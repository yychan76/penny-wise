# PennyWise

PennyWise is a browser-based grocery unit price calculator that helps you compare products fairly across different package sizes and units.

It supports single items and multi-packs, converts weight and volume measurements, identifies the best deal in each category, and can save and share your product list.

## Features

- Calculate unit prices for items, bundles, and multi-packs
- Compare weight, volume, and count-based products
- Choose a display unit such as per kg, per 100 g, per litre, or per item
- Convert between grams, kilograms, ounces, pounds, millilitres, litres, fluid ounces, cups, and tablespoons
- Convert between kilograms and litres using preset or custom liquid densities
- Compare deals within categories and highlight the lowest unit price
- Suggest a category automatically from the product name
- Configure a currency symbol
- Enter manual exchange rates for optional base-currency comparisons
- Search, filter, sort, edit, and delete saved products
- Export and import product lists as JSON
- Store products and settings locally in the browser
- Install as a standalone app on supported browsers
- Cache the app shell for offline use after it is served over localhost or HTTPS

## Getting Started

PennyWise has no build step or package dependencies.

### Open directly

Open `index.html` in a modern browser.

### Serve locally

From the project directory, run:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

Serving the app through localhost or HTTPS enables its service worker, installation prompt, and offline caching. Opening `index.html` directly still works, but PWA features are unavailable in that mode.

## Installing PennyWise

When supported by your browser, an **Install app** button appears in the header. Chromium-based browsers on Android and desktop can add PennyWise as a standalone application.

PennyWise includes a web app manifest and icons for PWA launch screens and home-screen installation:

- `icon-192.png` — 192 × 192 app icon
- `icon-512.png` — 512 × 512 app icon
- `maskable-512.png` — 512 × 512 maskable app icon
- `icon.svg` and `icon-maskable.svg` — additional SVG icons

The manifest also declares wide and narrow screenshots for richer install prompts on supported browsers.

The service worker uses an offline-first app-shell cache (`pennywise-v4`). It caches the app shell, manifest, and all manifest icons and screenshots on install, removes older PennyWise caches after activation, and caches successful same-origin requests as they are visited.

## Using PennyWise

1. Open the **Add** tab.
2. Enter the product name and category.
3. Choose **Single item** or **Bundle / multi-pack**.
4. Enter the shelf price and the amount per individual item.
5. Select the item's unit.
6. Save the product.

Open **My Products** to search and sort your list or change the display unit on a card. Open **Compare** to review the best deals grouped by category.

### Liquid density

For products sold by weight but commonly compared by volume, PennyWise can estimate litres using density.

For example, `1 kg` of a liquid with a density of `1.03 kg/L` is approximately `0.971 L`.

## Data Storage

PennyWise uses browser `localStorage`:

- Products: `unitprice.products`
- Settings: `unitprice.settings`

Data remains in the browser profile and device where it was entered. Clearing browser storage removes it.

Use **Settings > Share your list with family** to export a JSON file. An imported list can replace the current list or merge with it.

## Currency and Exchange Rates

The currency symbol is cosmetic and does not perform live conversion. Base-currency comparison uses manually entered rates that you maintain:

```text
base currency 1 = units of another currency
```

For example, `SGD 1 = 0.75 USD`.

## Browser Support

Use a current version of Chrome, Edge, Firefox, or Safari.

## Project Structure

```text
.
├── index.html           # Application markup, styles, and JavaScript
├── manifest.webmanifest # PWA name, colors, start URL, and icons
├── sw.js                # Offline app-shell cache and service worker
├── icon.svg             # PWA and browser icon
├── icon-maskable.svg    # Maskable PWA icon
├── icon-192.png         # 192 × 192 PWA icon
├── icon-512.png         # 512 × 512 PWA icon
├── maskable-512.png     # 512 × 512 maskable PWA icon
├── screenshot-wide.png   # 1280 × 800 PWA install screenshot
├── screenshot-mobile.png # 720 × 1280 PWA install screenshot
├── make-icons.html       # Browser-based PNG icon generator
├── make-screenshots.html # Browser-based PWA screenshot generator
├── LICENSE              # GNU General Public License v3
└── README.md
```

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
