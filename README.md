# Igaz vagy hamis? – A számításelmélet alapjai II.

Gyakorlóoldal az ELTE *A számításelmélet alapjai II.* vizsga 1. feladatához (20 igaz/hamis állítás).

**Élő oldal:** https://daavid-codes.github.io/szamelm2-igaz-hamis/

## Mit tud

- **211 állítás** 11 témában: nulladrendű és elsőrendű logika, aszimptotika, Turing-gépek, számosság, eldönthetőség, Chomsky-hierarchia és LKA, P/NP, NP-teljes problémák, coNP, tárbonyolultság és PSPACE.
- Minden állításhoz **magyarázat** és az előadás sorszáma tartozik.
- **Vizsga-szimuláció:** 20 véletlen állítás a papíros lap mintájára (igaz/hamis jelölőnégyzetek), beadás után pontszámmal és magyarázatokkal.
- **Gyakorlás:** egyesével, azonnali visszajelzéssel. Billentyűk: `I` = igaz, `H` = hamis, `Enter` = következő, `E` = elmélet. Vizsgalapon `↑`/`↓` lépked, `I`/`H` jelöl.
- **Korábbi vizsgák:** a 4 korábbi vizsgalap igaz/hamis feladata eredeti sorrendben (20 + 15 + 15 + 20 kérdés), vagy véletlen 20 a korábbi vizsgakérdések közül. Gyakorlásnál és vizsga-szimulációnál a ★ szűrővel csak ezek kérhetők. A [razak1989-féle kérdésbank](https://razak1989.github.io/Szamelm2/) összes kérdése benne van; ahol a bank válasza szerintem hibás, a magyarázat jelzi.
- **Hibáim:** a rosszul megválaszolt állítások újragyakorlása (a böngésző `localStorage`-ában tárolva).
- **Kapcsolódó elmélet:** minden állítás mellett egy jegyzetlap a hozzá tartozó definíciókkal és tételekkel (41 elméleti kártya, előadás-hivatkozással). Gyakorlásnál a válasz után nyílik ki, vizsga-szimulációnál beadás után (vagy kérésre, `E`).
- **Turing-szalag haladásjelző:** a kérdések a szalag cellái, a fej (qₖ) az aktuális kérdésen áll, a cellákba I/H kerül; a szalagon a kérdések közt lehet lépkedni.
- **Telefonra optimalizálva:** vizsgán egyesével lapozós kártyanézet (húzással is), alsó válaszsáv nagy Igaz/Hamis gombokkal, alulról felcsúszó elméletpanel, mindig elérhető „Beadom” a szalag mellett; asztalin bármikor váltható lap- és kártyanézet.
- Témaszűrő, eredmény témakörönként, világos/sötét téma.

## llms.txt

A teljes elméleti anyag (vizsgajegyzet, korábbi vizsgák kidolgozva, a 211 állítás válaszokkal) egyetlen szövegfájlban, nyelvi modelleknek: **https://daavid-codes.github.io/szamelm2-igaz-hamis/llms.txt**. Egy LLM-nek ezt megadva meg tudja oldani a feltöltött igaz/hamis és definíciós feladatokat.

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
