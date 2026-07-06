# 🌿 Plant Disease Detection using AlexNet

A Deep Learning project that detects plant leaf diseases using a pre-trained AlexNet Convolutional Neural Network (CNN). This project uses Transfer Learning with PyTorch to classify plant leaf images into 38 different disease categories.

---

## 📌 Project Overview

This project aims to identify plant diseases from leaf images automatically. The model is trained using the New Plant Diseases Dataset (Augmented) from Kaggle and leverages the power of Transfer Learning with AlexNet for accurate classification.

---

## 🚀 Features

- Plant leaf disease classification
- Transfer Learning using AlexNet
- Image preprocessing and augmentation
- Predict disease from a single image
- Confidence score for predictions
- PyTorch implementation
- Google Colab compatible

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pillow
- Google Colab

---

## 📂 Dataset

Dataset:
New Plant Diseases Dataset (Augmented)

Source:
https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

---

## 🧠 Model

- Pre-trained AlexNet
- Transfer Learning
- Modified final classification layer for 38 classes
- CrossEntropy Loss
- Adam Optimizer

---

## 📊 Training

- Image Size: 224 × 224
- Batch Size: 32
- Learning Rate: 0.0001
- Epochs: 5

---

## 📸 Prediction

The trained model can predict diseases from a single plant leaf image and returns:

- Predicted Disease
- Confidence Score

---

## 📁 Project Structure

```
Plant-Disease-Detection-AlexNet/
│── Plant_Disease_Detection_AlexNet.ipynb
│── alexnet_plant_disease.pth
│── class_names.json
│── requirements.txt
│── README.md
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone <your-repository-link>
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

4. Run all cells

---

## 🎯 Future Improvements

- Web application using Gradio
- Real-time webcam prediction
- Mobile application integration
- Compare AlexNet with ResNet, DenseNet, and EfficientNet
- Deploy using Hugging Face Spaces

---

## 👨‍💻 Author

**Jananapriya Jana**

If you like this project, consider giving it a ⭐ on GitHub.# Plant-Disease-Detection-AlexNet
