# Planetarium

Res genom solsystemet, lär dig planeternas namn och samla stämplar i rymdpasset. Spelas på https://jmai80.github.io/planetarium/

- `src/data.js` himlakroppar, fakta, ledtrådar och uppdrag. Lägg till ett uppdrag genom att lägga till en rad i `UPPDRAG`.
- `src/varld.js` solsystemet i 3D, utan knappar och sidor, så att det kan delas med en VR-version.
- `src/spel.js` kameran, korten, passet och uppdragen. `src/ljud.js` gör allt ljud i webbläsaren.
- `verktyg/manytor.js` målar ytorna på månar som saknar fri bild.

Bygg: `npm install` och sedan `npm run build`, som skriver `spel.js`.

Planeternas plats i banan räknas ut för rätt datum (medellongitud enligt JPL). Banorna är förenklade till cirklar, och avstånd och storlekar är förminskade så att allt får plats. Knappen Storlek visar rätt storlekar.

## Bilder

Solen, planeterna, månen, Saturnus ringar och Vintergatan: [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), förminskade och omsparade som webp. Övriga månar, Pluto och kometen är målade för spelet och är inte kartor.
