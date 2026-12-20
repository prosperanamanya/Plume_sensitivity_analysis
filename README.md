# Plume_sensitivity_analysis
Sensitivity analysis of a pump-and-treat design: how pumping rate and hydraulic conductivity affect contaminant reaching a downstream monitoring point, using Python, FloPy, MODFLOW and MT3D-USGS
# Plume Sensitivity Analysis

Case study 2 of my groundwater remediation portfolio. It builds on [plume-remediation-model](https://github.com/prosperanamanya/plume-remediation-model), which simulates a contaminant plume and a pump-and-treat well using one set of assumed inputs. This study tests how reliable that design is when the inputs change.

All inputs are hypothetical. For a real site they would come from field measurements.

## Question

How much pumping is needed to protect a downstream monitoring point, and how sensitive is the design to the aquifer's hydraulic conductivity, a value that is never known exactly in the field?

## Model setup

- Confined, single-layer aquifer: 500 m x 500 m (50 x 50 cells of 10 m), 10 m thick
- Groundwater flows left to right (water level 10 m on the left edge, 9 m on the right edge)
- Contaminant source: 100 mg/L at one cell (row 25, column 8), simulated for 10 years
- One extraction well at row 25, column 20
- One monitoring point at row 25, column 40, downstream of the well
- Base case: hydraulic conductivity 10 m/day, pumping 100 m³/day
- Tools: Python, FloPy, MODFLOW-2005 (flow), MT3D-USGS (transport)

## Method

One-at-a-time sensitivity analysis. Each run changes one input, holds the others at the base case, and records the concentration at the monitoring point after 10 years.

1. **Pumping rate:** 0 (no well) to 100 m³/day, hydraulic conductivity fixed at 10 m/day
2. **Hydraulic conductivity:** 1 to 50 m/day, pumping fixed at 100 m³/day

## Results

![Sensitivity plots](sensitivity_plots.png)

**Test 1: pumping rate (K = 10 m/day)**

| Pumping (m³/day) | Concentration at monitor (mg/L) |
|---|---|
| 0 (no well) | 6.210 |
| 25 | 0.322 |
| 50 | 0.020 |
| 100 | < 0.001 |

**Test 2: hydraulic conductivity (pumping = 100 m³/day)**

| K (m/day) | Concentration at monitor (mg/L) |
|---|---|
| 1 | < 0.001 |
| 5 | < 0.001 |
| 10 | < 0.001 |
| 20 | 0.230 |
| 50 | 3.096 |

## Key findings

- With no well, the plume reaches the monitor at 6.2 mg/L. Pumping only 25 m³/day cuts that by about 95%, and 50 m³/day brings it to 0.02 mg/L. The base design of 100 m³/day has a large safety margin.
- The design is much more sensitive to conductivity than to pumping. It holds up to K = 10 m/day, starts to leak at 20 m/day, and at 50 m/day (5x the base value) 3.1 mg/L reaches the monitor.
- Practical takeaway: before sizing a pumping system, measuring the hydraulic conductivity at the site matters more than adding pumping capacity.

## Limitations

- Hypothetical, homogeneous aquifer in a single layer
- One well and one monitoring point
- Steady-state flow and a constant contaminant source
- No sorption or degradation of the contaminant
- Parameters varied one at a time, so interactions between them are not captured

## How to run

Open `Plume_sensitivity_analysis.ipynb` in Google Colab or Jupyter and run the cell. It installs FloPy, downloads the MODFLOW executables, runs all cases, prints the results tables, and saves `sensitivity_plots.png`.