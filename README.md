# Semiconductor-Yield-Analysis
AI-assisted learning project on semiconductor manufacturing yield analysis and machine learning 

## Project Overview 
This project explores the application of statistical analysis and machine learning to semiconductor manufacturing yield analysis and failure detection. 

As a first-year NanoEngineering at the University of California, So Diego (UCSD), I completed this project as a self-directed, AI-assisted learning experience to explore the intersection of semiconductor engineering, data science, and applied machine learning. 

## Objectives 
- Explore relationships between manufacturing sensor measurements and product quality.
- Identify statistically significant sensor features.
- Investigate dimensionality reduction and feature selection.
- Compare machine learning classification models.
- Understand the challenges of highly imbalanced manufacturing datasets.
- Develop practical skills in statistical analysis and machine learning.

## Dataset 
**Source:** https://archive.ics.uci.edu/dataset/179/secom

| Dataset Characteristic | Value |
|---|---:|
| Total Samples | 1,567 |
| Sensor Features After Preprocessing | 442 |
| Passed Samples | 1,463 |
| Failed Samples | 104 | 
| Failure Rate | 6.64% | 

## Tools and Libraries 
- Python
- NumPy
- Pandos
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Methodology
1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Sensor Distribution and Correlation Analysis
4. Standardized Mean Difference (SMD)
5. Principal Component Analysis (PCA)
6. Permutation Hypothesis Testing
7. Bonferroni Correction
8. Train-Test Split and Feature Standardization
9. Logistic Regression
10. Statistical Feature Classification
11. Random Forest Classification
12. ROC-AUC and Average Precision Evaluation
13. Stratified Cross-Validation
14. Classification Threshold Optimization
15. Final Model Performance Comparison

## Model Performance
| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Baseline | 93.31% | 0.00% | 0.00% | 0.0000 |
| Logistic Regression - All Features | 84.08% | 10.81% | 19.05% | 0.1379 |
| Logistic Regression - PCA | 78.03% | 8.62% | 23.81% | 0.1266 |
| Logistic Regression - Selected Features | 68.47% | 9.38% | **42.86%** | 0.1538 |
| Default Random Forest | 93.31% | 0.00% | 0.00% | 0.0000 |
| Threshold-Optimized Random Forest | 90.13% | **18.75%** | 14.29% | **0.1622** | 

### Random Forest Evaluation
| Metric | Value |
|---|---:|
| ROC-AUC | 0.7776 |
| Average Precision | 0.2260 |
| Baseline Average Precision | 0.0669 |
| Default Classification Threshold | 0.50 |
| Selected Classification Threshold | 0.13 | 
| Out-of-Fold F1-Score at Selected Threshold | 0.2400 |
| Test F1-Score After Threshold Optimization | 0.1622 | 

## Key Findings 
- Seven sensor features remained statistically significant after Bonferroni correction in the full-dataset exploratory analysis.
- Statistical significance did not necessarily translate into strong predictive performance.
- PCA substantially reduced dimensionality but did not improve the F1-score of logistic regression.
- Logistic regression using statistically selected features achieved the highest recall 0f 42.86%.
- Random Forest achieved a ROC-AUC of 0.7776, demonstrating meaningful discrimination between passed and failed samples.
- Threshold optimization improved Random Forest failure detection without retraining the model.
- The threshold-optimized Random Forest achieved the highest precision and F1-score among the evaluated models.
- High classification accuracy alone was insufficient for evaluating failure detection in highly imbalanced manufacturing datasets.

## Limitations
- Substantial class imbalance and a limited number of manufacturing failure samples.
- High dimensionality relative to the available sample size.
- Limited physical interpretation due to anonymized sensor measurements.
- Limited predictive performance across all evaluated models.
- No comprehensive hyperparameter optimization.
- Initial preprocessing involved the full dataset, and the test dataset was examined repeatedly.

The reported results should therefore be interpreted a exploratory findings rather than fully independent estimates of generalization performance. 

The evaluated models are not suitable for reliable industrial deployment without further development and validation. 

## Future Work
- Advanced class imbalance techniques, including SMOTE, undersampling, and Balanced Random Forest.
- Domain-informed feature engineering.
- Hyperparamenter optimization using GridSearchCV and RandomizedSearchCV.
- Altermative classification models, including XGBoost, LightGBM, and Support Vector Machines.
- Anomaly detection for rare manufacturing failures.
- Explainable AI techniques, including SHAP and permutation feature importance.
- Leakage-safe preprocessing pipelines and independent model vaildation.
- Additional manufacturing failure data collection.

## Learning Outcomes 
Through this project, I developed a practical understanding of: 
- Statistical reasoning and hypothesis testing
- Data preprocessing and exploratory analysis
- Dimensionality reduction and feature selection
- Supervised machine learning
- Class imbalance and minority-class detection
- Cross-validation and model evaluation
- Classification threshold optimization
- Data leakage and reproducibility
- Precision-recall trade-offs
- Applications of data science to semiconductor manufacturing

## AI Assistance and Learning Disclosure
This project was completed as a self-directed, AI-assisted learning experience. 

AI tools provided substantial guidance in analytical methodology, code development, debugging, and interpretation. 

Throughout this project, I executed the code, examined the results, questioned methodological decisions, and studied the underlying statistical and machine learning concepts. 

The primary goal was to develop practical analytical skills and understand the application of data science and machine learning to semiconductor manufacturing rather than to present independently developed original research or an industrial-ready predictive model. 

## Conclusion 
This project demonstrates the challenges of applying statistical analysis and machine learning to highly imbalanced semiconductor manufacturing datasets. 

Although the evaluated models exhibited limited failure detection performance, the project provided valuable insights into sensor analysis, dimensionality reduction, classification modeling, and model evaluation. 

This learning experience establishes a foundation for future exploration of semiconductor process optimization, materials informatics, and applied machine learning. 

##Author 
**Dongeun (Erica) Seo**
University of California, San Diego (UCSD) 

- **Major:** NanoEngineering
- **Intended Minors:** Data Science and Mathematics
- **Research Interests:** Semiconductor, Nanoelectronics, Nanomedicine, Materials Informatics, and Applied Machine Learning. 


