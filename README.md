# 🫀 Perio ECG-OralNet

### Deep Learning-Based ECG Signal Classification

---

## 🌟 Overview

**Perio ECG-OralNet** is a deep learning project that classifies ECG (Electrocardiogram) signals using a Convolutional Neural Network (CNN) and Vision Transformer (ViT) built with TensorFlow/Keras.

This project focuses on:

* Accurate ECG signal classification
* Clean preprocessing pipeline
* Reproducibility across environments

---

## 🎯 Key Features

* 📊 ECG signal preprocessing & normalization
* 🧠 CNN-based deep learning model
* 📈 Performance evaluation (Accuracy, Confusion Matrix, etc.)
* 📉 Visualization using Matplotlib
* 🔁 Fully reproducible setup

---

## 📂 Project Structure

Perio_ECG-OralNet/
│── Perio_ECG-OralNet_Working.ipynb   # Main project notebook
│── requirements.txt                 # Dependencies (exact versions)
│── data/                            # Synthetic data generated within the project
│── outputs/                         # Graphs & results

---

## ⚙️ System Requirements

### 🐍 Python Version

```
Python 3.11.9 (STRICT)
```

> ⚠️ This project is tested ONLY on Python 3.11.9
> Using other versions may cause unexpected errors.

---

## 📦 Dependencies (Exact Working Versions)

```
tensorflow==2.20.0
numpy==1.26.4
matplotlib==3.10.7
scikit-learn==1.7.2
scipy==1.16.3
```

---

## 🚀 Setup Instructions (Step-by-Step)

### 1️⃣ Create Virtual Environment

```bash
py -3.11 -m venv ecg_env
```

---

### 2️⃣ Activate Environment

#### ▶ Windows (PowerShell fix required)

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
ecg_env\Scripts\activate
```

#### ▶ OR (Simpler - Command Prompt)

```cmd
ecg_env\Scripts\activate.bat
```

---

### 3️⃣ Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

### 4️⃣ Run the Project

```bash
jupyter notebook
```

Open:

```
Perio_ECG-OralNet_Working.ipynb
```

👉 Run all cells sequentially

---

## 🧠 Workflow

1. Load ECG dataset
2. Preprocess data

   * Scaling
   * Label encoding
3. Split dataset (train/test)
4. Train CNN and Vision Transformer (ViT) models
5. Evaluate performance
6. Visualize predictions

---

## 📊 Output

* Predicted ECG classes
* Graph visualizations
* Model performance metrics

---

## ⚠️ IMPORTANT: Environment Warning

This project **must be run in the correct Jupyter environment**.

### 🔍 Verify inside notebook:

```python
import tensorflow as tf
import sys

print("TF Version:", tf.__version__)
print("Python Path:", sys.executable)
```

Expected:

```
TF Version: 2.20.0
```

---

## ❗ Known Issues & Notes

### ⚠️ SciPy Version

```
scipy==1.16.3
```

* This is an older version
* Still works in this project
* Do NOT upgrade unless tested

---

### ⚠️ Multiple Python Environments

If you see mismatched versions:

* Your terminal and Jupyter are using different environments
* Always run inside the correct kernel

---

## 🔒 Reproducibility Guide

To recreate the exact environment in future:

```bash
py -3.11 -m venv ecg_env
ecg_env\Scripts\activate
pip install -r requirements.txt
```

---

## 💡 Future Improvements

* Convert notebook → production Python script
* Add model saving/loading
* Deploy using Flask or FastAPI
* Improve model architecture

---

## 🤝 Contributing

Feel free to fork and enhance the project.

---

## 👨‍💻 Author

**Prajwal H**

---

## ⭐ Final Note

This project is built with a focus on **clarity, reproducibility, and real-world usability**.

---
