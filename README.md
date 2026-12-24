# VetXray Abnormality Detection

Deep learning for detecting abnormalities in veterinary X-rays. The current work covers thoracic radiographs of dogs and cats (multi-label).

This is an independent project that uses the public VetXRay dataset.

> **Status:** research in progress. More details will be added with the paper.

## Objectives

- Understand and validate a public veterinary chest X-ray dataset.
- Detect eight thoracic abnormalities in dogs and cats with multi-label models.
- Evaluate it without patient leakage, and check for bias across species, device and view.

## Dataset

[VetXRay v3 on Zenodo](https://zenodo.org/records/23762009): 9,882 canine and feline thoracic radiographs, annotated for lesions and image quality, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The images are not stored in this repository.

**Findings studied:** cardiomegaly, alveolar pattern, bronchial pattern, pleural effusion, mass, interstitial pattern, pneumothorax, pleural mineralization.

## Data analysis

| Step | What was done |
|---|---|
| Data scan | File inventory, DICOM headers, image sizes, patients |
| Validation | Table/file consistency, label conflicts, pixel checks, duplicates, orientation, patient-safe folds |
| EDA | Class and device distributions, normalization tests, markers, cropping, rotation and view checks |

| Set | Images |
|---|---|
| DICOM files scanned | 9,880 |
| Image quality set | 9,878 |
| Lesion classification set (3,019 patients) | 6,673 |

In our checks, the acquisition device was easy to predict from the images, and the published folds shared patients between train and test. We therefore built our own patient-grouped folds.

## Preliminary results

5-fold cross-validation, mean over folds.

| Model | AUROC | AUPRC |
|---|---|---|
| V1: DenseNet121 | 0.872 | 0.493 |
| V2: DenseNet121 | 0.874 | 0.490 |
| V2: DenseNet121 + CBAM | 0.872 | 0.491 |
| V2: DenseNet121 + CBAM (partial fine-tuning) | 0.869 | 0.487 |
| V2: TorchXRayVision ResNet50 | 0.837 | 0.383 |

EfficientNet-B4 is also part of V2, but its full cross-validation was not completed within the time budget.

## Repository structure

```
notebooks/
  data_processing/   01 scan, 02-03 validation, 04 EDA
  models/
    v1_densenet121_baseline/
    v2_experiments/
docs/                dataset version comparison (Persian)
requirements.txt
```

## How to run

The notebooks were developed on Kaggle (GPU for the models). Run them in order: `01` → `04`, then V1, then V2. Each step reads the outputs of earlier steps, so attach those outputs and the dataset as inputs.

```bash
pip install -r requirements.txt
```

Outside Kaggle, change the `/kaggle/input` and output paths.

## Citation

If you use the dataset, cite:

> Wodzinski, M., Burti, S., Zotti, A. et al. A dataset of 9,882 manually annotated canine and feline thoracic radiographs with lesion and image quality annotations. *Sci Data* (2026). https://doi.org/10.1038/s41597-026-08902-9
