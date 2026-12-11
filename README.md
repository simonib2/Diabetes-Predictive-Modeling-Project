# Diabetes-Predictive-Modeling-Project
Simoni Behl, Shloka Reddy, Aryana Kianpour

## Dataset
**Source:** [Diabetes Health Indicators Dataset (Kaggle)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset/data)  
CDC's 2015 Behavioral Risk Factor Surveillance System (BRFSS) survey  
**File Name:** `diabetes_binary_5050split_health_indicators_BRFSS2015.csv`  
**Size:** 70,692 responses, 21 predictors, perfectly balanced (35,346 per class), no missing values. 
**Target:** Diabetes_binary (0 = no diabetes, 1 = prediabetes/diabetes).  
**Variable types:** most predictors are binary (e.g. HighBP, HighChol, Smoker). GenHlth, Age, Education and Income are ordinal. BMI, MentHlth and PhysHlth are numeric.  

## Repository Contents
### Documents
| File | Description |  
| :--- | :--- |
| `CMDA Project Milestone.pdf` | Milestone report (draft of the methodology and results sections). |
| `CMDA_Final_Project_Proposal.pdf` | Original project proposal. |
| `ChiSquareTest.pdf` | Chi-square test and Cramér's V work |
| `Diabetes Final Paper.pdf` | Written report: introduction, related literature, methodology, results, conclusion and future work. |
| `Diabetes Final Presentation.pdf` | Slides for the final presentation. |
### Notebooks
| File | Description |  
| :--- | :--- |
| `Diabetes_Nonlinear_classification.ipynb` | XGBoost model on the 2015 data (our final model). |
| `Diabetes_linear_classification.ipynb` | Linear SVC model on the 2015 data. |
| `Diabetes_linear_classification2023.ipynb` | Linear SVC model on the 2023 data. |
| `diabetes_analysis.ipynb` | Data exploration and visualizations (graphs, tables) |
| `models_2015_2023.ipynb` | Models trained and tested on the combined 2015 and 2023 data, using only the shared indicators. |
### Data
| File | Description |  
| :--- | :--- |
| `diabetes_binary_5050split_health_indicators_BRFSS2015.csv` | 2015 BRFSS data, balanced 50/50. Used for the main analysis and final models. |
| `diabetes_binary_5050split_health_indicators_BRFSS2023.csv` | 2023 BRFSS data, balanced 50/50. |
| `diabetes_2015_2023_shared_features.csv` | 2015 and 2023 rows combined, keeping only the indicators both years share. |

## Usage
1. Install requirements  
   `pip install pandas numpy matplotlib scipy scikit-learn xgboost jupyter`
2. Download dataset csv file in the same folder as notebook
3. Launch and run notebook from top to bottom

## Methods
### Statistical Analysis
- Chi-square tests of independence (scipy.stats.chi2_contingency) between diabetes status and each of the 18 categorical/ordinal variables, at a significance level of 0.05.
- Cramér's V for each variable to measure the strength of the association. This matters because with 70,692 rows, even tiny differences are statistically significant.
- BMI, MentHlth and PhysHlth were excluded because they are numeric.
### Classification Models
- **Split:** the first 25,000 respondents from each class were shuffled to form a 50,000-row training set. The remaining 20,692 respondents form the test set.
- **Linear SVC:** predictors scaled with StandardScaler, C = 0.1.
- **XGBoost:** unscaled predictors, n_estimators=400, learning_rate=0.2, max_depth=3.
- Changing C, the number of trees, tree depth and learning rate made almost no difference to accuracy.

## Results
| Measure | No Diabetes | Prediabetes/diabetes |
| :--- | :--- | :--- |
| High blood pressure	| 37.4%	| 75.3% |
| High cholesterol	| 38.1%	| 67.0% |
| Heart disease or heart attack	| 7.3%	| 22.3% |
| Difficulty walking	| 13.4%	| 37.1% |
| Median BMI	| 27	| 31 |
| BMI of 30 or higher	about | 30%	| 58.2% |

The share of respondents with prediabetes/diabetes rises steadily with age, from about 8% in the youngest group to over 60% by the late sixties. Worse general health and lower income also go with higher diabetes rates.

### Cramer's V
General health (about 0.42), high blood pressure (about 0.38), age (about 0.30) and high cholesterol (about 0.29) were the strongest. Having any health care coverage and being unable to see a doctor because of cost were statistically significant but had the weakest associations (below 0.05).

### Model Performance
| Metric	| Linear SVC	| XGBoost |
| :--- | :--- | :--- |
| Training accuracy	| 74.64%	| 76.35% |
| Test accuracy	| 75.17%	| 75.61% |
| F1 score (no diabetes)	| 74%	| 74% |
| F1 score (prediabetes/diabetes)	| 76%	| 77% |

XGBoost was slightly better, with a higher F1 score and more positive cases found, but also more false positives. We chose it as our final model because missing a diagnosis (a false negative) is worse than a false alarm.

## Limitations
- The data is self-reported survey data, so answers may be inaccurate.
- The results show associations, not causes.
- Some Linear SVC coefficients look counterintuitive (for example heavy alcohol use and income are negative). These likely reflect how the survey variables relate to each other and should not be read as real protective effects.
- The model is a class project and is not a medical diagnostic tool.

## Future Work
- Try other models (KNN, logistic regression, random forest) and report AUC.
- Analyze the numeric indicators (BMI, mental and physical health days) with methods suited to numeric data.
- Explore other indicators such as family history, diet quality or lab results.
  
## References
- Chang, V., Ganatra, M. A., Hall, K., Golightly, L., & Xu, Q. A. (2022). An assessment of machine learning models and algorithms for early prediction and diagnosis of diabetes using health indicators. Healthcare Analytics, 2, 100118. https://doi.org/10.1016/j.health.2022.100118
- Riveros Perez, E., & Avella-Molano, B. (2025). Learning from the machine: Is diabetes in adults predicted by lifestyle variables? A retrospective predictive modelling study of NHANES 2007-2018. BMJ Open, 15(3), e096595. https://doi.org/10.1136/bmjopen-2024-096595
- U.S. National Institute of Diabetes and Digestive and Kidney Diseases. What is Diabetes? https://www.niddk.nih.gov/health-information/diabetes/overview/what-is-diabetes
- Xie, Z., Nikolayeva, O., Luo, J., & Li, D. (2019). Building risk prediction models for type 2 diabetes using machine learning techniques. Preventing Chronic Disease, 16, 190109. https://doi.org/10.5888/pcd16.190109
