# DSA 301 - Project 3

Interactive cartography and spatial analysis project using NYC taxi pickup data.

## Author

- Name: Kerem Zeybek
- Student ID: 34147
- Course: DSA 301

## Project overview

This project delivers a single interactive HTML report that covers three tasks:

1. Graticule and projection reasoning (Web Mercator vs Albers Equal-Area Conic)
2. Map label placement with overlap-aware positioning
3. Kernel Density Estimation (KDE) heatmap with temporal filtering and bandwidth control

The report is fully viewable in a browser and uses Leaflet and XLSX parsing in the client.

## Repository structure

- `DSA301_P3_34147_Zeybek.html`: Main report page containing all tasks, maps, controls, and written analysis.
- `NYC-5April2016-TaxiTrips.csv`: Raw trip dataset (CSV).
- `NYC-5April2016-TaxiTrips.xlsx`: Dataset used by the HTML app for in-browser loading.
- `task1-graticules.jpeg`: Task 1 sketch image displayed in the report.
- `.gitignore`: Ignore rules for OS/editor files and excluded submission folder.

## Ignored content

The folder `DSA301_P3_34147_Zeybek/` is intentionally excluded from version control.

## Features implemented

### Task 1: Graticules and projection selection

- Includes a visual sketch image for projection comparison.
- Explains when to prefer:
  - Web Mercator for interactive web maps (shape/angle familiarity and ecosystem compatibility)
  - Albers Equal-Area Conic for area-normalized thematic maps
- Includes projection identification rationale based on graticule behavior.

### Task 2: Label placement

- Loads trip data and converts pickup coordinates into valid lat/lon points.
- Aggregates pickups with a grid clustering approach and ranks top hotspots.
- Draws hotspot markers and rank labels.
- Uses a four-position label strategy with collision checks.
- Adds leader lines when the preferred label position is not available.
- Recomputes label layout after zoom changes.

### Task 3: KDE heatmap

- Renders a second interactive map for density visualization.
- Allows kernel radius (bandwidth) adjustment via slider.
- Supports temporal slicing:
  - All Day
  - Morning (07:00 - 09:59)
  - Midday (12:00 - 14:59)
  - Evening (18:00 - 21:59)
- Shows active trip count for the current filter.
- Uses dynamic intensity ceiling values to keep visual contrast across filtered subsets.

## Technologies used

- HTML, CSS, JavaScript
- Leaflet 1.9.4
- Leaflet.heat
- SheetJS (XLSX)
- OpenStreetMap tiles

## How to run

### Option A (recommended): run via local server

Using a local server avoids browser restrictions on local file requests.

1. Open terminal in the project root.
2. Start a server, for example:

```bash
python3 -m http.server 8000
```

3. Open:

```text
http://localhost:8000/DSA301_P3_34147_Zeybek.html
```

### Option B: open HTML directly

If you open the HTML file directly (file://), some browsers may block automatic loading of the XLSX file.

In that case, use the fallback upload panel shown at the top of the page and select:

- `NYC-5April2016-TaxiTrips.xlsx`

## Data notes

- Pickup coordinates are sanitized in the script to handle scaled or comma-formatted values.
- Spatial filtering keeps points within expected NYC bounds before analysis.
- Time parsing supports multiple datetime formats used in spreadsheet exports.
