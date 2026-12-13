# Photovoltaic (PV) Solar Farm Site Suitability Analysis

Multi-criteria raster and remote sensing analysis in QGIS aimed at identifying optimal locations for a utility-scale photovoltaic solar farm in northern Poland (**Malbork County, Pomeranian Voivodeship**).

## Project Overview
- **Course:** Fundamentals of Remote Sensing and Photogrammetry (*Podstawy teledetekcji i fotogrametrii* – AGH University of Krakow)
- **Study Area:** Malbork County (*powiat malborski*), Pomeranian Voivodeship, Poland
- **Coordinate System:** UTM Zone 34N (EPSG:32634)
- **Tools & Plugins:** QGIS, Semi-Automatic Classification Plugin (SCP), Raster Calculator, ULDK (*Usługa Lokalizacji Działek Katastralnych*)

## Data Sources
- **Satellite Imagery:** Landsat 8 (surface temperature) & Sentinel-2 Bands B04, B08 (vegetation analysis)
- **Digital Elevation Model (DEM):** SRTM (`SRTM_UTM34`)
- **Cadastral Data:** GUGiK ULDK service (land parcel boundaries and areas)

## Suitability Criteria & Raster Algebra Workflow
Binary suitability masks (`1` = suitable, `0` = unsuitable) were generated and combined via raster multiplication:

1. **Terrain Slope (`nachylenie_6`):** Areas with gentle slopes **$< 6^\circ$** derived from SRTM DEM.
2. **Terrain Aspect (`ekspozycja_wes`):** South-facing slopes (W–E–S exposure) maximizing solar insolation.
3. **Land Surface Temperature (`temp_10`):** Areas with surface temperature **$> 10^\circ\text{C}$** derived from Landsat 8 thermal data.
4. **Vegetation Density (`NDVI_04`):** Low-vegetation or bare agricultural areas with **$\text{NDVI} < 0.4$** calculated as:
   $$\text{NDVI} = \frac{\text{B08} - \text{B04}}{\text{B08} + \text{B04}}$$
5. **Final Suitability Map:**
   $$\text{Final Suitability} = \text{ekspozycja\_wes} \times \text{nachylenie\_6} \times \text{temp\_10} \times \text{NDVI\_04}$$

## Candidate Cadastral Parcels Evaluation (ULDK)

| Parcel ID | Precinct / Commune | Area [m²] | Area [ha] | Assessment & Recommendation |
| :--- | :--- | :---: | :---: | :--- |
| **31/13** | Czerwone Stogi (Malbork) | 1,073,516.22 | 107.35 | Large agricultural plot without buildings; irregular northern boundary. |
| **387** | Lichnowy (Lichnowy) | 946,719.85 | 94.67 | **Recommended (Best Option):** Regular elongated shape, uniform surface, easiest layout for PV rows. |
| **228** | Lichnowy (Lichnowy) | 1,409,022.87 | 140.90 | Largest area, but qualifying zones are sparse and scattered across the plot. |

### Key Conclusions
- **Parcel 387 (Lichnowy)** was selected as the optimal site due to its regular geometry and high spatial continuity of suitable zones.
- Further feasibility stages should incorporate proximity to power grid infrastructure and geological hazard screening.

## Deliverables
- 📄 [Full Remote Sensing & GIS Analysis Report (PDF)](./solar-farm-suitability-report.pdf)
