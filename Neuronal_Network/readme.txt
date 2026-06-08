Diabetes Health Indicators Dataset
Overview
This dataset contains 100,000 patient records designed for diabetes risk prediction, analysis, and machine learning applications. The dataset is clean, preprocessed, and ready for use in classification, regression, feature engineering, statistical analysis, and data visualization.

Rows: 100,000
Columns: 35+
File: diabetes_dataset.csv
Dataset Description
The dataset includes patient profiles with features based on demographics, lifestyle habits, family history, and clinical measurements that are well-established indicators of diabetes risk. All data is generated using statistical distributions inspired by real-world medical research, ensuring privacy preservation while reflecting realistic health patterns.

Features
Column	Type	Description	Values/Range
patient_id	Integer	Unique patient identifier	1–100000
age	Integer	Age of patient in years	18–90
gender	String	Patient gender	'Male', 'Female', 'Other'
ethnicity	String	Ethnic background	'White', 'Hispanic', 'Black', 'Asian', 'Other'
education_level	String	Highest completed education	'No formal', 'Highschool', 'Graduate', 'Postgraduate'
income_level	String	Income category	'Low', 'Medium', 'High'
employment_status	String	Employment type	'Employed', 'Unemployed', 'Retired', 'Student'
smoking_status	String	Smoking behavior	'Never', 'Former', 'Current'
alcohol_consumption_per_week	Float	Drinks consumed per week	0–30
physical_activity_minutes_per_week	Integer	Physical activity (weekly minutes)	0–600
diet_score	Integer	Diet quality (higher = healthier)	0–10
sleep_hours_per_day	Float	Average daily sleep hours	3–12
screen_time_hours_per_day	Float	Average daily screen time hours	0–12
family_history_diabetes	Integer	Family history of diabetes	0 = No, 1 = Yes
hypertension_history	Integer	Hypertension history	0 = No, 1 = Yes
cardiovascular_history	Integer	Cardiovascular history	0 = No, 1 = Yes
bmi	Float	Body Mass Index (kg/m²)	15–45
waist_to_hip_ratio	Float	Waist-to-hip ratio	0.7–1.2
systolic_bp	Integer	Systolic blood pressure (mmHg)	90–180
diastolic_bp	Integer	Diastolic blood pressure (mmHg)	60–120
heart_rate	Integer	Resting heart rate (bpm)	50–120
cholesterol_total	Float	Total cholesterol (mg/dL)	120–300
hdl_cholesterol	Float	HDL cholesterol (mg/dL)	20–100
ldl_cholesterol	Float	LDL cholesterol (mg/dL)	50–200
triglycerides	Float	Triglycerides (mg/dL)	50–500
glucose_fasting	Float	Fasting glucose (mg/dL)	70–250
glucose_postprandial	Float	Post-meal glucose (mg/dL)	90–350
insulin_level	Float	Blood insulin level (µU/mL)	2–50
hba1c	Float	HbA1c (%)	4–14
diabetes_risk_score	Integer	Risk score (calculated, 0–100)	0–100
diabetes_stage	String	Stage of diabetes	'No Diabetes', 'Pre-Diabetes', 'Type 1', 'Type 2', 'Gestational'
diagnosed_diabetes	Integer	Target: Diabetes diagnosis	0 = No, 1 = Yes
Data Quality
✅ Complete: No missing values or duplicates
✅ Clean: All values fall within medically realistic ranges
✅ Balanced Features: Distribution matches realistic population health patterns
✅ Target Distribution: ~20–25% diagnosed cases (balanced for ML classification)
Use Cases
🩺 Binary Classification → Predict diagnosed_diabetes (Yes/No)
🧮 Multiclass Classification → Predict diabetes_stage
📊 Regression → Predict glucose_fasting, hba1c, or diabetes_risk_score
🔍 EDA & Visualization → Explore lifestyle and clinical health patterns
🧠 Machine Learning → Train ML/DL models for healthcare prediction tasks
📈 Statistical Testing → Hypothesis testing on health indicators