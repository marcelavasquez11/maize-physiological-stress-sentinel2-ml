# Estimating a Spectral Indicator of Potential Physiological Stress in Maize Using Sentinel-2 and Machine Learning

<p align="center">

<img src="https://img.shields.io/badge/Python-3.10+-blue.svg">
<img src="https://img.shields.io/badge/Model-Random%20Forest-green.svg">
<img src="https://img.shields.io/badge/Data-Sentinel--2-orange.svg">
<img src="https://img.shields.io/badge/License-Academic-lightgrey.svg">

</p>

---

## Overview

This repository contains the implementation of the research study:

**"Estimating a Spectral Indicator of Potential Physiological Stress in Maize Using Sentinel-2 and Machine Learning"**

The objective of this work is to estimate a spectral indicator associated with potential physiological stress conditions in maize crops by integrating Sentinel-2 satellite imagery, spectral indices, environmental information, and machine learning techniques.

The proposed methodology combines remote sensing data and Random Forest regression models to characterize spatial patterns related to maize physiological stress across agricultural areas in El Salvador.

---

## Research Objectives

The main objective of this research is:

- To estimate a spectral indicator of potential physiological stress in maize using Sentinel-2 data and machine learning.

The specific objectives are:

- Process Sentinel-2 multispectral imagery for maize crop monitoring.
- Generate spectral indices related to vegetation physiological conditions.
- Evaluate different machine learning approaches for stress indicator estimation.
- Analyze the spatial distribution of predicted stress patterns.
- Assess spatial consistency through geospatial statistical analysis.

---

## Methodology

The workflow consists of four main stages:

### 1. Stress Indicator Construction

Sentinel-2 multispectral imagery was processed to generate spectral variables associated with maize vegetation response and potential physiological stress conditions.

The dataset integrates Sentinel-2 spectral bands, vegetation indices, and temporal spectral variations throughout the agricultural cycle.

### Sentinel-2 Spectral Bands

The study used the Sentinel-2 MSI bands most relevant for vegetation monitoring, including visible, red-edge, near-infrared, and short-wave infrared regions.

| Band | Spectral Region | Main Information |
|------|-----------------|------------------|
| B2 | Blue | Atmospheric correction and vegetation reflectance characteristics |
| B3 | Green | Vegetation vigor and chlorophyll-related response |
| B4 | Red | Chlorophyll absorption and vegetation condition |
| B5 | Red Edge | Early vegetation stress detection |
| B6 | Red Edge | Vegetation structure and chlorophyll variation |
| B7 | Red Edge | Vegetation biochemical properties |
| B8 | Near Infrared (NIR) | Biomass and vegetation density |
| B8A | Narrow Near Infrared | Enhanced vegetation monitoring |
| B11 | Short Wave Infrared (SWIR) | Vegetation water content and stress response |
| B12 | Short Wave Infrared (SWIR) | Moisture variation and vegetation stress |

### Spectral Indices

Vegetation indices were calculated to enhance the detection of vegetation conditions:

| Index | Description |
|-------|-------------|
| NDVI | General vegetation vigor indicator |
| NDRE | Sensitive to chlorophyll variation and red-edge responses |
| NDWI | Vegetation water content estimation |
| MSI | Vegetation water stress indicator |
| EVI | Improved vegetation monitoring under high biomass conditions |
| REP | Red-edge position related to chlorophyll dynamics |

Temporal variations between agricultural periods were incorporated to characterize spectral changes throughout the maize crop cycle and capture potential stress-related patterns.

---

# Machine Learning Models

Four Random Forest regression models were developed and evaluated.

## Model Performance Comparison

| Model | Input Features | R² | MAE |
|---|---|---|---|
| Model 01 | Spectral indices | 0.9798 | 0.00238 |
| Model 02 | Sentinel-2 spectral bands | 0.8566 | 0.0170 |
| Model 03 | Spectral anomaly indicator | 0.7168 | 0.2651 |
| Model 04 | Bands + temporal variations | 0.6993 | 0.2697 |

