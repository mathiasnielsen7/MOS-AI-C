# MOSAIC – mobilversion (v0.41)

MOSAIC er et wargame, der viser Mosaic Warfare og en AI-understøttet drone assault brigade.
Denne mappe er klar til GitHub Pages. Den kan installeres som app på telefonen og virker uden net, når den først er åbnet én gang.

## Upload til GitHub (via browseren)
1. Opret et nyt repository på github.com, fx `mosaic`. Det skal være **Public**, for GitHub Pages på gratis konti kræver offentlige repos.
2. Vælg **Add file → Upload files**. Træk **alle filer fra denne mappe** ind, også `.nojekyll`. Tryk **Commit changes**.
   - Spillet er delt i tre filer (`mosaic.1–3.txt`) på hver ca. 9 MB, fordi GitHub højst tager imod 25 MB pr. fil via browseren.
3. Gå til **Settings → Pages**. Vælg *Source: Deploy from a branch*, *Branch: main* og */ (root)*, og tryk **Save**.
4. Efter 1–2 minutter ligger spillet på `https://<dit-brugernavn>.github.io/mosaic/`.

## Installer på telefonen
- **iPhone (Safari):** Åbn adressen, vent til spillet er indlæst, og vælg derefter **Del → Føj til hjemmeskærm**.
- **Android (Chrome):** Åbn adressen og vælg **⋮ → Installer app** (eller *Føj til startskærm*).

Den første åbning henter ca. 28 MB, så brug gerne wifi. Derefter ligger alt på telefonen, og appen starter også i flytilstand.

## Brug på telefonen
- Vælg AO, blå og rød ORBAT og profil, og tryk **▶ START AUTONOM SIMULATION**. Tryk derefter på målområdet, eller vælg **BRUG RØDT HOVEDFORSVAR**.
- **Statuslinjen øverst** har STOP, instruktørkamera og hastighederne II, 1×, 5×, 30× og 120×. Tryk på teksten for at folde den ud.
- **◐-skyderen** øverst til højre dæmper kortet.
- **LAG** slår kortlag til og fra, fx bevægelsespile, luftdomæne og køretøjer.
- Kortet styres med fingrene: én finger panorerer eller drejer, to fingre zoomer.

## Opdatering til en ny version
Erstat `mosaic.1–3.txt` med de nye filer. Ret derefter `VERSION` i `sw.js` (fx til `mosaic-v0.41`), så telefonen henter den nye version næste gang appen åbnes med net. Hvis den nye version har en anden størrelse, skal tallet `TOTAL` i `index.html` også rettes; det bruges kun til statuslinjen under indlæsning.
