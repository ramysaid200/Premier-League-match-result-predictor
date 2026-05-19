# ⚽ Premier League Match Result Predictor

A machine learning project that predicts **Premier League home wins** using a Support Vector Machine (SVM) classifier trained on historical match data.

---

## 📌 Overview

This project applies supervised machine learning to predict whether the **home team will win** an English Premier League match. It uses in-game statistics such as shots on target, red cards, and half-time scores as predictive features.

---

## 🗂️ Project Structure

```
Premier-League-match-result-predictor/
│
├── untitled0.py                              # Main ML pipeline script
├── epl_final.csv                             # EPL historical match dataset
├── Comprehensive Machine Learning Model Report.pdf   # Full project report
├── Comprehensive Machine Learning Model Report.docx  # Full project report (editable)
├── Tech design.pptx                          # Technical design presentation
└── README.md                                 # Project documentation
```

---

## 🧠 Machine Learning Pipeline

The model follows a structured 13-step pipeline:

| Step | Description |
|------|-------------|
| 1 | **Data Collection** — Load EPL match dataset from CSV |
| 2 | **Data Cleaning** — Fill missing values with median, remove duplicates, clip outliers |
| 3 | **Feature Engineering** — Create differential features (shots, on-target, red cards, half-time goals) |
| 4 | **Target Variable** — Binary label: `1` = Home Win, `0` = Not Home Win |
| 5 | **Feature Selection** — Select 4 key differential features |
| 6 | **Feature Scaling** — StandardScaler normalization |
| 7 | **Train/Test Split** — 80% train / 20% test (random_state=42) |
| 8 | **Model Training** — SVM with RBF kernel and balanced class weights |
| 9 | **Prediction** — Predict outcomes on test set |
| 10 | **Confusion Matrix** — TP, TN, FP, FN breakdown |
| 11 | **Metrics** — Accuracy and Precision computed manually |
| 12 | **Classification Report** — Full precision/recall/F1 table |
| 13 | **Example Prediction** — Predict a custom match scenario |

---

## 🔢 Features Used

| Feature | Description |
|---------|-------------|
| `OnTargetDiff` | Home shots on target − Away shots on target |
| `ShotDiff` | Home total shots − Away total shots |
| `RedCardDiff` | Home red cards − Away red cards |
| `HalfTimeGoalsDiff` | Home HT goals − Away HT goals |

---

## 🤖 Model

- **Algorithm**: Support Vector Machine (SVM)
- **Kernel**: Radial Basis Function (RBF)
- **Class Weight**: Balanced (handles class imbalance)
- **Library**: scikit-learn

---

## 📊 Evaluation

The model is evaluated using:
- **Confusion Matrix** (TP, TN, FP, FN)
- **Accuracy** — `(TP + TN) / Total`
- **Precision** — `TP / (TP + FP)`
- **Full Classification Report** — Per-class precision, recall, and F1-score

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas scikit-learn
```

### Run the Model

```bash
python untitled0.py
```

### Example Output

```
Confusion Matrix with Labels:
True Negative (TN): ...
False Positive (FP): ...
False Negative (FN): ...
True Positive (TP): ...

Calculated Accuracy: XX.XX%
Calculated Precision: XX.XX%

Classification Report:
              precision    recall  f1-score   support
Not Home Win       ...
    Home Win       ...

Predicted Result: Home Win ✅  (or Not Home Win ❌)
```

---

## 📁 Dataset

The dataset `epl_final.csv` contains historical English Premier League match statistics including:
- Full-time and half-time scores
- Shots (total and on target)
- Red and yellow cards
- Match result labels (`H` = Home Win, `D` = Draw, `A` = Away Win)

---

## 📄 Documentation

- 📘 **Full Report**: `Comprehensive Machine Learning Model Report.pdf` — covers methodology, results, and analysis
- 📊 **Presentation**: `Tech design.pptx` — technical design slides

---

## 👤 Author

**Ramy Said**  
[GitHub Profile](https://github.com/ramysaid200)

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
