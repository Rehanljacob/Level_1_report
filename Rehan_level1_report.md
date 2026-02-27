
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
 
&gt;                         TASK 6: Battle-Test Your Model- SVM Noise 

Objective:

Evaluate how an SVM classifier’s performance degrades under increasing Gaussian noise and identify the threshold where it begins to fail.

Dataset

-	Red Wine Quality Dataset
-	1599 samples
-	11 physicochemical features
-	Target converted to binary classification:
o	quality ≥ 6 → Good (1)
o	quality < 6 → Bad (0)

Methodology

-	Preprocessed data and confirmed no missing values
-	Converted regression target to binary classification
-	Performed stratified train-test split
-	Applied StandardScaler (SVM is distance-based)
-	Trained baseline SVM on clean data
-	Added Gaussian noise at 0%, 1%, 5%, 10%, and 20%
-	Retrained and evaluated at each level
-	Recorded accuracy, precision, recall, and F1 score
-	Analyzed performance degradation
 

Results Summary:
| Noise Level | Accuracy | Precision | Recall | F1 Score |
|------------|----------|-----------|--------|----------|
| 0.00       | 0.7625   | 0.8146    | 0.7193 | 0.7640   |
| 0.01       | 0.7594   | 0.8052    | 0.7251 | 0.7631   |
| 0.05       | 0.7563   | 0.8079    | 0.7135 | 0.7578   |
| 0.10       | 0.7531   | 0.7949    | 0.7251 | 0.7584   |
| 0.20       | 0.7500   | 0.7862    | 0.7310 | 0.7576   |

Key Insights
- Clean data produced the strongest performance baseline.
- Low noise (1–5%) caused minimal degradation.
- Performance declined steadily beyond 10% noise.
- Even at 20% noise, the model degraded gradually rather than collapsing.

Conclusion:

The SVM demonstrated moderate robustness, with graceful performance degradation as noise increased. This highlights the importance of stress-testing models before real-world deployment.

Kaggle notebook: https://www.kaggle.com/code/rehanlukejacob/task-6-svm-noise-robustness-red-wine-quality

<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-6-svm-noise-robustness-red-wine-quality?kernelSessionId=300413690" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="Task 6: SVM Noise Robustness (Red Wine Quality)"></iframe>

---
&gt;                         Task 5: Logistic Regression from Scratch

Objective

-	Implement Logistic Regression manually
-	Compare with scikit-learn’s implementation
-	Evaluate using classification metrics

Dataset

-	Framingham Heart Study Dataset (4238 × 16)
-	Target: TenYearCHD
-	0 → No heart disease
-	1 → Heart disease within 10 years

Workflow

-	Inspected dataset using info(), describe(), and missing value checks
-	Found missing values in features like glucose, BMI, totChol, education
-	Applied median imputation (robust to outliers)
-	Separated features (X) and target (y)
-	Performed stratified 80–20 split
-	Applied StandardScaler

Implementation From Scratch

-	Implemented sigmoid function
-	Initialized weights and bias
-	Computed gradients manually
-	Trained using gradient descent
-	Used 0.5 threshold for predictions

Using scikit-learn

-	LogisticRegression(solver='lbfgs', max_iter=1000)
-	Trained on same preprocessed data

RESULTS:

| Model         | Accuracy | Precision | Recall | F1 Score |
|--------------|----------|-----------|--------|----------|
| From Scratch | 0.8526   | 0.6250    | 0.0775 | 0.1379   |
| Sklearn      | 0.8479   | 0.5000    | 0.0698 | 0.1224   |

Errors & Learnings

-	NaN errors due to missing values → fixed with median imputation
-	Initial instability from high learning rate → adjusted for convergence
-	High accuracy but very low recall → dataset is highly imbalanced
-	Learned why accuracy is misleading in medical prediction problems
-	Understood the importance of minimizing False Negatives

Kaggle notebook:https://www.kaggle.com/code/rehanlukejacob/task-5-logistic-regression-from-scratch


<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-5-logistic-regression-from-scratch?kernelSessionId=300420140" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="TASK 5 : Logistic Regression from Scratch"></iframe>

---

&gt;                         Task 7: Fairness Meets Functionality

Objective
- Implement an ID3 Decision Tree from scratch
- Evaluate model performance and feature influence
- Assess fairness across gender and age
- Examine how bias can arise through proxy variables

Dataset
- Utrecht Fairness Recruitment Dataset (2025)
- 225 rows × 21 columns
- Target: Should-hire (binary)
- Sensitive attributes: gender, age
- Columns labeled as (feature), (feature, sensitive), and (hidden — excluded from training)

