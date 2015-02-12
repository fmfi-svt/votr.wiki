Tu je zoznam tagov pre chybové hlášky. Všeobecný úvod do chybových logov je v #60.

### %open
Chyba je nevyriešená a nevieme, čo ju spôsobilo.

### %OSError
Nepodarilo sa poslať dáta klientovi -- prerušilo sa spojenie (napríklad používateľ zavrel Votr kartu). Netreba riešiť.

### %unauthorized
Nastane, keď sa snažíme otvoriť novú aplikáciu, ale AIS login už vypršal. (Keď posielame request existujúcej aplikácii a vyprší login, je to AISApplicationClosedError.) Netreba riešiť.

### %SQLError
AIS má problémy so svojou Oracle databázou. Väčšinou len dočasný problém. Netreba riešiť.

### %ConnectionError
Votr sa nevie pripojiť na AIS, alebo sa TCP spojenie nečakane prerušilo. Predpokladáme, že je to chyba na strane AISu, ale ťažko povedať. Zatiaľ to neriešime, kým ich je málo.

### %HTTPError
Votr sa úspešne pripojil na AIS a dostal chybový HTTP status (503, 500 apod). Netreba riešiť.

### %LoggedOutError
REST login vypršal, treba nový cosign cookie. Netreba riešiť.