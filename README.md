# 🍄 Fungal Colony Detection and Growth Analysis

## 📖 Overview

This project focuses on detecting and analyzing fungal colony growth using digital image processing techniques. A sequence of fungal colony images is processed to isolate the colony region from the background, enabling automated monitoring of colony expansion over time.

The system applies image preprocessing, segmentation, thresholding, and binary image generation techniques to accurately identify fungal growth areas and support quantitative growth analysis.

---

## 🎯 Objectives

- Detect fungal colonies from digital images.
- Separate fungal regions from the background.
- Generate binary masks for colony identification.
- Track fungal colony growth over time.
- Support automated biological image analysis.

---

## 🔬 Methodology

### 1. Image Acquisition

A sequence of fungal colony images was captured at different growth stages.

### 2. Image Preprocessing

The images undergo preprocessing steps such as:

- Image loading
- Noise reduction
- Color space conversion
- Contrast enhancement

### 3. Segmentation

The fungal colony is separated from the background using image segmentation techniques.

### 4. Binary Mask Generation

A binary image is created where:

- White pixels represent fungal colony regions.
- Black pixels represent the background.

### 5. Growth Analysis

The extracted colony regions can be used to:

- Measure colony area
- Compare growth progression
- Monitor fungal expansion over time

---

## 📊 Sample Results

### Original Images

- Sequential fungal colony growth images
- Visible increase in colony size over time

### Processed Images

- Binary segmented masks
- Colony region successfully isolated from the background

---

## 🛠 Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-Image
- Jupyter Notebook

---

