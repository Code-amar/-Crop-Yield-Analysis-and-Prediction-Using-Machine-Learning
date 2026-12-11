# 🌾 Crop Yield Analysis and Prediction Using Machine Learning

## 📌 Project Overview

Crop yield prediction plays an important role in agricultural planning, resource optimization, and sustainable farming. Crop productivity is influenced by several factors, including crop type, rainfall, temperature, soil characteristics, nutrient availability, and farm management practices.

This project uses Exploratory Data Analysis (EDA), statistical analysis, K-Means clustering, Principal Component Analysis (PCA), and machine learning regression to explore crop yield patterns and predict yield in tons per hectare.

The project also identifies relationships between agricultural factors and crop yield and translates the findings into actionable insights.

> **Dataset note:** The dataset used in this project is realistically simulated. The findings demonstrate analytical methods and patterns in the supplied dataset; they should not be treated as validated agricultural recommendations for real farms.

---

## 🎯 Project Objectives

- Understand the dataset through Exploratory Data Analysis.
- Identify patterns and relationships between agricultural factors and crop yield.
- Perform data cleaning and preprocessing.
- Apply feature encoding and scaling.
- Use K-Means clustering to identify groups of similar crop-growing conditions.
- Apply PCA to visualize cluster patterns.
- Conduct statistical hypothesis testing.
- Build a machine learning regression model to predict crop yield.
- Evaluate model performance using R², RMSE, and MAE.
- Identify important predictors and derive actionable insights.

---

## 📂 Dataset Description

The dataset contains **2,000 observations and 14 columns**, including 13 predictor variables and one target variable.

| Feature | Description |
|---|---|
| Crop_Type | Type of crop grown |
| Region | Geographical region |
| Soil_Type | Soil category |
| Rainfall_mm | Annual rainfall in millimeters |
| Temperature_C | Average temperature |
| Humidity_percent | Relative humidity |
| pH_Level | Soil pH level |
| Nitrogen_kg_per_hectare | Nitrogen content |
| Phosphorus_kg_per_hectare | Phosphorus content |
| Potassium_kg_per_hectare | Potassium content |
| Irrigation_Days | Number of irrigation days |
| Fertilizer_Used | Fertilizer usage indicator |
| Pesticide_Used | Pesticide usage indicator |
| Yield_tons_per_hectare | Crop yield (target variable) |

**Target variable:** `Yield_tons_per_hectare`

---

## 🛠️ Tools and Technologies

- **Python** – Data analysis and machine learning
- **Pandas** – Data manipulation
- **NumPy** – Numerical computations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Preprocessing, clustering, PCA, and regression
- **SciPy** – Statistical hypothesis testing
- **Jupyter Notebook** – Analysis and model development
- **Microsoft Word** – Project documentation
- **Microsoft PowerPoint** – EDA and statistical analysis presentation
- **GitHub** – Project version control and portfolio hosting

---

## 🔍 Project Workflow

### 1. Data Understanding and Exploratory Data Analysis

- Inspected dataset dimensions, data types, and feature distributions.
- Examined categorical variables and unique crop, region, and soil categories.
- Analyzed the target variable distribution.
- Compared crop-wise and soil-wise yield patterns.
- Explored rainfall and irrigation relationships with crop yield.

### 2. Data Cleaning and Preprocessing

- Checked missing values and duplicate records.
- Validated numerical values against documented ranges.
- Prepared categorical and numerical features for analysis.
- Separated predictor variables and the target variable.

**Data quality observations:**
- Missing values: 0
- Duplicate rows: 0
- No out-of-range numerical values were detected against the documented ranges.

### 3. Feature Engineering and Scaling

- Applied One-Hot Encoding to nominal categorical variables for clustering and regression.
- Applied StandardScaler to continuous numerical features used in clustering.
- Kept binary management indicators as binary variables.
- Prepared separate preprocessing pipelines for the relevant analytical tasks.

### 4. K-Means Clustering

Applied K-Means clustering to identify groups of similar crop-growing conditions.

