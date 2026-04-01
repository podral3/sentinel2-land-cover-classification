# 🛰️ Sentinel-2 Land Cover Classification

Automated land cover classification pipeline using Sentinel-2 L2A satellite imagery, trained on one season and evaluated on another — demonstrating real temporal generalization.

**Area:** Olsztyn region, Warmia-Masuria, Poland  
**Resolution:** 10m/pixel  
**Dates:** June 2024 (train) → August 2024 (test)  

---

## Results

| Class | Precision | Recall | F1 |
|---|---|---|---|
| Water | 0.98 | 1.00 | 0.99 |
| Vegetation | 1.00 | 1.00 | 1.00 |
| Built-up | 0.93 | 0.98 | 0.96 |
| Meadows | 0.99 | 0.98 | 0.99 |
| **Overall accuracy** | | | **1.00** |

Model trained on June imagery, tested on August imagery (~1M unseen pixels).

---

## Pipeline

```
STAC (Planetary Computer)
        ↓
Sentinel-2 L2A bands: B02, B03, B04, B08, B11
        ↓
Spectral indices: NDVI, NDWI, NDSI, NIR/R ratio
        ↓
Rule-based pseudo-labels (spectral thresholds)
        ↓
XGBoost classifier (trained on June)
        ↓
Temporal evaluation (tested on August)
```

---

## Tech Stack

- **Data access:** `pystac-client`, `planetary-computer`, `stackstac`
- **Raster processing:** `rasterio`, `xarray`, `numpy`
- **ML:** `xgboost`, `scikit-learn`
- **Visualization:** `matplotlib`, `geopandas`

---

## Methodology

### Data
Sentinel-2 L2A scenes acquired via Microsoft Planetary Computer STAC API. Two scenes selected for the same area with cloud cover < 10%:
- **Train:** 2024-06-30
- **Test:** 2024-08-29

### Features
Nine features per pixel: raw spectral bands (R, G, B, NIR, SWIR) plus derived indices:
- **NDVI** — Normalized Difference Vegetation Index
- **NDWI** — Normalized Difference Water Index  
- **NDSI** — Normalized Difference Soil Index
- **NIR/R ratio** — simple vegetation proxy

### Labels
Rule-based pseudo-labels derived from spectral thresholds applied to the training scene only. The model must learn to generalize these patterns to unseen August data with different phenological conditions.

### Limitations
- Labels are derived from spectral thresholds, not field surveys or authoritative datasets (e.g. CORINE). This limits the absolute accuracy assessment.
- Single geographic area — spatial generalization not evaluated in this version.

---

## Visualizations

**Land cover classification — June vs August**
![classification](classification.png)

**Change detection**
![changes](changes.png)

---

## Quickstart

```bash
git clone https://github.com/YOUR_USERNAME/sentinel2-land-cover-classification
cd sentinel2-land-cover-classification
pip install -r requirements.txt
jupyter notebook sentinel2_land_cover.ipynb
```

### requirements.txt
```
pystac-client
planetary-computer
stackstac
rasterio
xarray
numpy
pandas
geopandas
xgboost
scikit-learn
matplotlib
```
