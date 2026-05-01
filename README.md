# 🐝 Pollinator Decline Analysis (UK)

## Project Overview
This project analyses environmental datasets from DEFRA (1976–2024) to investigate the decline of pollinating insects in the UK.

The goal is to identify trends in pollinator populations and understand the impact of environmental factors such as habitat connectivity and agricultural changes using data analysis and machine learning.

---

## Features
- Data cleaning and preprocessing using Python (Pandas, NumPy)  
- Exploratory Data Analysis (EDA) to identify trends in pollinator populations  
- Handling missing data using linear interpolation  
- Machine learning analysis using Linear Regression  
- Visualisations using Matplotlib and Seaborn  
- Identification of key environmental drivers affecting biodiversity  

---

## Tools & Technologies
- Programming: Python (Pandas, NumPy, Scikit-learn)  
- Data Visualisation: Matplotlib, Seaborn  
- Data Processing: Excel (openpyxl)  
- Environment: Jupyter Notebook, VS Code  

---

## Data
- Source: DEFRA environmental datasets (1976–2024)  
- Raw datasets are not included due to size constraints  
- Processed datasets are generated through the pipeline scripts

---

## 📊 Data Preparation
The notebook `notebooks/pollinator_analysis.ipynb` demonstrates exploratory analysis and visualisation.

Raw Excel datasets are not included due to size limitations.  

---

## 📊 Data Pipeline
- 01_data_preprocessing.ipynb → Data cleaning and preprocessing  
- 02_merge_data.ipynb → Data merging  
- 03_interpolation.ipynb → Handling missing values  
- 04_ai_model.ipynb → Model building and evaluation

## Results
- Model Accuracy (R²): 0.5146  
- Mean Absolute Error (MAE): 7.18  
- Key Insight: Habitat connectivity is the most significant factor influencing pollinator health, while agricultural land expansion alone does not significantly improve biodiversity.  

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `04_ai_model.ipynb` and run all cells.


## Notes

This project demonstrates an end-to-end data pipeline from preprocessing to machine learning analysis.  
Intermediate datasets are excluded to keep the repository clean and focused.  

This project follows a structured data pipeline approach, transforming raw ecological data into actionable insights.