- Evaluated candidate cluster counts from K = 2 to K = 10.
- Used the silhouette score to compare cluster separation.
- Selected K = 2 based on the highest silhouette score among the tested values.

**Best silhouette score:** 0.0703

The low silhouette score indicates weak overall cluster separation. Therefore, the clusters are interpreted as exploratory profiles rather than clearly distinct natural groups.

### 5. Principal Component Analysis (PCA)

Applied PCA to reduce the dimensionality of the clustering feature space and visualize cluster patterns.

- PC1 explained approximately 10.17% of variance.
- PC2 explained approximately 9.98% of variance.
- Combined explained variance: approximately 20.15%.

The two-dimensional projection provides a simplified view of the data, but it does not capture most of the total variation.

---

## 📊 Statistical Analysis and Hypothesis Testing

Statistical tests were conducted to examine whether crop yield distributions differ across categories and whether continuous agricultural variables are associated with yield.

### Hypothesis 1: Does crop yield differ across crop types?

- **H₀:** Crop yield distributions are the same across crop types.
- **H₁:** At least one crop type has a different yield distribution.
- **Test:** Kruskal–Wallis H-test.
- **Result:** H = 623.69, p = 1.16 × 10⁻¹³³.

**Conclusion:** Reject H₀. The data provides strong evidence of differences in yield distributions across crop types.

### Hypothesis 2: Does crop yield differ across soil types?

- **H₀:** Crop yield distributions are the same across soil types.
- **H₁:** At least one soil type has a different yield distribution.
- **Test:** Kruskal–Wallis H-test.
- **Result:** H = 55.70, p = 4.86 × 10⁻¹².

**Conclusion:** Reject H₀. Yield distributions differ across soil categories.

### Hypothesis 3: Is irrigation associated with crop yield?

- **H₀:** There is no monotonic association between irrigation days and crop yield (ρ = 0).
- **H₁:** A monotonic association exists (ρ ≠ 0).
- **Test:** Spearman rank correlation.
- **Result:** ρ = 0.527, p = 1.96 × 10⁻¹⁴³.

**Conclusion:** The data indicates a moderate positive monotonic association between irrigation days and yield.

### Hypothesis 4: Is rainfall associated with crop yield?

- **H₀:** There is no monotonic association between rainfall and crop yield (ρ = 0).
- **H₁:** A monotonic association exists (ρ ≠ 0).
- **Test:** Spearman rank correlation.
- **Result:** ρ = 0.353, p = 1.05 × 10⁻⁵⁹.

**Conclusion:** The data indicates a positive monotonic association between rainfall and yield.

*Statistical interpretation:* Small p-values provide evidence against the null hypotheses. They do not establish causation or measure practical importance. Pairwise post-hoc tests would be required to identify which specific crop or soil groups differ.

---

## 🌱 Key EDA Observations and Actionable Insights

### Crop-wise Yield

| Crop | Average Yield (tons/hectare) |
|---|---:|
| Corn | 3.54 |
| Rice | 2.16 |
| Wheat | 1.74 |
| Barley | 1.69 |
| Soybean | 1.38 |

**Observation:** Corn recorded the highest average yield, while soybean recorded the lowest.

**Actionable insight:** Crop selection should consider local climate, soil conditions, and resource availability rather than relying only on overall average yield.

### Rainfall and Irrigation

- Higher rainfall bands showed higher average yields.
- Higher irrigation-day bands also showed higher average yields.
- Irrigation had a stronger observed Spearman association with yield than rainfall.

**Actionable insight:** Irrigation planning and rainfall monitoring deserve further investigation. Water use should be optimized rather than simply maximized.

### Soil-wise Yield

Loamy soil recorded the highest observed average yield among the four soil categories.

**Actionable insight:** Soil testing and crop-specific nutrient management can help guide further field-level investigation.

### Clustering Insights

| Cluster | Observations | Average Yield |
|---|---:|---:|
| Cluster 0 | 982 | 1.55 |
| Cluster 1 | 1,018 | 2.60 |

Cluster 1 showed a higher average yield than Cluster 0.

**Actionable insight:** These groups can be used as exploratory profiles for comparing agricultural conditions, but their weak silhouette separation means they should not be treated as sharply distinct farm categories.

