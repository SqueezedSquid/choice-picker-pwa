# Choice Picker
Samostojna PWA brez zunanjih odvisnosti. 2–12 enakovrednih možnosti, One Spin, First to Three, First to Five. Vsako vrtenje je ročno. Zobnik odpre Spin Tuner; test ne vpliva na igro. Nastavitve, imena in način se hranijo lokalno.

## Objava
Ustvari javni GitHub repozitorij `choice-picker-pwa`, naloži vsebino te mape (index.html v korenu), Settings → Pages → Deploy from a branch → main → / (root) → Save. Na iPhonu odpri objavljeni HTTPS URL v Safariju, Share → Add to Home Screen → Add. Po prvem spletnem zagonu preveri delovanje v letalskem načinu.

## Lokalni preizkus
`python3 -m http.server 8000` v korenu projekta; odpri http://localhost:8000. Test logike: `node tests/engine.test.js`.

## Posodobitve
Ob spremembi produkcijskih datotek spremeni CACHE v sw.js. Aplikacija ponudi posodobitev izven aktivnega odločanja. Haptika je odvisna od podpore brskalnika; iOS je praviloma ne podpira. Naključnost uporablja crypto.getRandomValues z rejection sampling; nastavitve animacije ne vplivajo na izbor.
