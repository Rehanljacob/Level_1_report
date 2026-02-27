
              27|02|2026 || Rehan Jacob || UVCE ISE 28'
---

&gt;                        TASK 2: Kaggle Crafter-Dataset Creation & Publishing

Overview:
<br />
Created and published a high-quality synthetic dataset on Kaggle, focusing on data curation, documentation, usability, and discoverability rather than model building.
<br />

Dataset Description:

A synthetic OTT (Over-The-Top) platform user activity dataset simulating streaming platform behaviour.
- Format: CSV
-	Size: 1,500 rows
-	Type: Fully synthetic (no real user data)
-	Includes: demographics, subscriptions, device usage, engagement metrics, and churn
<br />
Data Provenance:

-	Programmatically generated using Python (Faker + NumPy).
-	Static dataset (no planned updates).
-	A public Kaggle notebook demonstrates data loading, inspection, and basic visualization.
<br />
Metadata & Accessibility:

-	Published with complete metadata (title, description, tags, documentation).
-	Licensed under CC0 (Public Domain).
-	Provided in widely compatible .csv format.
<br />
Outcomes:

-	Designed a clean, interpretable dataset
-	Practiced documentation and exploratory storytelling
-	Gained hands-on experience with Kaggle publishing
-	Achieved a usability score of 10

<br />

Links:

-	Dataset: https://www.kaggle.com/datasets/rehanlukejacob/synthetic-ott-platform-user-activity-dataset
-	Notebook: https://www.kaggle.com/code/rehanlukejacob/dataset-overview-basic-exploration
-	Dataset creation notebook: https://github.com/Rehanljacob/Marvel-Level-1-/blob/main/generate_ott_dataset.ipynb
-	CSV file: https://github.com/Rehanljacob/Marvel-Level-1-/blob/main/synthetic_ott_user_activity.csv
---
 
&gt;                         TASK 9: Evaluation Metrics - Model Comparison

Objective:

-	Compare five pretrained ML models and identify the best performer using evaluation metrics
Models Evaluated
-	Decision Tree
-	Logistic Regression
-	KNN
-	SVM
-	Random Forest

Issues Faced
-	Initial scikit-learn version incompatibility caused model loading errors
- Environment was reset and dependencies aligned
-	All models were eventually loaded successfully

Test Dataset
-	No test dataset provided
-	Created a synthetic test dataset
-	Number of features inferred using n_features_in_ (4 features)
-	Dataset: 300 samples, 4 numerical features

Evaluation Method
-	Labels generated using a reference model
-	Metrics used:
-	Accuracy
-	Precision
-	Recall
-	F1-score (primary-balances precision and recall)

Results Summary

| Model               | Accuracy | Precision | Recall | F1 Score |
|---------------------|----------|-----------|--------|----------|
| Decision Tree       | 1.000    | 1.000     | 1.000  | 1.000    |
| Random Forest       | 1.000    | 1.000     | 1.000  | 1.000    |
| KNN                 | 0.993    | 0.993     | 0.993  | 0.993    |
| Logistic Regression | 0.987    | 0.993     | 0.987  | 0.990    |
| SVM                 | 0.980    | 0.997     | 0.980  | 0.987    |

<br />
Final Selection

-	Random Forest chosen as the best-performing model
-	Reason: ensemble-based and more robust than a single Decision Tree
<br />
Key Learnings

-	Model evaluation depends on environment consistency
-	Metrics must be interpreted in context
- Serialized ML models are sensitive to library versions

Kaggle notebook: 
https://www.kaggle.com/code/rehanlukejacob/task-9-model-evaluation-and-comparison


<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-9-model-evaluation-and-comparison?kernelSessionId=300318666" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="Task 9: Model Evaluation andComparison"></iframe>

---



&gt;                         TASK 3: Data Detox- Data Cleaning using Pandas

Task Objective

-	Clean and preprocess a raw dataset using Pandas
-	Handle missing values, inconsistent categories, incorrect data types, and duplicates and prepare a structured dataset ready for analysis or modeling

Dataset Used

-	Dataset name: customer_data
-	Initial size: 51,000 rows × 10 columns
-	Final size: 47,493 rows × 10 columns

Issues Identified

-	Missing values across multiple columns
-	Date columns stored as object instead of datetime
-	Typographical errors in categorical columns (e.g., femlae, mle, indai, canda, dasktop, moblie)
-	Inconsistent casing and whitespace
-	Duplicate records
-	Placeholder values like "unknown" masking missing data

Cleaning Steps Performed

1. Handling Missing Values
    
-	Dropped rows with missing CustomerID
-	Imputed numeric columns (Age, TotalPurchase) using median
-	Removed invalid or missing date entries
-	Replaced placeholder labels with appropriate values

2. Standardizing Categorical Data
   
-	Converted text to lowercase and trimmed whitespace
-	Corrected spelling errors:
-	femlae, mle → male/female
-	indai → india
-	canda, cannada → canada
-	dasktop, moblie → desktop/mobile
-	Final categories were consistent and duplicate-free

3. Data Type Corrections
   
-	Converted SignupDate, LastLogin to datetime
-	Ensured numeric fields were properly typed

4. Duplicate Removal
   
-	Identified and removed duplicate rows

Final Dataset Status:

-	No missing values
-	Clean categorical labels
-	Correct data types
-	No duplicate records
-	Exported as customer_data_cleaned.csv

Conclusion:

Small inconsistencies in categorical values can significantly distort analysis and modeling outcomes. Proper standardization and validation are essential for reliable downstream results.

