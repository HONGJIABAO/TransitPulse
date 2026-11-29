================================================================================
TRANSITPULSE MALAYSIA - SMARTER RAIL MOBILITY
MDIT: Global Challenge 2026 - Official Submission README
================================================================================

1. PROJECT METADATA, OVERVIEW & PACKAGE CONTENTS MANIFEST
--------------------------------------------------------------------------------
Project Title : TransitPulse Malaysia - Smarter Rail Mobility
Competition   : Malaysian Data Innovation Talent (MDIT) Datathon 2026:
                Global Challenge (Universiti Teknologi MARA / inStats)
Team Name     : 404 Name Not Found
Team Members  : Hong Jia Bao, Lee Pei Yuan, Leong Jia Ling, Parthiv Gunalan
Institution   : Faculty of Computing, Universiti Teknologi Malaysia (UTM),
                Skudai, Johor, Malaysia
Advisor       : Dr. Ahmad Najmi bin Amerhaider Nuar
                (Department of Applied Computing and Artificial Intelligence,
                Universiti Teknologi Malaysia)
Live Web App  : https://transitpulsemalaysia.vercel.app/
GitHub Repo   : https://github.com/HONGJIABAO/TransitPulse
Video Demo    : https://drive.google.com/file/d/1nG1Q79W1EzjlbRLHrjLrGUN3KphHOrP7/view?usp=sharing
Licence       : MIT License (Code) | CC BY 4.0 (Official Malaysian Open Data)

Summary:
TransitPulse Malaysia is an interactive rail passenger demand analytics,
forecasting, and evidence-based service planning platform built for APAD, MOT,
Prasarana (Rapid Rail), KTMB, and urban transport planners. It advances
Sustainable Development Goal 9 (Industry, Innovation and Infrastructure) and
Sustainable Development Goal 8 (Decent Work and Economic Growth), with
complementary alignment to SDG 11 (Sustainable Cities) and SDG 16 (Transparent
Institutions). All metrics are derived exclusively from official Malaysian open
datasets (CC BY 4.0) via OpenDOSM / data.gov.my, DOSM / StatsDW, Prasarana KL
and KTMB Static GTFS feeds, JPJ, MOF / KPDN, and JPM holiday calendars.

Submission Package Contents Manifest (404 Name Not Found_Datathon2026_dashboard.zip):
- README.txt
    Plain-text evaluator guide covering software versions, launch steps,
    interactive navigation instructions, zero-plugin requirements, and
    analytical/technical limitations (MDIT Guidelines Sections B.5 & B.6).
- Data Product.pdf
    20-page widescreen (16:9) high-resolution static documentation export
    covering the executive cover/attribution page plus Modules 1 through 4.