Data Preparation
- Inspected structure using info(), columns, isnull()
- Removed hidden/internal columns
- Renamed key columns (age, gender, hired, test_result, lives_near)
- Selected explainable feature subset:
1. test_result
2. lives_near
3. A1(testresult)
4. A2(testresult,30under)
5. A3(Age,Gender,test)
- Excluded age and gender from training; used only for fairness evaluation


ID3 Decision Tree (From Scratch)
- Implemented entropy, information gain, feature selection, and recursive tree building
- Applied depth limitation to reduce overfitting
- Root node: test_result (highest information gain)

Model Performance
| Metric    | Value  |
|-----------|--------|
| Accuracy  | ~81%   |
| Precision | ~73%   |
| Recall    | ~69%   |
| F1 Score  | ~71%   |

Model showed balanced predictive behavior across classes.

Feature Influence
- Most influential: test_result (job-relevant)
- Secondary features:
1.	lives_near (possible socioeconomic proxy)
2.	A3(Age,Gender,test) (demographic proxy)
- Proxy variables introduced indirect bias despite excluding sensitive attributes

Fairness Analysis
Demographic Parity
| Category | Group   | Hire Rate |
|----------|--------|-----------|
| Gender   | Female | ~16%      |
| Gender   | Male   | ~39%      |
| Age      | <25    | ~68%      |
| Age      | 25–35  | ~48%      |
| Age      | 35+    | ~11%      |
Hiring outcomes were not independent of gender or age.

Equal Opportunity

| Category | Group   | TPR (True Positive Rate) |
|----------|--------|--------------------------|
| Gender   | Female | ~53%                     |
| Gender   | Male   | ~73%                     |
| Age      | <25    | ~91%                     |
| Age      | 25–35  | ~79%                     |
| Age      | 35+    | ~35%                     |
Even among qualified candidates, older and female applicants were disadvantaged.

Issues & Learnings
- Multiple target-like columns required careful selection
- Removing sensitive features alone does not ensure fairness
- Proxy features can encode demographic bias
- Fairness metrics are essential alongside accuracy
Key Takeaways
- Decision trees are interpretable but not inherently fair
- Accuracy does not guarantee ethical decision-making

Kaggle notebook: https://www.kaggle.com/code/rehanlukejacob/task-7-fairness-meets-functionality

<iframe src="https://www.kaggle.com/embed/rehanlukejacob/task-7-fairness-meets-functionality?kernelSessionId=300431695" height="800" style="margin: 0 auto; width: 100%; max-width: 950px;" frameborder="0" scrolling="auto" title="TASK 7 : Fairness Meets Functionality"></iframe>

---

&gt;                         Task 1: Machine Learning Onramp – MATLAB

Platform: MATLAB Academy
Course Completed: Machine Learning Onramp

Certificate:
https://matlabacademy.mathworks.com/progress/share/certificate.html?id=27c80074-83d0-43f2-898b-6d4fdbad9dea&
![]( https://github.com/Rehanljacob/Marvel-Level-1-/blob/main/Course%20certificate.jpg?raw=true)

Objective:

To understand the end-to-end machine learning workflow in MATLAB, including data handling, feature extraction, labeling, and preparation for supervised classification.

Workflow Learned:

The course covered the standard ML pipeline:

![]( https://github.com/Rehanljacob/Marvel-Level-1-/blob/main/pipeline.png?raw=true)

Key Implementation
1. Data Import & Visualization
- Used readtable() to import handwritten letter data.
- Plotted X–Y coordinates to visualize letter shapes.
- Used axis() for consistent scaling.
2. Handling Multiple Files
- Used datastore("*.txt") to manage multiple samples.
- Used read() and readall() to load data.
- Applied functions to entire datasets using transform().
3. Feature Extraction
Extracted meaningful features:
-	Time to write
-	Letter height & width
-	Initial and final pen positions
-	Number of strokes (using missing pressure values)
Combined features into a structured table for model input.
4. Function Automation
Created a custom function:
- function features = extractLetterFeatures(letter)
- Applied it to all files using:
- featds = transform(letterds,@extractLetterFeatures);
5. Label Preparation
- Extracted letter labels from filenames using extractBetween().
- Converted labels into categorical variables for classification.

Skills Gained
-	Data handling using MATLAB tables and datastores
-	Feature engineering from raw signals
-	Automating preprocessing pipelines
-	Preparing labeled datasets for supervised learning
-	Understanding MATLAB’s ML workflow compared to Python

Conclusion


The course provided practical exposure to building a complete supervised learning pipeline in MATLAB.

---


 

 
![](https://github.com/Rehanljacob/HARVEST-resources/blob/main/end%20title%20590.jpg?raw=true)

