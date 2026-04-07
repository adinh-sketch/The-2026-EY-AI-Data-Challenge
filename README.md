# The 2026 EY AI & Data Challenge — Water Quality Prediction

A machine learning solution for predicting river water quality across South Africa, built for the [EY AI & Data Challenge 2026](https://challenge.ey.com).

---

## 📌 Challenge Overview

The goal of this challenge is to build a robust ML model capable of predicting three key water quality parameters at various river locations in South Africa:

| Parameter | Description |
|---|---|
| **Total Alkalinity (TA)** | Measure of water's ability to neutralise acids |
| **Electrical Conductance (EC)** | Proxy for dissolved mineral content / salinity |
| **Dissolved Reactive Phosphorus (DRP)** | Indicator of nutrient pollution |

Measurements were collected between **2011 and 2015** from approximately **200 river monitoring stations** across South Africa.

---

## 🗂️ Repository Structure

```
.
├── Benchmark_Model_Notebook.ipynb         # Official starter/benchmark notebook
├── Landsat_Data_Extraction_Notebook.ipynb # Extract Landsat satellite features
├── Landsat_Demonstration_Notebook.ipynb   # Demo: exploring Landsat data
├── TerraClimate_Data_Extraction_Notebook.ipynb  # Extract TerraClimate climate features
├── TerraClimate_Demonstration_Notebook.ipynb    # Demo: exploring TerraClimate data
├── spatial_data_extraction.ipynb          # Geographic & spatial feature extraction
├── model.ipynb                            # Advanced modelling pipeline (KNN imputation, Optuna tuning, PCA)
├── xgboost.ipynb                          # XGBoost model with engineered features & adversarial validation
├── llo-cv.ipynb                           # Leave-location-out cross-validation experiments
├── spreg1.ipynb / spreg2.ipynb            # Spatial regression experiments
├── Untitled-1.ipynb                       # Scratch / exploratory notebook
│
├── water_quality_training_dataset.csv     # Ground-truth water quality measurements
├── wq_data.csv                            # Processed water quality data
├── val_data.csv                           # Validation set locations
├── submission_template.csv                # Submission format template
├── submission.csv                         # Generated predictions for submission
│
├── final_landsat_features_training.csv    # Final Landsat feature set (training)
├── final_terraclimate_features_training.csv  # Final TerraClimate feature set (training)
├── geographic_features_training.csv       # Geographic features (training)
├── geographic_features_val.csv            # Geographic features (validation)
├── land_cover_features_training*.csv      # Land cover features (training, multi-part)
├── land_cover_features_val.csv            # Land cover features (validation)
├── landsat_features_training.csv          # Raw Landsat features (training)
├── landsat_features_validation.csv        # Raw Landsat features (validation)
├── landsat_addfeatures_val.csv            # Additional Landsat features (validation)
├── terraclimate_*.csv                     # Per-variable TerraClimate CSVs
├── water_proximity_*.csv                  # Water proximity / HydroWASTE features
│
├── HydroWASTE_v10.csv                     # Global wastewater treatment plant database
├── 2026_EY_AI_&_Data_Challenge_Participant_Guidance.pdf
└── requirements.txt                       # Python dependencies
```

---

## 🛰️ Data Sources

### Satellite & Climate Data (via Microsoft Planetary Computer)
| Source | Variables Used |
|---|---|
| **Landsat Collection 2 Level 2** | SWIR22, NIR, Green, SWIR16, NDMI, MNDWI |
| **TerraClimate** (~4 km, monthly) | PET, AET, PPT, DEF, soil moisture, Tmax, Tmin, vapour pressure, wind speed, solar radiation |

### Ancillary Datasets
- **HydroWASTE v1.0** — Global wastewater treatment plant locations and characteristics
- **Geographic / spatial features** — Latitude, longitude, elevation, proximity to water bodies
- **Land cover** — Derived land-use classification features

---

## 🔧 Feature Engineering Highlights

- **Spectral indices**: NDMI (Normalized Difference Moisture Index), MNDWI (Modified Normalized Difference Water Index)
- **Climate-derived indices**: Aridity index (`PET / PPT`), evaporative fraction (`AET / PET`), water surplus (`PPT − AET`), moisture deficit ratio
- **Spatial features**: IDW-interpolated water quality estimates, distance to nearest wastewater treatment plants
- **Log / quantile transforms** on skewed targets

---

## 🤖 Modelling Approach

### Benchmark (official starter)
A linear baseline using Landsat (SWIR22, NDMI, MNDWI) and TerraClimate (PET) features with standard scaling and a 70/30 train/test split.

### Enhanced models
| Notebook | Highlights |
|---|---|
| `model.ipynb` | KNN imputation, Optuna hyperparameter tuning, PCA, spatial train/test split |
| `xgboost.ipynb` | XGBoost, adversarial validation, feature importance selection, quantile transforms |
| `llo-cv.ipynb` | Leave-location-out cross-validation for unbiased spatial generalisation |
| `spreg*.ipynb` | Spatial regression / spatial econometrics experiments |

All three water quality parameters (TA, EC, DRP) are modelled independently and evaluated with **R²** and **RMSE** on held-out data.

---

## 🚀 Getting Started

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Extract satellite and climate features
Run the extraction notebooks in order (these require internet access to Microsoft Planetary Computer and can take several hours):

```
Landsat_Data_Extraction_Notebook.ipynb
TerraClimate_Data_Extraction_Notebook.ipynb
spatial_data_extraction.ipynb
```

> **Tip:** Pre-extracted CSV files are already included in the repository so you can skip this step and go straight to modelling.

### 3. Train & evaluate a model
Open and run one of the modelling notebooks:
- **Quickstart**: `Benchmark_Model_Notebook.ipynb`
- **Advanced**: `model.ipynb` or `xgboost.ipynb`

### 4. Generate a submission
The notebooks produce a `submission.csv` with predictions for the validation locations in the format required by the challenge platform.

Upload `submission.csv` at [challenge.ey.com](https://challenge.ey.com).

---

## 📦 Dependencies

Key libraries (see `requirements.txt` for pinned versions):

| Category | Libraries |
|---|---|
| Data access | `pystac-client`, `planetary-computer`, `odc-stac`, `rioxarray`, `rasterio` |
| Data processing | `pandas`, `numpy`, `xarray`, `geopandas`, `zarr`, `netCDF4`, `dask` |
| ML | `scikit-learn`, `xgboost` |
| Visualisation | `matplotlib`, `seaborn` |
| Geo | `shapely` |

---

## 📄 References

- **HydroWASTE**: Ehalt Macedo, H. et al. (2022). *Distribution and characteristics of wastewater treatment plants within the global river network.* Earth System Science Data.
- **TerraClimate**: Abatzoglou, J.T. et al. (2018). *TerraClimate, a high-resolution global dataset of monthly climate and climatic water balance.* Scientific Data.
- **Landsat Collection 2 Level 2**: USGS / NASA via [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).

---

## 📝 License

This project is submitted as part of the EY AI & Data Challenge 2026. All data sources are subject to their respective licences.
