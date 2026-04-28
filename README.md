# 📊 Employee Segmentation using Clustering (HR Analytics)

## 📌 Project Overview

Organizations often treat employees as a single group, but in reality, the workforce consists of **distinct segments with different behaviors, risks, and needs**.

This project uses **unsupervised machine learning (K-Means Clustering)** to segment employees into meaningful groups and uncover patterns that help HR teams take **targeted, data-driven actions**.

---

## 🎯 Objective

* Identify natural employee segments based on key attributes
* Understand behavioral and structural differences across segments
* Link segments to attrition risk
* Provide actionable HR strategies for each group

---

## 🛠️ Tools & Technologies

* **Python** (Pandas, NumPy)
* **Scikit-learn** (K-Means Clustering, StandardScaler)
* **Matplotlib & Seaborn** (Visualization)
* **Power BI** (Optional – Dashboard layer)

---

## 📂 Dataset

* HR Analytics Dataset
* ~1400 employees

### Key Features Used:

* Age
* Monthly Income
* Years at Company
* Job Satisfaction
* Work-Life Balance
* Performance Rating
* Years with Current Manager

---

## 🔍 Data Preprocessing

* Selected relevant features for clustering
* Handled missing values using **median imputation**
* Scaled data using **StandardScaler** (critical for clustering)

---

## 🔢 Methodology

### 1. Feature Selection

Focused on variables representing:

* Compensation
* Experience
* Satisfaction
* Performance

---

### 2. Data Scaling

Standardized all features to ensure equal contribution to clustering.

---

### 3. Optimal Cluster Selection

Used **Elbow Method** to determine optimal number of clusters.

---

### 4. Model Implementation

Applied **K-Means Clustering** with `k = 4`

---

## 📊 Cluster Summary

| Cluster       | Description     | Key Characteristics                    |
| ------------- | --------------- | -------------------------------------- |
| **Cluster 3** | 🔴 High Risk    | Very low satisfaction, moderate tenure |
| **Cluster 0** | 🟡 Silent Risk  | High performers, moderate satisfaction |
| **Cluster 1** | 🟢 Stable       | High satisfaction, balanced profile    |
| **Cluster 2** | 🔵 Loyal Senior | High income, long tenure               |

---

## 📈 Attrition Analysis by Segment

| Segment         | Attrition Rate |
| --------------- | -------------- |
| 🔴 High Risk    | **20.6%**      |
| 🟡 Silent Risk  | **18.1%**      |
| 🟢 Stable       | **16.1%**      |
| 🔵 Loyal Senior | **8.2%**       |

---

## 🧠 Key Insights

### 🔴 Disengaged Employees (High Risk)

* Highest attrition rate
* Very low job satisfaction

👉 **Insight:** Immediate attention required

---

### 🟡 Silent Risk Group

* Good performers but not fully satisfied

👉 **Insight:** Risk of losing valuable talent without warning

---

### 🟢 Stable Employees

* Highest satisfaction levels
* Balanced performance

👉 **Insight:** Core workforce stability

---

### 🔵 Loyal Senior Employees

* High tenure and income
* Lowest attrition

👉 **Insight:** High-value employees with strong retention

---

## 💼 Business Recommendations

* **Target High-Risk Segment**

  * Conduct manager-level interventions
  * Improve job satisfaction

* **Retain Silent Risk Employees**

  * Provide recognition and career growth opportunities

* **Maintain Stable Workforce**

  * Continue engagement strategies

* **Protect Senior Talent**

  * Leadership development and succession planning

---

## 📊 Output

* Cluster labels assigned to each employee
* Segment-based risk classification
* Exported dataset for visualization (`employee_segments_final.csv`)

---

## 🚀 Business Impact

This project enables organizations to:

* Move from generic HR policies to **segment-based strategies**
* Identify high-risk employee groups early
* Improve retention and engagement effectiveness
* Optimize HR decision-making

---

## 🙌 Conclusion

This project demonstrates how clustering can uncover hidden workforce patterns and enable **data-driven HR strategies**.

👉 The focus is not just segmentation, but **turning insights into actionable business decisions**.
