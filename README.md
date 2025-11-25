# CMAF-Net: Cross-Modal Attention Fusion with Information-Theoretic Regularization for Imbalanced Breast Cancer Histopathology

This repository contains the official implementation of CMAF-Net, proposed in

CMAF-Net: Cross-Modal Attention Fusion with Information-Theoretic Regularization for Imbalanced Breast Cancer Histopathology  

CMAF-Net combines convolutional and transformer streams with cross-modal attention and information-theoretic regularization to improve classification of breast cancer histopathology images under severe class imbalance.


1. Repository structure

CMAF-Net/
│
├─ README.md
├─ requirements.txt        
├─ .gitignore
│
├─ src/
│   ├─ cmaf_model.py       # CMAF-Net architecture
│   ├─ dataset.py          # dataset loaders and transforms
│   ├─ train.py            # training / evaluation script
│   ├─ utils.py            # metrics, logging, helpers
│   └─ sweep.py            # (optional) hyperparameter sweep
│
├─ configs/
│   ├─ breakhis.yaml       # config for BreakHis
│   └─ idc.yaml            # config for IDC
│
├─ splits/                 # train/val/test split files
│   ├─ breakhis/
│   └─ idc/
│
├─ notebooks/
│   └─ CMAFNet_analysis.ipynb      
│
└─ figures/
    

