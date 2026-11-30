# Changelog

All notable changes to the dataset and to this repository are recorded here.
The dataset is archived on Zenodo under the concept DOI
[10.5281/zenodo.18603158](https://doi.org/10.5281/zenodo.18603158), which always
resolves to the most recent version.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] — 2026-11-30

Re-encoded to make the data practical to access. In v1, obtaining a single annual
raster meant downloading one 37.85 GB archive; v2 is 6.72 GB split into 58
individually downloadable Cloud-Optimized GeoTIFFs, which can also be read remotely
over HTTP without downloading them. **No results, figures or numbers published in the
article change**: the values are the same, re-encoded.

### Changed

- The 58 ET<sub>a</sub> rasters were rewritten from Float32 to **int16 Cloud-Optimized
  GeoTIFF** with internal overviews, ZSTD level 9, `PREDICTOR=2` and 512×512 blocks.
  EPSG:4326, ~30 m, nodata `-32768`. File names are unchanged from v1.
- Total size **39.19 GB → 6.72 GB** (5.83× smaller):

  | Product | Files | v1 | v2 |
  | :--- | ---: | ---: | ---: |
  | Daily | 36 | 33.78 GB | 4.926 GB |
  | Monthly | 11 | 4.46 GB | 1.587 GB |
  | Annual | 11 | 0.95 GB | 0.209 GB |

- Values are now stored as scaled integers. **The scale factor differs between
  products** and is not embedded in the file metadata — see
  [Data format](README.md#data-format):
  daily ÷ 100, monthly ÷ 10, annual ÷ 10.

### Fixed

- **Basin mask.** In v1 the aggregated products wrote the area outside the basin as
  `0.00`, indistinguishable from a genuine zero ET<sub>a</sub>; averaging over a whole
  raster produced a wrong figure with no way of noticing. In v2, nodata marks the area
  outside the basin only (51.46% of the grid, identical across all 58 files), and zeros
  inside the basin are preserved as real zero ET<sub>a</sub>.

### Notes

- Quantization error is at most 0.005 mm day⁻¹ (daily) and 0.05 mm (monthly, annual),
  against the product's own interpolation RMSE of 0.245 mm day⁻¹ — 5 to 49 times larger.
- **Known limitation, inherited from v1 and not corrected here.** In months with no
  Landsat scene the monthly product under-reports and diverges from the daily product
  (June 2022: monthly is zero over 43% of the basin while daily is positive throughout;
  monthly-to-daily-sum ratio 0.882 in June against 1.000 in July). This affects results
  computed from the monthly series, including published ones, and is present in v1 and
  v2 alike. Prefer the daily product or the annual sums where a missing scene would
  matter. Reprocessing the monthly product is separate work.
- Published 2026-11-30 as 58 rasters plus `MANIFEST.csv`, 6.72 GB.
  Version DOI: [10.5281/zenodo.24690872](https://doi.org/10.5281/zenodo.24690872).
  The concept DOI [10.5281/zenodo.18603158](https://doi.org/10.5281/zenodo.18603158)
  now resolves here; v1 remains published at its own DOI.

## [1.0.0] — 2026-11-11

First public release of the dataset, as used in the article.

### Added

- Daily ET<sub>a</sub> for 2022–2024 and monthly and annual ET<sub>a</sub> for 2014–2024,
  as Float32 GeoTIFF at 30 m, clipped to the Aconcagua River Basin. No scale factor.
- Version DOI: [10.5281/zenodo.18603159](https://doi.org/10.5281/zenodo.18603159)

> v1 remains available and is the exact data underlying
> *Ecohydrology & Hydrobiology* **26** (2026) 100843,
> <https://doi.org/10.1016/j.ecohyd.2026.100843>. Use it to reproduce the published
> values; use v2 for new work.
