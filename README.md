# ✍️ Handwritten Digit Recognition using TensorFlow

A beginner-friendly Deep Learning project that recognizes handwritten digits (0–9) using the **MNIST dataset** and a neural network built with TensorFlow and Keras.

## 📌 Project Overview

The goal of this project is to train a neural network to recognize handwritten digits from grayscale images.

The model learns patterns from handwritten digit images and predicts which digit each image represents.

## 🖼️ MNIST Dataset – Visual Reference

The following image illustrates examples of handwritten digits similar to those found in the MNIST dataset.

\<p align="center">   \<img src="visual.png" alt="Visual reference of handwritten MNIST digits" width="450"> \</p>

## 📊 Dataset Information

This project uses the MNIST handwritten digit dataset.

- **Training images:** 60,000
- **Testing images:** 10,000
- **Image size:** 28 × 28 pixels
- **Color:** Grayscale
- **Number of classes:** 10 (digits 0–9)

## ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib

## 🧠 Model Training

The neural network was trained using the following configuration:

| Parameter     | Value                           |
| ------------- | ------------------------------- |
| Optimizer     | Adam                            |
| Loss Function | Sparse Categorical Crossentropy |
| Metric        | Accuracy                        |
| Epochs        | 16                              |

### Why Sparse Categorical Crossentropy?

The MNIST dataset provides labels as integer values (0–9). Sparse Categorical Crossentropy accepts integer labels directly without converting them into one-hot encoded vectors.

## 📈 Model Performance

| Metric            |     Result |
| ----------------- | ---------: |
| Training Accuracy | **99.36%** |
| Testing Accuracy  | **98.16%** |
| Training Loss     |     0.0191 |
| Testing Loss      |     0.0945 |

The model achieved **98.16% accuracy** on the test dataset.

## 🔍 How Prediction Works

1. Select a handwritten digit image.
2. Normalize the pixel values.
3. Pass the image to the trained neural network.
4. Obtain prediction scores for digits 0–9.
5. Use `argmax` to identify the digit with the highest score.

## 📁 Project Structure

```text
Handwritten-Digit-Recognition/
│
├── digit_recognition.ipynb
├── visual.png
└── README.md
```

## 🚀 How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Handwritten-Digit-Recognition.git
```

2. Open the project folder:

```bash
cd Handwritten-Digit-Recognition
```

3. Install the required libraries:

```bash
pip install tensorflow numpy matplotlib
```

4. Open `digit_recognition.ipynb` using Jupyter Notebook or Google Colab.

5. Run the notebook cells to train and evaluate the model.

## 📚 What I Learned

- Understanding the MNIST dataset.
- Loading and preprocessing image data.
- Normalizing pixel values.
- Building a neural network using TensorFlow and Keras.
- Understanding loss functions and optimizers.
- Training and evaluating a classification model.
- Making predictions using a trained model.
- Understanding training accuracy and testing accuracy.

## 🔮 Future Improvements

- Build an interface to draw handwritten digits.
- Allow users to upload their own digit images.
- Display prediction confidence.
- Experiment with different neural network architectures.

---

\<p align="center">
&#x20; Made with ❤️ while learning Deep Learning
\</p>
