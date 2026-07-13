# FieldRecord - Spark Homes Repair Estimator

FieldRecord is a mobile-first, offline-capable property acquisition notebook and repair-cost estimator built for the Spark Homes Developer Contest.

## Live use

Open `index.html` through a static web server or deploy the repository with GitHub Pages. No build tools, package installation, backend, or database are required.

For local testing, run one of these commands from the repository folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Core capabilities

- Multiple saved property files using `localStorage`
- Configurable Bathrooms, Bedrooms, Living/Common areas, Kitchen, Exterior, Interior/General, and Systems rooms
- Repair groups with No Action Needed, Needs Review, and Scope Work states
- Quantity, per-project field-price override, notes, serial/model data, and photos
- Add custom line items, delete lines, and restore them
- Global standard-price updates through CSV upload
- Real-time totals, progress, cost concentration, readiness, and repair-cost-per-square-foot metrics
- Creative addition: deal analysis with MAO, projected profit, ROI, stress tests, and protected-offer calculation
- ZIP export containing a multi-sheet Excel workbook and evidence photos
- Installable PWA with cache-first offline support

## Files

- `index.html` - complete application
- `manifest.json` - PWA metadata
- `sw.js` - cache-first service worker
- `icon-192.png`, `icon-512.png` - PWA icons
- `Akshay_Raavi_Spark_Homes_Writeup.pdf` - one-page contest writeup

## Technical approach

The application is implemented with vanilla HTML, CSS, and JavaScript. Pricing, application data, ZIP creation, and a minimal XLSX writer are embedded directly in the app, so core use and export do not depend on third-party CDN availability.

## Browser support

Designed for Chrome on Android and Safari on iOS. Camera capture uses a standard file input with `accept="image/*"` and `capture="environment"`.
