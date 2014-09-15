# Formatovanie kodu

Pri formatovani kodu sa riadime [Google Python Style Guide](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html).

# Kodenie

## Vynimky

Vynimky, ktore boli sposobene nestandardnym vstupom (vlastny request mimo UI), treba nechat propagovat. Nestandardny vstup je napriklad, ak combo box dovoluje vybrat rok studia od 1 do 5 a na vstupe bude nieco ine.

Ostatne vynimky by sa mali "prebalit" do konkretnej hlasky, ktora bude zrozumitelna pre pouzivatela.