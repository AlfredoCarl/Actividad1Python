# Flower Object Detection & Analysis Pipeline
A Python-based computer vision pipeline for automated flower detection, segmentation, and quantitative feature extraction across single- and multi-image test sets (including the flores_1 benchmark set).

This project focuses on building a reproducible, modular image-processing workflow capable of handling varying lighting conditions, background noise, and multiple overlapping objects without relying solely on heavy black-box frameworks.

## Key Features
Multi-Image Batch Processing: Automated ingestion and evaluation across full test sets (flores_1 and multi-image datasets).

Robust Preprocessing & Segmentation: Image normalization, color-space transformations, and noise reduction optimized for botanical features.

Object Detection & Feature Extraction: Identification, region extraction, and quantitative measurement of detected flower instances.

Visual Reporting & Diagnostics: Automated generation of annotated output images and visual comparisons using matplotlib.

## Tech Stack
Language: Python 3.x

Core Libraries: opencv-python, numpy, matplotlib, scikit-image, scipy, pandas

## Project Structure
Actividad1Python/
├── detector_de_flores.py    # Core object detection & segmentation pipeline
├── requirements.txt         # Project dependencies
└── README.md

## Getting Started
Clone the repository:
git clone https://github.com/AlfredoCarl/Actividad1Python.git
cd Actividad1Python

Install dependencies:
pip install -r requirements.txt

Run the pipeline:
python detector_de_flores.py

## Original Notebook
You can also view the original notebook version on Google Colab:
https://colab.research.google.com/drive/1dfj7FKLTgOW5Zf-_-Uj2a9tpx0_cMbMD?hl=es

## Active Roadmap (Planned Enhancements)
I am actively expanding this project from a core processing pipeline into a production-ready computer vision tool:

- [ ] Modular Refactoring & CLI: Split preprocessing, detection, and visualization into separate modules with a clean command-line interface.

- [ ] Evaluation & Benchmarking Suite: Implement precision, recall, and IoU (Intersection over Union) tracking across larger multi-image test sets.

- [ ] Performance Optimization: Vectorize remaining bottlenecks and benchmark processing latency per image.

- [ ] Species Classification Layer: Extend detection outputs to classify flower types using lightweight ML/deep learning models.

- [ ] Automated Unit Testing: Add a pytest suite to validate preprocessing steps and edge cases (low contrast, partial occlusion).

## License
This project is open for personal and educational exploration. All rights reserved by the author.


