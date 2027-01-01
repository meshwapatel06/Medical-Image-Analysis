# AI-Based Medical Image Analysis and Clinical Report Generation System

## Project Overview
This project focuses on medical image analysis using Chest X-ray images and their corresponding clinical reports. The aim is to prepare medical images and report text for AI-based analysis and clinical report generation.

## Dataset
- **Dataset:** IU X-Ray Dataset
- **Modality:** Chest X-ray
- **Dataset Link:** https://www.kaggle.com/datasets/raddar/chest-xrays-indiana-university

The dataset images are stored locally and are not uploaded to this repository.

## Weekly Tasks

### Week 01 – Medical Dataset Audit
- Selected medical images and reports.
- Checked patient/study IDs and finding labels.
- Created an image-report manifest.
- Checked unmatched images and reports.

### Week 02 – Image Preprocessing
- Normalized medical images.
- Compared two image resolutions.
- Applied brightness and contrast adjustments.
- Preserved anatomical orientation.
- Created a reproducible image loader.

### Week 03 – Report Text Cleaning and Data Splitting
- Cleaned the findings and impression sections of medical reports.
- Preserved negation and uncertainty expressions.
- Checked important terms in the cleaned reports.
- Created patient-disjoint training, validation, and testing splits.
- Checked patient overlap across the splits.
- Exported aligned image-text pairs and cleaned report examples.

## Project Files
- `Medical_Analysis_Week01.ipynb`
- `Medical_Analysis_Week02.ipynb`
- `Medical_Analysis_Week03.ipynb`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- PIL (Pillow)
- Jupyter Notebook
- Scikit-learn

