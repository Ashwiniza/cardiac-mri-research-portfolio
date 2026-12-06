# Cardiac MRI Research Portfolio: 3D Reconstruction, Motion Estimation & Quantitative Analysis

## 1. Project Overview

This research project focuses on computational analysis of Cardiac Magnetic Resonance Imaging (MRI), exploring cardiac structure, functional characteristics and motion patterns through medical image processing and computational techniques.

The project investigates cardiac MRI data using image processing, quantitative analysis, machine learning and motion estimation approaches to extract meaningful information from cardiac imaging sequences.

The research includes cardiac image analysis, 3D reconstruction, DENSE MRI data analysis, optical flow-based motion estimation and quantitative assessment of cardiac function.

## 2. Research Objectives

The primary objectives of this research are:

- To investigate cardiac MRI image processing and analysis techniques.
- To explore 3D reconstruction of cardiac MRI data.
- To analyse cardiac motion using optical flow techniques.
- To investigate DENSE MRI data for quantitative motion analysis.
- To evaluate cardiac functional parameters.
- To explore machine learning approaches for cardiac image classification.
- To understand the potential of computational imaging in cardiovascular research.

## 3. Dataset Description

The research uses cardiac MRI imaging data, including:

**ACDC Dataset (Automated Cardiac Diagnosis Challenge)**

Used for cardiac MRI analysis and machine learning-based classification experiments.

**DENSE MRI Dataset**

Used to investigate myocardial motion and displacement through displacement-encoded MRI data.

Dataset information:

- MRI volume dimensions: 216 × 256 × 10 × 30
- Selected slice: 2
- Number of frames: 30
- DENSE03 arrays: AveMag, X, Y and Z

*Note: Dataset access and redistribution are subject to their respective usage and licensing conditions.*

## 4. Research Methodology

The research methodology consists of the following stages:

### 4.1 Cardiac MRI Data Loading and Preprocessing
- Loading and validating cardiac MRI data.
- Inspecting image dimensions and data structures.
- Selecting relevant image slices and frames.
- Preparing imaging data for further analysis.

### 4.2 Cardiac Image Analysis
- Exploring cardiac MRI image characteristics.
- Analysing cardiac structures and temporal image sequences.
- Investigating quantitative cardiac parameters.

### 4.3 3D Reconstruction
- Analysing volumetric MRI data.
- Investigating spatial cardiac structure.
- Exploring three-dimensional representation of cardiac anatomy.

### 4.4 Optical Flow-Based Motion Estimation
- Applying TV-L1 optical flow.
- Estimating motion between consecutive cardiac MRI frames.
- Calculating mean, median and maximum displacement.
- Evaluating displacement in pixels and millimetres.

### 4.5 DENSE MRI Analysis
- Loading and validating DENSE03 arrays.
- Analysing AveMag, X, Y and Z components.
- Investigating displacement information for myocardial motion analysis.

### 4.6 Machine Learning Analysis
- Exploring feature extraction and classification.
- Investigating Support Vector Machine (SVM) classification.
- Evaluating classification performance using appropriate metrics.

## 5. Technical Skills and Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Medical Imaging | Cardiac MRI |
| Image Processing | OpenCV, NumPy |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn, SVM |
| Motion Estimation | TV-L1 Optical Flow |
| Visualisation | Matplotlib |
| MRI Analysis | ACDC, DENSE MRI |

## 6. Research Results and Findings

The research includes the following quantitative analyses:

- Cardiac volume comparison using ED and ES measurements.
- Stroke volume and ejection fraction assessment.
- Optical flow-based cardiac motion estimation.
- Mean, median and maximum displacement analysis.
- DENSE MRI array loading and validation.
- Machine learning classification experiments.

**Optical Flow Analysis Highlights**

- Average mean displacement: 0.461 mm.
- Largest mean frame-pair displacement: 0.719 mm.
- Number of analysed frame pairs: 29.

These results represent computational motion-analysis outputs from the investigated MRI data.

## 7. Research Significance

This research explores how computational imaging and machine learning can support quantitative cardiac MRI analysis.

The integration of image processing, motion estimation and quantitative assessment provides a framework for investigating cardiac structure and myocardial movement.

The work contributes to the broader exploration of Medical AI, computational cardiology and biomedical image analysis.

## 8. Limitations and Future Work

Potential future research directions include:

- Advanced deep learning architectures for cardiac MRI.
- Improved myocardial segmentation.
- More robust cardiac motion estimation.
- Integration of multimodal medical imaging.
- Explainable AI for cardiac image classification.
- Validation using larger and independent datasets.

## 9. Repository Structure

```text
cardiac-mri-research-portfolio/
│
├── README.md
│
├── Research-Portfolio/
│   └── Cardiac_MRI_Research_Portfolio.pdf
│
├── Methodology/
│
├── Results/
│
└── Figures/
```

## 10. Research Areas

- Medical Artificial Intelligence
- Cardiac Magnetic Resonance Imaging
- Biomedical Image Processing
- Computational Medical Imaging
- Machine Learning
- Cardiac Motion Analysis
- Quantitative Medical Image Analysis

## 11. Researcher

**Ashwini Zade**

Research Interests:
- Medical AI and Healthcare Analytics
- Medical Image Analysis
- Machine Learning and Deep Learning
- Computational Imaging
- Cancer Detection and Cardiac Imaging

I welcome academic discussions, research collaborations and opportunities in Medical AI, Biomedical Engineering and Computational Medical Imaging.

---

**Disclaimer:** This repository presents independent research and technical exploration for academic and research portfolio purposes. It is not intended for clinical diagnosis or direct medical decision-making.
