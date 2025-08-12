# Earthquake Damage Assessment Using Satellite Imagery

AGH University - Image Processing for Remote Sensing Course Project.

This repository contains my final term project for the Image Processing for Remote Sensing course. The project applies the concepts and methods learned during the semester to a real-world case study.

## Overview
This project analyzes regions affected by the 2023 Kahramanmaraş Earthquake in Turkey using Sentinel-2 satellite imagery.  
The goal is to assess structural damage, land cover changes, and environmental impacts by comparing pre- and post-earthquake data.

The analysis is implemented in Python as a Jupyter Notebook, with image processing workflows for change detection, vegetation analysis, water index evaluation, and building detection.

---

## Objectives
- Compare satellite images taken before and after the earthquake.
- Detect significant changes in urban and environmental features.
- Identify potential building destruction and damaged areas.
- Evaluate vegetation and water body changes.
- Determine whether the coastline was affected by the earthquake.

---

## Data
- **Source:** [Copernicus Sentinel-2](https://scihub.copernicus.eu/)
- **Area of Interest:** Regions affected by the 2023 Kahramanmaraş Earthquake, Turkey.
- **Bands Used:** B02 (Blue), B03 (Green), B04 (Red), B08 (NIR), B11 (SWIR), B12 (SWIR)
- **Dates:**
  - Before Earthquake: 2022-12-31
  - After Earthquake: 2023-06-24

---

## Methods
1. **Data Preparation**
   - Metadata extraction and visualization.
   - Band resampling (20m → 10m resolution).
   - Band stacking for multi-band analysis.
   - Cropping to areas of interest.

2. **Visualization**
   - True Color and RGB composites.
   - Histograms for each band.

3. **Change Detection**
   - Difference images.
   - Histogram equalization for improved visual contrast.

4. **Feature Detection**
   - Blob detection for identifying buildings.
   - NDVI (Normalized Difference Vegetation Index) analysis.
   - NDWI (Normalized Difference Water Index) analysis.

5. **Case Study Analysis**
   - Urban area changes.
   - Vegetation cover changes.
   - Coastline stability check.

---

## Results
- **Urban Impact:** Visible changes in building distribution and possible debris accumulation.
- **Vegetation:** NDVI changes show both losses and gains in green cover.
- **Water Bodies:** NDWI analysis confirms no significant change in coastline.
- **Change Maps:** Difference images highlight high-damage zones.

---

## Technologies Used
- **Python Libraries:** `rasterio`, `numpy`, `matplotlib`, `scikit-image`, `scipy`
- **Data Format:** GeoTIFF (.tif), JPEG2000 (.jp2)
- **Environment:** Jupyter Notebook

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/earthquake-damage-assessment-satellite-imagery.git

2. Install dependencies
3. Download Sentinel-2 images from Copernicus Hub.
4. Update file paths in the notebook to match your data.
5. Run the Jupyter Notebook.