---

## 🤖 Machine Learning Model

A Gradient Boosting Regressor was developed to predict crop yield.

### Model Development

- Train-test split: 80:20
- Random state: 42
- Categorical preprocessing: One-Hot Encoding
- Target transformation: Natural logarithm
- Model: GradientBoostingRegressor
- Cross-validation: 5-fold K-Fold

### Model Hyperparameters

| Parameter | Value |
|---|---:|
| n_estimators | 400 |
| learning_rate | 0.05 |
| max_depth | 3 |
| subsample | 0.8 |
| min_samples_leaf | 10 |
| random_state | 42 |

### Model Performance

| Metric | Training Set | Testing Set |
|---|---:|---:|
| R² Score | 0.9760 | 0.9288 |
| RMSE | 0.1857 | 0.3636 |
| MAE | 0.1261 | 0.2432 |

**Test R² Score: 92.88%**

The model explains approximately 92.88% of the variation in the test-set target values.

**Five-fold cross-validation:**
- Mean R²: 0.9355
- Standard deviation: approximately 0.0085

The cross-validation results indicate consistent predictive performance across the five validation folds.

*Note: R² is a regression evaluation metric, not classification accuracy.*

---

## 📌 Feature Importance Analysis

A separate Random Forest model was used for feature-importance analysis.

The leading features identified through permutation importance were:

1. Crop_Type
2. Irrigation_Days
3. Rainfall_mm
4. Nitrogen_kg_per_hectare
5. Potassium_kg_per_hectare

These features were among the most influential predictors in the fitted Random Forest model.

Feature importance indicates predictive contribution within the model; it does not establish a causal relationship with crop yield.

---

## 💡 Final Recommendations

Based on the EDA, statistical analysis, clustering, and predictive modeling:

1. Use crop-specific yield patterns to support agricultural planning.
2. Investigate irrigation requirements using local water availability and crop conditions.
3. Incorporate soil testing into nutrient-management decisions.
4. Evaluate fertilizer and pesticide outcomes using adjusted or controlled comparisons.
5. Use machine learning predictions as decision-support estimates, not guaranteed yield outcomes.
6. Validate the model with real-world agricultural data before practical deployment.

---

## 📁 Suggested Repository Structure

```text
Crop-Yield-Analysis-and-Prediction/
│
├── data/
│   └── Crop_Data.csv
│
├── notebooks/
│   └── Crop_Yield_Analysis_Final_Revised.ipynb
│
├── reports/
│   └── Crop_Yield_Analysis_Project_Report.docx
│
├── presentation/
│   └── Crop_Yield_EDA_Statistical_Analysis_Presentation.pptx
│
├── README.md
│
└── requirements.txt
```

*Adjust the filenames and folders to match the files you actually upload.*

---

## ⚙️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Crop-Yield-Analysis-and-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Crop-Yield-Analysis-and-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open the crop-yield analysis notebook and execute the cells sequentially.

---

## 📦 Requirements

The project uses the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
jupyter
```

---

## ⚠️ Limitations

- The dataset is realistically simulated and may not represent actual agricultural conditions.
- Clustering separation is weak, as indicated by the silhouette score.
- Statistical associations do not prove causality.
- The first two PCA components explain only about 20.15% of total variance.
- Model performance should be validated on independent real-world datasets before deployment.
- Further analysis, including post-hoc statistical testing and external validation, can improve the reliability of the findings.

---

## 👨‍💻 Author

**[Your Name]**

Data Analytics | Machine Learning | Python | SQL | Power BI

---

## ⭐ Project Summary

This project demonstrates an end-to-end analytical workflow combining:

- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Statistical Hypothesis Testing
- K-Means Clustering
- Principal Component Analysis
- Gradient Boosting Regression
- Model Evaluation
- Feature Importance Analysis
- Evidence-Based Insights and Recommendations

The objective is to demonstrate how data analysis and machine learning can be combined to explore agricultural yield patterns and support data-driven decision-making.

**If you find this project useful, feel free to explore the repository and share your feedback!**
