# 🐟 Rybičky pro kočičky

Dotyková hra pro kočky na tablet a mobil. Rybky plavou z jednoho kraje obrazovky
na druhý, kočka na ně klepne tlapkou, ozve se jemný cink, rybka zmizí a padnou
penízky. Za nasbírané penízky se v shopu odemykají větší, barevnější rybky
v různých tvarech (zlatička, velrybka, žralok, hvězdička, duhová rybka).
Hra má úrovně, které se postupně zrychlují.

## Instalace a spuštění

1. Rozbal ZIP.
2. Přenes `index.html` na tablet/mobil (AirDrop, e-mail, Drive, kabel) **nebo**
   nahraj celou složku na GitHub / jiný webhosting jako `index.html`.
3. Otevři `index.html` v prohlížeči (Chrome, Safari). Hra běží offline,
   bez instalace, na celou obrazovku.

### Rychlý tip pro „appku" na tabletu

Otevři hru v prohlížeči a klepni na *Sdílet → Přidat na plochu*. Na ploše se
objeví ikona a hra se spouští na celou obrazovku jako aplikace.

## Proč tyto barvy?

Kočky jsou dichromaty: nejlépe vidí **modrou a žlutou** (žlutozelenou), červená
a zelená pro ně splývají do šedivých tónů. Proto je pozadí hry tmavě modré
a rybky jasné žluto-modré, s velkorysou zónou zásahu pro nepřesné tlapky.

## Obsah ZIP

- `index.html` – celá hra (jediný soubor, vše v jednom)
- `README.md` – tento návod

## Struktura hry (pro vývojáře)

- Čistě HTML5 Canvas + JavaScript, bez závislostí
- Zvuky generované přes WebAudio API (žádné zvukové soubory)
- Úrovně: každá další úroveň rybky zrychlí a přibude jich víc
- Shop: 6 typů rybek s rostoucí hodnotou penízků

## TODO / nápady na rozšíření

- [ ] Ukládání postupu do localStorage (penízky a koupené rybky přežijí zavření)
- [ ] Režim „kočičí hodiny": obrazovka se nepřepne do spánku
- [ ] GitHub Pages nasazení: firytova.github.io/kocki-hra-rybicky
