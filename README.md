# DAIKIBO_TELEMETRY_DATA_ANALYSIS

# Daikibo Telemetry Data Analysis (Tableau)

Forensic downtime analysis of Daikibo manufacturing telemetry data using Tableau to identify which factory locations experience the highest machine downtime and which device types contribute most to those breakdowns.

## Overview

Daikibo's manufacturing operations generate telemetry status messages across multiple factory sites and machine types. By modeling unhealthy status reports as potential downtime and visualizing them interactively in Tableau, operations teams can spot high-downtime plants and drill down into problematic device types.

## Key Metrics & Logic

* **Factory Locations:** 4 Daikibo factories (`Daikibo Factory Meiyo`, `Daikibo Factory Seiko`, `Daikibo Berlin`, `Daikibo Shenzhen`)
* **Unhealthy Status Rule:** Each `Unhealthy` telemetry status message represents **10 minutes** of potential downtime based on the reporting interval
* **Primary Analytical Questions:**
  1. Which factory location had the most machine breakdowns / downtime?
  2. Which device types failed most—both overall and within a selected factory?

## Tableau Workbook Structure

1. **Data Connection & Calculated Field:**
   * Connect the unified Daikibo telemetry dataset to Tableau.
   * Create the calculated field for **Unhealthy** downtime (`10` minutes per unhealthy status message) so unhealthy intervals aggregate cleanly.
2. **Down Time per Factory (Worksheet):**
   * Compare total unhealthy downtime across all 4 Daikibo factory locations to rank high-downtime sites.
3. **Down Time per Device Type (Worksheet):**
   * Break down unhealthy downtime by device type to isolate which machines drive outages.
4. **Interactive Telemetry Dashboard:**
   * Combine the factory and device-type visualizations on a single dashboard.
   * Configure **Down Time per Factory** as a dashboard filter so selecting a factory updates **Down Time per Device Type** to show device-level downtime for that specific location.

## Repository Structure

```text
├── data/                  # Telemetry dataset files (JSON / processed extracts)
├── tableau/               # Tableau workbook (.twb / .twbx) files
├── screenshots/           # Dashboard and worksheet captures
└── README.md              # Project documentation
```

## How to Use

1. Open the Tableau workbook in **Tableau Desktop** (or **Tableau Public** if using a public extract) and verify the telemetry data source connection.
2. Inspect **Down Time per Factory** to see which plant has the highest total downtime.
3. Open the **Telemetry Dashboard** and click a factory in the factory chart to filter **Down Time per Device Type** to that location's breakdown.
4. Clear the filter to return to the cross-factory device view.
