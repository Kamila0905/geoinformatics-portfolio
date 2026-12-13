# Multi-Temporal Impervious Surface Analysis (2003–Present)

Spatial and statistical analysis of urban sealing and land cover changes over a 40,000 m² test area using historical and current orthophotomaps in **PUWG 1992 (EPSG:2180)**.

## Project Overview
- **Course:** Fundamentals of Remote Sensing and Photogrammetry (*Podstawy teledetekcji i fotogrametrii* – AGH University of Krakow)
- **Study Area:** 40,000 m² (4 ha) urban test site
- **Coordinate System:** ETRF2000-PL / CS92 (EPSG:2180)
- **Tools Used:** QGIS (Vector Digitization, Field Calculator, Basic Statistics for Fields)

## Methodology & Data Sources
1. **Data Acquisition:** Orthophotomaps retrieved from GUGiK (Geoportal.gov.pl) across three time horizons:
   - **2003:** 0.25 m spatial resolution
   - **2013:** 0.10 m spatial resolution
   - **Current (Geoportal):** 0.10 m spatial resolution
2. **Vectorization:** Manual polygon digitization of impervious surfaces (buildings, roads, parking lots, paved areas) for each timestamp.
3. **Statistical Analysis:** Calculation of polygon areas (`$area`), summary statistics, and the **Imperviousness Index** (*Wskaźnik nieprzepuszczalności terenu* = Impervious Area / Total Study Area).

## Key Results

| Dataset / Year | Spatial Resolution | Total Area [m²] | Impervious Area [m²] | Pervious Area [m²] | Imperviousness Index |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2003 Orthophoto** | 25 cm | 40,000 | 9,512.54 | 30,487.46 | **0.24** |
| **2013 Orthophoto** | 10 cm | 40,000 | 23,516.70 | 16,483.30 | **0.59** |
| **Current Orthophoto** | 10 cm | 40,000 | 26,007.40 | 13,992.60 | **0.65** |

### Conclusions
- Between **2003 and 2013**, impervious surface coverage more than doubled (index rose from **0.24** to **0.59**), indicating rapid urbanization and loss of permeable green space[cite: 12].
- Between **2013 and the present**, land sealing stabilized, with a minor increase to **0.65** driven primarily by the construction of a single new road segment[cite: 12].

## Deliverables
- 📄 [Full Analysis Report & QGIS Screenshots (PDF)](./impervious-surface-report.pdf)
