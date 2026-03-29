Here’s a clean, professional **GitHub README** for your project 👇

---

# 🌍 USCS Soil Classification Using Machine Learning & Neural Networks

## 📌 Project Overview

This project focuses on classifying soil types using the **Unified Soil Classification System (USCS)** based on geotechnical engineering features. The goal is to predict soil categories from borehole and laboratory data using a combination of:

* Neural Networks
* Ensemble learning (Stacking, Random Forest, XGBoost, SVM)
* Traditional machine learning models

Despite experimenting with advanced ensemble techniques, the best achieved accuracy was around **~50%**, indicating the complexity and non-linearity of the dataset.

---

## 🧠 Problem Statement

Soil classification is a critical task in geotechnical engineering. Manual classification using USCS rules can be time-consuming and subjective.

This project aims to automate the classification process using machine learning to:

* Improve efficiency
* Reduce human error
* Explore the feasibility of ML in geotechnical classification

---

## 📊 Dataset Description

The dataset contains geotechnical soil properties such as:

* Borehole ID
* Depth (m)
* Moisture Content (%)
* Liquid Limit (LL)
* Plastic Limit (PL)
* Plasticity Index (PI)
* Grain size distribution
* Effective stress parameters
* Other derived geotechnical features

Target variable:

* Soil class (USCS categories such as CL, CH, SM, SC, etc.)

---

## ⚙️ Models Used

### 🔹 Machine Learning Models

* Random Forest Classifier
* Support Vector Machine (SVM)
* XGBoost Classifier
* Logistic Regression

### 🔹 Deep Learning Model

* Fully Connected Neural Network (PyTorch / TensorFlow)

### 🔹 Ensemble Methods

* Stacking Classifier
* Voting Classifier (soft/hard voting)
* Hybrid approach: Neural Network + XGBoost features

---

## 🧪 Evaluation Strategy

* Train/Test Split
* Stratified Cross Validation
* Accuracy Score as main metric
* Class distribution analysis

---

## 📈 Results

| Model                            | Accuracy |
| -------------------------------- | -------- |
| Logistic Regression              | ~35–40%  |
| Random Forest                    | ~40–45%  |
| SVM                              | ~40%     |
| XGBoost                          | ~45–48%  |
| Neural Network                   | ~45–50%  |
| Stacking (NN + XGBoost + others) | ~50%     |

> ⚠️ Even with ensemble learning, performance remained limited (~50%), suggesting:

* Possible feature limitations
* Class imbalance issues
* Complex nonlinear soil behavior
* Need for more domain-specific feature engineering

---

## 📉 Key Challenges

* Imbalanced soil class distribution
* Overlapping feature ranges between soil types
* Limited dataset size
* High noise in geotechnical measurements
* Feature correlation and redundancy

---

## 💡 Key Learnings

* Ensemble models improve stability but not always accuracy
* XGBoost performs best among classical ML models
* Neural networks require more data for significant improvement
* Feature engineering is more important than model complexity in geotechnical datasets

---

## 🚀 Future Improvements

* Improve feature engineering (soil mechanics-based transformations)
* Use SMOTE or advanced balancing techniques
* Collect larger and more diverse dataset
* Try transformer-based tabular models (e.g., TabNet)
* Hyperparameter optimization using Bayesian methods
* Incorporate spatial/geological context

---

## 🛠️ Tech Stack

* Python 🐍
* Scikit-learn
* PyTorch / TensorFlow
* XGBoost
* NumPy / Pandas
* Matplotlib / Seaborn

---

## 📌 Conclusion

This project demonstrates that while advanced machine learning models and ensemble methods can improve performance, **domain-specific data quality and feature engineering are critical in geotechnical classification problems**. The relatively low accuracy (~50%) highlights the complexity of USCS soil classification as a machine learning problem.

---

## 👨‍💻 Author

Dappa Precious
Machine Learning & Geotechnical Data Enthusiast

---


* Or add a **project architecture diagram**
* Or help you write a **research paper version of this** 📄
