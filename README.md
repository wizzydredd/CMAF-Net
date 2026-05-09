# CMAF-Net: Cross-Modal Attention Fusion with Information-Theoretic Regularization for Imbalanced Breast Cancer Histopathology

This repository provides the implementation and failure-case analysis utilities for CMAF-Net, a cross-modal attention fusion framework for imbalanced breast cancer histopathology classification.

CMAF-Net combines a convolutional spatial branch and a transformer-based contextual branch through a cross-modal attention fusion module. The framework is designed to improve malignant tissue detection under class imbalance by integrating local histopathological texture features with broader contextual representations.

## Paper

**CMAF-Net: Cross-Modal Attention Fusion with Information-Theoretic Regularization for Imbalanced Breast Cancer Histopathology**

The model was developed for breast cancer histopathology classification, with emphasis on class imbalance, malignant sensitivity, cross-modal feature fusion, and interpretability-oriented error analysis.

## Repository Contents

The repository includes:

- `src/cmaf_idc/data.py`: IDC dataset scanning, patient-level splitting, and dataloaders.
- `src/cmaf_idc/model.py`: CMAF-Net-style IDC model implementation.
- `src/cmaf_idc/losses.py`: adaptive class-balanced focal loss.
- `src/cmaf_idc/engine.py`: training and evaluation loops.
- `src/cmaf_idc/metrics.py`: classification metrics and threshold selection.
- `src/cmaf_idc/gradcam.py`: Grad-CAM implementation.
- `src/cmaf_idc/morphology.py`: image-derived morphology-proxy feature extraction.
- `src/cmaf_idc/visualize.py`: publication-style failure-case visualization.
- `scripts/prepare_splits.py`: prepare patient-level train/validation/test splits.
- `scripts/train_idc.py`: train the IDC model.
- `scripts/evaluate_idc.py`: evaluate the model and export predictions.
- `scripts/make_failure_figures.py`: generate Grad-CAM and representative failure-case figures.

## Dataset Structure

The IDC dataset is expected to follow the structure below:

```text
IDC/
  8863/
    0/
      *_class0.png
    1/
      *_class1.png
  8864/
    0/
    1/
  ...
