Pri vývoji Votru sa často hodí experimentovať. Keď vývojár pridáva podporu pre novú činnosť alebo aplikáciu, väčšinou to spraví ručne v AISe a popri tom prekladá všetko čo robí a všetko čo sa stane do Votr kódu. Na toto sú veľmi užitočné Jupyter notebooky. (Terminológia: Jupyter notebooky podporujú veľa jazykov, Pythonová verzia sa volá IPython.)

Notebooky sú kríženci medzi normálnym príkazovým riadkom a skriptami. Príkazy sa dajú písať po jednom podľa aktuálnej situácie, ale keď treba, celý program sa dá spustiť odznova.

### Ako nainštalovať a spustiť JupyterLab

```
./x uv run --with jupyterlab jupyter lab
```

Bonus: vyrob adresár `notebooks` a spusti Jupyter s `--preferred-dir=notebooks`.

### Čo napísať do nového notebooku

```py
from nbenv import *
client = await create_client(ais, get_login_params())
```

To spustíme (Shift+Enter) a dostaneme nový `client`. Čo sa s ním dá robiť:

```py
# Volať fladgejt metódy
await client.get_som_student()

# Zistiť zoznam aplikácii
await aisikl.portal.get_apps(client.context)

# Otvárať aplikácie, ktoré už poznáme
app = await client._open_administracia_studia()

# Otvárať nové aplikácie
url = '/ais/servlets/WebUIServlet?...'
app, ops = await Application.open(client.context, url)
await app.awaited_open_main_dialog(ops)

# Robiť veci v otvorených aplikáciach
app.d.components
await app.d.nejakyTextField.write('obsah')
with app.collect_operations() as ops: await app.d.nejakyButton.click()
await app.awaited_open_dialog(ops)
```

Funkcia `get_login_params()` si prvýkrát vypýta meno a heslo a uloží ho v `/tmp/votrlogin-$USER`. Vďaka tomu nebude heslo nikdy viditeľné na obrazovke alebo uložené v ipynb súbore.

### Ako v AISe zistiť ID konkrétnych komponentov

Toto technicky nesúvisí s IPythonom, ale hodí sa vedieť:

Votr pristupuje ku komponentom v `app.d.*` podľa interných IDčiek, ktoré majú v AISe. Kompletný zoznam sa dá vytiahnuť s `app.d.components`, ale nie vždy je zjavné, ktoré ID korešponduje s ktorým viditeľným komponentom. Ak otvoríme AIS aplikáciu v normálnom prehliadači, sú dva spôsoby, ako zistiť ID nejakého tlačidla / tabuľky / atď:

1. Ctrl+Alt+Shift+ľavým kliknúť na komponent ukáže jeho ID. Pozor: stále to zaberie ako kliknutie (napr. stlačené tlačidlo sa aktivuje).
2. Otvoríme developer tools, stlačíme inspect element, a klikneme na hľadanú vec. Potom ideme vyššie (napríklad stláčaním šípky vľavo) až kým nenájdeme vhodného predka (napr. z tabuľkovej bunky až po koreň celej tabuľky), a prečítame si jeho `id=""`.

### Ako sa prihlásiť na AIS betu

```py
client = await create_client(ais_beta, get_login_params())
```

### Ako sa prihlásiť s cookie

```py
client = await create_client(ais, dict(
    type='cookie',
    ais_cookie='hodnota JSESSIONID cookie z ais2.uniba.sk',
))
```

### Ako spustiť celý notebook odznova

Stlačíme "Kernel" &rightarrow; "Restart Kernel and Run All Cells".

Hodí sa pridať si na to klávesovú skratku. Podľa https://stackoverflow.com/a/65304663:

* Otvor "Settings" &rightarrow; "Settings Editor".
* Vpravo hore stlač "JSON Settings Editor" alebo "Advanced Settings Editor".
* Otvor "Keyboard Shortcuts".
* Napíš do "User Preferences":
  ```json
  {
      "shortcuts": [
          {
              "args": {},
              "command": "runmenu:restart-and-run-all",
              "keys": [
                  "9",
                  "9"
              ],
              "selector": "[data-jp-code-runner]"
          }
      ]
  }
  ```
* Ulož nastavenia s Ctrl+S.
* Odteraz keď v notebooku dvakrát za sebou stlačíš "9", notebook sa vykoná odznovu.

### Ako vyrábať notebooky v podadresári

Cez `uv` už to funguje samo od seba. Kedysi bolo treba na začiatok notebooku napísať:

<del>

```py
import sys
sys.path[0] = '..'
```

</del>
