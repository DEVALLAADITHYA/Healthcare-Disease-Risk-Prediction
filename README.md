

# 🏥 Healthcare Data – Disease Risk Prediction & Reporting

## 📌 Project Overview
This project simulates a real-world **Healthcare Analytics scenario**.  
We worked as a Junior Analytics Task Force for **MedXCare Analytics**, analyzing Electronic Health Record (EHR) data to **predict patients at high risk of chronic diseases** such as **diabetes and heart disease**.

The goal is to help hospitals **proactively intervene** and improve health outcomes using **machine learning, SQL analysis, and Power BI dashboards**.

---

## 🎯 Project Goals
- Predict disease risk using **ML models** (Logistic Regression, Decision Tree)  
- Segment patient risk by **age, gender, region, lifestyle**  
- Provide **business insights** on high-risk groups  
- Build an **interactive Power BI dashboard** for decision-makers  
- Deliver **recommendations for preventive healthcare strategies**  

---

## 🛠 Tools & Technologies
- **Python** (pandas, scikit-learn, seaborn, matplotlib) → Data cleaning, EDA, ML modeling  
- **SQL** (MySQL/PostgreSQL) → Patient segmentation, risk clustering  
- **Power BI** → Interactive dashboard creation  
- **Jupyter / Google Colab** → Development environment  

---

## 🔑 Execution Workflow
1. **Data Cleaning & Feature Engineering**
   - Handled missing values (median/mode imputation)  
   - Normalized lab results (BMI, BP, cholesterol)  
   - Created new features: BMI Category, Lifestyle Index  

2. **Exploratory Data Analysis (EDA in Python)**
   - Univariate & bivariate analysis  
   - Plots: Age vs. Disease, Gender distribution, Correlation heatmap  
   - Found that **older age, higher BMI, and poor lifestyle habits** increase disease risk  

3. **Machine Learning Modeling**
   - Models: Logistic Regression & Decision Tree  
   - Dataset split: 70% train / 30% test  
   - Metrics: Accuracy, Precision, Recall, AUC-ROC  
   - Key predictors: Age, BMI, Cholesterol, Exercise Frequency  

4. **SQL Analysis**
   - Segmented patients by **age, region, gender, risk level**  
   - Queries to detect high-risk patients (e.g., Age > 60 + High BP + Cholesterol)  
   - Exported results for BI integration  

5. **Power BI Dashboard**
   - Designed interactive visuals for hospital management  
   - KPIs: Total Patients, Avg Risk Score, High-Risk Patients, Risk %  
   - Filters: Gender, Age Group, Lifestyle factors  

6. **Reporting & Strategy**
   - Final report compiled with insights, challenges, and recommendations  
   - Suggested targeted screening, lifestyle modification programs, and ethical data handling  

---

## 📊 Power BI Dashboard Description
The **Power BI dashboard** provides an **interactive view of patient risk distribution** across multiple dimensions, helping hospital management quickly identify high-risk groups and prioritize preventive interventions.  

### 🔎 Dashboard Highlights
- **KPI Cards:** Total Patients (160K), Avg Risk Score (6.31), High-Risk Patients (12K), High-Risk % (0.07)  
- **Risk by Gender:** Bar chart shows female patients have slightly higher high-risk counts  
- **High-Risk by Disease:** Nearly 50% of high-risk patients are associated with a single chronic disease  
- **Age & Gender Breakdown:** Risk is higher in 25–34 and 65+ age groups  
- **Heatmap:** Age 60–80+ groups show highest vulnerability  
- **BMI vs. Height Risk Trend:** Highlights BMI correlation with chronic disease risk  
- **Bubble Chart:** Combines age, BMI, and sex to visualize high-risk clusters  

### 💡 Insights
- **Age & Lifestyle Impact:** Young adults (25–34) and elderly (65+) most vulnerable  
- **Gender Factor:** Females slightly more at risk  
- **Disease Clustering:** 50% of high-risk linked to one chronic illness  
- **BMI Connection:** Strong positive correlation with risk score  

📷 Dashboard Screenshot:  


<img width="1280" height="714" alt="image" src="https://github.com/user-attachments/assets/89af402c-4ce0-45a6-8dba-f6290e8a6382" />






<img width="1280" height="716" alt="image" src="https://github.com/user-attachments/assets/487e71d3-cd9f-4b3e-a9ff-1e9f76749d47" />





---

## 📦 Deliverables
- Python Notebooks (`.ipynb`)  
- SQL Queries (`.sql`)  
- Power BI Dashboard (`.pbix`)  
- Final Report (`.pdf`)  
- README with visuals  

---

## 📚 Learning Outcomes
- Built an **end-to-end healthcare ML pipeline** (Data Cleaning → EDA → ML → SQL → BI → Report)  
- Strengthened understanding of **disease risk modeling**  
- Gained hands-on practice with **real-world healthcare analytics**  
- Portfolio-ready project to showcase in **Data Analytics / Data Science interviews**
