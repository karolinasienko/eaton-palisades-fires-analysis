# Geospatial & Environmental Justice Analysis of the 2025 Eaton and Palisades Fires


<figure>
  <img src="images/la_fire.jpg" alt="Wildfire damage in the Pacific Palisades following the 2025 Los Angeles fires." width="100%">
  <figcaption align="center">
    Firefighters responding the Los Angeles wildfires.
    Source: <a href="https://www.news.caloes.ca.gov/a-year-after-the-la-fires-pacific-palisades-and-altadena-communities-recover/">Cal OES News</a>
  </figcaption>
</figure>

## About

This repository contains a geospatial analysis of the January 2025 Eaton and Palisades fires that uses false color imagery to visualize the burn scars and perimeters of the fires, and explores the sociodemographic spread of communities living in the fire areas.

The analysis has two parts:

1. **False Color Analysis**: True and false color image visualization of the fire scars and perimeters using Landsat 8 satellite imagery data
2. **Environmental Justice Analysis**: Examining the socioedemographic characteristics of fire-affected communities using the CDC/ATSDR Environmental Justice Index 


**Highlights**

*False Color Analysis*:

* Exploring wildfire perimeter vector data with `pandas` and `geopandas`
* Exploring and wrangling raster data stored in a netCDF file using `xarray` and `rioxarray`
* Restoring CRS information to enable geospatial analysis using `rioxarray`
* Creating and customizing true and false color image maps with `matplotlib`

*Environmental Justice Analysis*:

* Spatially joining datasets to find census tracts intersecting the fire perimeters using `gpd.sjoin()`
* Geometric clipping with `gpd.clip()` to isolate census tracts within the fire perimeters
* Creating maps to visualize socioeconomic disparities across both fire areas
* Analyzing environmental justice metrics to understand communities affected by the fires 


This project was completed as part of EDS 220: Working with Environmental Datasets at the Bren School of Environmental Science & Management, UC Santa Barbara.

## Repository Structure
```
eaton-palisades-fire-analysis
│
├── LICENSE
├── README.md
├── data/
├── images
│   ├── eaton_palisades_fire.png
│   └── la_fire.jpg
└── notebooks
    ├── eji_analysis.ipynb
    └── hwk4-task2-false-color-SIENKO.ipynb
```

## Data

**Fire Perimeter Data**

The data was retrieved from the [County of Los Angeles Enterprise GIS](https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about), which was pulled from CAL FIRE's Historical Fire Perimeter Dataset. It was downloaded as two separate shapefiles, one for each fire.

**Landsat 8 Data**

The data was retrieved from the [Microsoft Planetary Computer data catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) and clipped to an area surrounding the fire perimeters. This data should be used for visualization and educational purposes only, and was downloaded from the course's shared Google Drive.

Neither of the datasets are included in this repository. The fire perimeter data is accessible through the link in the References section, and the Landsat data can be accessed through the EDS 220 course shared Google Drive.

**Environmental Justice Index (EJI) Data**

The data was retrieved from the [Environmental Justice Index](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html) (EJI) tool produced by the Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR). We use 2024 data specific to California. It measures the cumulative impacts of environmental burden on human health and health equity, and this analysis specifically focuses on the social vulnerability variables.

## Package Dependencies

The analysis requires the following packages:

* `numpy` - Numerical operations
* `pandas` - Data manipulation and analysis
* `geopandas` - Vector geospatial data handling (shapefiles, geodatabases)
* `matplotlib` - Data visualization and plotting
* `xarray` - Multi-dimensional array handling and NetCDF file operations
* `rioxarray` - Tools for working with geospatial raster data.
* `contextily` - Retrieves internet map tiles to add basemaps to plots

## References

Centers for Disease Control and Prevention, Agency for Toxic Substances and Disease Registry. (2024, December 2). *EJI data download*. https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html

Galaz García, C. (2025). *EDS 220: Working with environmental datasets* [Course website]. Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Los Angeles County. (2025). *Palisades and Eaton dissolved fire perimeters (2025)* [GIS dataset]. Los Angeles County Enterprise GIS. https://egis-lacounty.hub.arcgis.com/datasets/lacounty::palisades-and-eaton-dissolved-fire-perimeters-2025

Microsoft. (n.d.). *Landsat Collection 2 Level-2*. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2