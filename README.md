## 📂 Dataset

This project uses the [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) dataset provided by the Canadian Institute for Cybersecurity.

Due to its size and licensing, the dataset is **not included** in this repository.

### 🛠️ Setup Instructions

1. **Download the CICIDS2017 dataset** from the official [website](https://www.unb.ca/cic/datasets/ids-2017.html).
2. Place the CSV files inside the following folder:

```
/data/raw/
├── Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
├── Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv
├── …
```

- **Size:** ~3M+ rows, 80+ features
- **Classes:** 15 attack/benign labels (e.g., DoS Hulk, Heartbleed, PortScan, etc.)
- **Challenge:** Extremely imbalanced, with some attacks having <10 instances
# 🛡️ AI-Enhanced Cybersecurity Threat Detection

Detecting and explaining rare and complex cyberattacks using Random Forest, SHAP, and Transformers on the CICIDS2017 dataset.

---

## 📌 Table of Contents
- Overview
- Project Motivation
- Dataset
- Pipeline Summary
- Modeling Approaches
- Model Performance
- SHAP Explainability
- Transformer on Tabular Data
- Evaluation Metrics
- Project Structure
- Usage Instructions
- Results Snapshot
- Conclusion
- Future Roadmap
- Credits

---

## 🧠 Overview

This project builds a powerful multi-stage machine learning pipeline for network intrusion detection using the CICIDS2017 dataset. It focuses on identifying both common and ultra-rare cyberattacks, combining:
- Robust classic models like Random Forest
- Advanced explainability via SHAP
- A Transformer-based deep learning model for tabular data

---

## 🎯 Project Motivation

Traditional cybersecurity systems often fail to:
- Detect zero-day or ultra-rare attacks
- Provide explanations behind classifications
- Scale to modern, complex network traffic

This project addresses these gaps by:
- Using SHAP to rank top features globally and per class
- Building a custom Transformer to learn relationships between features
- Comparing various models to identify optimal trade-offs in interpretability vs. accuracy

---

## 📂 Dataset

- **Source:** CICIDS2017
- **Size:** ~3M+ rows, 80+ features
- **Classes:** 15 attack/benign labels (e.g., DoS Hulk, Heartbleed, PortScan, etc.)
- **Challenge:** Extremely imbalanced, with some attacks having <10 instances

---

## ⚙️ Pipeline Summary

```mermaid
graph LR
A[Raw CICIDS2017 CSVs] --> B[Data Cleaning & Merging]
B --> C[Preprocessing & Scaling]
C --> D[Feature Selection via SHAP + RF]
D --> E1[Random Forest - Full / Reduced / Top30]
D --> E2[SHAP Visualizations & Explanations]
D --> E3[Transformer - Tabular DL Model]
```

---

## 🧪 Modeling Approaches

### 1. Random Forest (Full, Reduced, Top30)
- Trained on:
  - Full feature set
  - Reduced features (manual + domain knowledge)
  - SHAP-selected Top 30 features
- Used class weighting for imbalance handling

### 2. SHAP Explainability
- Used TreeExplainer for the trained Random Forest
- Visualized global and per-class feature importance
- Justified Top 30 feature subset for downstream models

### 3. Transformer on Tabular Data
- Custom Transformer block with Multi-head Attention
- Applied to reshaped (n_samples, 30, 1) inputs
- Trained with early stopping, dropout, and Adam optimizer
- Enabled model to learn inter-feature interactions across time-like axis

---

## 🚀 Model Performance

![Model Performance](output/model_performance.png)

| Model | Accuracy | Macro F1 Score | Avg Precision | Avg Recall | Train Time |
|-------|----------|---------------|--------------|------------|------------|
| 🎯 Random Forest (Full Features) | 99.86% | 0.89 | 0.93 | 0.86 | 243 sec |
| 🖊️ Random Forest (Reduced Features) | 99.87% | 0.87 | 0.93 | 0.85 | 175 sec |
| ✅ Random Forest (Top 30 Features) | 99.86% | 0.86 | 0.93 | 0.83 | 256 sec |
| 🤖 Transformer (Tabular, Top 30 Features) | 95.0% | 0.39 | 0.46 | 0.37 | ~70 mins |

ℹ️ Metrics are computed on a test set of 565,576 samples with 15 attack classes  
💡 Transformer model was trained using a custom architecture for tabular inputs

---

## 🔍 Model Explainability with SHAP

Understanding why our model makes certain predictions is critical in cybersecurity. We used SHAP (SHapley Additive exPlanations) to quantify the contribution of each feature towards a model’s prediction. Below are the global and class-specific insights.

### 📊 Top 20 Features by Global SHAP Importance

This plot shows the most influential features across the entire dataset, regardless of class. Each bar represents the mean absolute SHAP value of a feature.

![Global SHAP Top 20](output/shap_top20_bar.png)

### 🐝 Beeswarm Plot for BENIGN Class (Class 0)

The beeswarm plot shows how each feature pushes the prediction for or against the BENIGN class. Each dot is a data sample; color represents feature value.

![Beeswarm BENIGN](output/shap_beeswarm_benign.png)

### 🧠 Class-wise Top 10 Important Features

We also analyzed which features are most important for each individual class. Below are examples for a few classes (all classes available in `/output/`):

![Class 0 Top 10](output/shap_class0_top10.png)
![Class 1 Top 10](output/shap_class1_top10.png)
<!-- Add more as needed -->

- 📁 All SHAP plots for each class are stored in `/output/`
- 📄 Global summary CSV: `output/shap_global_importance.csv`

### ⚡ Why SHAP?

- **Model transparency:** Understand decisions in critical applications like intrusion detection.
- **Trust:** Know what features are driving false positives or missed attacks.
- **Feature engineering:** Identify irrelevant/noisy features or opportunities for interaction terms.

---

## 📈 Evaluation Metrics

- Classification Report (Precision, Recall, F1)
- Confusion Matrix
- Stratified Train/Test split (80/20)
- Special attention to ultra-rare attacks like Heartbleed, Infiltration

---

## 📁 Project Structure

```
cyber-threat-detection/
├── data/
│   ├── combined_df.csv
│   ├── top30_features.json
│   ├── X_sample.csv, y_sample.csv
│   ├── X_test_tf.npy, y_test.npy
├── models/
│   ├── rf_full_model.joblib
│   ├── transformer_model.keras
│   ├── transformer_model.h5
│   ├── scaler_top30.pkl
├── notebooks/
│   ├── 01_random_forest.ipynb
│   ├── 02_shap_analysis.ipynb
│   ├── 03_transformer_training.ipynb
│   ├── 04_evaluation.ipynb
├── analysis/
│   ├── shap_summary_plots/
│   ├── confusion_matrices/
├── output/
│   ├── shap_top20_bar.png
│   ├── shap_beeswarm_benign.png
│   ├── shap_class0_top10.png
│   ├── shap_class1_top10.png
│   ├── shap_global_importance.csv
│   ├── model_performance.png
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Usage Instructions

```bash
# Clone repo
git clone https://github.com/anuj-sule/cyber-threat-detection
cd cyber-threat-detection

# Setup environment
pip install -r requirements.txt

# Run notebooks
Open notebooks/01_random_forest.ipynb and proceed sequentially
```

---

## 📊 Results Snapshot

- ✅ Random Forest (Top30): Accuracy ~99.86%, Macro F1 ~0.86
- ✅ Transformer Model: Accuracy ~95.0%, Performs well on majority classes; lower recall on rare classes
- ⚠️ Transformer to be improved via sequence modeling or anomaly detection for rare classes

---

## 🏁 Conclusion

Even with just 30 features selected using SHAP and Random Forest, our model maintained exceptional accuracy. The transformer model, though initially underperforming due to class imbalance and non-sequential nature of data, lays the foundation for future sequence-based anomaly detection enhancements.

**Key Insight:**
- The transformer model was unable to perform well on ultra-rare attacks due to the tabular, non-sequential nature of the data and class imbalance. Random Forest proved to be the best model for this scenario, especially for rare and complex attack detection.

---

## 📈 Future Roadmap

- 🔁 Anomaly Detection via Autoencoders or Isolation Forest
- ⏳ Time-series Modeling to capture sequential patterns in traffic
- 🧩 Fine-tune Transformer for rare class recall
- 🌐 Deployment via FastAPI + Streamlit + Docker
- 📡 Integration with live network capture (PCAP streaming)

---

## 🙌 Credits

- CICIDS2017 Dataset - UNB
- SHAP
- TensorFlow, Scikit-learn, Pandas, NumPy

---

## 🔒 Disclaimer

This project is for educational and research purposes only. It is not production-ready for real-time cybersecurity systems.
