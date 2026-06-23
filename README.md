# Decodes-Lab-Week-2-Project
Python-based Exploratory Data Analysis (EDA) on the Titanic dataset. Calculates descriptive statistics, identifies trends, and visualizes outliers using Pandas, Seaborn, and Matplotlib.


# Exploratory Data Analysis (EDA) - Titanic Dataset

This project focuses on performing comprehensive Exploratory Data Analysis (EDA) to uncover insights, calculate descriptive statistics, detect outliers, and visualize underlying trends within the Titanic dataset.

## 🎯 Project Objectives
* **Descriptive Statistics:** Compute core statistical metrics including counts, means, and medians across features.
* **Outlier Detection:** Mathematically isolate anomalies using the Interquartile Range (IQR) method and visually identify extreme values using box plots.
* **Trend & Data Distribution Analysis:** Map passenger distributions (e.g., age curves) and extract behavioral/survival trends relative to demographics and passenger classes.
* **Key Insights:** Document core takeaways regarding missing data structures, class disparities, and demographic trends.

## 🧰 Tech Stack
* **Environment:** Google Colab / Jupyter Notebook
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## 📊 Key Findings
* **Survival Disparities:** A distinct upward trend in survival rates was observed among female passengers and individuals traveling in First Class.
* **Extreme Outliers:** Ticket pricing (`fare`) exhibited massive right-skewed outliers, pointing to an elite group of passengers paying significantly higher rates than the baseline median.
* **Data Integrity:** Identified significant missing values within the `age` column, flagging the need for specific data imputation techniques during preprocessing.

## 🚀 How to Run
1. Open Google Colab.
2. Clone this repository or upload the `.ipynb` notebook file.
3. Execute the code cells sequentially to view statistics and generated plots.
