# Handwritten Digit Recognition | Deep Learning with TensorFlow

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge\&logo=tensorflow\&logoColor=white)" alt="TensorFlow">   \<img src="[https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white](https://img.shields.io/badge/Keras-D00000?style=for-the-badge\&logo=keras\&logoColor=white)" alt="Keras">   \<img src="[https://img.shields.io/badge/MNIST-Dataset-6C63FF?style=for-the-badge](https://img.shields.io/badge/MNIST-Dataset-6C63FF?style=for-the-badge)" alt="MNIST"> \</p>

\<p align="center">   A Deep Learning project that trains a neural network to recognize handwritten digits (0–9) using the MNIST dataset. \</p>

---

## Overview

Handwritten Digit Recognition is an image classification project developed using **Python, TensorFlow, and Keras**.

The project uses the MNIST dataset to train a neural network that identifies handwritten digits from grayscale images.

The objective is to understand the fundamental workflow of a Deep Learning model, from image preprocessing and model training to evaluation and prediction.

## MNIST Dataset

The project uses the **MNIST (Modified National Institute of Standards and Technology) dataset**, a widely used benchmark for handwritten digit recognition.

\<p align="center">
&#x20; \<img src="images/visula.png" alt="MNIST handwritten digit dataset visual reference" width="450">
\</p>

### Dataset Specifications

| Property         | Description                |
| ---------------- | -------------------------- |
| Training samples | 60,000                     |
| Testing samples  | 10,000                     |
| Image dimensions | 28 × 28 pixels             |
| Image format     | Grayscale                  |
| Classes          | 10 (0–9)                   |
| Pixel range      | 0–255 before normalization |

## Project Workflow

1. **Dataset Loading** – Load training and testing data using TensorFlow.
2. **Preprocessing** – Normalize pixel values to a range of 0 to 1.
3. **Model Configuration** – Configure the neural network and training parameters.
4. **Model Training** – Train the model using the Adam optimizer.
5. **Model Evaluation** – Evaluate performance on unseen test data.
6. **Prediction** – Generate prediction scores and identify the most likely digit.

## Technologies & Libraries

| Technology | Purpose                 |
| ---------- | ----------------------- |
| Python     | Programming language    |
| TensorFlow | Deep Learning framework |
| Keras      | Neural network API      |
| NumPy      | Numerical operations    |
| Matplotlib | Data visualization      |

## Model Configuration

| Parameter         | Configuration                   |
| ----------------- | ------------------------------- |
| Dataset           | MNIST                           |
| Optimizer         | Adam                            |
| Loss function     | Sparse Categorical Crossentropy |
| Evaluation metric | Accuracy                        |
| Training epochs   | 16                              |

### Loss Function

**Sparse Categorical Crossentropy** is used because the MNIST labels are provided as integer values from 0 to 9.

It allows the model to learn from integer class labels without requiring one-hot encoding.

## Model Performance

The model was trained for 16 epochs and evaluated on the MNIST test dataset.

\<p align="center">
&#x20; \<strong>Test Accuracy\</strong>\<br>
&#x20; \<img src="[https://img.shields.io/badge/98.16%25-Model%20Accuracy-2E8B57?style=for-the-badge](https://img.shields.io/badge/98.16%25-Model%20Accuracy-2E8B57?style=for-the-badge)" alt="98.16% test accuracy">
\</p>

| Evaluation Metric |     Result |
| ----------------- | ---------: |
| Training Accuracy | **99.36%** |
| Testing Accuracy  | **98.16%** |
| Training Loss     |     0.0191 |
| Testing Loss      |     0.0945 |

The model achieved **98.16% accuracy on unseen test images**, demonstrating its ability to recognize handwritten digits.

## Prediction Process

The trained model produces prediction scores for the ten digit classes.

The `argmax()` function identifies the index with the highest score, which represents the predicted digit.

```python
import numpy as np

my_image = x_test[0]

prediction = model.predict(
    my_image.reshape(1, 28, 28)
)

predicted_number = np.argmax(prediction)

print("Predicted number:", predicted_number)
print("Actual number:", y_test[0])
```

## Repository Structure

```text
Handwritten-Digit-Recognition/
│
├── digit_recognition.ipynb
├── images/
│   └── visula.png
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Handwritten-Digit-Recognition.git
```

### 2. Navigate to the project directory

```bash
cd Handwritten-Digit-Recognition
```

### 3. Install dependencies

```bash
pip install tensorflow numpy matplotlib
```

### 4. Run the notebook

Open `digit_recognition.ipynb` in Google Colab or Jupyter Notebook and execute the cells.

## Key Learnings

- Loading and exploring image datasets.
- Image preprocessing and pixel normalization.
- Understanding neural network training.
- Working with TensorFlow and Keras.
- Understanding optimizers and loss functions.
- Evaluating classification performance.
- Generating predictions using a trained model.

## Future Enhancements

- Develop an interactive handwritten digit drawing interface.
- Support predictions on user-uploaded images.
- Display prediction confidence scores.
- Experiment with different neural network architectures.

---

\<p align="center">
&#x20; \<strong>Built with Python & TensorFlow\</strong>\<br>
&#x20; Exploring Deep Learning, one project at a time.
\</p>

