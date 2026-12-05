# Modeling Ice Accretion Impacts on Electric Infrastructure Using WRF Output

This repository contains the Jupyter notebooks, scripts and figures for a study of freezing-rain ice accretion and the resulting customer power outages, using a 12-member WRF ensemble.

The main case study is the **14 December 2024** winter storm. The workflow is set up per event and has also been run for **5 January 2025** and **24 February 2022**.

## Workflow: run the notebooks in this order

Each notebook has its own README with full details (data, settings, outputs and caveats). Read it before running that notebook.

| Step | Notebook | README | What it does |
|---|---|---|---|
| 1 | `storyofthestorm_clean.ipynb` | `README_storyofthestorm.md` | Sets up the meteorology of the event |
| 2 | `ensemble_analysis_clean.ipynb` | `README_ensemble_analysis.md` | Builds the FRAM inputs and computes ice accretion for each ensemble member |
| 3 | `outageFRZRanalysis_clean.ipynb` | `README_outageFRZRanalysis.md` | Turns ice into outage probabilities and checks them against observed outages |

### 1. Story of the storm
Describes the large-scale setup of the event, first from ERA5 reanalysis and then from the WRF ensemble:
- **Synoptic maps and table:** 4-panel maps of MSLP, 500-hPa height and the 2-m and 850-hPa 0 °C lines, plus a table of the surface low, the 500-hPa trough and where the freezing lines cross.
- **Freezing-rain/sleet zone:** shows where surface T < 0 °C and 850-hPa T > 0 °C (the warm nose).
- **Sanity check:** whether that zone lines up with where the WRF frozen fraction of precipitation (SR) changes from liquid to frozen.

### 2. Ensemble analysis
Runs a modified FRAM (Freezing Rain Accumulation Model) on each of the 12 WRF members (4 microphysics × 3 PBL schemes):
- **FRAM input files:** reads every `wrfout` file and saves one file per member with wind speed, wet-bulb temperature, precipitation rate and SR.
- **Ice accretion:** computes the ice-to-liquid ratio (ILR), flat ice and radial ice.
- **Member comparison:** storm-total ice by member, the probability of exceeding an ice threshold, ILR distributions, and diagnostics of why the MYJ members produce the most ice.
- **Observations:** compares the ensemble mean with NWS ice reports. Each event has its own report file.
- **Output for step 3:** `fram_flatice_<event>.nc`, the flat ice for every member, used by the outage notebook.

### 3. Outage–freezing rain analysis
Turns modeled ice into county outage probabilities:
- **Training curve:** links HRRR freezing rain to EAGLE-I outages over four cold seasons (2018–2022). The result is an empirical freezing rain → outage probability curve.
- **Event prediction:** applies the curve to each member's FRAM flat ice, then averages across members.
- **Verification:** scores the predictions against EAGLE-I outages observed during the event, and compares flat ice with WRF liquid freezing rain as the predictor.
- **Sensitivity checks:** different outage thresholds, and county size.

### Running a new event
Each notebook has a settings cell at the top. Set the event date (and storm days) there, then run the three notebooks in order. Each README lists the event-specific inputs, such as the NWS report file in step 2 and the EAGLE-I file for the event's year in step 3.

## Repository contents

1. **Main workflow notebooks:** see the table above.
2. **Earlier and supporting notebooks:**
   - `FRAMandOutageAnalysis.ipynb`: the original statistical modeling and regression analysis of radial ice accretion and customer power outages (statsmodels OLS). Step 2 uses the same modified-FRAM equations.
   - `variables_in_wrfout.ipynb`: workflows for processing and visualizing WRF output, calculating variables such as wet-bulb temperature, and animating the event's evolution.
   - `FRANA_implementation.ipynb`: in development.
3. **Figures:** `/figures` contains output plots and maps for each event.

## Data

- **WRF ensemble:** 12 members, NetCDF4 (`wrfout_d01_*`), 30-minute output covering each event. Stored on the university HPC (see "How to access the data").
- **ERA5:** read directly from Google's public ARCO ERA5 archive (no login needed).
- **HRRR:** downloaded with Herbie, for the training curve.
- **EAGLE-I power outages (ORNL):** 2014–2024 from figshare, downloaded automatically for training. Event-year files come from the ORNL/Globus EAGLE-I datasets.
- **NWS ice reports:** Local Storm Reports or report lists, one file per event.

### How to access the data
- **For users on the university HPC:** the raw WRF output files are stored in the shared project directory. The derived files (FRAM inputs, flat ice, cached HRRR and EAGLE-I data) are written to the folders set in each notebook's settings cell.

## License
[Open Source / MIT License - update as needed]
