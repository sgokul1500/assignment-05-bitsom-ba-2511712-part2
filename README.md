# Part 2: CNN-Based Computer Vision Prototype

This project focuses on building a basic Convolutional Neural Network (CNN) model for image classification using TensorFlow/Keras.

The dataset contains different types of surface conditions:
- Dent
- Normal
- Scratch
- Stain

The CNN model is trained to automatically classify images into these categories.

---

# Project Structure

```text
part-2-cnn-computer-vision/
│
├── dataset/
│   └── images/
│       ├── dent/
│       ├── normal/
│       ├── scratch/
│       └── stain/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
│
├── sample_predictions/
│   └── prediction_outputs.png
│
└── results/
    ├── accuracy_loss_curves.png
    └── confusion_matrix.png
```

---

# Dataset Link

Dataset Google Drive Link:

https://drive.google.com/drive/folders/17xoSIAe-24-18iJiN3zKPqJl-RNDqIeW

---

# Technologies Used

- Python 3.10
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow

---

# Task 1: Problem Identification

## Problem Type

The given dataset represents an **Image Classification** problem.

## Reason

The dataset contains images organized into separate folders:

- dent
- normal
- scratch
- stain

Each folder represents one category/class.

The goal of the CNN model is to analyze an input image and classify it into one of these predefined classes.

This is not:

- **Object Detection** → because there are no bounding boxes
- **Semantic Segmentation** → because there are no pixel-wise masks
- **Instance Segmentation** → because individual object masks are not provided

Hence, the dataset is best suited for **Image Classification**.

---

# Task 2: Dataset Exploration

The dataset was analyzed to understand:

- Number of classes
- Number of images per class
- Sample images
- Image dimensions
- Dataset imbalance

Visualization graphs and sample images were generated during exploration.

---

# Task 3: Image Preprocessing

The following preprocessing techniques were applied:

- Resizing images to `128 x 128`
- Normalizing pixel values
- Splitting dataset into training and validation sets
- Data augmentation:
  - Random Flip
  - Random Rotation
  - Random Zoom

These preprocessing steps help improve model performance and reduce overfitting.

---

# Task 4: CNN Model Creation

A Convolutional Neural Network (CNN) model was built using TensorFlow/Keras.

## CNN Architecture

The model contains:

- Convolution Layers
- ReLU Activation Function
- MaxPooling Layers
- Flatten Layer
- Dense Layers
- Softmax Output Layer

The model learns image features automatically and classifies images into the correct category.

---

# Task 5: Model Training and Evaluation

The CNN model was trained and evaluated using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Confusion Matrix
- Sample Predictions

Generated outputs:

- Accuracy/Loss Curves
- Confusion Matrix
- Prediction Output Images

---

# Task 6: CNN Concept Explanation

## What is Convolution?

Convolution is a mathematical operation where filters scan over an image to extract important features such as edges, textures, and shapes.

---

## Why is Pooling Used?

Pooling reduces the size of feature maps.

Benefits:
- Reduces computation
- Prevents overfitting
- Extracts important features

MaxPooling selects the maximum value from a region.

---

## Why is ReLU Commonly Used?

ReLU introduces non-linearity into the CNN model.

Formula:

```text
f(x) = max(0, x)
```

Advantages:
- Faster training
- Prevents vanishing gradient problem
- Computationally efficient

---

## Why are CNNs Better Than Regular Feed-Forward Networks?

CNNs are designed specifically for image processing because:

- They automatically learn image features
- They preserve spatial relationships
- They require fewer parameters
- They perform better on visual data

---

# Task 7: Business Use Case Mapping

## Manufacturing Industry Use Case

This CNN-based computer vision system can be used in manufacturing industries for automated defect detection.

The model can identify:

- Dents
- Scratches
- Surface stains
- Normal products

## Benefits

- Improves quality control
- Reduces manual inspection
- Detects defects automatically
- Saves time and operational cost

Such systems are widely used in:

- Automobile manufacturing
- Metal industries
- Electronics inspection

---

# Results

The project generates the following outputs:

## Accuracy and Loss Curves

Saved in:

```text
results/accuracy_loss_curves.png
```

## Confusion Matrix

Saved in:

```text
results/confusion_matrix.png
```

## Sample Predictions

Saved in:

```text
sample_predictions/prediction_outputs.png
```

---

# How to Run the Project

## Step 1: Create Virtual Environment

```bash
py -3.10 -m venv venv
```

---

## Step 2: Activate Virtual Environment

### Windows PowerShell

```bash
.\venv\Scripts\Activate.ps1
```

### Windows CMD

```bash
venv\Scripts\activate
```

---

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebook.ipynb
```

and run all cells.

---

# Conclusion

This project demonstrates how Convolutional Neural Networks (CNNs) can be used for image classification and automated defect detection.

The CNN model successfully learns visual patterns from images and classifies defects such as dents, scratches, and stains effectively.