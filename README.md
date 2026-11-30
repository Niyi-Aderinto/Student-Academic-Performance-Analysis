# 🎓 Student Academic Performance Analysis

<img width="1200" height="675" alt="2315_11_3_2026_11_0_31_4_EXAM4" src="https://github.com/user-attachments/assets/d0026a42-ebdd-4cc6-a682-dd208c511c49" />

![Project Status](https://img.shields.io/badge/Project-Completed-success)
![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-green)
![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow)
![Analysis](https://img.shields.io/badge/Analysis-Regression-blue)

## 📌 Project Overview

Student Academic Performance Analysis is a data analytics project designed to investigate factors associated with students' academic achievement.

The project analyses a dataset containing **10,000 student records** to explore how study habits, attendance, assignment completion, classroom participation, previous academic performance, family background and access to learning resources relate to final examination scores.

Using **Microsoft Excel and Power BI**, the project applies data cleaning, exploratory data analysis (EDA), Pivot Tables, data visualisation, correlation analysis and regression modelling to identify patterns and communicate meaningful insights.

The ultimate goal is to demonstrate how data analytics can support evidence-based decisions and help educational institutions better understand student performance.

## 🎯 Project Objectives

The main objectives of this project are to:

- Examine students' overall academic performance.
- Investigate the relationship between daily study hours and final examination scores.
- Analyse the relationship between attendance rates and academic performance.
- Explore the relationship between family income, parental education and student achievement.
- Compare academic performance across genders and subjects.
- Examine pass and failure rates among students.
- Identify important predictors of final examination scores through regression analysis.
- Develop informative dashboards to communicate findings and recommendations.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis, Pivot Tables, charts and statistical analysis |
| Power Query | Data cleaning and transformation |
| Microsoft Power BI | Data visualisation and dashboard development |
| Excel Data Analysis ToolPak | Correlation and regression analysis |

## 📂 Project Workflow

The project followed these major stages:

### 1. Data Cleaning and Preparation
- Imported the student dataset into Excel.
- Used Power Query to clean and transform the data.
- Checked data quality and consistency.
- Created additional analytical columns required for the analysis.
- Loaded the cleaned dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)
Used Excel Pivot Tables and charts to investigate:
- Average examination scores by study hours.
- Average examination scores by attendance category.
- Academic performance by family income and parental education.
- Subject performance by gender.
- Pass and failure rates by gender.
- Other relevant student performance patterns.

### 3. Correlation Analysis
Pearson correlation analysis was performed to examine the strength and direction of relationships between:
- Study hours per day and final examination scores.
- Attendance rate and final examination scores.

### 4. Simple Linear Regression
Two separate regression models were developed to investigate the relationship between individual predictors and final examination scores.

**Model 1: Study Hours and Final Examination Score**

Regression equation:

`Y = 31.7667 + 5.9328X`

- Correlation coefficient (r): 0.5758
- R-squared: 33.16%

**Model 2: Attendance Rate and Final Examination Score**

Regression equation:

`Y = 33.3813 + 0.1924X`

- Correlation coefficient (r): 0.1506
- R-squared: 2.27%

### 5. Multiple Linear Regression

A multiple linear regression model was developed to examine the combined relationship between seven explanatory variables and final examination scores.

The explanatory variables included:

1. Study hours per day
2. Attendance rate
3. Assignment completion rate
4. Participation score
5. Previous GPA
6. Tutoring
7. Internet access

**Multiple Regression Results**

| Regression Metric | Result |
|---|---:|
| Multiple R | 0.9051 |
| R-squared | 81.92% |
| Adjusted R-squared | 81.91% |
| Standard Error | 5.1683 |
| Observations | 10,000 |
| F-statistic | 6466.60 |

**Statistical Significance**

Six of the seven explanatory variables were statistically significant at the 5% significance level. Tutoring was not statistically significant in the fitted model.

### 6. Dashboard Development

Developed visual dashboards using Excel and Power BI to communicate the findings.

The dashboard presents student performance indicators, comparisons across student categories, academic trends and regression analysis.

## 📊 Key Findings and Insights

The analysis produced the following findings:

**1. Study Hours and Academic Performance**

Students who spent more time studying generally recorded higher average examination scores.

The correlation coefficient of 0.5758 indicates a moderate positive relationship between daily study hours and final examination scores.

The simple regression model explained approximately 33.16% of the variation in examination scores.

**2. Attendance and Academic Performance**

Attendance had a weak positive relationship with final examination scores, with a correlation coefficient of 0.1506.

The simple regression model explained approximately 2.27% of the variation in examination scores.

**3. Family Income and Parental Education**

The Pivot Table analysis showed relatively small differences in average examination scores across family income and parental education categories.

**4. Gender and Subject Performance**

Female students recorded slightly higher average scores than male students across the four subjects examined. Mathematics had the lowest overall average among the subjects analysed.

**5. Pass and Failure Rates**

The overall failure rate was approximately 51.42%, while the pass rate was approximately 48.58%.

**6. Multiple Regression Analysis**

The multiple regression model achieved an R-squared value of approximately 81.92%, indicating that the seven explanatory variables jointly accounted for approximately 81.92% of the variation in final examination scores in the fitted model.

## 💡 Recommendations

Based on the findings, the following recommendations are proposed:

- Encourage students to develop consistent and effective study habits.
- Monitor attendance and identify students with frequent absences.
- Provide additional academic support in Mathematics.
- Identify students with low previous academic performance for early intervention.
- Encourage assignment completion and active classroom participation.
- Improve access to digital learning resources.
- Investigate the high failure rate and introduce appropriate academic support programmes.
- Evaluate the effectiveness of tutoring programmes using further evidence.

## 📁 Repository Structure

The repository can be organised as follows:

```text
Student-Academic-Performance-Analysis/
│
├── Dataset/
│   └── student_data.csv
│
├── Excel/
│   └── Student_Performance_Analysis.xlsx
│
├── PowerBI/
│   └── Student_Performance_Dashboard.pbix
│
├── Dashboard_Screenshots/
│   ├── Student_Performance_Overview.png
│   └── Regression_Analysis.png
│
└── README.md
```


## 📈 Project Outcomes

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Exploratory data analysis using Excel.
- Creating Pivot Tables and charts.
- Performing Pearson correlation analysis.
- Developing simple and multiple linear regression models.
- Interpreting regression coefficients, R-squared values and p-values.
- Building dashboards using Power BI.
- Translating analytical findings into practical recommendations.

## ⚠️ Limitations

The regression models identify statistical relationships and do not establish causation.

The results are based on the available dataset and selected explanatory variables. Other factors not included in the models may also influence student academic performance.

## 🏁 Conclusion

This project demonstrates the application of data analytics techniques in understanding student academic performance.

By combining Microsoft Excel, Power Query, statistical analysis and Power BI, the project transforms raw student data into meaningful insights that can support educational decision-making.

It also demonstrates practical skills in data preparation, exploratory analysis, statistical modelling, data visualisation and insight communication.

---

**Project Category:** Data Analytics

**Tools:** Microsoft Excel | Power Query | Power BI

**Analysis Techniques:** EDA | Pivot Tables | Pearson Correlation | Simple Linear Regression | Multiple Linear Regression

**Author:** Adeniyi Aderinto
