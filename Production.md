This page collects notes on how Votr's Python server runs in production.

## Load balancing

**Each Python worker process listens on its own socket address. Our reverse proxy is explicitly configured to balance between them.**

Rationale:

Sharing a single listening address works nicely in two kinds of daemons:

1. Simple synchronous ones, where each process or thread calls accept() only when it's idle. Load balancing is done for free by the kernel's accept queue. Example: sync Python.
2. Single-process runtimes with work stealing. Any idle thread can pick up any queued task, so it doesn't matter which thread originally accepted the connection. Examples: Go, BEAM, Tokio.

It does not work so nicely when multiple independent processes (or threads with their own task queues) all call accept() alongside other work. Example: async Python. The kernel does not guarantee a balanced distribution of incoming connections -- they can pile up in a few workers. The [Node.js `cluster` docs](https://nodejs.org/api/cluster.html#how-it-works) say the same. (Their solution is to accept only in the primary process and give fds to workers.)

Round-robin might not be desirable anyway, even if the kernel could do it. If some requests are much slower than others, it's better to balance by least active requests (or a randomized variant thereof). A real load balancer can do that.

For what it's worth: if HTTP/2 is used between the reverse proxy and the application, one connection can carry multiple concurrent requests. In practice this doesn't change the calculus: real load balancers are request-aware, and if you don't use one, you can disable concurrency (e.g. `h2_max_concurrent_streams = 1`).

Larp disclosure: none of this really matters. Votr's traffic is tiny. Honestly, I just wanted to do it the Right Way™.

## Process management

**Workers are managed by systemd. Each process is its own systemd service. They directly call the single-process `anycorn.serve()` API.**

Rationale:

Firstly, we can give each worker its own socket address (see [Load balancing](#load-balancing)).

Secondly, the built-in process supervisor in Hypercorn/Anycorn has a number of problems:

- If any worker dies for any reason (e.g. SIGKILL from the OOM killer), the supervisor doesn't restart it. Instead, it shuts down all the other workers and exits.
- It logs almost nothing: only worker starts, but not reloads, shutdowns, or worker deaths.
- It never sends SIGKILL. A worker stuck in an infinite loop makes the supervisor wait forever. (This hurts more on reload (SIGHUP) than on shutdown (SIGTERM), because on shutdown systemd eventually SIGKILLs the whole service anyway.)
- Reload (SIGHUP) stops all old workers, waits for them to exit (up to `graceful_timeout`), and only then spawns new ones. Queued clients must wait.
- It does too much work inside signal handlers. It's a code smell, and an unforced error when `anyio` was right there. (I/O is especially risky due to Python locks, so they got lucky by not logging.)
- It doesn't support SIGUSR1 to reopen log files (see [Server logs](#server-logs)).

Smaller complaints:

- In development, the reloader dies on syntax errors in your code. We'd need an outer loop around it.
- It always prepends the CWD to `sys.path`, even if the app could be imported without it.
- Workers needlessly poll for shutdown messages with `anyio.sleep(0.1)`.
- The CLI depends on `rich-click`, whose dependency tree is bigger than I'd like. `argparse` would have been fine.

## Blue-green deployment

**There are two sets of workers, "blue" and "green", listening on separate addresses. Only one set is live at a time; our reverse proxy switches between them on deploy. But both run on the same machine, from the same Git clone.**

Rationale:

1. Less downtime during version upgrades. This goal is traditionally accomplished with a reload (SIGHUP) signal. But neither Anycorn's supervisor nor our systemd setup handles SIGHUP well enough, and even servers that do handle it usually can't use it to upgrade the server itself.
2. The new version can be tested before it goes live.
3. Quick rollbacks: just switch the reverse proxy to the previous set, running the old code.

Larp disclosure: I'm not sure how much these reasons actually apply to Votr.

1. Technically true, but Votr version upgrades are usually disruptive to users anyway: sessions must be deleted because of incompatible pickle data.
2. Only theoretical. Our deploy script doesn't do this. A separate `votr-beta` instance is used for testing, which works well enough, despite not using the exact same `local_settings`.
3. True rollback has never been tried.

Arguably, restarting workers with SIGTERM, and tolerating a few seconds of downtime and some interrupted requests, may well have been enough.

Given all that, I went with a half-assed version in which both worker sets share the same Git repo. It's more convenient for manual operations, but worse for isolation. It mostly works because Python imports code at process startup.

## Server logs

**Global access and error logs are written to files, mostly through `logging`, and are rotated with `logrotate` and SIGUSR1.**

Rationale:

This is the most common approach.

The runner-up is a separate logging service connected with a pipe or named FIFO. Such designs have some advantages (e.g. exact file size caps, no need for SIGUSR1), but write atomicity is a problem. If several processes concurrently write to the same pipe, only writes of PIPE_BUF bytes or fewer (4096 on Linux) are [guaranteed](https://www.man7.org/linux/man-pages/man3/write.3p.html#:~:text=PIPE_BUF) not to interleave. Python tracebacks can easily exceed this threshold, especially with Trio and exception groups (e.g. ~18 KB errors from RequestTimeoutMiddleware).

Files fare better. Empirically, Python's `logging` makes one write() call per message, newline included, and doesn't preventively split long messages into fixed-size chunks. The Linux kernel accepts large write() calls ([up to 2 GB](https://www.man7.org/linux/man-pages/man2/write.2.html#:~:text=0x7ffff000)), and keeps O_APPEND writes from interleaving.

In theory, Unix sockets might get the best of both. Unix stream sockets don't have an officially documented threshold like PIPE_BUF, but empirically it's ~36 KB (see `unix_stream_sendmsg`). Unix datagram sockets are [reliable and ordered](https://man7.org/linux/man-pages/man7/unix.7.html), unlike UDP, and datagram sizes up to ~128 KB [may be possible](https://stackoverflow.com/q/4729315). One notable hurdle is that they can't be opened with a simple open(), nor duplicated with open("/dev/stderr"). Another is that few logging tools support them.

journald is, of course, a notable tool based on Unix sockets. It's a poor fit because it puts all logs into one database. The stream of access logs would overwhelm other system logs. `journalctl -u` can filter by unit, but not exclude a unit. journald storage also isn't very disk space efficient.
