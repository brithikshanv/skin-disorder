# PRCP-1027: Skin Disorder Prediction

Multi-class classification of erythemato-squamous diseases using clinical and histopathological features.

---

## Problem Statement

Erythemato-squamous diseases are difficult to diagnose because they share overlapping clinical and histopathological features. This project builds a machine learning pipeline to:

- **Task 1** — Complete exploratory data analysis report
- **Task 2** — Predictive model to classify 6 skin diseases
- **Task 3** — Clinical suggestions to assist doctors in early diagnosis

---

## Dataset

| Property | Detail |
|---|---|
| Source | UCI Dermatology Dataset |
| Samples | 366 patients |
| Features | 34 (33 input + 1 target) |
| Target Classes | 6 disease types |
| Domain | Healthcare |

**Disease Classes:**
1. Psoriasis
2. Seborrheic Dermatitis
3. Lichen Planus
4. Pityriasis Rosea
5. Chronic Dermatitis
6. Pityriasis Rubra Pilaris

**Download Dataset:**
```
https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1028-Skin-Disorder-Prediction-20220512T101734Z-001.zip
```

---

## Project Structure

```
PRCP-1027-Skin-Disorder/
│
├── PRCP_1027_Skin_Disorder.ipynb   # Main notebook (all tasks)
├── dermatology.csv                 # Dataset (place here after extracting ZIP)
├── requirements.txt                # Python dependencies
├── Visualization_Notes.md          # Notes on every plot
├── .gitignore
└── README.md
```

---

## Setup & Usage

**1. Clone the repo**
```bash
git clone https://github.com/your-username/PRCP-1027-Skin-Disorder.git
cd PRCP-1027-Skin-Disorder
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Download and place dataset**

Extract the ZIP from the link above and place `dermatology.csv` in the root folder.

**4. Run the notebook**
```bash
jupyter notebook PRCP_1027_Skin_Disorder.ipynb
```

---

## Models Trained

| Model | Expected Accuracy |
|---|---|
| Logistic Regression | ~85% |
| K-Nearest Neighbors | ~90% |
| Decision Tree | ~93% |
| Random Forest | ~97–99% |
| SVM | ~96% |
| Gradient Boosting | ~98–99% |

> **Recommended for Production:** Random Forest or Gradient Boosting

---

## Key Techniques Used

- Median imputation for missing `age` values
- Stratified train-test split (80/20)
- 5-fold cross validation
- SHAP for model explainability (force plot, summary plot, dependence plot)
- ROC & Precision-Recall curves for multi-class evaluation

---

## Requirements

See `requirements.txt` for full list. Core dependencies:

- `pandas`, `numpy`
- `scikit-learn`
- `matplotlib`, `seaborn`
- `shap`
- `jupyter`