---

## Model 01 - Spectral Indices

This model used vegetation spectral indices as predictors.

Performance:

```
R² = 0.9798
MAE = 0.00238
```

---

## Model 02 - Sentinel-2 Spectral Bands

This model used Sentinel-2 spectral bands as input variables.

Performance:

```
R² = 0.8566
MAE = 0.0170
```

---

## Model 03 - Spectral Anomaly Indicator

This model estimated spectral anomalies associated with potential physiological stress conditions.

Performance:

```
R² = 0.7168
MAE = 0.2651
```

---

## Model 04 - Final Integrated Model

The final model incorporated:

- Sentinel-2 spectral bands.
- Temporal spectral variations.
- Agricultural cycle information.

Performance:

```
R² = 0.6993
MAE = 0.2697
```

The final predictions were used for spatial analysis and stress indicator mapping.

---

# Spatial Analysis

The predicted spectral indicator was analyzed using geospatial methods.

## Spatial Distribution

The spatial distribution of the estimated physiological stress indicator was represented through maps generated from georeferenced maize samples.

## Spatial Autocorrelation

Global Moran's I was calculated to evaluate spatial dependency.

Results:

```
Moran's I = 0.4767

Expected value = -0.0002

p-value = 0.001
```

The results indicate positive spatial autocorrelation, suggesting spatial clustering patterns in the estimated stress indicator.

---

# Repository Structure

```
├── data/
│   ├── predicciones_maiz_estres
│   ├── puntos_muestreo_maiz
│   ├── spectral_data_maiz
│   └── spectral_data_maiz_enriquecido
│
├── models/
│   ├── random_forest_model1.pkl
│   ├── random_forest_model2.pkl
│   ├── random_forest_model3.pkl
│   └── random_forest_model4.pkl
│
├── notebooks/
│   ├── 01_build_stress_index
│   ├── 02_random_forest_models
│   ├── 03_external_validation
│   └── 04_spatial_visualization
│
└── results/
    ├── figures/
    │   ├── feature_importance_final_model
    │   ├── feature_importance_model1
    │   ├── feature_importance_model2
    │   ├── feature_importance_model3
    │   ├── maize_potential_map
    │   ├── moran_scatterplot
    │   └── physiological_stress_spectral_indicator_map
    │
    └── tables/
        ├── external_consistency_assessment
        ├── feature_importance_final_model
        ├── feature_importance_model1
        ├── feature_importance_model2
        ├── feature_importance_model3
        └── model_performance_comparison
```

---

# Technologies Used

## Programming Language

- Python

## Machine Learning

- Scikit-learn
- Random Forest Regression

## Remote Sensing

- Sentinel-2 MSI
- Google Earth Engine

## Geospatial Analysis

- GeoPandas
- PySAL

## Data Processing

- Pandas
- NumPy

## Visualization

- Matplotlib

---

# Reproducibility

Clone this repository:

```bash
git clone https://github.com/marcelavasquez11/Estimating-Maize-Physiological-Stress-Sentinel2-ML.git
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Execute the notebooks in the following order:

1. `01_build_stress_index`
2. `02_random_forest_models`
3. `03_external_validation`
4. `04_spatial_visualization`

---

# Dataset Description

The repository includes processed datasets used for model development and evaluation.

The datasets contain:

- Sentinel-2 spectral information.
- Vegetation indices.
- Temporal spectral variables.
- Georeferenced maize samples.
- Predicted stress indicator values.

Some external agricultural datasets are not included due to data availability restrictions.

---

# Author

**Wendy Marcela Aguilar Vasquez**

Research Project:

**Estimating a Spectral Indicator of Potential Physiological Stress in Maize Using Sentinel-2 and Machine Learning**

---

# Citation

If you use this repository for academic purposes, please cite:

```
Aguilar Vasquez, W. M.
Estimating a Spectral Indicator of Potential Physiological Stress in Maize Using Sentinel-2 and Machine Learning.
```

---

# License

This repository is intended for academic and research purposes.
