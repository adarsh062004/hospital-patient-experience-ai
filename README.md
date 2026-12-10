# hospital-patient-experience-ai
AI-powered hospital patient experience classification and analytics using a synthetic dataset of 100 hospital records. Identifies negative experience signals, department-level issues, operational patterns, and actionable quality improvement strategies.
# 🏥 AI-Powered Hospital Patient Experience Analytics

### 🤖 Leveraging AI, Prompt Engineering & Data Analytics for Better Patient Experiences

![Healthcare](https://img.shields.io/badge/Domain-Healthcare-blue)
![AI](https://img.shields.io/badge/Technology-Artificial%20Intelligence-purple)
![Dataset](https://img.shields.io/badge/Dataset-100%20Records-green)
![Project](https://img.shields.io/badge/Type-Academic%20Project-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🌟 About the Project

Hospitals handle hundreds of patient interactions every day. Identifying patient dissatisfaction, operational delays, communication gaps and recurring service-quality issues is essential for improving healthcare delivery.

This project explores how **Artificial Intelligence (AI), Few-Shot Prompting and Data Analytics** can support hospital patient experience management.

Using a synthetic dataset of 100 hospital nurse-doctor ward interaction records, this project focuses on classifying patient experience signals, identifying operational issues, analyzing departmental performance and developing actionable management strategies.

🎯 **The primary goal is to help hospitals move from reactive complaint management towards proactive, data-driven quality improvement.**

## 🎯 Project Objectives

- 🤖 Classify patient experience signals using AI.
- 🔍 Identify recurring operational and service-quality issues.
- 🏥 Analyze negative experiences across hospital departments.
- 📊 Understand patterns based on shifts, priorities and operational domains.
- 💡 Generate actionable recommendations for hospital management.
- 📈 Support patient-centred and data-driven decision-making.

## 📂 Dataset Overview

The project uses a synthetic hospital dataset containing 100 interaction records.

| Dataset Component | Description |
|---|---|
| Total Records | 100 |
| Data Format | CSV |
| Patient Identifiers | Patient_ID, Record_ID |
| Time Information | Date, Month, Quarter, Shift |
| Issue Information | Scenario, Main_Domain, Issue Summary |
| Operations | Department, Priority, Target SLA |
| Classification | Patient Experience Signal |
| Target Variable | Target_Is_Negative |

### 📌 Key Data Fields

- Patient_ID
- Record_ID
- Interaction_Date
- Shift
- Scenario
- Main_Domain
- Responsible_Department
- Priority_Level
- Target_SLA_Minutes
- Issue_Summary_Text
- Suggested_Follow_Up_Text
- Patient_Experience_Signal
- Target_Is_Negative

## 🧠 AI Classification Approach

The project applies structured prompt engineering and few-shot prompting concepts to classify hospital interaction records.

**Input Features:**
- Issue Summary Text
- Main Domain
- Priority Level

**Classification Categories:**

🔴 **Negative:** Dissatisfaction, delay, confusion, frustration or an unmet patient need.

🟢 **Neutral / Operational:** Routine operational processes or safety-check activities without expressed dissatisfaction.

⚠️ **Uncertain:** Used when the available information is ambiguous or insufficient.

The classification output includes:

1. Patient experience signal.
2. One-sentence explanation.
3. Suggested owner department.
4. Confidence level.

## ⚙️ Project Workflow

1. 📥 **Data Collection:** Understand the synthetic hospital interaction dataset.
2. 🧹 **Data Understanding:** Examine the available fields and operational information.
3. ✍️ **Prompt Engineering:** Develop structured instructions and few-shot examples.
4. 🤖 **AI Classification:** Classify patient experience signals.
5. 📊 **Data Analysis:** Identify patterns across departments, shifts and priorities.
6. 💡 **Management Insights:** Identify operational improvement opportunities.
7. 🚀 **Action Planning:** Develop practical recommendations and measurable KPIs.

## 📊 Key Findings

Based on the dataset analysis:

| Performance Indicator | Result |
|---|---:|
| Total Records | 100 |
| Negative Records | 55 |
| Neutral / Operational | 45 |
| Overall Negative Rate | 55% |
| Morning Shift Negative Rate | 60% |
| Afternoon Shift Negative Rate | 40% |
| Evening Shift Negative Rate | 60% |

### 🏥 Department-Level Insights

Four departments recorded a 100% negative experience share:

- Diagnostics & Lab: 10 out of 10
- Environmental Services: 10 out of 10
- Pharmacy & Nursing: 5 out of 5
- Food & Nutrition: 5 out of 5

Together, these departments account for 30 of the 55 negative records.

### ⏰ Shift-Level Insights

- Morning Shift: 60% negative.
- Afternoon Shift: 40% negative.
- Evening Shift: 60% negative.

### 🚨 Priority-Level Insights

- Medium Priority: 67% negative (30 out of 45).
- High Priority: 45% negative (25 out of 55).

These findings highlight why patient experience concerns should be considered alongside clinical urgency.

## 💡 Five Actionable Hospital Management Strategies

**1. Department Accountability 🏥**

Assign departmental owners and conduct 30-day root-cause reviews in departments with recurring negative experiences.

**2. Patient-Impact-Based Prioritization 🎯**

Introduce patient-impact indicators for issues involving privacy, noise, dietary mismatches and communication gaps.

**3. Improve Response-Time Targets ⏱️**

Review departmental service-level agreements and introduce automatic escalation when response targets are missed.

**4. Strengthen Shift Management 👨‍⚕️**

Improve staffing coordination and handover processes during morning and evening shifts.

**5. Monthly Quality Improvement Reviews 📈**

Conduct monthly departmental performance reviews, assign corrective actions and monitor progress through measurable KPIs.

## 🛠️ Tools & Technologies

- 🤖 Artificial Intelligence
- ✍️ Prompt Engineering
- 🧠 Few-Shot Prompting
- 📊 Microsoft Excel
- 📁 CSV Dataset
- 📈 Data Analytics & Visualization
- 🏥 Healthcare Operations Management
- 💡 Quality Improvement Strategies

## 📁 Repository Structure

```text
hospital-patient-experience-ai/
│
├── data/
│   └── Hospital_100_Patients_ML_Dataset.csv
│
├── documentation/
│   └── database_doc.docx
│
├── dashboard/
│   └── Dashboard files
│
├── README.md
│
└── LICENSE
```

## ⚠️ Disclaimer

This project uses synthetic hospital interaction data for academic and learning purposes. It does not represent verified real-world patient records.

AI-generated classifications and recommendations are intended to support analytical learning and hospital management discussions. They should not replace professional clinical judgment or formal hospital investigations.

## 🎓 Academic Information

**Programme:** MBA in Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Course:** Prompt Engineering, Artificial Intelligence & Machine Learning  
**Project Domain:** Patient Experience Management & Healthcare Analytics

## 🚀 Project Vision

My vision is to explore how Artificial Intelligence and Data Analytics can transform hospital management by making healthcare operations more efficient, patient-centred and data-driven.

**Better Data. Smarter Decisions. Better Patient Experiences.** 🏥💙

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

