# BCA MINI PROJECT

## PROJECT TITLE
**Comparative Analysis of Deep Learning Models for Bone Fracture Detection Using X-ray Images**

---

## STUDENT DETAILS
* **Course:** Bachelor of Computer Applications (BCA)
* **Project:** Mini Project (5th Semester)
* **Project Members:**
  * Anshuman Sarma
  * Nyubenlo Seb
  * Owen Warlarpih

---

## PROJECT OVERVIEW
This mini-project was developed as part of the 5th-semester BCA curriculum to analyze and compare deep learning models for automatic bone fracture detection from X-ray images. The models classify X-ray images into **fractured** and **non-fractured** categories and are evaluated using standard classification metrics. To ensure a fair comparison, the implementations were trained and tested using the same dataset and preprocessing steps.

---

## MODELS EVALUATED & IMPLEMENTED
The project evaluates pre-trained convolutional neural network architectures for binary fracture classification:
* ResNet50
* DenseNet121
* VGG16
* MobileNet
* EfficientNet-B7

---

## DATASET INFORMATION
* **Size & Classes:** 8,683 X-ray images divided into fractured and non-fractured categories.
* **Availability:** Raw images are not included in this repository due to size constraints. See the `Dataset/` folder for dataset details and the Google Drive download link.

---

## TOOLS AND TECHNOLOGIES USED
| Category | Tools / Libraries |
|---|---|
| Language | Python |
| Deep Learning | TensorFlow, Keras |
| Numerical & Visualization | NumPy, Matplotlib |
| Environment | Jupyter Notebook (`.ipynb`) |

---

## SOURCE CODE & NOTEBOOK STRUCTURE
The `Project_Source_Code/` folder contains Jupyter Notebook (`.ipynb`) implementations for training and evaluating the models. Each notebook is structured around:
1. Dataset loading and preprocessing
2. Image resizing and normalization
3. Model architecture definition using pre-trained networks
4. Training and validation workflows
5. Performance evaluation using accuracy and loss metrics

> **Trained Weights Note:** Pre-trained model weight files are not included due to system and storage limitations. You can regenerate the models by running the provided notebooks. Model references are documented in the project report's References section.

---

## RESEARCH PAPER
* **Title:** *Performance Evaluation of Deep Learning Models for Bone Fracture Detection Using X-ray Images*
* **Summary:** Compares the evaluated models across standard metrics; in the reported results, **EfficientNet-B7** achieved the highest accuracy at **96%**.
* **Location:** `Research_Paper/` (contains the manuscript and submission documents).
* **Publication Status:** Submitted to *Sadhana* for consideration; not accepted.

---

## USAGE INSTRUCTIONS
1. Download the dataset using the Google Drive link in the `Dataset/` folder.
2. Place the dataset into the expected directory structure before running any code.
3. Open and run the Jupyter Notebooks inside `Project_Source_Code/`.
4. Consult the project report and research paper for full methodology, experimental setup, results, analysis, and references.

---

## DISCLAIMER / NOTE
This repository contains academic coursework from the 5th-semester BCA mini-project. All models, notebooks, and reported metrics are intended strictly for educational and research reference and do not constitute evidence of clinical readiness.
