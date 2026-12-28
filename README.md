# Handwritten Digit Recognition | Deep Learning with TensorFlow

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/MNIST-Dataset-6C63FF?style=for-the-badge" alt="MNIST">
</p>

<p align="center">
  A Deep Learning project that trains a neural network to recognize handwritten digits (0–9) using the MNIST dataset.
</p>

---

## Overview

Handwritten Digit Recognition is an image classification project developed using **Python, TensorFlow, and Keras**.

The project uses the MNIST dataset to train a neural network that identifies handwritten digits from grayscale images.

The objective is to understand the fundamental workflow of a Deep Learning model, from image preprocessing and model training to evaluation and prediction.

## MNIST Dataset

The project uses the **MNIST (Modified National Institute of Standards and Technology) dataset**, a widely used benchmark for handwritten digit recognition.

<p align="center">
  <img src="images/visula.png" alt="MNIST handwritten digit dataset visual reference" width="450">
</p>

### Dataset Specifications

| Property | Description |
|---|---|
| Training samples | 60,000 |
| Testing samples | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Image format | Grayscale |
| Classes | 10 (0–9) |
| Pixel range | 0–255 before normalization |

## Project Workflow

1. **Dataset Loading** – Load training and testing data using TensorFlow.
2. **Preprocessing** – Normalize pixel values to a range of 0 to 1.
3. **Model Configuration** – Configure the neural network and training parameters.
4. **Model Training** – Train the model using the Adam optimizer.
5. **Model Evaluation** – Evaluate performance on unseen test data.
6. **Prediction** – Generate prediction scores and identify the most likely digit.

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep Learning framework |
| Keras | Neural network API |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |

## Model Configuration

| Parameter | Configuration |
|---|---|
| Dataset | MNIST |
| Optimizer | Adam |
| Loss function | Sparse Categorical Crossentropy |
| Evaluation metric | Accuracy |
| Training epochs | 16 |

### Loss Function

**Sparse Categorical Crossentropy** is used because the MNIST labels are provided as integer values from 0 to 9.

It allows the model to learn from integer class labels without requiring one-hot encoding.

## Model Performance

The model was trained for 16 epochs and evaluated on the MNIST test dataset.

<p align="center">
  <strong>Test Accuracy</strong><br>
  <img src="https://img.shields.io/badge/98.16%25-Model%20Accuracy-2E8B57?style=for-the-badge" alt="98.16% test accuracy">
</p>

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy | **99.36%