- Data Sources/ (or backend/data/ in repository checkout)
    Official Malaysian open datasets and GTFS feeds used across the analytical
    pipelines, accompanied by SHA-256 provenance manifests
    (backend/data/*/source_manifest.json).
- frontend/
    Complete React + TypeScript + Vite dashboard source code, pre-aggregated
    static JSON/GeoJSON datasets (frontend/src/data/ and
    frontend/src/modules/module4_service_planning/data/), compiled production
    bundle (frontend/dist/), package manifests (package.json,
    package-lock.json), and automated frontend test suites (frontend/tests/).
- backend/
    Reproducible Python ETL, geospatial, forecasting, and capacity-screening
    pipelines (backend/pipelines/), Python dependency list
    (backend/requirements.txt), and open-data provenance manifests.
- README.md & LICENSE
    Full repository documentation and MIT Licence.


2. SOFTWARE NAME & VERSIONS USED (MDIT GUIDELINE 5.1)
--------------------------------------------------------------------------------
Frontend Runtime, Build Toolchain & Visualization Libraries:
- Node.js                 : v24.15.0 (Node.js 24+ recommended for tests/build)
- npm                     : 11.12.1
- React & React DOM       : 19.3.1
- TypeScript              : 7.0.2
- Vite                    : 8.3.8 (@vitejs/plugin-react 6.3.0)
- Apache ECharts          : 6.1.0 (echarts-for-react 3.1.0)
- MapLibre GL JS          : 6.19.0 (2.5D WebGL Malaysia Rail Atlas)
- Leaflet & React-Leaflet : 1.9.4 / 5.0.0 (OD Flow & District Choropleth Maps)
- Oxlint                  : 1.94.0

Offline Python Data Processing, Geospatial & Forecasting Pipeline:
- Python                  : 3.14.4 (reproducibility seed = 42)
- Polars                  : 2.0.0 (requirements: >= 1.0.0)
- NumPy                   : 2.5.4 (requirements: >= 1.26.0)
- Scikit-learn            : 1.9.1 (requirements: >= 1.4.0)
- LightGBM                : 4.7.0 (requirements: >= 4.3.0)
- Statsmodels             : 0.15.0 (requirements: >= 0.14.0)
- PyArrow                 : >= 15.0.0
- Pandas                  : >= 2.2.0

Supported Web Browsers & Display Recommendation:
- Browsers   : Google Chrome 120+, Microsoft Edge 120+, Mozilla Firefox 120+,
               or Apple Safari 17+ (WebGL enabled for 2.5D map view).
- Resolution : Desktop viewport >= 1280 x 720 recommended
               (1600 x 900 or 1920 x 1080 optimal).


3. STEP-BY-STEP INSTRUCTIONS TO OPEN & NAVIGATE THE DASHBOARD (GUIDELINE 5.2)
--------------------------------------------------------------------------------
Judges may evaluate the interactive dashboard either immediately online (Option
A) or locally from the bundled source/build with zero backend setup (Option B).
A 20-page static PDF reference is also included (Option C).

OPTION A - LIVE HOSTED WEB DASHBOARD (RECOMMENDED, ZERO SETUP)
1. Open Google Chrome, Microsoft Edge, Firefox, or Safari.
2. Navigate directly to:
      https://transitpulsemalaysia.vercel.app/
3. The dashboard loads immediately on the default "Network Overview" tab with
   all pre-aggregated analytical datasets already bundled.

OPTION B - LOCAL OFFLINE EXECUTION (FROM ARCHIVE ROOT)
Prerequisites: Node.js (v24.15.0 or Node 20+) and npm installed.
1. Open a terminal (Command Prompt, PowerShell, or Bash) in the root folder
   and move into the frontend directory:
      cd frontend
2. Install Node dependencies:
      npm install
   (Note for Windows PowerShell: if script execution policy blocks "npm",
   run "npm.cmd install" and "npm.cmd run dev" instead.)
3. Start the interactive development server:
      npm run dev
   Then open the local URL printed in the terminal (default):
      http://localhost:5173/
4. Optional - Run the compiled production preview locally:
      npm run build
      npm run preview
   Then open:
      http://localhost:4173/
5. Optional - Run linting and automated verification tests (Node 24+):
      npm run lint
      node --test tests/network-map.test.mjs

OPTION C - STATIC OFFLINE DOCUMENT FALLBACK
Open "Data Product.pdf" in any PDF reader for a complete 20-page 16:9 static
export capturing the Executive Cover, SDG Alignment, Malaysian Open Data
Credits, and all views across Modules 1 through 4.

--------------------------------------------------------------------------------
STEP-BY-STEP DASHBOARD NAVIGATION GUIDE (MODULES 1 TO 4)
--------------------------------------------------------------------------------
Use the top sticky navigation bar to switch cleanly across the four modules:
  [Network Overview] | [OD Flow & Peak Hours] |
  [Demand Drivers & Forecasting] | [Service Planning & Accessibility]

MODULE 1: NETWORK OVERVIEW (Baseline Demand & 2.5D Rail Atlas)
1. Top KPI Strip: Review Total Trips (1.8B, +8.24% YoY vs 2024), Busiest Line
   (LRT Kelana Jaya, 29.63% share), and Peak Hour (7 - 9 AM & PM 18:00-20:00
   for KTM Komuter, with interactive 24-hour weekday bar tooltip). Hover over
   any card for exact cumulative counts and methodological notes.
2. Left Sidebar (Network Filters & Ridership Trend): Select a Rail Line or
   Station and click "Apply" (or click the Reset button) to filter KPIs, the
   YTD Ridership Trend chart, and the map simultaneously.
3. Center 2.5D Malaysia Rail Atlas: Toggle between "2D" and "2.5D", click
   "Reset view" or the Expand (fullscreen) icon, zoom into Klang Valley or
   click any station marker to view monthly boardings, rank, and growth rate.
   Click "Rail lines +" to toggle the 20 corridor layers, or "Data & map
   sources" to inspect official OpenDOSM / GTFS provenance. Use the bottom
   Timeline Playbar (Jan 2019 - Aug 2026) to scrub or animate monthly history.
4. Right Sidebar: Click any bar in "Line Performance" to jump to that line, and
   hover over the "KTMB Services" donut chart to compare KTMB service shares.

MODULE 2: OD FLOW & PEAK HOURS (Corridors, Hotspots & Bottlenecks)
1. Upper KPI Strip & OD Analytics Filters: Review the 4 dynamic KPIs (Peak-Hour
   Demand, Top OD Corridor, Total Passenger Trips, Weekday vs Weekend Split).
   Use the left filter card to slice by Rail Network Mode (All Included, Rapid
   Rail, KTM Komuter, KTM Intercity), Time Horizon (Full 2026 Observed, Q1-Q4),
   and Day Profile Type (All Days, Weekdays Mon-Fri, Weekends Sat-Sun), then
   click "Apply". Click Short (<5km), Medium (5-25km), or Long (>25km) bars in
   the Trip Distance & Haul Profile card to isolate haul tiers.
2. Passenger OD Flow Map & Top OD Pairs: Switch between "Klang Valley" and
   "Peninsular Malaysia" map presets, scrub the 2026 monthly timeline bar, or
   click any directional arc / row in "Top Passenger OD Pairs" (or search by
   station name) to open the "Corridor Focus" detail card.
3. Temporal Charts: Scroll below the map to inspect the "Weekday x Hour
   Passenger Demand Heatmap" and "Weekday vs Weekend Hourly Profile" ECharts.
4. Passenger Demand & Capacity Intelligence (Panels 1 & 2): Use the local view
   switcher ("All Panels (2)", "Panel 1 - Station Demand", "Panel 2 - Capacity
   & Bottlenecks"). Both panels have independent filters and "Export CSV":
   - Panel 1 (Station Demand Intelligence): Search 388 station-service records
     across all 6 official 2026 OD datasets, toggle "Rank by Avg Daily" vs
     "Rank by Peak Hour", click any station row to view its daily or hourly
     trajectory, and open "Data Coverage & Exclusions" for audit details.
   - Panel 2 (Capacity & Service Bottlenecks): Filter 156 directed KTMB
     Komuter segments by network, day profile, observation period, train
     capacity benchmark, and peak statistic; switch between "Segment View" and
     "Station View"; toggle "Show Tx-Hour Baseline" and "Show 0m Buffer
     Sensitivity" on the 24-hour demand-vs-capacity chart; and open "Coverage,
     Provenance & Methodology" for KITS temporal sensitivity documentation.
5. Bottom Insight Strip: Review dynamic SDG 9, SDG 11, and SDG 8 operator
   considerations generated for the active filter slice.

MODULE 3: DEMAND DRIVERS & FORECASTING (Macro Drivers & ML Outlook)
1. Top KPI Strip: View Passenger Forecast (6M avg 32.57M/mo, Broadly Stable),
   Fuel Price Index (RON95 RM 3.75/L, unsubsidised market), Vehicle
   Registrations (151.1k/mo), and Labour & Economy (2.9% Jobless Rate, 16.87M
   employed).
2. Left Sidebar: Filter Historical Horizon (Last 12 Months, 24 Months,
   Post-COVID, Full Series), Driver Feature Focus (Fuel Prices, Vehicle
   Registrations, Unemployment/Labour), and Forecast Horizon (3M, 6M, 12M),
   and inspect LightGBM Feature Importance (split counts) and Pearson
   Correlations.
3. Dual Charts & Key Insights: Use the inline pill buttons on "Ridership vs Key
   Drivers" (Fuel Price / Vehicle Reg. / Jobless Rate) and "Passenger Demand
   Forecast" (3M / 6M / 12M) to compare historical actuals, Additive
   Holt-Winters projections, and the shaded Indicative Prediction Range,
   summarised in the three Key Insights cards below.

MODULE 4: SERVICE PLANNING & ACCESSIBILITY (SP01 - SP04)
Use the custom 4-station animated railway navigation track to switch tabs, or
click "Methodology & Data Sources" (top right) for full provenance & sources:
1. SP01 (Service Readiness & Capacity): Explore GTFS scheduled terminal
   departures and effective headways by route, day type, and direction; review
   LRT3 nominal capacity (142,896 nominal places/weekday across 229
   departures) and network service intensity; and inspect Low/Base/High KTM
   proxy peak sensitivity tables.
2. SP02 (Demand Scenario Planning): Toggle LRT3 planning scenarios (Low, Base,
   High) and horizons (30, 60, 90 days) on the forecast chart, and inspect the
   "Predictive demand watchlist" and 14-day terminal holdout reliability audit.
3. SP03 (Temporal Service Planning): Select Rapid Rail target series to compare
   weekday vs weekend demand bars, explore the 2026 daily calendar heatmap, and
   review matched-weekday verified holiday demand changes (-36.70%).
4. SP04 (Equity & Accessibility): Switch between 2022 (8 districts) and 2024
   (6 districts) socioeconomic cohorts, 3 equity screening rules, and map
   metrics; click any district on the interactive Leaflet choropleth map or in
   the Equity Priority Matrix; and inspect LRT3 station concentration bars.


4. ADDITIONAL REQUIREMENTS, PLUGINS, OR ADD-ONS (GUIDELINE 5.3)
--------------------------------------------------------------------------------
- No Browser Plugins or Extensions Required: Standard WebGL (built into modern
  browsers) is sufficient; no custom extensions or add-ons are needed.
- No API Keys, Logins, or Database Servers Required: All analytical datasets
  (JSON/GeoJSON) are pre-processed and bundled directly inside the frontend
  application. Judges do not need to configure environment variables, database
  connections, or paid map API keys.
- Internet Connectivity Note: The live Vercel link requires internet access.
  When running locally offline (Option B), all charts, station counts, OD
  flows, forecasts, and rail geometries work out-of-the-box without internet;
  only external decorative street/building vector tiles (OpenFreeMap / OSM
  ODbL) and Google Fonts (Inter / Space Grotesk) require internet access, with
  automatic graceful fallback if offline.


5. LIMITATIONS, ASSUMPTIONS & SPECIAL CONSIDERATIONS (GUIDELINE 5.4)
--------------------------------------------------------------------------------
- Official Dataset Coverage & Upstream Cutoffs:
  Different Malaysian agency feeds have distinct publication cutoffs, preserved
  transparently without extrapolation:
  - National headline ridership (ridership_headline): Jan 2019 - Aug 2026
    (2,800 days) in Modules 1 & 3, and extended through Oct 2026 in Module 4.
  - KTMB daily service series: Oct 2020 - Nov 2026 (Shuttle Tebrau from Jun
    2022; Klang Valley Komuter from Sep 2023).
  - Aligned 6-service 2026 OD datasets: Jan 1 - Nov 20/26, 2026 (324-330 days);
    LRT Shah Alam (LRT3) launched Jun 29, 2026 and records zero paid gate OD
    trips during Jan-Jul free/pre-revenue operations.
  - Module 2 Panel 2 GTFS overlap: Aug 18 - Nov 26, 2026 (100 active KV days
    excluding the unverified 2026-11-09 Deepavali replacement holiday; 101
    Komuter Utara days).
- Granularity & Zero-Fabrication Boundary:
  Prasarana Rapid Rail OD (rapidrail_2026_daily.csv) publishes daily totals
  without hourly timestamps. All hourly peak-hour curves and segment capacity
  screenings strictly reflect hourly-instrumented KTMB logs (or explicitly
  labelled KTM proxy sensitivities in Module 4 SP01). Unmeasured corridors
  (ERL, Sabah State Railway, Penang Hill Railway) retain "No data", and
  18,847 non-physical admin/Penalty OD rows are excluded from physical flows.
- Forecasting & Correlation Assumptions (Module 3):
  - All macroeconomic series are truncated strictly at 2026-08-31 (n = 92
    months) to prevent future-data leakage.
  - Additive Holt-Winters (Undamped) was selected via a horizon-purged
    chronological split (anchored at 2024-07-01) and validated on an
    independent holdout window (3.19% H=12 endpoint MAPE). Direct LightGBM is
    restricted strictly to nonlinear driver feature-importance analysis because
    tree splits degrade on long-horizon regime shifts.
  - Out-of-sample rolling RMSE bands (+-1.960 * OOS_RMSE) are labelled as an
    "Indicative Prediction Range" rather than a calibrated frequentist 95% CI.
  - Full-period Pearson correlations (e.g., unemployment r = -0.9251) reflect
    shared post-COVID recovery trends rather than causal elasticity.
- Nominal Capacity & Spatial Mapping Assumptions (Module 2 Panel 2 & Module 4):
  - Segment load ratios and LRT3 nominal places (624 places/3-car train; 1,118
    pax KV SCS; 400 pax Komuter Utara 3-car EMU) represent reference-timetable
    scenario screenings rather than physical onboard sensor crowding counts.
  - Module 2 Panel 2 uses arrival-aligned AFC matching (<= 90m) for KV and
    symmetric 50/50 bounded mixed matching (<= 120m) for Komuter Utara, with a
    full 6-scenario sensitivity band exposed for KITS ticket-timestamp uncertainty.
  - Module 4 SP04 assigns GTFS stop points to 8 Klang Valley administrative
    districts via unambiguous interior OpenStreetMap polygon joins verified
    against historical PLANMalaysia district counts.
- Technical & Archive Considerations:
  - Because rapidrail_2026_daily.csv exceeds 333 MB (above GitHub's 100 MB file
    limit), the frontend bundles compact, pre-aggregated JSON/GeoJSON assets so
    judges can launch the dashboard instantaneously without Python or heavy RAM.
    Full raw dataset URLs and SHA-256 checksums are recorded in
    backend/data/*/source_manifest.json.
  - If a local browser blocks WebGL or offline environments lack street tiles,
    all charts and local rail data continue rendering, and Data Product.pdf
    serves as a complete static 20-page visual reference.
================================================================================
