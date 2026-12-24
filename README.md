# ROUTEMATE

**Explore More. Travel Smarter.** A responsive, static road trip planner focused on India, built with HTML, CSS and vanilla JavaScript. It uses open routing and map services without requiring an API key. The app runs without a build step and can be hosted on GitHub Pages or Cloudflare Pages.

## Run locally

Serve this directory with any static HTTP server. For example, with Python installed:

```sh
python -m http.server 8000
```

Open `http://localhost:8000`. A local server is needed for browser geolocation and reliable fetch requests; opening the HTML file directly may limit those features. No dependencies need installing.

## Project structure

```text
index.html          Landing page and quick route search
explore.html        Destination cards and category filters
planner.html        Leaflet map, route planning, fuel and budget estimates
vehicles.html       Local vehicle garage
destination.html    Destination editorial notes
guides.html         Sample itineraries and saved destinations
css/style.css       Shared visual system and layout
css/responsive.css  Responsive layout and navigation
css/pages.css       Supporting page components
js/app.js           Shared navigation, home cards and preferences
js/storage.js       LocalStorage wrapper and toast notifications
js/vehicle-manager.js Vehicle persistence and select options
js/routing.js       Nominatim lookup, OSRM route and Leaflet map
js/fuel-calculator.js Fuel and EV energy estimate
js/trip-planner.js  Trip budget, saved trips and print
manifest.json       Basic PWA metadata
```

## Features

- Route locations and optional stops are geocoded and routed live; route distance and duration are returned by OSRM. No route is shown if the routing service fails.
- Leaflet map shows OpenStreetMap tiles, endpoint/stop markers and the returned driving route.
- Browser geolocation can fill the starting location, subject to user permission.
- Vehicle garage supports create, edit and delete for bikes, scooters, hatchbacks, sedans and SUVs; petrol, diesel, CNG and electric; optional nickname, fuel tank, and user-entered price.
- Fuel estimate uses distance divided by user-entered km/L. EV estimate uses distance × user-entered kWh/100 km ÷ 100. Costs use the optional user-entered ₹/L or ₹/kWh. Round-trip can be estimated by doubling distance; per-person cost is in the budget splitter.
- Trip budget supports fuel, tolls, accommodation, food, parking, miscellaneous and people; trips and destination saves persist in LocalStorage. Trip summaries can be printed.
- Destination/guide copy is clearly editorial sample content. There are no invented live business listings, fuel prices, opening hours or weather values.
- Light/dark preference and saved vehicles, trips and destinations are stored locally in the browser.

Fuel use and costs are estimates. Mileage, traffic, terrain, route conditions, load and driving style affect actual consumption. Enter prices and efficiency from your own sources. Routes are driving directions and may be incomplete or unavailable.

## GitHub upload

Create a GitHub repository, then from this project directory run:

```sh
git init
git add .
git commit -m "Build ROUTEMATE travel planner"
git branch -M main
git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git push -u origin main
```

The project contains no build step. GitHub Pages can serve the repository root as a static site (Settings → Pages → deploy from `main` and `/ (root)`).

## Cloudflare Pages

1. In Cloudflare dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
2. Select the repository and production branch (`main`).
3. Choose **No framework**. Leave the build command empty and set the output directory to `/` (repository root).
4. Deploy. Every HTML page and asset uses relative paths; no server function or secret is required.

Alternatively, use Cloudflare Wrangler Pages direct upload after installing/configuring Wrangler in your own environment. No Cloudflare account credentials are needed by this project.

## External services and limits

- **OpenStreetMap tile servers** (`tile.openstreetmap.org`): community service with attribution and fair-use requirements. Do not bulk download, prefetch or treat as an SLA-backed production tile CDN. For substantial production traffic, choose a suitable tile provider or self-host.
- **Nominatim** (`nominatim.openstreetmap.org`): public geocoder with a strict usage policy and limited capacity. This app queries only after user submissions and sends an identifying app name via browser defaults where supported; avoid autocomplete/polling or high volume. For production scale, use a compliant hosted provider or self-host Nominatim. Public Nominatim may block clients and browser CORS/policy restrictions may apply.
- **OSRM demo server** (`router.project-osrm.org`): public demo routing endpoint, no availability or throughput guarantee. Use a hosted or self-managed OSRM-compatible service for production traffic. Errors are surfaced to the user.
- **Unsplash image URLs** are used as remote editorial photography and require network access; images may change or be unavailable.
- Google Fonts is optional remote typography; system sans-serif fallbacks are configured.

## Future backend opportunities

Flask and MongoDB can replace the LocalStorage boundary for accounts, synced vehicles, saved trips, shared itineraries and expense collaboration. A backend could also provide rate-limited geocoding/routing proxying, verified places/POI ingestion, current weather, accommodation/restaurant integrations and user-generated reviews. These live provider integrations require suitable data sources, privacy controls and applicable API terms; the current app does not fabricate them.
