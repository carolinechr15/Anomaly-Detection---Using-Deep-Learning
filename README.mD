# 🧠 Fetal Health Anomaly Detection using Deep Learning

## 📋 Overview
This project focuses on developing a **Deep Learning model** to detect anomalies in **fetal health data**.  
As a Data Scientist, your goal is to build a model that can identify abnormal fetal conditions based on physiological signal measurements collected during pregnancy monitoring.

By applying anomaly detection techniques, this project aims to support **early diagnosis and intervention**, improving maternal and fetal healthcare outcomes.

---

## 🧾 Dataset Description
The dataset used in this project is `fetal_data.csv`, which contains **cardiotocogram (CTG)** features representing fetal heart rate patterns and uterine contractions.  
These parameters are crucial for evaluating the condition of the fetus and detecting potential risks.

### 📄 Key Features
| Feature | Description |
|----------|-------------|
| `baseline value` | Average fetal heart rate (FHR) baseline |
| `accelerations` | Number of accelerations per second |
| `fetal_movement` | Number of fetal movements per second |
| `uterine_contractions` | Number of uterine contractions per second |
| `light_decelerations` | Number of light decelerations per second |
| `severe_decelerations` | Number of severe decelerations per second |
| `prolongued_decelerations` | Number of prolonged decelerations per second |
| `abnormal_short_term_variability` | % of time with abnormal short-term variability |
| `mean_value_of_short_term_variability` | Average of short-term variability |
| ... | (and other physiological indicators) |
| `fetal_health` | Target variable (1 = Normal, 2 = Suspect, 3 = Pathological) |

This dataset allows us to train models capable of detecting anomalies and classifying fetal health conditions based on signal data.

---

## 🎯 Project Goals
The primary goals of this project are:
1. To analyze fetal cardiotocogram data and understand key patterns related to fetal health.  
2. To build a **Deep Learning-based anomaly detection model** capable of identifying abnormal fetal conditions.  
3. To evaluate model performance using appropriate classification metrics.  

---

## ⚙️ Methodology

### 🔹 1. Data Preprocessing
- Load and inspect dataset (`fetal_data.csv`).  
- Handle missing values and data inconsistencies.  
- Normalize all features for stable neural network training.  
- Split the dataset into **training and testing sets**.

### 🔹 2. Model Development
A **Deep Learning classifier** is developed using **Artificial Neural Networks (ANN)**.  
The model learns complex feature interactions and distinguishes between normal and abnormal fetal patterns.

**Architecture Overview:**
- Input Layer: Receives all normalized features.  
- Hidden Layers: Several Dense layers with ReLU activation and Dropout for regularization.  
- Output Layer: Softmax activation for multi-class classification (Normal, Suspect, Pathological).  
- Loss Function: Categorical Crossentropy  
- Optimizer: Adam  
- Metrics: Accuracy, Precision, Recall, F1-score  

### 🔹 3. Model Training & Evaluation
- Model is trained on the training set with early stopping to avoid overfitting.  
- Evaluation performed on test data using:
  - Confusion Matrix  
  - Accuracy  
  - Precision, Recall, and F1-score  
  - Classification Report  

---

## 📊 Results & Analysis
After training the model (`Quiz_DL_Anomaly_Detection_No_9_Caroline.ipynb`):
- The ANN model successfully classifies fetal health conditions based on input signals.  
- Results show high accuracy in distinguishing **normal** and **pathological** cases.  
- Visualization of loss and accuracy curves demonstrates good model convergence.  

This model provides a valuable foundation for **automated fetal health monitoring systems**.

---

## ✅ Conclusion
- The **Deep Learning model** effectively detects anomalies in fetal cardiotocogram data.  
- The model supports **early identification of abnormal fetal conditions**, which is crucial for healthcare decision-making.  
- This approach demonstrates how data-driven systems can contribute to **preventive medicine** and **maternal-fetal care optimization**.