Kaggle notebook:https://www.kaggle.com/code/rehanlukejacob/task-3-data-detox-pandas-cleaning-marvel

<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-3-data-detox-pandas-cleaning-marvel?kernelSessionId=300370256" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="Task-3-data-detox-pandas-cleaning-marvel"></iframe>

---
 
&gt;                         TASK 8: KNN with Feature Ablation Study

Objective
The goal of this task was to implement a K-Nearest Neighbors (KNN) classifier on the Breast Cancer Wisconsin dataset and analyze the importance of individual features using a feature ablation stud

Dataset Used

-	Breast Cancer Wisconsin Dataset (Kaggle)
-	File used: data.csv
-	Target variable: diagnosis
-	Malignant (M) → 1
-	Benign (B) → 0

Methodology

-	Loaded the provided dataset from Kaggle and inspected its structure.
-	Removed non-informative columns (id and an empty unnamed column).
-	Encoded the target variable as per task requirements.
-	Split the dataset into training and testing sets (80–20).
-	Normalized all features using StandardScaler due to KNN’s distance-based nature.
-	Trained a baseline KNN model with k = 5 and recorded evaluation metrics.
-	Performed feature ablation by removing one feature at a time, retraining the model, and logging performance metrics for each iteration.
-	Visualized the impact of feature removal on F1-score.

Results Summary

| Metric    | Baseline Value |
|-----------|----------------|
| Accuracy  | 0.9473         |
| Precision | 0.9302         |
| Recall    | 0.9302         |
| F1 Score  | 0.9302         |

Note:
Removing any single feature did not cause a significant drop in performance, indicating redundancy and high correlation among features.

Observation:

-	The dataset contains multiple correlated features measuring similar tumor characteristics.
-	KNN relies on collective feature information rather than a single dominant feature.
-	Minor improvements after removing certain features suggest reduced noise in distance calculations.
-	Feature scaling was critical for achieving stable and reliable results.

Conclusion

This task demonstrated the importance of preprocessing, particularly feature scaling, when using distance-based models like KNN. The feature ablation study revealed that no individual feature alone drives model performance, emphasizing the role of feature redundancy and collective information in medical datasets.

Dataset used:
Breast Cancer Wisconsin dataset

Kaggle notebook:
https://www.kaggle.com/code/rehanlukejacob/task-8-knn-with-feature-ablation-breast-cancer


<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-8-knn-with-feature-ablation-breast-cancer?kernelSessionId=300373746" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="Task 8: KNN with Feature Ablation (Breast Cancer)"></iframe>

---
 
&gt;                         TASK 4: Anomaly Detection – G-Flix User Activity

Objective:

Identify suspicious internal user behavior in G-Flix activity logs using both statistical and unsupervised anomaly detection methods, without prior knowledge of what the anomaly looked like.

Dataset Used:

-	File: anomaly_detection.csv
-	Total records: 505
-	Key features:
-	login_duration_min
-	data_accessed_MB
-	files_downloaded
-	remote_access
-	timestamp, user_id

Methodology:

-	Explored dataset structure and distributions.
-	Converted timestamps to datetime.
-	Selected key numeric behavioral features.
-	Standardized features using StandardScaler.
-	Applied two anomaly detection methods:
-	Z-score (statistical outliers)
-	Isolation Forest (multivariate anomaly detection)
-	Flagged users identified by both methods as high-confidence anomalies.
-	Visualized and analyzed suspicious users.

Results Summary:

-	Z-score anomalies: 4
-	Isolation Forest anomalies: 26
-	High-confidence anomalies (both methods): 4

| User ID  | Login Duration | Data Accessed | Files Downloaded | Remote Access |
|----------|---------------|--------------|------------------|--------------|
| user_033 | 200 min       | 5 MB         | 100              | No           |
| user_036 | 300 min       | 5000 MB      | 50               | Yes          |
| user_032 | 120 min       | 4000 MB      | 60               | Yes          |
| user_045 | 3 min         | 4500 MB      | 0                | Yes          |


Key Insights:

-	Normal users showed moderate session length and data usage.
-	Z-score detected extreme individual values.
-	Isolation Forest captured unusual behavior patterns across multiple features.
-	High-confidence anomalies showed suspicious patterns such as:
-	Heavy data transfer in short sessions
-	Extremely high file downloads
-	Long remote sessions with massive data access

Conclusion:

Combining statistical and machine learning methods improved anomaly detection reliability. Cross-validation between Z-score and Isolation Forest reduced false positives and successfully identified high-confidence suspicious users hidden within normal activity logs.

Dataset:
https://www.kaggle.com/datasets/rehanlukejacob/anomaly-detection

Kaggle notebook:
https://www.kaggle.com/code/rehanlukejacob/task-4-anomaly-detection-g-flix-user-activity

<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-4-anomaly-detection-g-flix-user-activity?kernelSessionId=300379088" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="Task 4: Anomaly Detection (G-Flix User Activity)"></iframe>

---
 
&gt;                         Task 2: API

Objectives met:

* Understood the working of an API, its applications and its requirements for the current generation
* Understood that API’s function similar to waiters at a restaurant( an interesting analogy) where they transmit requests from the host to servers and databases and return the desired output based on host input
* Was able to successfully code and execute a weather app

<br />
Issues faced:

* Was unable to open the index.html from vscode on live server. Solved this issue by downloading live server extension from marketplace on vscode

![]( https://github.com/Rehanljacob/Marvel-Level-0-/blob/main/task%202_%20screenshot.jpg?raw=true)

---
 
![](https://github.com/Rehanljacob/HARVEST-resources/blob/main/end%20title%20590.jpg?raw=true)

