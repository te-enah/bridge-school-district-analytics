# Bridge School District – Student Performance & Risk Analysis Dashboard

![Bridge School District Dashboard]  <img width="1319" height="738" alt="Bridge sch  District Dashboard" src="https://github.com/user-attachments/assets/e863b8ae-6040-4296-9853-b7a0c9cd0a41" />


## 📌 Project Overview
The **Bridge School District Dashboard** is an interactive Power BI analytics solution designed for educational administrators, school leaders, and district policymakers. The project consolidates academic test scores, attendance patterns, socioeconomic indicators, and disciplinary records into a single executive dashboard to enable data-driven decision-making and early intervention for students at risk.

---

## 📊 Key Dashboard Features & Insights

1. **Executive KPI Overview:**
   - Real-time tracking of **Total Students (650)**, **Overall Pass Rate (38.15%)**, **Average Attendance Rate (78.99%)**, and total **Students at Risk (307)**.
   - Comparative tracking of average test scores across **Standard** and **Free/Reduced** lunch programs.

2. **Attendance vs. Academic Performance Analysis:**
   - Scatter plot tracking individual student attendance against test scores across grade levels (9–12) to pinpoint performance clusters and correlation.

3. **Subject Benchmarking by Socio-Economic Status:**
   - Clustered column chart breaking down Math, Reading, and Science averages across lunch program categories (*Free/Reduced*, *Standard*, *Not Specified*).

4. **Socioeconomic & Demographics Breakdown:**
   - Donut visual detailing student distribution across Free/Reduced (44.77%), Standard (52.15%), and Not Specified categories.

5. **Targeted Early Intervention Table:**
   - Matrix displaying individual student records with Grade Level, Attendance Rate, and Disciplinary Incidents for rapid targeting of students requiring extra support.

---

## 📖 Data Dictionary

| Field Name | Data Type | Description |
| :--- | :--- | :--- |
| `Student_ID` | Text / Integer | Unique identifier assigned to each student. |
| `Name` | Text | Full name of the student. |
| `Gender` | Text | Gender classification (`Female`, `Male`). |
| `Address Type` | Text | Geographical classification (`Rural`, `Suburban`, `Urban`). |
| `Grade Level` | Text / Integer | Student grade classification (`9`, `10`, `11`, `12`). |
| `Lunch_Program` | Text | Indicator of household socio-economic status (`Standard`, `Free/Reduced`, `Not Specified`). |
| `att. rate` | Decimal | Overall student attendance percentage. |
| `Math_Score` | Decimal / Integer | Math assessment score. |
| `Reading_Score` | Decimal / Integer | Reading assessment score. |
| `Science_Score` | Decimal / Integer | Science assessment score. |
| `D_I` | Integer | Total count of recorded Disciplinary Incidents. |
| `Pass_Fail_Status` | Text | Flag indicating whether a student passed or failed. |
| `At_Risk_Flag` | Integer / Binary | Flag identifying high-risk students requiring academic/behavioral intervention. |

---

## 🛠️ Data Transformation & DAX Calculations

### Power Query Transformations
- Standardized data types across numeric scores, dates, and text columns.
- Handled missing and non-specified entries within socioeconomic fields.
- Formatted percentage indicators for clean display in visuals.

### Key DAX Measures

```dax
Avg Test Score = 
AVERAGEX(
    'Student Data',
    ('Student Data'[Math_Score] + 'Student Data'[Reading_Score] + 'Student Data'[Science_Score]) / 3
)
