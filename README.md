# Deep Learning Image Classification using ResNet18 on CIFAR-10

## 📌 Project Overview

This project implements an **Image Classification System** using **Deep Learning** with the **ResNet18 Convolutional Neural Network (CNN)** architecture and the **CIFAR-10 dataset**. The model is trained to classify images into 10 different categories and provides prediction results on custom test images.

The project demonstrates the complete deep learning workflow, including:

* Data preprocessing
* Data augmentation
* Model training
* Performance evaluation
* Confusion matrix generation
* Image inference

---

## 🚀 Features

* ✅ CIFAR-10 dataset loading and preprocessing
* ✅ Data augmentation using TorchVision transforms
* ✅ ResNet18 architecture for image classification
* ✅ GPU/CPU support using PyTorch
* ✅ Training and validation pipeline
* ✅ Accuracy and loss monitoring
* ✅ Confusion Matrix visualization
* ✅ Classification Report generation
* ✅ Custom image prediction (Inference)

---

## 🛠️ Technologies Used

* Python
* PyTorch
* TorchVision
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## 📂 Project Structure

```text
Deep_learning_image_classification/
│
├── data_loader.py          # Dataset loading and preprocessing
├── model.py                # ResNet18 model definition
├── train.py                # Model training script
├── evaluate.py             # Model evaluation script
├── inference.py            # Predict custom image
├── notebook.ipynb          # Experimentation notebook
├── requirements.txt        # Required dependencies
├── test_image.jpeg         # Sample test image
│
├── outputs/
│   ├── confusion_matrix.png
│   └── training_curve.png
│
└── README.md
```

---

## 📊 Dataset

The project uses the **CIFAR-10 Dataset**, containing:

* 60,000 color images
* 10 classes
* 32×32 image size

### Classes

1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/vishaltelkar589-sudo/Deep_learning_image_classification.git
cd Deep_learning_image_classification
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🏋️ Training the Model

Run the training script:

```bash
python train.py
```

During training, the model:

* Loads CIFAR-10 dataset
* Applies data augmentation
* Trains ResNet18 model
* Saves trained weights
* Generates training curves

---

## 📈 Model Evaluation

Evaluate the trained model:

```bash
python evaluate.py
```

Outputs:

* Test Accuracy
* Classification Report
* Confusion Matrix

---

## 🔍 Image Inference

Predict a custom image:

```bash
python inference.py
```

Example Output:

```text
Predicted Class: Deer
```

---

## 📉 Results

### Training Performance

* Training Accuracy: ~78%
* Test Accuracy: ~80%
* Loss Reduction across epochs

### Generated Outputs

* Training Curve
* Confusion Matrix
* Classification Report

---

## 🎯 Learning Outcomes

This project demonstrates:

* Deep Learning Fundamentals
* Transfer Learning with ResNet18
* Image Classification Techniques
* Model Evaluation Metrics
* Data Augmentation Strategies
* PyTorch Workflow

---

## 🔮 Future Improvements

* Increase training epochs
* Hyperparameter tuning
* Use pretrained ResNet18 weights
* Deploy model using Flask/FastAPI
* Build a web-based prediction interface

---

## 👨‍💻 Author

Vishal Telkar H

GitHub:
[vishaltelkar589-sudo](https://github.com/vishaltelkar589-sudo?utm_source=chatgpt.com)

---

⭐ If you found this project useful, consider giving it a star on GitHub!
