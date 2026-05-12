# YAAACE Community Safety Data Portal

A static website hosting interactive consoles that analyze Toronto Police Service open data through a violence prevention lens.

## Structure

```
index.html               Portal home page
homicides.html           Console 01 — Homicides (blue)
shootings.html           Console 02 — Shootings & firearm discharges (teal)
neighbourhoods.html      Console 03 — Neighbourhood crime rates (deep green)
neighbourhoods.geojson   Boundary file required by Console 03's Map tab
README.md                This file
```

Each console is a self-contained HTML file with its data embedded inline. All files use system fonts and CDN-hosted libraries (Chart.js, Leaflet), with no build step required.

**One exception:** `neighbourhoods.html` requires a sibling `neighbourhoods.geojson` file in the same folder for its Map tab to work. All other tabs (city-wide trend, crime mix, rankings, concentration, year-over-year change, neighbourhood profile) work without the GeoJSON. If the file is missing, the Map tab shows a clear error message with a download link.

## Setting up the GeoJSON

Download the 158-hood boundary file from the City of Toronto Open Data Portal:

<https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/fc443770-ef0a-4025-9c2c-2cb558bfab00/resource/0719053b-28b7-48ea-b863-068823a93aaa/download/neighbourhoods-4326.geojson>

Save it as `neighbourhoods.geojson` (rename from `neighbourhoods-4326.geojson`) in the same folder as the HTML files. It's about 2-3 MB.

The console expects WGS84/EPSG:4326 (the `4326` variant). The `2952` projection variant will not work with Leaflet.

## Adding a new console later

1. Build the new console as a self-contained `.html` file in the same visual style. Use one of the existing consoles as a template — copy the header, tab navigation, sources modal, and back-link pattern.
2. Pick a distinctive accent color and define it in the file's CSS as `--<name>-700` (the existing consoles use `#2C5F8C`, `#2C7A7B`, and `#2F855A`).
3. In `index.html`:
   - Add the color variable to the `:root` block (e.g. `--newconsole: #XYZABC`)
   - Add a per-card accent rule: `.card-newconsole { --card-accent: var(--newconsole); }`
   - Add an `<a href="newconsole.html" class="card card-newconsole">` card following the pattern of the three existing cards

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. In repo Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site will be live at `https://<username>.github.io/<repo-name>/`.
4. To use a custom domain, add a `CNAME` file containing the domain name, and configure DNS at the registrar.

## Color palette per console

| # | Console | Accent | Hex |
|---|---|---|---|
| 01 | Homicides | Blue | `#2C5F8C` |
| 02 | Shootings | Teal | `#2C7A7B` |
| 03 | Neighbourhood crime rates | Deep green | `#2F855A` |

## Data sources

All consoles use data from the Toronto Police Service Public Safety Data Portal at <https://data.torontopolice.on.ca/>, published under the Open Government Licence (Ontario). Each console's Data & sources tab includes a downloadable copy of the dataset used and a link to the latest version on the TPS portal.

The neighbourhood boundary file is from the City of Toronto Open Data Portal (`open.toronto.ca`).
