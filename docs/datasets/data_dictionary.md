# AquaRoute — Data Dictionary

## Purpose

Document the structure, meaning, format and interpretation of
every dataset used in AquaRoute.

## Sen1Floods11

### Sentinel-1 imagery

| Field | Description |
|---|---|
| VV | Vertical transmit, vertical receive backscatter |
| VH | Vertical transmit, horizontal receive backscatter |
| Format | GeoTIFF |
| Dimensions | 512 x 512 pixels |
| Data type | To be verified from actual files |
| Units | dB, to be verified from actual files |

### Ground-truth mask

| Value | Meaning |
|---|---|
| 0 | Not water |
| 1 | Water |
| -1 | No data |

### Geographic metadata

| Field | Description |
|---|---|
| CRS | To be verified |
| Transform | To be inspected |
| Pixel resolution | Approximately 10 m, subject to verification |
| Bounds | To be inspected |

## UrbanSARFloods

To be completed after inspecting the official dataset documentation
and sample GeoTIFF files.

## General geospatial terminology

- Raster: A grid of pixels representing geographic information.
- Band: One layer of values in a raster.
- CRS: Coordinate Reference System.
- Transform: Maps raster pixel coordinates to geographic coordinates.
- NoData: A value representing missing or invalid observations.
- Ground truth: Reference labels used to train and evaluate a model.

## Verification status

No actual dataset files have been inspected yet.
All unverified metadata must be checked before preprocessing.
