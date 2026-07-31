# Assignment-9: Dog and Cat Classification with Enhanced CNN

An image classification project built with TensorFlow and Keras to classify images of dogs and cats using an enhanced Convolutional Neural Network (CNN). The dataset is automatically fetched and configured directly from Kaggle using `kagglehub`.

---

## 📌 Project Overview

This repository contains a Jupyter Notebook designed for multi-class image classification (Cats vs. Dogs). It covers the full pipeline from automated dataset retrieval and exploratory data visualisations to custom CNN modeling, training, and model evaluation.

### Key Features
* **Automated Data Retrieval:** Integrated with `kagglehub` for seamless dataset downloading.
* **Exploratory Data Analysis (EDA):** Folder structure inspection, class balance checks, and sample image visualisations.
* **Data Augmentation:** Techniques applied to prevent overfitting and improve model generalization.
* **Deep Learning Framework:** Built using TensorFlow / Keras with convolutional architectures.
* **Evaluation Metrics:** Comprehensive reporting using accuracy/loss curves, confusion matrices, precision, recall, and F1-score.

---

## 📁 Dataset Details

* **Dataset Name:** [Dog and Cat Classification Dataset](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset)
* **Kaggle Handle:** `bhavikjikadara/dog-and-cat-classification-dataset`
* **Total Images:** 24,998 images
* **Classes:** 2 (`Dog`, `Cat`) — 12,499 images each

### Data Split
| Split | Percentage | Number of Images | Purpose |
| :--- | :--- | :--- | :--- |
| **Training Set** | 80% | ~20,000 | Used to train the model weights. |
| **Validation Set** | 20% | ~4,998 | Used to tune hyperparameters and monitor overfitting. |

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python 3.x
* **Deep Learning:** TensorFlow, Keras
* **Data Retrieval:** Kagglehub
* **Data Processing & Analytics:** NumPy, Pandas, Scikit-learn
* **Visualization:** Matplotlib, Seaborn

---

## 🚀 Getting Started

### 1. Prerequisites & Installation

Ensure you have Python installed, then install the required dependencies:

```bash
pip install tensorflow kagglehub numpy pandas matplotlib seaborn scikit-learn
