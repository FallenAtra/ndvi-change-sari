# Vegetation Change Detection in Sari County (2019 vs 2025)

Detection of summer NDVI change in Sari County, Mazandaran, Iran, using Sentinel-2 and the Google Earth Engine Python API.

![Change map](outputs/change_sari.png)

## Goal
Compare summer vegetation between 2019 and 2025 and quantify areas of increase and decrease.

## Data
- Sentinel-2 SR Harmonized, June–August (97 images in 2019, 126 in 2025, cloud < 30%)
- Boundary: FAO GAUL 2015 (level 2); county borders have changed since, so the area may differ from the current boundary

## Method
1. Cloud masking with SCL, median composite per year
2. NDVI = (B8 - B4) / (B8 + B4)
3. Change = NDVI 2025 - NDVI 2019
4. Classes: decrease (< -0.2), no major change, increase (> 0.2)
5. Area per class computed with pixel area (30 m scale)

## Results
| Class | Area (km²) | Share |
|---|---|---|
| Decrease | 51.2 | 1.4% |
| No major change | 3565.6 | 95.4% |
| Increase | 121.6 | 3.3% |

The largest and most coherent area of NDVI increase is a linear band along the Tajan River corridor, with additional clusters of increase in the northern plains. Decreases are small and scattered, mostly in the north. The river pattern may reflect riparian vegetation growth, but it could also result from a narrower water surface or channel changes in summer 2025; this was not validated with discharge, rainfall or high-resolution imagery.

## Limitations
- Summer NDVI differences can also reflect crop calendar (e.g., rice planting dates), rainfall and drought, not only land-use change
- The ±0.2 threshold is a simple choice and was not validated with field or high-resolution data
- Only two years were compared

## How to run
`pip install -r requirements.txt`, run `earthengine authenticate`, set your own project ID and run `ndvi_change_sari.ipynb`.
