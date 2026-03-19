# RA-Data-Imputation

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Last Commit](https://img.shields.io/github/last-commit/hectorleonidas/RA-Data-Imputation)

---

## 📄 Paper Information

| Field | Details |
|------|--------|
| **Title** | Evaluation of Imputation Techniques using Reanalysis Data for Meteorological Variables in Northern Chile |
| **Manuscript ID** | IEEE LATAM Submission ID: 10340 |
| **Authors** | Francisco García Barrera¹, David Contreras Aguilar², Héctor Aldea Navarro¹, Pablo Cárcamo Zúñiga³, Mauricio Oyarzún Silva¹, Alonso Inostrosa-Psijas⁴, Gabriel Icarte Ahumada¹, Francisco Moreno Herrera⁵ |
| **Affiliations** | ¹ Universidad Arturo Prat, Faculty of Engineering and Architecture, Chile <br> ² La Salle-Universitat Ramon Llull, Barcelona <br> ³ Universidad Católica de la Santísima Concepción, Chile <br> ⁴ Universidad de Valparaíso, School of Computer Engineering, Chile <br> ⁵ Universidad de Santiago de Chile, Department of Mathematics and Computer Science, Chile |

---

## 📌 Overview

This repository provides a Python-based workflow to:

- Analyze meteorological station data
- Visualize spatial and statistical relationships
- Simulate missing data scenarios
- Evaluate imputation techniques using reanalysis datasets (CFSR, CFSv2)

The study focuses on **temperature** and **precipitation** data from stations located in **Northern Chile**.

---

## ⚠️ Important Note

Although the repository contains several folders, **the entire experiment can be reproduced using only the `experimento/` directory**.

Other folders (e.g., exploratory analysis, correlation studies, maps) were used during the research phase and are **not required** to replicate the results.

---

## 📂 Repository Structure
``` your tree 
├── notebooks/ 
├── Análisis exploratorio/ # Exploratory analysis (not required for replication)
├── Mapas/ # Station mapping (not required)
├── Matrices/ # Correlation analysis (not required)
├── experimento/ # ✅ MAIN EXPERIMENT WORKFLOW
├── knime/ # Optional data workflows
└── README.md
```

---

## 🧪 How to Reproduce the Experiment

### 🔹 Step 1: Go to the main folder

All experiments are located in:
``` your tree 
experimento/
├── Temperatura Alta/
├── Temperatura Media/
├── Temperatura Baja/
├── Precipitación/
```

---

### 🔹 Step 2: Choose variable

Each variable contains preprocessed datasets:

- Temperature (Mean, Max, Min)
- Precipitation

These datasets already include:
- Selected stations
- Cleaned data
- Prepared structure for experiments

---

### 🔹 Step 3: Choose missing data scenario

Inside each variable folder:
Vacios_Aleatorios/
Vacios_Continuos/

These represent two types of missing data:

- **Random gaps**
- **Continuous gaps**

---
### 🔹 Step 4: Run the experiment notebooks

Inside each scenario folder, there are **two key notebooks**:
#### 1. Generate gaps and perform imputation

Generar vacíos e imputar.ipynb

This notebook:
- Simulates missing data (random or continuous)
- Applies imputation techniques using reanalysis data
- Generates reconstructed datasets

---

#### 2. Evaluate results

Calcular correlaciones y error residual.ipynb


This notebook:

- Computes correlation between original and imputed data
- Calculates residual errors
- Generates evaluation metrics

---

### 🔹 Step 5: Review outputs

Each experiment generates:

- CSV files with results
- Correlation outputs
- Residual error metrics
- Organized result folders such as:

Resultados_Imputacion_KNN/
Resultados_Imputacion_IDW/
Resultados_Imputacion_Hot_Deck/
...

---

## 📊 Experiment Workflow Summary

Input Data (CSV)
↓
Missing Data Simulation
↓
Imputation using Reanalysis
↓
Evaluation (Correlation + Error)
↓
Results (CSV + Metrics)

## ⚙️ Requirements

- **Python** 3.8+
- **Jupyter Notebook** / **JupyterLab**
### Recommended libraries:
  - `numpy`
  - `pandas`
  - `folium`
  - `matplotlib`
  - `seaborn`
  - `geopandas`
  - `scikit-learn`
  - `sklearn.metrics`
  - `scipy.stats`
