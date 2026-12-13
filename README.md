# PrepScale — Cocktail Builder v8

Offline-first recipe scaling app for the Hunan-style cocktail program.

## Use
1. Open `index.html` in a modern browser, or serve this folder from a local/static web server.
2. Select a cocktail and prep or batch recipe.
3. Choose **I HAVE** to scale from an ingredient on hand, or **I NEED** to scale to a finished-product quantity.
4. Enter the amount. Results update automatically as you type.

### Calculator behavior
- The **I HAVE** reference ingredients appear as selectable tag buttons for every recipe; selecting a tag pre-fills its original recipe quantity. Garden State Adjacent defaults to Tomatoes and offers only Tomatoes, English cucumber and Fennel bulb. All recipe calculations update live as the quantity changes.
- **I NEED** uses only the recipe's finished product as the scaling reference.
- Recipes without a confirmed finished yield cannot be scaled in **I NEED** mode until the yield is added in the recipe library.
- Mass and volume are not automatically interconverted.

## Recipe data
The initial library includes the user-provided recipes available at the time of this build. Unknown yields are left blank/variable. Unconfirmed recipes are not populated with invented ingredient ratios. The Saturday Morning Cartoons Earl Grey quantities are preserved as a discrepancy note.

Use Recipe library to add, edit or delete formulas. Export recipe backup regularly; browser storage is local to that device/browser.

## Install / offline
For full PWA installation and service-worker offline caching, serve over localhost or HTTPS. Opening the HTML file directly still allows local use, but service workers may not run under `file://`.

### Summer Echoes — Guava purée clarification
- I HAVE reference: Guava purée only, default 360 oz.
- Recipe basis: 360 oz guava purée + 175 oz water; 21 g pectinase, 51 g Kieselsol and 51 g chitosan.
- Warm with pectinase at 95–105°F for 60–90 minutes; add Kieselsol, wait 20–30 minutes, then add chitosan; settle overnight, decant and finish through the Spinzall.
- Finished yield is variable; measure the actual clarified yield before calculating cordial additions.

### Baijiu By The Bayou — Shiitake ghee wash
- Reference options: Michter’s Rye whiskey (default, 9,000 ml), Ghee (750 g), and dried shiitake mushrooms (90 g) only.
- Method and temperatures/times are included in the recipe instructions.
- Finished yield is variable and should be measured after fat separation.
