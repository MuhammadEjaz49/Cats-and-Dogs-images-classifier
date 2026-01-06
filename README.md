# 🐱🐶 Cat vs Dog Image Classification using CNN

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN) from scratch** to perform **binary image classification**, identifying whether an image contains a **Cat** or a **Dog**.
The model is trained on the **Kaggle Cats vs Dogs dataset** and demonstrates the effectiveness of CNNs in computer vision tasks.

---

## 🎯 Objective

* Build a CNN model for **binary image classification**
* Classify images as:

  * **Cat (0)**
  * **Dog (1)**
* Gain hands-on experience with **image preprocessing, CNN architecture, and model evaluation**

---

## 📊 Dataset

* **Name:** Kaggle Cats vs Dogs
* **Total Images:** ~25,000
* **Classes:** Cats, Dogs
* **Format:** JPG images (RGB)

**Folder Structure:**

```
cats_dogs_dataset/
 ├── cats/
 │    ├── cat1.jpg
 │    ├── cat2.jpg
 └── dogs/
      ├── dog1.jpg
      ├── dog2.jpg
```

---

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Google Colab

---

## 🧠 Model Architecture

The CNN model consists of:

* Multiple **Convolutional layers** with ReLU activation
* **MaxPooling layers** for spatial reduction
* **Flatten layer**
* **Fully connected (Dense) layers**
* **Dropout** to reduce overfitting
* **Sigmoid activation** for binary classification

---

## ⚙️ Workflow

1. Dataset loading and preprocessing
2. Image resizing and normalization
3. Train–validation split
4. CNN model construction
5. Model training
6. Model evaluation
7. Prediction on unseen images

---

## 🚀 Model Training

* **Loss Function:** Binary Crossentropy
* **Optimizer:** Adam
* **Metrics:** Accuracy
* **Epochs:** 10–15

---

## 📈 Results

* Achieved **80–90% validation accuracy**
* Model successfully classifies unseen images as **Cat or Dog**

---

## 🧪 Sample Prediction

```python
Prediction: 🐱 Cat
Prediction: 🐶 Dog
```

---

## 📌 Conclusion

This project demonstrates how a **CNN built from scratch** can effectively learn spatial features from images and perform accurate binary classification. It strengthens core concepts of **deep learning and computer vision**.
