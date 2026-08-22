# Spectral Anomaly Estimation in Maize Using Sentinel-2 and Machine Learning

<p align="center">

<img src="https://img.shields.io/badge/Python-3.10+-blue.svg">
<img src="https://img.shields.io/badge/Model-Random%20Forest-green.svg">
<img src="https://img.shields.io/badge/Data-Sentinel--2-orange.svg">
<img src="https://img.shields.io/badge/License-Academic-lightgrey.svg">

</p>

---

## Overview

This repository contains the implementation of the research study:

**"Spectral Anomaly Estimation in Maize Using Sentinel-2 and Machine Learning"**

The study estimates a spectral anomaly indicator potentially associated with stress in maize crops using multitemporal Sentinel-2 imagery and Random Forest regression.

The methodology integrates Sentinel-2 spectral bands, spectral indices, and temporal variation variables to characterize changes in spectral response throughout the agricultural period in El Salvador.

---

## Research Objective

The main objective of this research is:

- To estimate a spectral anomaly indicator potentially associated with stress in maize crops using multitemporal Sentinel-2 information and machine learning.

The specific objectives are:

- Process Sentinel-2 multispectral imagery for maize crop monitoring.
- Calculate spectral indices related to vegetation and water conditions.
- Construct spectral indicators from multitemporal spectral information.
- Evaluate four Random Forest regression configurations using different predictor sets and target definitions.
- Analyze the spatial distribution of the estimated spectral anomaly indicator.
- Assess external consistency using soil and drought-related variables.
- Evaluate spatial autocorrelation using Global Moran's index.

---

## Methodology

The workflow consists of four main stages:

### 1. Spectral Indicator Construction

Sentinel-2 multispectral imagery was processed to obtain spectral bands and vegetation indices for different periods of the 2024 agricultural cycle.

The dataset integrates:

- Sentinel-2 spectral bands.
- Vegetation and water-related indices.
- Temporal spectral variations.
- Georeferenced maize sampling locations.

The spectral anomaly indicator was constructed from normalized spectral indices and was interpreted as a spectral pattern potentially associated with stress, rather than as a direct physiological measurement.

---

### Sentinel-2 Spectral Bands

The study used ten Sentinel-2 spectral bands relevant to vegetation monitoring:

| Band | Spectral Region | Main Information |
|------|-----------------|------------------|
| B2 | Blue | Spectral response related to vegetation and atmospheric conditions |
| B3 | Green | Vegetation response |
| B4 | Red | Chlorophyll absorption |
| B5 | Red Edge | Vegetation and chlorophyll response |
| B6 | Red Edge | Vegetation structure |
| B7 | Red Edge | Vegetation properties |
| B8 | Near Infrared (NIR) | Vegetation vigor and biomass |
| B8A | Narrow Near Infrared | Vegetation structure and red-edge response |
| B11 | Short Wave Infrared (SWIR) | Vegetation water conditions |
| B12 | Short Wave Infrared (SWIR) | Moisture-related spectral response |

---

### Spectral Indices

The following spectral indices were calculated:

| Index | Description |
|-------|-------------|
| NDVI | Vegetation vigor and canopy response |
| NDRE | Red-edge response related to vegetation properties |
| NDWI | Vegetation water-related response |
| MSI | Vegetation moisture-related response |
| EVI | Enhanced vegetation monitoring |
| REP | Red-edge position |

Temporal variations between selected agricultural periods were also calculated to characterize changes in spectral response.

---

# Machine Learning Models

Four Random Forest regression configurations were developed and evaluated.

## Model Performance Comparison

| Model | Input Features | R² | MAE |
|---|---|---:|---:|
| Model 01 | Spectral bands + spectral indices | 0.9798 | 0.0024 |
| Model 02 | Sentinel-2 spectral bands | 0.8566 | 0.0170 |
| Model 03 | Sentinel-2 spectral bands | 0.7168 | 0.2651 |
| Model 04 | Bands + temporal variations | 0.6993 | 0.2269 |

---

## Model 01 - Composite Spectral Indicator

Model 01 used Sentinel-2 spectral bands together with spectral index variables to estimate the composite spectral indicator.

Performance:

```text
R² = 0.9798
MAE = 0.0024


