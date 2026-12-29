This repository contains my completed work for the Deloitte Australia Virtual Experience Program on Forage, covering industrial telemetry data analysis in Tableau and forensic compensation equality classification in Microsoft Excel.

Repository Structure

├── Daikibo-telemetry-dashboard.twbx   # Packaged Tableau workbook (interactive dashboard)
├── Dashboard.png                      # Screenshot of the dashboard with top factory selected
├── Task 5 Equality Table.xlsx         # Completed Excel file with Equality class & summary
├── .gitignore                         # Excludes raw large telemetry JSON folder
└── README.md                          # Project overview, methodology, and key insights


Task 1: Daikibo Telemetry Data Analysis (Tableau)

Objective

Analyze manufacturing telemetry data collected from Daikibo's global factories to identify which factory and machine types experienced the highest amount of downtime.

Work Done

Data Import: Imported daikibo-telemetry-data.json into Tableau Desktop and selected all Schema Levels (deviceID, deviceType, timestamp, data, and location) to make all dimensions and measures available.

Calculated Field: Since telemetry messages are sent every 10 minutes, created a calculated measure named Unhealthy to quantify downtime in minutes:

IF [Status]="unhealthy" THEN 10 ELSE 0 END


Visualizations Built:

Down Time per Factory: Vertical bar chart comparing total SUM(Unhealthy) downtime across all four factories (daikibo-berlin, daikibo-factory-meiyo, daikibo-factory-seiko, and daikibo-shenzhen).

Down Time per Device Type: Vertical bar chart showing downtime broken down by machine type (AirWrench, CNC, ConveyorBelt, Furnace, HeavyDutyDrill, LaserCutter, LaserWelder, MetalPress, and SpotWelder).

Interactive Dashboard: Combined both sheets into a single dashboard and configured Down Time per Factory as a filter (Use as Filter), allowing interactive drill-downs into machine downtime for any selected factory.

Key Insights

daikibo-factory-seiko recorded the highest total downtime overall (approaching 500 minutes), followed closely by daikibo-shenzhen.

LaserWelder and LaserCutter were the top contributors to downtime across all factories.

Filtering specifically on daikibo-shenzhen isolates LaserCutter as the primary machine driving downtime at that facility.

Dashboard Preview

Task 2: Forensic Technology – Equality Table Classification (Excel)

Objective

Audit employee compensation equality data across Daikibo's factories and classify each job role's Equality Score (ranging from -100 to +100, where 0 is ideal) into three categories to flag potential pay disparities.

Classification Rules

A 4th column (Equality class) was added using the following thresholds:

Fair: Equality Score between -10 and +10 (inclusive)

Unfair: Equality Score between -20 and -11 OR between +11 and +20

Highly Discriminative: Equality Score < -20 OR > +20

Work Done

Dynamic Formula: Implemented a live Excel formula in column D (D2:D38) to automatically classify all 37 factory-role combinations:

=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))


Conditional Formatting: Color-coded classifications for immediate visual scanning — Green (Fair), Amber (Unfair), and Red (Highly Discriminative).

Summary & Breakdown: Added a Summary tab using COUNTIF, COUNTIFS, and AVERAGEIF formulas along with a distribution bar chart comparing all four factories.

Key Insights

Across the 37 factory–job role entries:

Fair (-10 to +10): 19 roles (51.4%)

Unfair (-20 to -11 / +11 to +20): 11 roles (29.7%)

Highly Discriminative (< -20 / > +20): 7 roles (18.9%)

Notable Finding: Nearly half (48.6%) of the evaluated roles fall outside the fair range. The most severe disparities (Highly Discriminative) are concentrated in leadership roles (C-Level, VP, Managers) and Operational Support at daikibo-factory-meiyo, daikibo-factory-seiko, and daikibo-shenzhen.
