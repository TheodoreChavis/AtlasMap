# AtlasMap

**An interactive atlas for exploring data center research across all 50 U.S. states.** Browse facility and project records, compare reported power and project status, and inspect available source links and location evidence.

## What’s included

- **4,192 research records across 50 states**, based on the collection updated December 3, 2026.
- Interactive U.S. map, state filters, search, status and facility-type filters, record details, state briefs, and CSV export.
- Record-level source links, evidence and verification notes where available.
- Location precision labels that distinguish street matches from approximate city, county, or state reference points.
- A browser-local CSV/JSON import feature for exploring additional records.

A record can describe a facility, a campus, a project phase, or several sites. Records may overlap, so the record count is **not** a count of unique physical buildings. Reported power figures keep their original basis; facility capacity, IT load, utility service, campus buildout, estimates, and generation are different measures and should not be added together. Source claims and dates come from the included research collection; verify important claims against the linked sources before relying on them.

## Run locally

You need Python 3 and a modern browser. No package installation or build step is required.

1. Clone the repository and move into it:

   ```sh
   git clone https://github.com/TheodoreChavis/AtlasMap.git
   cd AtlasMap
   ```

2. Start a local static web server from the repository root:

   ```sh
   python3 -m http.server 8000 --directory dist
   ```

3. Open [http://localhost:8000](http://localhost:8000).

Serve the `dist/` directory over HTTP; opening `index.html` directly as a `file://` URL will prevent the browser from fetching the data files. The research data and map boundaries are included in the repository. The background map tiles come from Esri and need an internet connection.

## Run on GitHub Pages

A workflow is included at `.github/workflows/pages.yml`. It publishes the static app from `dist/` whenever a commit is pushed to `main`, and can also be started manually.

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open **Actions** and wait for **Deploy AtlasMap to GitHub Pages** to finish.
4. Open the Pages URL shown in the workflow run or in **Settings → Pages**.

The site is a static app; GitHub Pages does not need a server-side runtime or secrets.

## Data and project files

The browser loads the compressed research dataset from ten files in `dist/data/`, joins them in order, and decompresses them locally. Keep all ten files together when copying or publishing the app.

| Path | Contents |
| --- | --- |
| `dist/index.html` | App page and interface |
| `dist/app.js` | Search, filters, map, details, import, and data loading |
| `dist/style.css` | App styling |
| `dist/data/data-01.gz` … `data-10.gz` | Compressed research dataset |
| `dist/states.geojson` | State boundary geometry |
| `dist/vendor/` | Leaflet, marker clustering, and license files |
| `.github/workflows/pages.yml` | GitHub Pages deployment workflow |

## Notes

- Map tiles require an internet connection; the bundled records and state boundaries are served from this repository.
- Location markers communicate the precision recorded for each row. An approximate marker does not confirm a facility’s exact address.
- “Research records” are research entries, not a verified count of operating facilities.
- The app does not independently validate every underlying claim. Use the record’s source links and notes to review information.
