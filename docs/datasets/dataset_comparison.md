# AquaRoute — Dataset Comparison

Research started: 13 December 2026

## 1. Sen1Floods11

Official repository:
https://github.com/cloudtostreet/Sen1Floods11

Original paper:
Bonafilia et al. (2020), CVPR Workshops.

### Dataset characteristics

- Satellite: Sentinel-1
- Product: Ground Range Detected (GRD)
- Image format: GeoTIFF
- Image dimensions: 512 x 512 pixels
- Spatial reference: EPSG:4326
- Ground resolution: approximately 10 m
- SAR channels: VV and VH
- SAR values: dB
- Hand-labelled chips: 446
- Weakly labelled chips: 4,385

### Ground-truth labels

- 0: Not water
- 1: Water
- -1: No data / invalid

### Important considerations

- The v1.1 release has a reorganised Google Cloud Storage structure.
- Official train, validation and test split files must be preserved.
- Hand-labelled and weakly labelled samples must not be treated as equivalent.
- The dataset includes Sentinel-2 imagery as an additional data source.
- Dataset licensing and redistribution terms require verification.

## 2. UrbanSARFloods

Official repository:
https://github.com/jie666-6/UrbanSARFloods

Original paper:
Zhao, Xiong and Zhu (2024), CVPR Workshops.

### Dataset characteristics

- Satellite: Sentinel-1
- Source product: Single Look Complex (SLC)
- Image format: GeoTIFF
- Image dimensions: 512 x 512 pixels
- Geographic coverage: 5 continents
- Flood events: 18
- Land-cover classes: 20
- SAR information: intensity and interferometric coherence
- Ground truth: separate GeoTIFF files
- License: CC BY 4.0

### Dataset organisation

- 01_NF
- 02_FO
- 03_FU
- SAR imagery and GT labels
- Train_dataset.txt
- Valid_dataset.txt
- Separate testing data

The precise meanings and label encoding of NF, FO and FU must be
confirmed from the paper and dataset metadata before preprocessing.

## 3. Initial comparison

Sen1Floods11 is a suitable candidate for learning and implementing
the first Sentinel-1 flood segmentation pipeline.

UrbanSARFloods is particularly relevant to AquaRoute because it
includes urban flood events and Sentinel-1 intensity/coherence data.

These datasets have different acquisition products, input features,
label definitions and splits. Their labels and evaluation results
must not be combined or compared directly without a documented
harmonisation strategy.

## 4. Preliminary project strategy

1. Inspect Sen1Floods11 hand-labelled data and official splits.
2. Build and validate the initial preprocessing pipeline.
3. Train a baseline segmentation model.
4. Implement and evaluate U-Net.
5. Inspect UrbanSARFloods and determine a compatible evaluation
   or transfer-learning strategy.
6. Document all preprocessing and label harmonisation decisions.

## 5. Pending verification

- Exact file counts and split membership.
- Label encoding and class definitions for UrbanSARFloods.
- Dataset access and download requirements.
- Sen1Floods11 licensing and redistribution terms.
- No-data handling and pixel-value ranges.
- CRS, transform, resolution and band metadata for actual files.

## Sources

- https://github.com/cloudtostreet/Sen1Floods11
- https://github.com/jie666-6/UrbanSARFloods
- https://openaccess.thecvf.com/content/CVPR2024W/EarthVision/papers/Zhao_UrbanSARFloods_Sentinel-1_SLC-Based_Benchmark_Dataset_for_Urban_and_Open-Area_Flood_Mapping_CVPRW_2024_paper.pdf
