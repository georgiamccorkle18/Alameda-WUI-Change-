# Alameda-WUI-Change-
Calculating percentage change in WUI Area(km^2) for Alameda County from 1990-2020 
# Alameda County WUI Analysis

This repository contains the workflow, data processing steps, and R code used to analyze Wildland–Urban Interface (WUI) area changes in Alameda County from 1990–2020.

## Contents
- **/data/** — WUI CSVs for 1990, 2000, 2010, and 2020
- **/scripts/** — R scripts for regression, visualization, and data cleaning
- **/figures/** — Plots included in the final presentation
- **/docs/** — Presentation slides and write-up 

## Methods Overview
1. Calculate WUI area (sq km) for each year's data for Alameda county using QGIS/ArcGIS.
2. Import data into R using `sf` or `readr`.
3. Combine data across years.
4. Run linear regressions (lm) to model WUI area change over time.
5. Visualize trends with `ggplot2`.
6. Summarize p-values and slopes for county studied. 
