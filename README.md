# Cook kapitány utolsó útja

Interaktív térkép James Cook harmadik, utolsó útjáról (1776–1780): 49 megálló és 7 további horgonyzóhely, mai és korhű stílusú térképpel.

A nyilak a haladási irányt mutatják, a sárga vonal az Északnyugati átjárót, amelyet Cook keresett (a ma ismert, Amundsen-féle útvonal).

A fehér fokhálózat a nagyítással sűrűsödik; a szaggatott fehér vonal a két sarkkör (66,56°).

## Megnyitás

Az oldal fájlokból tölti be az adatait, ezért webszerver kell hozzá, például GitHub Pages. Saját gépen:

    python3 -m http.server

majd a böngészőben: http://localhost:8000

## Fájlok

- `index.html`: az oldal és a térkép kódja
- `data.js`: a megállók, dátumok, leírások és az útvonal
- `world.json`: világtérkép (Natural Earth, world-atlas)
- `detail.json`: részletes partvonalak a megállók környékén (Natural Earth)

A megállók közti útvonal és a horgonyzóhelyek helye közelítő. A korhű változat új rajz, a partvonala mai felmérésből származik.

Források: Captain Cook Society, Wikipedia, az 1784-es útleírás.
