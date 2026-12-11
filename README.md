# PrepScale — Cocktail Builder

Offline-first recipe scaling app for the Hunan-style cocktail program.

## Use
1. Open `index.html` in a modern browser, or serve this folder from a local/static web server.
2. Select a cocktail.
3. Select one of that cocktail's prep or batch recipes.
4. Select the ingredient you want to scale from.
5. Choose **I HAVE** to scale from stock on hand, or **I NEED** to scale to a target amount of that ingredient.
6. Enter the amount and compatible unit, then build the recipe.

The app scales every recipe ingredient proportionally from the selected reference ingredient. It does not convert mass to volume.

## Recipe data
The initial library includes the user-provided recipes available at the time of this build. Unknown yields are left blank/variable. Unconfirmed recipes are not populated with invented ingredient ratios. The Saturday Morning Cartoons Earl Grey quantities are preserved as a discrepancy note.

Use Recipe library to add, edit or delete formulas. Export recipe backup regularly; browser storage is local to that device/browser.

## Install / offline
For full PWA installation and service-worker offline caching, serve over localhost or HTTPS. Opening the HTML file directly still allows local use, but service workers may not run under `file://`.
