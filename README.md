# TransitPulse Malaysia — Smarter Rail Mobility

**Malaysian Data Innovation Talent (MDIT) Datathon 2026: Global Challenge**

An end-to-end railway passenger demand analytics, forecasting, and evidence-based service planning platform built exclusively on official Malaysian open datasets.

- **Live Deployed Dashboard:** https://transitpulsemalaysia.vercel.app/
- **GitHub Repository:** https://github.com/HONGJIABAO/TransitPulse
- **Written Report:** [`404 Name Not Found_Datathon2026_Report.pdf`](404%20Name%20Not%20Found_Datathon2026_Report.pdf) (Official MDIT 2026 technical report)
- **Video Presentation:** [`404 Name Not Found_Datathon2026_VidPre.mp4`](https://drive.google.com/file/d/1nG1Q79W1EzjlbRLHrjLrGUN3KphHOrP7/view?usp=sharing) (Google Drive walkthrough)
- **Static Data Product:** [`Data Product.pdf`](Data%20Product.pdf) (20-page widescreen 16:9 export)
- **Evaluator Guide:** [`README.txt`](README.txt) (Plain-text launch instructions, software versions & assumptions)
- **Licence:** [MIT License](LICENSE) (Application code) · **CC BY 4.0** (Official Malaysian open datasets)

---

## Project & Team Metadata

| Field | Details |
| :--- | :--- |
| **Project Title** | TransitPulse Malaysia — Smarter Rail Mobility |
| **Competition** | Malaysian Data Innovation Talent (MDIT) Datathon 2026: Global Challenge *(Universiti Teknologi MARA / inStats)* |
| **Team Name** | `404 Name Not Found` |
| **Team Members** | **Hong Jia Bao**, **Lee Pei Yuan**, **Leong Jia Ling**, **Parthiv Gunalan** |
| **Affiliation** | Faculty of Computing, Universiti Teknologi Malaysia (UTM), Skudai, Johor |
| **Supervisor / Advisor** | **Dr. Ahmad Najmi bin Amerhaider Nuar** *(Department of Applied Computing and Artificial Intelligence, Universiti Teknologi Malaysia)* |
| **Primary SDG Alignment** | **SDG 9** (Industry, Innovation & Infrastructure) · **SDG 8** (Decent Work & Economic Growth) |
| **Complementary SDGs** | **SDG 11** (Sustainable Cities & Communities) · **SDG 16** (Peace, Justice & Strong Institutions) |

---

## Official MDIT 2026 Submission Deliverables

| Deliverable | Package / Filename | Description |
| :--- | :--- | :--- |
| **1. Written Report** | [`404 Name Not Found_Datathon2026_Report.pdf`](404%20Name%20Not%20Found_Datathon2026_Report.pdf) | Comprehensive technical and analytical report covering Introduction, Literature Review, Reframed Problem Statement & Scope, Multi-Source Methodology & SDG Alignment, Module 1–4 Findings, Interactive Dashboard Output, Decision-Making Criteria, Conclusion, and APA References. |
| **2. Interactive & Static Data Product** | `404 Name Not Found_Datathon2026_dashboard.zip` | Includes the live Vercel web app (https://transitpulsemalaysia.vercel.app/), complete React + TypeScript + Vite source/build ([`frontend/`](frontend/package.json)), reproducible Python pipelines ([`backend/`](backend/requirements.txt)), 20-page high-resolution static export ([`Data Product.pdf`](Data%20Product.pdf)), plain-text evaluator guide ([`README.txt`](README.txt)), and official Malaysian open datasets (`Data Sources/` in submission archive; raw cache & SHA-256 manifests under `backend/data/`). |
| **3. Video Presentation** | [`404 Name Not Found_Datathon2026_VidPre.mp4`](https://drive.google.com/file/d/1nG1Q79W1EzjlbRLHrjLrGUN3KphHOrP7/view?usp=sharing) | Concise (< 5-minute) walkthrough demonstrating problem framing, live interactive controls across Modules 1–4, verified findings, operational recommendations, and SDG contributions. |

---

## Analytical Architecture & Modules (Modules 1–4)

TransitPulse Malaysia uses a **decoupled static-analytics architecture** designed for zero runtime server dependencies and deterministic reproducibility. Heavy ingestion, multi-million-row origin-destination (OD) aggregation, GTFS topology reconstruction, and time-series/ML backtesting execute offline in Python (`Polars`, `Pandas`, `PyArrow`, `Statsmodels`, `LightGBM`, `Scikit-learn`), emitting schema-validated JSON and GeoJSON bundles rendered client-side by `React 19`, `TypeScript`, `Vite 8`, `MapLibre GL` (2.5D WebGL), `Leaflet`, and `Apache ECharts`.

| Module | Source & Methodology | Core Analytical Capabilities & Verified Metrics |
| :--- | :--- | :--- |
| **Module 1: Network Overview** | [`NetworkOverview.tsx`](frontend/src/modules/module1_network_overview/NetworkOverview.tsx) · [`MODULE1_METHODOLOGY.md`](frontend/src/modules/module1_network_overview/MODULE1_METHODOLOGY.md) | Nationwide **2.5D Malaysia Rail Atlas** (`20` rail layers, `38` landmark models), **1.78B** cumulative headline trips (`Jan 2019–Aug 2026`; **+8.24% YoY** in 2025; **+4.44% YTD** in 2026), isolated legacy 4-line baseline (**+20.34%** daily growth vs. `Jan–Aug 2019`), `P50/P75/P90` station boarding tiers (`311` GTFS joins), and empirical KTM Komuter weekday peak windows (**07:00–09:00 AM** & **18:00–20:00 PM**, 47.6% of weekday volume). |
| **Module 2: OD Flow & Peak Hours** | [`OdPeakHours.tsx`](frontend/src/modules/module2_od_peak_hours/OdPeakHours.tsx) · [`SCHEMA_AND_METHODOLOGY.md`](backend/pipelines/module2_capacity_screening/SCHEMA_AND_METHODOLOGY.md) | Multimodal OD flow map covering **205.0M** aligned physical trips across **22,126 directional corridors** (`8.6 km` weighted avg haul; `-79%` midday lull), **Panel 1: Station Demand Intelligence** across all `6` 2026 OD datasets (**388** station-service records, led by `Bukit Bintang` at `24,834`/day), and **Panel 2: Capacity & Service Bottlenecks** screening **156 directed Komuter segments** with strict flow conservation ($D_{\text{in}} - A + B = D_{\text{out}}$), flagging **35 oversubscribed segments (> 100%)** led by `Gurun → Sungai Petani` (**280.4% load ratio**, `+2` extra trains/hr, `253.0%–427.3%` KITS temporal band). |
| **Module 3: Demand Drivers & Forecasting** | [`DriversForecast.tsx`](frontend/src/modules/module3_drivers_forecast/DriversForecast.tsx) · [`MODULE3_METHODOLOGY.md`](backend/pipelines/MODULE3_METHODOLOGY.md) | Multi-window Pearson correlation analysis across JPJ vehicle registrations, unsubsidised RON95/diesel prices, and DOSM labour/unemployment (`n = 92` months), **LightGBM** (`LGBMRegressor`) nonlinear feature importance, and leak-free **Additive Holt-Winters (Undamped)** `3M / 6M / 12M` forecasts selected via horizon-purged chronological splits (`2024-07-01`), achieving **3.19% $H=12$ holdout MAPE** (`32.57M/mo` 6-month forecast plateau) with an OOS-RMSE Indicative Prediction Range. |
| **Module 4: Service Planning & Accessibility** | [`ServicePlanning.tsx`](frontend/src/modules/module4_service_planning/ServicePlanning.tsx) | Four-station interactive planning workbench: **SP01** GTFS scheduled departures & LRT3 nominal carrying capacity (**229** weekday departures; **142,896** nominal places/day) + network service intensity; **SP02** 90-day LRT3 planning scenarios (`Low/Base/High`) & 14-day terminal holdout watchlist; **SP03** 2026 daily calendar & matched-weekday holiday impact (**-36.70%**); and **SP04** interactive Leaflet district equity screening across **8 Klang Valley districts**. |

---

## UN SDG Alignment & Official Malaysian Open Data Sources

- **SDG 9 (Industry, Innovation & Infrastructure):** Quantifies post-COVID load intensification across legacy rail corridors, identifies structural directional segment bottlenecks, and aligns GTFS timetable supply and LRT3 nominal capacity with forecasted demand.
- **SDG 8 (Decent Work & Economic Growth):** Empirical weekday peak-hour profiling (`07:00–09:00` AM, `18:00–20:00` PM; +47.0% Komuter / +51.0% Rapid Rail weekday uplift) and national labour-market driver analysis (`u_rate`, `lf_employed`).
- **SDG 11 (Sustainable Cities & Communities):** Evaluates physical station density against DOSM district household income and absolute poverty across 8 Klang Valley districts in support of the **Thirteenth Malaysia Plan (RMK13)** 40% public transport modal share target.
- **SDG 16 (Peace, Justice & Strong Institutions):** Enforces zero-fabrication missing-vs-zero semantics, administrative ticket exclusions (`18,847` `Penalty`/`Unknown` rows isolated), SHA-256 provenance manifests, and chronological anti-leakage audits.

| Official Portal / Agency | Integrated Datasets (CC BY 4.0) | Provenance Manifest |
| :--- | :--- | :--- |
| **OpenDOSM / MOT / Prasarana / KTMB** (`data.gov.my`) | `ridership_headline`, `ridership_ktmb_daily`, `ridership_od_rapidrail_daily` (`5.62M+` rows), `ridership_od_komuter` (`7.04M+` rows), `komuter_utara`, `ets`, `intercity`, `shuttle_tebrau` | [`module2_station_demand/source_manifest.json`](backend/data/module2_station_demand/source_manifest.json) |
| **data.gov.my Developer API & KTMB** | Prasarana Rapid Rail KL & KTMB Static GTFS feeds, `ETS-REDCARD.pdf` (2023), Nov 2026 Komuter timetables & KVDT2 notices | [`module2_capacity_screening/source_manifest.json`](backend/data/module2_capacity_screening/source_manifest.json) |
| **DOSM / StatsDW, JPJ, MOF / KPDN & JPM** | Monthly labour force (`u_rate`, `lf_employed`), district population, income & poverty surveys (2022/2024), JPJ vehicle registrations, RON95/diesel market prices, KL/Selangor holiday calendars, DOSM state geodata | [`MODULE3_METHODOLOGY.md`](backend/pipelines/MODULE3_METHODOLOGY.md) |

---

## Project Structure

```text
TrafficPulse/
├── 404 Name Not Found_Datathon2026_Report.pdf # Official MDIT 2026 written technical report
├── Data Product.pdf                         # 20-page high-resolution 16:9 static dashboard export
├── README.txt                               # Plain-text MDIT 2026 evaluator guide (Section B.5)
├── README.md                                # Complete repository overview & technical documentation
├── LICENSE                                  # MIT License
├── frontend/
│   ├── src/
│   │   ├── data/                            # Pre-aggregated JSON/GeoJSON datasets (Modules 1–3)
│   │   ├── modules/
│   │   │   ├── module1_network_overview/    # Module 1: Network Overview & 2.5D Rail Atlas
│   │   │   ├── module2_od_peak_hours/       # Module 2: OD Flow Map, Panel 1 Station Demand & Panel 2 Capacity
│   │   │   ├── module3_drivers_forecast/    # Module 3: Demand Drivers & Holt-Winters Forecasting
│   │   │   ├── module4_service_planning/    # Module 4: Service Readiness, Scenarios, Calendar & Equity (SP01–SP04)
│   │   │   ├── module4_whatif_simulator/    # Legacy simulator prototype (outside active navigation)
│   │   │   └── shared/                      # Shared types, Navbar shell, TelemetryIcon & palettes
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── public/                              # Static branding assets (logo.png, favicon.svg, icons.svg)
│   ├── tests/                               # Node.js automated verification suites (6 test files)
│   ├── package.json
│   └── vite.config.ts
├── backend/
│   ├── data/
│   │   ├── README.md                        # Raw/processed pipeline data layout guide
│   │   ├── raw/                             # Raw OpenDOSM/DOSM inputs (large >100MB CSVs gitignored)
│   │   ├── module2_station_demand/          # SHA-256 provenance manifest for 6 OD & GTFS feeds
│   │   ├── module2_capacity_screening/      # SHA-256 provenance manifest for 21 GTFS & KTMB feeds
│   │   └── processed/                       # Intermediate pipeline cache (gitignored)
│   ├── pipelines/
│   │   ├── module1_geospatial.py            # Module 1: Headline KPIs, legacy 4-line & Komuter peak calculation
│   │   ├── module1_rail_geometry.py         # Module 1: Rapid Rail GTFS shape builder
│   │   ├── module1_national_context.py      # Module 1: DOSM borders & KTMB schematic corridors
│   │   ├── module1_station_registry.py      # Module 1: Canonical GTFS station registry (311 joins)
│   │   ├── module1_station_ridership.py     # Module 1: Monthly station boardings & growth metrics
│   │   ├── module2_od_aggregation.py        # Module 2: Upper OD aggregation & Haversine haul stats
│   │   ├── module2_station_demand/          # Module 2 Panel 1: 6-service station demand pipeline
│   │   ├── module2_capacity_screening/      # Module 2 Panel 2: Segment capacity, flow conservation & pytest suite
│   │   ├── module3_demand_forecast.py       # Module 3: Purged model selection, Holt-Winters & LGBM drivers
│   │   └── test_module3_demand_forecast.py  # Module 3: Anti-leakage & reconciliation unit tests
│   └── requirements.txt
└── .gitignore                               # Excludes >333MB raw CSVs and heavy caches
```

---

## Verified Tech Stack

- **Frontend Runtime & Visualization:** `Node.js v24.15.0`, `npm 11.12.1`, `React 19.3.1`, `TypeScript 7.0.2`, `Vite 8.3.8`, `Apache ECharts 6.1.0`, `MapLibre GL JS 6.19.0`, `Leaflet 1.9.4` / `react-leaflet 5.0.0`, `Oxlint 1.94.0` (see [`frontend/package.json`](frontend/package.json)).
- **Offline Python Pipelines:** `Python 3.14.4`, `Polars 2.0.0`, `NumPy 2.5.4`, `Scikit-learn 1.9.1`, `LightGBM 4.7.0`, `Statsmodels 0.15.0`, `PyArrow >= 15.0.0`, `Pandas >= 2.2.0` (see [`backend/requirements.txt`](backend/requirements.txt)).

---

## Quick Start & Verification

### Frontend (React + TypeScript)
```bash
cd frontend
npm install
npm run dev      # http://localhost:5173/
```
*(On Windows PowerShell where `.ps1` shims are restricted, use `npm.cmd install` and `npm.cmd run dev`.)*

Production build, local preview, linting, and automated checks (Node 24+):
```bash
cd frontend
npm run build
npm run preview  # http://localhost:4173/
npm run lint
node --test tests/network-map.test.mjs tests/module1-kpis.test.mjs tests/module2-od-analytics.test.mjs tests/module2-station-demand.test.mjs tests/module2-capacity-screening.test.mjs tests/module3-analytics.test.mjs
```

### Backend (Offline Python Pipelines)
See [`backend/data/README.md`](backend/data/README.md) for placing large raw datasets (`>333 MB` `rapidrail_2026_daily.csv`) before regenerating static assets:
```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
Run Module 1–3 pipelines and verification tests from the repository root:
```powershell
python backend/pipelines/module1_geospatial.py
python backend/pipelines/module2_od_aggregation.py
python backend/pipelines/module3_demand_forecast.py
pytest backend/pipelines/test_module3_demand_forecast.py backend/pipelines/module2_capacity_screening/test_capacity_screening.py
```

---

## Data Scope, Assumptions & Limitations

- **Observed vs. Forecast vs. Nominal Screening Distinction:** Historical ridership (`network_overview.json`) and OD counts (`od_summary.json`, station demand) measure **observed demand**, whereas Module 2 Panel 2 (`load_ratio_pct`) and Module 4 (`SP01`–`SP02`) evaluate **nominal scheduled capacities** (`1,118` pax KV 6-car SCS, `400` pax Komuter Utara 3-car EMU, `624` pax LRT3 3-car train) and **model forecasts** rather than physical onboard load sensors.
- **Daily-Only Rapid Rail OD Granularity:** Prasarana Rapid Rail OD (`rapidrail_2026_daily.csv`) provides daily totals only; hourly profiles strictly reflect hourly-instrumented KTMB feeds (or explicitly labelled KTM proxy sensitivities in Module 4 `SP01`).
- **Correlations vs. Causality & Anti-Leakage:** Module 3 enforces a strict `2026-08-31` information cutoff (`n = 92` months) and labels out-of-sample rolling RMSE bands as an **Indicative Prediction Range**; Pearson correlations reflect statistical co-movement rather than causal elasticity.
- **No External Plugins or API Keys Required:** All analytical JSON/GeoJSON assets are bundled locally inside `frontend/`. Street/building vector context tiles (OpenFreeMap / OSM ODbL) gracefully fall back if viewed offline.


## Malaysia 2.5D Overview map

The Overview uses MapLibre GL with OpenFreeMap/OpenStreetMap vector tiles and
extruded building footprints. No API key is required. The country mask isolates
Malaysia, including Sabah and Sarawak. One **2D / 2.5D** switch applies nationwide;
there are no region-view tabs. In 2D, both landmark models and building
footprints are hidden. In 2.5D, 38 grey landmark models use distinctive architectural silhouettes,
with white OSM blocks around them at city scale. The national atlas places East
Malaysia closer at 70% scale (explicitly labelled, with its distance scale hidden).
Station, route, state and landmark layers share this display-only transform;
zooming to level 9 or selecting a destination restores geographic coordinates. Select a
model to zoom in; city scale adds small white building blocks automatically.
All 20 railway layers retain their checked-in geometry and colours at every zoom,
including the published KTMB shuttle stop sequences. No rail geometry is rerouted
to accommodate decorative landmarks, and no Sarawak railway is invented.
The default national models use 0.8 times the original dimensions (applied once), with
a lighter monochrome palette and land-constrained placement. The default selection
contains 13 landmarks; additional assets remain available in detailed views. Minor
state-label overlap is allowed without shrinking or hiding miniatures. Railway and
station clearance has much greater placement priority than decorative labels. The original
36 detailed models retain identical geometry, materials and scale. Penang Bridge
and Mount Kinabalu add two monochrome models at verified geographic anchors.
Their location references are [Penang Bridge](https://en.wikipedia.org/wiki/Penang_Bridge)
and [Mount Kinabalu](https://mapcarta.com/15859528).
Nearby landmarks appear progressively as the map zooms in, and models expose
their names on hover and in the destination selector. Landmark dimensions are exaggerated at country scale and settle to architectural
massing at city scale; these are not surveyed models. The initial camera fits
both halves of Malaysia to the available panel and refits on resize/fullscreen
until the user pans, zooms or selects a destination. Buildings depend on
internet access, OSM coverage and WebGL. Local station and route data remains
available when the tile service fails. Fullscreen preserves the map controls,
landmarks, route overlays and selected station details.

Rapid Rail geometry and station positions come from the official
[data.gov.my GTFS API](https://developer.data.gov.my/realtime-api/gtfs-static)
(Prasarana, CC BY 4.0). The checked-in `rapid_rail_geometry.json` is a compact
snapshot, not a realtime train feed. Refresh from the repository root with:

```powershell
python backend/pipelines/module1_rail_geometry.py --refresh
```

Without `--refresh`, the pipeline uses `backend/data/raw/rapid-rail-gtfs.zip`
when available. It validates the feed before replacing the previous snapshot.
The atlas displays 20 route/service layers: seven Rapid Rail routes, nine KTMB
services, ERL Ekspres and Transit, Sabah State Railway, and Penang Hill Railway.
KTMB's official feed has no track shapes, so its longest published stop sequence
per service is drawn as a schematic corridor. ERL, Sabah and Penang Hill use
approximate reference corridors, with no invented ridership. All reference
geometry is marked with an asterisk in the map legend. Route geometry represents
the current snapshot at every timeline date, not historical service availability.

Country/state outlines come from [DOSM geodata](https://github.com/dosm-malaysia/data-open/tree/main/datasets/geodata).
Refresh the outlines and KTMB services with:

```powershell
python backend/pipelines/module1_national_context.py --refresh
```

Omit `--refresh` to rebuild from the public-data cache in `backend/data/raw`.
Landmark locations and supplementary corridors are maintained in
`frontend/src/modules/module1_network_overview/nationalAtlas.ts`; grey architectural
massing geometry is in `landmarkModels.ts` in the same directory.

Fixed-size station circles use six categories: teal below P50, yellow from P50,
orange from P75, and red from P90 of positive monthly station boardings within
the selected line. Nearest-rank percentiles include ties; camera changes do not
recalculate the cohort. Hollow circles are recorded zero and grey is missing.
These are origin-trip totals, not occupancy, capacity or realtime crowding.
`Unknown`, `Penalty`, foreign stops and invalid positions are excluded.

The nationwide Klang Valley point represents the **highest observed category**,
not a regional sum. Its tooltip reports measured/eligible station coverage.
Only complete all-zero coverage produces a hollow point. The operational rail
catchment (101.25–102.25 E, 2.45–3.75 N) includes outer commuter terminals and the
airport; it is not an administrative boundary. Clicking it fits the complete
supported catchment in the geographic map. Zoom thresholds 9/8 prevent flicker;
zooming out restores the representative, and direct station selection bypasses it.

High/top stations breathe, top stations have a coordinated expanding ring and
subtle double heartbeat, and hovered/selected routes have a decorative energy
trail along their existing geometry. A shared loop pauses during camera movement,
when the page is hidden, and for reduced-motion preferences. Missing/zero stations
have no demand effects. These effects never represent live train positions.

The station registry joins cached official GTFS `stop_times` to `trips` and matches
existing station identifiers or normalised names, independently of demand data:

```powershell
python backend/pipelines/module1_station_registry.py
```

The checked-in audit has 288 existing-record route mappings and 22 added official
stop records. It retains 28 unmatched legacy records without inventing GTFS route
membership. These counts precede the map's invalid/foreign-stop exclusions.
Unmatched entries are listed in `frontend/src/data/verified_station_registry.json`.
KTMB stations added without a verified ridership join remain **No data**. This
registry does not move existing stations, infer missing observations, or turn
stop-to-stop schematic corridors into surveyed track geometry.

Run the map's geographic, missing-data and style checks with Node 24+:

```powershell
cd frontend
node --test tests/network-map.test.mjs
npm run build
```
