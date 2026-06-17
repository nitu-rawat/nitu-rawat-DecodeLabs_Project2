# 🌸 Project 2: Supervised Data Classification using AI
Active learning project under the **DecodeLabs AI Internship 2026**. This project focuses on implementing a complete machine learning classification pipeline.

---

## 📄 Project Description
This repository contains a production-ready **Data Classification System** that utilizes the **K-Nearest Neighbors (KNN)** algorithm to recognize patterns and categorize multi-dimensional data. Built using the benchmark **Iris Dataset**, the model is trained to process structural botanical dimensions and predict the exact plant species (Setosa, Versicolor, or Virginica) with high accuracy.

---

## 🛠️ Key Architectural Features
* **Automated Data Pipeline:** Loads and parses the structural benchmark dataset into independent features ($X$) and target labels ($y$).
* **The Gatekeeper Rule (Feature Scaling):** Implements `StandardScaler` to transform raw inputs into standardized dimensions (Mean = 0, Variance = 1), removing order bias.
* **Structural Integrity Split:** Shuffles and segments data into **80% Training Set** (for pattern recognition) and **20% Test Set** (for validation) to guarantee model generalization.
* **Hyperparameter Optimization:** Utilizes a tuned KNN Classifier ($K=5$) to analyze spatial neighborhood clusters for classification decisions.
* **Comprehensive Evaluation Panel:** Generates instant confusion matrices alongside classification metrics (Precision, Recall, and F1-Score).

---

## 📁 Project Structure
The repository organization is configured as follows:
```text
DecodeLabs_Project2/
├── DecodeLabs_Project2.ipynb   # Main Google Colab Notebook with pipeline execution blocks
└── README.md                    # Technical documentation and evaluation guidelines
