# 🌿 Leaffliction

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow 2.x](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Leaffliction** is a Computer Vision project developed as part of the 42 curriculum. The goal is to create a robust toolset for identifying diseases in plant leaves using advanced image processing and machine learning techniques.

The project covers the entire pipeline: from data analysis and balancing to feature extraction and deep learning classification.

---

## 🚀 Overview

The project is divided into several key components, each addressing a specific challenge in the computer vision workflow:

1.  **Exploratory Data Analysis:** Visualizing class distribution to identify imbalances.
2.  **Data Augmentation:** Balancing the dataset using various image manipulation techniques.
3.  **Feature Extraction:** Applying transformations to isolate leaf characteristics.
4.  **Deep Learning:** Training a Convolutional Neural Network (CNN) to classify diseases.
5.  **Inference:** Predicting the health of a leaf from a single image.

---

## 🛠️ Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hucarpent/Leaffliction.git
    cd Leaffliction
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Download the dataset:**
    ```bash
    sh script.sh
    ```

---

## 📊 Components

### 1. Data Distribution (`Distribution.py`)
Analyzes the dataset and generates visualizations (pie charts and bar graphs) to show the distribution of various plant species and their health status (healthy vs. diseased).

**Usage:**
```bash
python3 Distribution.py <path_to_dataset>
```

### 2. Image Augmentation (`Augmentation.py`)
Generates 6 augmented versions of an input image to help balance the dataset and improve model generalization.
- Transformations: **Flip, Rotation, Skew, Shear, Crop, Distortion**.

**Usage:**
```bash
python3 Augmentation.py <path_to_image>
```

### 3. Image Transformation (`Transformation.py`)
Applies a series of filters and processing steps to extract meaningful features from leaf images.
- Transformations include: **Gaussian Blur, Masking, Binary Thresholding, Pseudolandmarks, and Canny Edge Detection**.

**Usage:**
```bash
# Single image preview
python3 Transformation.py <path_to_image>

# Batch processing
python3 Transformation.py <source_dir> <destination_dir>
```

### 4. Training (`train.py`)
Handles dataset balancing by automatically augmenting minority classes, followed by training a CNN model using TensorFlow/Keras.

**Usage:**
```bash
# Balance dataset
python3 train.py <dataset_dir> --augment

# Train model
python3 train.py --train

# Zip augmented dataset for submission
python3 train.py --zip
```

### 5. Prediction (`predict.py`)
Uses the trained weights to predict the disease of a given leaf image.

**Usage:**
```bash
python3 predict.py <weights_path> <image_or_dir_path>
```

---

## 🧠 Model Architecture

The model is a sequential Convolutional Neural Network (CNN) built with:
- **Convolutional Layers** (32, 64, 128 filters) with ReLU activation.
- **MaxPooling Layers** for spatial downsampling.
- **Flatten Layer** to transition to fully connected layers.
- **Dense Layer** (128 units) with Dropout (0.5) for regularization.
- **Softmax Output Layer** for classification across 8 categories.

---

## 📁 Project Structure

```text
.
├── Augmentation.py        # Image augmentation logic
├── Distribution.py        # Dataset analysis & plotting
├── Transformation.py      # Feature extraction & filtering
├── train.py               # Dataset balancing & model training
├── predict.py             # Inference script
├── requirements.txt       # Python dependencies
├── script.sh              # Dataset download script
└── signature.txt          # Dataset hash signature
```

---

## 🧪 Requirements

Required libraries include:
- `tensorflow`
- `opencv-python`
- `plantcv`
- `imgaug`
- `matplotlib`
- `rembg`
- `numpy`
- `scikit-learn`
