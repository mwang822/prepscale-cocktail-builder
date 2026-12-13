# PrepScale — Cocktail Builder v3

Offline-first recipe scaling app for the Hunan-style cocktail program.

## Use
1. Open `index.html` in a modern browser, or serve this folder from a local/static web server.
2. Select a cocktail and prep or batch recipe.
3. Choose **I HAVE** to scale from an ingredient on hand, or **I NEED** to scale to a finished-product quantity.
4. Enter the amount. Results update automatically as you type.

### Calculator behavior
- The ingredient selector in **I HAVE** displays ingredient names only; the default recipe quantity is prefilled in the quantity field.
- Garden State Adjacent defaults to Tomatoes and limits the **I HAVE** reference choices to Tomatoes, English cucumber and Fennel bulb. The produce mix updates live as the quantity changes.
- **I NEED** uses only the recipe's finished product as the scaling reference.
- Recipes without a confirmed finished yield cannot be scaled in **I NEED** mode until the yield is added in the recipe library.
- Mass and volume are not automatically interconverted.

## Recipe data
The initial library includes the user-provided recipes available at the time of this build. Unknown yields are left blank/variable. Unconfirmed recipes are not populated with invented ingredient ratios. The Saturday Morning Cartoons Earl Grey quantities are preserved as a discrepancy note.

Use Recipe library to add, edit or delete formulas. Export recipe backup regularly; browser storage is local to that device/browser.

## Install / offline
For full PWA installation and service-worker offline caching, serve over localhost or HTTPS. Opening the HTML file directly still allows local use, but service workers may not run under `file://`.
