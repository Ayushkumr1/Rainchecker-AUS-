<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1E40AF,100:60A5FA&height=170&section=header&text=Rainchecker%20AUS&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Australian%20Next-Day%20Rainfall%20Prediction%20with%20ML&descAlignY=62&descSize=16" width="100%" alt="Rainchecker AUS Banner" />

<a href="https://github.com/Ayushkumr1/Rainchecker-AUS-">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=60A5FA&center=true&vCenter=true&width=640&lines=85.55%25+Accuracy+with+XGBoost+Random+Forest;145,460+Daily+Weather+Records+%C2%B7+23+Features;Will+It+Rain+Tomorrow+Across+Australia%3F" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Best%20Accuracy-85.55%25-238636?style=flat-square" alt="85.55% Accuracy" />
  <img src="https://img.shields.io/badge/Rows-145,460-1D4ED8?style=flat-square" alt="145,460 Rows" />
  <img src="https://img.shields.io/badge/Library-XGBoost%20%2B%20sklearn-189AB4?style=flat-square" alt="XGBoost + sklearn" />
  <a href="https://ayushkumr1.github.io/Rainchecker-AUS-/"><img src="https://img.shields.io/badge/Live%20Interactive%20Demo-GitHub%20Pages-238636?style=flat-square&logo=githubpages&logoColor=white" alt="Live Interactive Demo" /></a>
</p>

</div>

---

## Overview

Machine learning forecasting project built on **10 years of daily Australian meteorological observations** (`weatherAUS.csv`) to answer a simple question: **Will it rain tomorrow?** (`RainTomorrow`: Yes/No).

---

## Model Benchmark Results

| Model | Accuracy | F1-Score | Precision | Recall |
| :--- | :---: | :---: | :---: | :---: |
| **XGBoost Random Forest** 🏆 | **`85.55%`** | **`59.24%`** | `72.31%` | **`50.18%`** |
| **XGBoost Decision Tree** | `85.42%` | `58.28%` | `72.69%` | `48.63%` |
| **Random Forest (`sklearn`)** | `84.99%` | `55.26%` | **`73.45%`** | `44.29%` |
| **Decision Tree (`sklearn`)** | `77.39%` | `47.80%` | `46.24%` | `49.47%` |

---

## Dataset & Preprocessing

- **Dataset:** `weatherAUS.csv` — **`145,460` records**, **`23` features** (`Location`, `MinTemp/MaxTemp`, `Rainfall`, `Humidity9am/3pm`, `WindGustDir/Speed`, `WindDir/Speed`, `Cloud9am/3pm`, `RainToday`)
- **Missing Values:** Mean imputation for numeric features · Mode imputation for categorical features
- **Feature Engineering:** Label encoding for categoricals · removed redundant date/duplicate temp & humidity fields
- **Cleaning:** Removed **`410` duplicate rows** and filtered statistical outliers using the **Z-score** method

### Key Findings
- **XGBoost models consistently outperformed** standard `sklearn` trees
- **Temperature and humidity** emerged as the strongest predictors
- Class imbalance toward `"No Rain"` makes **F1 and recall** essential alongside accuracy

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![missingno](https://img.shields.io/badge/missingno-475569?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Quick Start

```bash
git clone https://github.com/Ayushkumr1/Rainchecker-AUS-.git
cd Rainchecker-AUS-
pip install -r requirements.txt
jupyter notebook
```

Open `Rain Pred (RF,DT).ipynb` and run all cells to reproduce the benchmarks.

## Future Improvements

- Deep learning / tabular neural network experiments
- Feature selection & stacked ensemble methods
- Stratified cross-validation and real-time forecast API

Built by **[Ayush Kumar](https://github.com/Ayushkumr1)**.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:60A5FA,100:0D1117&height=100&section=footer" width="100%" alt="Footer Wave" />
