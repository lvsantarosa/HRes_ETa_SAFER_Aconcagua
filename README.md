# High-resolution evapotranspiration dataset for the Aconcagua river basin

[![Article](https://img.shields.io/badge/Article-10.1016%2Fj.ecohyd.2026.100843-B31B1B.svg)](https://doi.org/10.1016/j.ecohyd.2026.100843)
[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18603158.svg)](https://doi.org/10.5281/zenodo.18603158)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lvsantarosa/HRes_ETa_SAFER_Aconcagua/blob/main/SAFER_ACONCAGUA_DEMO_0_1.ipynb)

**Authors:**
* **Lucas Vituri Santarosa** <sup>1,\*</sup> · [ORCID 0000-0001-7180-7715](https://orcid.org/0000-0001-7180-7715)
* **Cesar de Oliveira Ferreira Silva** <sup>2</sup> · [ORCID 0000-0002-5152-6497](https://orcid.org/0000-0002-5152-6497)

<sup>1</sup> Escuela de Agronomía, Facultad de Ciencias Agronómicas y de los Alimentos, Pontificia Universidad Católica de Valparaíso, Quillota, Chile
<sup>2</sup> Centro de Estudos Ambientais (CEA), Universidade Estadual Paulista (UNESP), Rio Claro, São Paulo, Brazil
<sup>\*</sup> Corresponding author: lucas.vituri@pucv.cl

---

## Overview

This repository contains the source code and operational workflow developed for the study **"Assessment of structural water stress in semi-arid agricultural basins using high-resolution evapotranspiration mapping"**, published in *Ecohydrology & Hydrobiology* (2026), https://doi.org/10.1016/j.ecohyd.2026.100843.

We present an automated, cloud-based framework (Google Earth Engine) to estimate **Actual Evapotranspiration ($ET_{a}$)** at high spatial resolution (30 m) in the Aconcagua River Basin, Chile. The model integrates **Landsat 8/9** imagery with **ERA5-Land** meteorological reanalysis data to overcome the scarcity of ground-based telemetry stations.

### Key Highlights
* Stable calibration ensures temporal consistency for basin-scale ET estimation.
* Automated cloud-based workflow enables high-resolution ET monitoring.
* Spatial mapping exposes the structural decoupling between supply and demand.

> [!WARNING]
> **Known limitation of the monthly product.** In months with no Landsat scene, the
> monthly ET<sub>a</sub> product under-reports and diverges from the daily product. In
> June 2022 it is zero over 43% of the basin while the daily product has positive
> ET<sub>a</sub> throughout, and the monthly-to-daily-sum ratio is 0.882 in June against
> 1.000 in July. This affects the **published monthly figures**, not only the file format,
> and is present in **both v1 and v2** of the dataset — the v2 conversion preserves the
> values as they are. Prefer the daily product, or the annual sums, where the monthly
> series would be sensitive to a missing scene. See
> [Known limitation](#known-limitation-monthly-product) for detail.

---

## Methodology & Parameters

The framework utilizes the **SAFER** (Simple Algorithm for Evapotranspiration Retrieving) algorithm. Unlike image-specific parameterization (which introduces noise in heterogeneous landscapes), this study validated the use of global coefficients derived from a 10-year historical analysis (2014–2024).

$$ET_{a} = ET_{r} \times ET_{0}, \qquad ET_{r} = \exp\left(a + b \cdot \frac{T_{s}}{\alpha_{0} \cdot NDVI}\right)$$

where $ET_{r}$ is the relative (evaporative fraction) term retrieved from Landsat, $T_{s}$ the land surface temperature (°C), $\alpha_{0}$ the surface albedo, $NDVI$ the normalized difference vegetation index, and $ET_{0}$ the daily reference evapotranspiration (FAO-56 Penman–Monteith) computed from ERA5-Land.

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| SAFER coefficient `a` | `0.3684` | Fixed (stable calibration, 2014–2024) |
| SAFER coefficient `b` | `-0.0012` | Fixed (stable calibration, 2014–2024) |
| $ET_{r}$ valid range | `0.0 – 1.2` | Clamped to suppress outliers |
| Spatial resolution | `30 m` | Landsat native grid |
| Temporal resolution | `daily` | Aggregated to monthly and annual sums |
| Target year (demo) | `2025` | Set via the `YEAR` variable |

### Input datasets

| Dataset | Earth Engine ID | Use |
| :--- | :--- | :--- |
| Landsat 9 C02 L2 | `LANDSAT/LC09/C02/T1_L2` | Albedo, NDVI, LST → $ET_{r}$ |
| Landsat 8 C02 L2 | `LANDSAT/LC08/C02/T1_L2` | Albedo, NDVI, LST → $ET_{r}$ |
| ERA5-Land daily | `ECMWF/ERA5_LAND/DAILY_AGGR` | $ET_{0}$ (Penman–Monteith) |
| SRTM DEM | `USGS/SRTMGL1_003` | Atmospheric pressure for $ET_{0}$ |
| Basin boundary | `projects/ee-lucasviturisantarosa/assets/ACG` | Processing/clipping region |

### Gap-filling strategy

Clouds are masked using the Landsat `QA_PIXEL` band (dilated cloud, cloud, cloud shadow). For each month, $ET_{r}$ is taken as the monthly median of the available scenes; where a month has no valid observation, the annual median is used as a fallback. Daily $ET_{a}$ is then obtained by multiplying the daily ERA5-Land $ET_{0}$ by this representative $ET_{r}$, which preserves day-to-day meteorological variability while keeping the surface term continuous in time.

---

## Repository contents

| File | Description |
| :--- | :--- |
| `SAFER_ACONCAGUA_DEMO_0_1.ipynb` | Main notebook: parameters, pre-processing, SAFER processing, export and visualization |
| `requirements.txt` | Python dependencies |
| `CITATION.cff` | Machine-readable citation metadata (GitHub "Cite this repository") |
| `CITATION.bib` | BibTeX entries for the article, the dataset and the code, ready to import into Zotero/Mendeley |
| `.zenodo.json` | Metadata Zenodo reads if this repository is archived as a software release |
| `CHANGELOG.md` | Dataset and repository version history |
| `data/MANIFEST.csv` | Per-file inventory of the v2 rasters: dimensions, bands, scale factor, divisor, nodata, CRS, compression, v1/v2 size and sha256 |
| `LICENSE` | MIT license |

---

## Requirements & usage

### Requirements
* A Google account with **Google Earth Engine** access and a registered cloud project ([sign up](https://code.earthengine.google.com/register)).
* Python 3.9+ with `earthengine-api` and `geemap` (`pip install -r requirements.txt`), or simply run the notebook in **Google Colab** (badge above — no local installation needed).
* The basin boundary as an Earth Engine asset. The notebook points to the authors' asset; replace `geometry` with your own asset or geometry to run it over a different area.

### Usage
1. **Authenticate.** In cell 1, set `ee.Initialize(project="<your-ee-project>")` to your own Earth Engine project id.
2. **Configure.** In cell 2, adjust `YEAR`, `SCALE` and the export folder names.
3. **Visualize.** Run all cells to render daily and annual $ET_{a}$ on the interactive `geemap` map.
4. **Export.** In section 6, uncomment the `task.start()` lines to submit the export tasks; results are written as GeoTIFFs to the configured Google Drive folders.

### Outputs

| Product | Band / file naming | Units |
| :--- | :--- | :--- |
| Daily $ET_{a}$ stacks (one file per month) | `SAFER_Daily_Stack_<YEAR>_<MM>` | mm day⁻¹ |
| Monthly $ET_{a}$ sums (12-band stack) | `SAFER_Monthly_Aggregated_<YEAR>` | mm month⁻¹ |
| Annual $ET_{a}$ sum | `SAFER_Annual_Sum_<YEAR>` | mm year⁻¹ |

All rasters are 32-bit float, 30 m, clipped to the basin boundary, in the Landsat native projection.

> **Note on export size.** Daily stacks at 30 m over the whole basin are large; exports are therefore batched by month. If a task fails with a memory or timeout error, increase `tileScale` in the `Export.image.toDrive` call or export sub-regions.

---

## How to cite

This work comprises three citable objects. Please cite the **article**, and also the **dataset** or the **code** where you use them directly.

**1. Peer-reviewed article**

> Santarosa, L. V., & Silva, C. O. F. (2026). Assessment of structural water stress in semi-arid agricultural basins using high-resolution evapotranspiration mapping. *Ecohydrology & Hydrobiology*, 26, 100843. https://doi.org/10.1016/j.ecohyd.2026.100843

**2. ET<sub>a</sub> dataset (Zenodo, CC BY 4.0)**

> Santarosa, L. V., & Silva, C. O. F. (2026). *High-resolution actual evapotranspiration dataset for the Aconcagua River Basin, Chile (SAFER / Landsat / ERA5-Land, 2014–2024)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18603158

**3. Source code (this repository, MIT)**

> Santarosa, L. V., & Silva, C. O. F. (2026). *HRes_ETa_SAFER_Aconcagua: a Google Earth Engine workflow for high-resolution SAFER evapotranspiration mapping* (Version 0.1.0) [Software]. https://github.com/lvsantarosa/HRes_ETa_SAFER_Aconcagua

BibTeX entries for all three are provided in [`CITATION.bib`](CITATION.bib) — download the file and use **File → Import…** in Zotero, or drag it into your library. GitHub's *Cite this repository* button (powered by [`CITATION.cff`](CITATION.cff)) also exports APA and BibTeX directly.

---

## Data format

The dataset is published in two versions. **v2 is the one to use for new work**; v1
remains available for reproducing the exact values in the article.

| | v1 (2026-11-11) | v2 (2026-11-30) |
| :--- | :--- | :--- |
| Size | 37.85 GB | **6.72 GB** (5.83× smaller) |
| Packaging | one `.zip` archive | 58 individually downloadable files + `MANIFEST.csv` |
| Type | Float32, no scale factor | int16 Cloud-Optimized GeoTIFF |
| Access | download everything | fetch one month or year; readable remotely |
| Values | — | **identical to v1** |
| DOI | [10.5281/zenodo.18603159](https://doi.org/10.5281/zenodo.18603159) | [10.5281/zenodo.24690872](https://doi.org/10.5281/zenodo.24690872) |

v2 exists to make the data practical to access: in v1, obtaining a single annual raster
meant downloading the whole 37.85 GB archive. As Cloud-Optimized GeoTIFFs, the v2 files
can also be read directly over HTTP — a window or an overview can be pulled without
downloading the file. **No published result changes**: the values are the same, re-encoded.

The cost of that compression is that values are stored as scaled integers:

> [!IMPORTANT]
> **The scale factor is not the same for all three products, and it is not embedded in the
> file metadata.** Values are stored as integers; divide by the factor below to get
> millimetres. Dividing everything by 100 makes the monthly and annual products **ten
> times smaller** than the real values.

| File pattern | Stored as | **Divide by** | Gives |
| :--- | :--- | :---: | :--- |
| `SAFER_Daily_Stack_YYYY_MM.tif` | mm day⁻¹ × 100 | **100** | mm day⁻¹ |
| `SAFER_Monthly_Stack_YYYY.tif` | mm month⁻¹ × 10 | **10** | mm month⁻¹ |
| `SAFER_Annual_Sum_YYYY.tif` | mm year⁻¹ × 10 | **10** | mm year⁻¹ |

### Reading the data

```r
# R
library(terra)
daily  <- rast("SAFER_Daily_Stack_2022_01.tif") / 100   # mm/day
annual <- rast("SAFER_Annual_Sum_2022.tif")     / 10    # mm/year
```

```python
# Python
import rasterio
with rasterio.open("SAFER_Daily_Stack_2022_01.tif") as src:
    daily = src.read(1, masked=True) / 100              # mm/day
with rasterio.open("SAFER_Annual_Sum_2022.tif") as src:
    annual = src.read(1, masked=True) / 10              # mm/year
```

Use `masked=True` (Python) or rely on the nodata value (R): `-32768` marks the area
outside the basin. Zeros **inside** the basin are real zero ET<sub>a</sub>, not missing data.

### Raster specification (v2.0.0)

Every file is inventoried in [`data/MANIFEST.csv`](data/MANIFEST.csv), which carries the
per-file divisor, band count, nodata, CRS, compression settings, v1 and v2 sizes and a
`sha256` for integrity checking.

| Property | Value |
| :--- | :--- |
| Data type | `int16` |
| Nodata | `-32768` |
| CRS | EPSG:4326 |
| Resolution | ~30 m |
| Format | Cloud-Optimized GeoTIFF with internal overviews |
| Compression | ZSTD level 9, `PREDICTOR=2`, 512×512 blocks |

**Quantization error** is at most 0.005 mm day⁻¹ (daily) and 0.05 mm (monthly, annual).
The product's own interpolation RMSE is 0.245 mm day⁻¹ — 5 to 49 times larger — so the
integer encoding is not a meaningful source of error.

> [!NOTE]
> **v1 used Float32 with no scale factor.** If you are reproducing the exact values used
> in the article, use v1 (https://doi.org/10.5281/zenodo.18603159) and apply no divisor.
> v2 is the recommended version for new work.

### Known limitation: monthly product

> [!WARNING]
> This is a **limitation of the data**, present in v1 and v2 alike. It is not introduced
> by the v2 format change, and it affects results computed from the monthly series.

In months with no Landsat scene, the monthly ET<sub>a</sub> product under-reports: the
gap-filling leaves part of the basin at zero rather than carrying the surface term
forward. The daily product does not share this behaviour.

| Month (2022) | Basin at zero, monthly | Monthly ÷ sum of daily |
| :--- | ---: | ---: |
| June (no scene) | 43% | 0.882 |
| July (scene available) | — | 1.000 |

**What to do.** For analyses sensitive to a missing scene, use the daily product, or the
annual sums, rather than the monthly series. The v2 conversion preserves the values
exactly as they were — reprocessing the monthly product is separate work and is not
part of this release.

---

## Data and code availability

The ET<sub>a</sub> dataset (daily 2022–2024; monthly and annual 2014–2024; 30 m GeoTIFF) is archived on Zenodo under CC BY 4.0 at https://doi.org/10.5281/zenodo.18603158. The Google Earth Engine workflow that generated it is openly available in this repository under the MIT licence.

**Which DOI to cite.** https://doi.org/10.5281/zenodo.18603158 is the *concept* DOI: it always resolves to the most recent version of the dataset, and is the one to cite in publications. https://doi.org/10.5281/zenodo.18603159 is the *version* DOI of v0.1.0 specifically; cite it only when a result must be tied to that exact release. Reprocessed data are published as new versions, which receive their own version DOI while the concept DOI follows the latest.

---

## Reference

* Teixeira, A. H. de C. (2010). Determining regional actual evapotranspiration of irrigated crops and natural vegetation in the São Francisco river basin (Brazil) using remote sensing and Penman-Monteith equation. *Remote Sensing*, 2(5), 1287–1319. https://doi.org/10.3390/rs2051287
* Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). *Crop evapotranspiration: Guidelines for computing crop water requirements*. FAO Irrigation and Drainage Paper 56. FAO, Rome.
* Muñoz-Sabater, J., Dutra, E., Agustí-Panareda, A., et al. (2021). ERA5-Land: A state-of-the-art global reanalysis dataset for land applications. *Earth System Science Data*, 13(9), 4349–4383. https://doi.org/10.5194/essd-13-4349-2021
* Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., & Moore, R. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27. https://doi.org/10.1016/j.rse.2017.06.031

---

## Funding

This research was funded by Pontificia Universidad Católica de Valparaíso — VINCI grant number 044.762/2026.

---

## License

Released under the [MIT License](LICENSE). Landsat and ERA5-Land source data remain subject to the terms of their respective providers (USGS/NASA and ECMWF/Copernicus).

## Contact

Lucas Vituri Santarosa — Escuela de Agronomía, Facultad de Ciencias Agronómicas y de los Alimentos, Pontificia Universidad Católica de Valparaíso, Quillota, Chile · lucas.vituri@pucv.cl
