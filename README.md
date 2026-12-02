# Igaz vagy hamis? – A számításelmélet alapjai II.

Gyakorlóoldal az ELTE *A számításelmélet alapjai II.* vizsga 1. feladatához (20 igaz/hamis állítás).

**Élő oldal:** https://daavid-codes.github.io/szamelm2-igaz-hamis/

## Mit tud

- **207 állítás** 11 témában: nulladrendű és elsőrendű logika, aszimptotika, Turing-gépek, számosság, eldönthetőség, Chomsky-hierarchia és LKA, P/NP, NP-teljes problémák, coNP, tárbonyolultság és PSPACE.
- Minden állításhoz **magyarázat** és az előadás sorszáma tartozik.
- **Vizsga-szimuláció:** 20 véletlen állítás a papíros lap mintájára (igaz/hamis jelölőnégyzetek), beadás után pontszámmal és magyarázatokkal.
- **Gyakorlás:** egyesével, azonnali visszajelzéssel. Billentyűk: `I` = igaz, `H` = hamis, `Enter` = következő.
- **Mintavizsga:** a mintavizsga 20 állítása.
- **Hibáim:** a rosszul megválaszolt állítások újragyakorlása (a böngésző `localStorage`-ában tárolva).
- Témaszűrő, mobilbarát elrendezés, világos/sötét téma.

## Felépítés

Egyetlen önálló `index.html` – nincs build, nincs függőség (csak a Google Fonts betűtípus). Az állításbank a fájlban lévő `Q` tömb:

```js
["téma", "állítás", 1 /* igaz */ vagy 0 /* hamis */, "magyarázat", előadás_sorszáma, 1 /* mintavizsgában is (opcionális) */]
```

Új állítás felvételéhez elég egy sort hozzáadni a tömbhöz.

## Futtatás helyben

Nyisd meg az `index.html`-t böngészőben, vagy:

```sh
python3 -m http.server
```

## Forrás

Az állítások Tichler Krisztián előadásdiái és a kiadott mintavizsgák alapján készültek. Nem hivatalos anyag – hibát találsz? Nyiss egy issue-t.
