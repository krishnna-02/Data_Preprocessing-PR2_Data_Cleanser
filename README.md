<div align="center">

# 🩺 Data Cleanser

### Turning messy patient health records into ML-ready data

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Imputation-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

**500 patients · 9 columns · 0 missing values after cleaning**

</div>

---

## 🎯 Objective
Health records often have gaps and extreme values. This project treats both and compares the data before and after.

## 🔄 Workflow

```mermaid
flowchart LR
    A[🗂️ Raw Data] --> B[🧩 Imputation] --> C[📉 Outlier Treatment] --> D[✨ Clean Data]
```

## 📊 Dataset
Columns: `patient_id`, `age`, `gender`, `region`, `bmi`, `blood_pressure`, `cholesterol`, `glucose`, `disease_risk`

| Column | Missing |
|---|---|
| cholesterol | 10% |
| bmi | 8% |
| glucose | 7% |
| age | 6% |
| region | 5% |
| gender | 4% |

## 🧩 Part A: Missing Values

| Method | Used for |
|---|---|
| Median | BMI (initial fill) |
| Most frequent | Gender, Region |
| Missing Indicator + Random Sample | Age, Cholesterol, Glucose (comparison) |
| KNN (k = 5) | Numeric columns (comparison) |
| **MICE** ✅ | Numeric columns (final) |

MICE estimates each missing value from the other numeric columns, and it kept the mean close to the original.

## 📉 Part B: Outliers

| Method | Result |
|---|---|
| Z-score (\|z\| > 3) | 500 → 454 rows |
| IQR (1.5 × IQR) | Detects and removes unusual values |
| Percentile (1% – 99%) | Caps values, 500 rows kept |
| **Winsorization (IQR limits)** ✅ | Caps values, 500 rows kept |

## ✨ Before vs After Winsorization

| Feature | Max before | Max after | Std before | Std after |
|---|---|---|---|---|
| BMI | 61.0 | 33.7 | 5.27 | 3.78 |
| Blood Pressure | 247.5 | 148.55 | 21.68 | 12.51 |
| Cholesterol | 499.9 | 265.48 | 42.63 | 29.53 |
| Glucose | 388.7 | 134.25 | 40.94 | 14.64 |

## 🖼️ Screenshots

### Outliers: Before vs After
![Outlier Boxplot](screenshots/outlier_boxplot.png)

### Missing Value Summary
![Missing Values](screenshots/missing_values.png)

### Z-Score Result
![Z-Score](screenshots/zscore.png)

### Final Dataset Check
![Final Check](screenshots/final_check.png)

## 📝 Key Takeaways
- **Imputation:** MICE was chosen for the final data because it uses relationships between columns.
- **Outliers:** Winsorization kept all 500 patients, while Z-score removal lost 46.
- **Usability:** The final data has no missing values, no duplicate rows and a much smaller spread.
- **Caution:** Very high health readings can be real medical cases, so capping should be reviewed before clinical use.

## 📁 Project Structure

```
├── PR2_Data_Cleanser.ipynb
├── patient_health_records.csv
└── README.md
```

## 🚀 How to Run
1. Install: `pip install pandas numpy matplotlib scikit-learn notebook`
2. Keep the CSV in the same folder as the notebook.
3. Open `PR2_Data_Cleanser.ipynb` and run all cells.

## 🎥 Project Explanation
[Watch the video](PASTE_VIDEO_LINK_HERE)

---
<div align="center">

**Made by Krishna** · ⭐ Star this repo if you found it useful

</div>
