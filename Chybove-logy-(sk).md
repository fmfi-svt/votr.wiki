Tu je zoznam tagov pre chybové hlášky. Všeobecný úvod do chybových logov je v [#60](https://github.com/fmfi-svt/votr/pull/60).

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

### %KnownLoginError
Rôzne problémy čo môžu nastať počas loginu o ktorých vieme a netreba ich riešiť.

### %afterconnerror
Tento `aisikl.exceptions.AISParseError: Unexpected script in result frame response` vznikol preto, že AIS povedal `Interna chyba: Interna chyba: WebUI - Spracovanie predosleho requestu este neskoncilo.`, lebo Votr poslal ďalší request príliš skoro po poslednom %ConnectionError. To je neškodné (používateľ asi uvidí iba ten ConnectionError), ale nechceme to v logoch. Issue [#62](https://github.com/fmfi-svt/votr/issues/62).

### %badrequest
Používateľ zadal zlú URL. To teoreticky nie je naša chyba, ale mohli by sme to riešiť lepšie (issue [#65](https://github.com/fmfi-svt/votr/issues/65)).
ValueErrory medzi 2014-12-18 a 2015-01-08: na konci URL chýba bodka.

### %deployerror
Deployli sme novú verziu Votru, ktorá mení formát sessionov, respektíve nejakú triedu ukladanú v sessionoch (napr. Application), a zabudli sme vymazať sessiony, takže Votr načítal dáta v starom formáte.

### %issue*N*
Popísané v danom GitHub issue.

### %commit*HHHHHHHHHH*
Fixnuté v danom Git commite (ak nemá issue).