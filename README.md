# Naša malá farma

Útulná farmárska hra na mobil. Beží priamo v prehliadači, netreba nič inštalovať.

## Ako ju spustiť cez GitHub Pages

1. Nahraj obsah tohto priečinka do repozitára tak, aby bol `index.html` hneď na začiatku, nie v podpriečinku.
2. Otvor **Settings → Pages**.
3. V časti **Build and deployment** vyber **Deploy from a branch**, vetvu **main** a priečinok **/ (root)**. Potvrď cez **Save**.
4. Po chvíli sa na tej istej stránke objaví adresa hry.

## Ako ju pridať na plochu iPhonu

1. Otvor adresu hry v Safari.
2. Ťukni na **Zdieľať** a potom na **Pridať na plochu**.
3. Hraj už len cez ikonu na ploche. Postup v Safari a postup cez ikonu sa ukladajú oddelene.

## Čo je v priečinku

- `index.html`: celá hra
- `sprites/`: obrázky
- `audio/`: hudba
- `icons/` a `manifest.webmanifest`: ikona a názov na ploche

## Ako ju skúsiť v počítači

Hru treba otvoriť cez malý server, inak sa nenačíta hudba:

    python3 -m http.server 8000

Potom otvor `http://localhost:8000`.
