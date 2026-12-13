# Supervised Land Cover Classification & Accuracy Assessment

Comparative remote sensing study evaluating three supervised classification algorithms on multispectral satellite imagery in QGIS, followed by training dataset (ROI) refinement and statistical accuracy assessment.

## Project Overview
- **Course:** Fundamentals of Remote Sensing and Photogrammetry (*Podstawy teledetekcji i fotogrametrii* – AGH University of Krakow)
- **Authors:** Kamila Bodziony, Julia Jamróz
- **Coordinate System:** UTM Zone 34N (EPSG:32634)
- **Tools & Plugins:** QGIS, Semi-Automatic Classification Plugin (SCP)

## Land Cover Classes
Six land cover classes were delineated using Regions of Interest (ROIs) on a false-color multispectral composite (RGB 8-4-3):
1. **Water** (*Wody*)
2. **Built-up / Urban** (*Zabudowa*)
3. **Forests** (*Lasy*)
4. **Meadows / Grasslands** (*Łąki*)
5. **Cropland** (*Uprawy*)
6. **Bare Soil** (*Gleba*)

## Algorithm Comparison & Accuracy Assessment

Three supervised classification algorithms were tested and validated using pixel-based and area-based error matrices (with 95% confidence level error margin $e$):

| Classification Algorithm | Overall Accuracy [%] | Error Margin ($e$, 95% CI) | Kappa Hat | Key Observations |
| :--- | :---: | :---: | :---: | :--- |
| **Minimum Distance** | **78.27%** | ±10.44 p.p. | **0.713** | Best initial accuracy and sharpest class boundaries; spectral confusion mainly in Meadows (Class 4). |
| **Spectral Angle Mapping (SAM)** | 70.50% | ±11.54 p.p. | 0.624 | Underestimated built-up and cropland areas; angular class edges. |
| **Maximum Likelihood** | 66.33% | ±11.96 p.p. | 0.582 | Smooth class transitions, but overestimated cropland/built-up and missed water pixels (PA: 8.3%). |

## Iterative Refinement (Minimum Distance)

Following the initial evaluation, training samples (ROIs) for the top-performing **Minimum Distance** algorithm were refined (`min_odleglosc_nowa`), resulting in an accuracy gain of **+9.02 percentage points**:

- **Refined Overall Accuracy:** **87.29%** (up from 78.27%)
- **Refined Kappa Hat:** **0.831** (up from 0.713)
- **Class-Level Performance:**
  - **Water (Class 1):** UA = 100.0%, PA = 98.0%
  - **Built-up (Class 2):** UA = 100.0%, PA = 92.5%
  - **Bare Soil (Class 6):** UA = 93.4%, PA = 95.5%
  - **Cropland (Class 5):** UA = 74.5%, PA = 88.2%
  - **Forests (Class 3):** UA = 97.3%, PA = 71.7%
  - **Meadows (Class 4):** UA = 59.7%, PA = 89.2% (major improvement in detection from initial PA of 43.8%, though spectral overlap with Forests remains)

## Deliverables
- 📄 [Supervised Classification & Error Matrix Report (PDF)](./supervised-classification-report.pdf)
