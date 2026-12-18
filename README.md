# IBM HR Attrition Analytics Dashboard (Looker Studio)

An interactive, two-page Business Intelligence dashboard built in **Looker Studio (formerly Google Data Studio)** to analyze employee attrition patterns using the **IBM HR Analytics Dataset** (1,470 employees, 32 attributes).

> **Live Dashboard:** [Add your Looker Studio Shareable Link Here]

---

## Project Overview

Employee turnover is costly and disruptive. This project transforms raw HR records into an interactive executive dashboard that helps HR leaders and managers identify **who is leaving, why they are leaving, and where to focus retention efforts**.

The dashboard is structured into two pages:
1. **Page 1 — HR Overview Dashboard:** High-level KPI scorecards, workforce demographics, raw attrition counts, and interactive filter controls.
2. **Page 2 — Advanced Attrition Analysis:** Deep-dive segmentation powered by **5 custom Looker Studio Calculated Fields** to reveal true attrition rates across departments, age bands, income brackets, and job satisfaction levels.

---

## Dataset Summary

* **Source:** IBM HR Analytics Dataset (`HR Analytics Final Dataset.xlsx`)
* **Records:** 1,470 employees
* **Fields:** 32 columns (Demographics, Job Role, Compensation, Overtime, Satisfaction, Tenure, and Attrition status)
* **Data Pipeline:** Excel (`main` sheet) $\rightarrow$ Google Sheets (`HR Data`) $\rightarrow$ Looker Studio

---

## Key Findings & Insights

* **Overall Attrition:** **237 of 1,470** employees left the company (**16.12%** attrition rate).
* **Department Risk (Rate vs. Count):** While **R&D** had the highest raw count of leavers (**133**), **Sales** had the highest attrition rate at **20.63%** (followed by **HR** at **19.05%** and **R&D** at **13.84%**).
* **Overtime Impact:** Employees working overtime experienced a **30.53%** attrition rate compared to **10.44%** for non-overtime staff.
* **Age Vulnerability:** Early-career employees (**18–25**) had the highest attrition rate at **35.77%**—more than double the company average.
* **Compensation Gap:** Leavers earned an average monthly income of **4,787** vs. **6,833** for retained employees; the lowest income bracket (`<3K`) showed the highest turnover risk.
* **Job Satisfaction:** Employees with **Low** job satisfaction left at **~22.8%**, compared to **~11.3%** for those with **Very High** satisfaction.

---

## Dashboard Architecture

### Page 1: HR Overview Dashboard
* **KPI Scorecards:** Total Employees (`1,470`), Attrition Count (`237`), Average Monthly Income (`6,502.93`), Average Employee Age (`36.9`).
* **Visuals:**
  * Employee Attrition Split (Donut Chart)
  * Attrition Count by Department (Bar Chart)
  * Workforce / Attrition by Job Role (Horizontal Bar Chart)
  * Gender Distribution (Pie/Donut Chart)
  * Attrition by Business Travel (100% Stacked Bar Chart)
* **Interactive Controls:** `Department`, `Gender`, `OverTime`, `JobRole`, and `Age` filters.

### Page 2: Advanced Attrition Analysis
* **Visuals:**
  * Attrition Rate (%) by Department with `16.1%` company average reference line
  * Attrition Rate (%) by Age Group
  * Attrition Rate (%) by Income Bracket
  * Attrition Rate (%) by Job Satisfaction Level
  * Department $\times$ Gender Attrition Rate Pivot Table (with conditional formatting)
* **Interactive Controls:** `JobRole`, `Age Group`, `Income Bracket`, and `OverTime`.

---

## Looker Studio Calculated Fields

All calculated fields were created at the **Data Source** level so they can be reused across charts and filters:

| Field Name | Type | Formula |
| :--- | :--- | :--- |
| **Attrition Flag** | Number | `CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END` |
| **Attrition Rate** | Percent | `SUM(Attrition Flag) / COUNT(EmployeeNumber)` |
| **Age Group** | Text | `CASE WHEN Age <= 25 THEN "18-25" WHEN Age <= 35 THEN "26-35" WHEN Age <= 45 THEN "36-45" ELSE "46-60" END` |
| **Income Bracket** | Text | `CASE WHEN MonthlyIncome < 3000 THEN "1-Low (<3K)" WHEN MonthlyIncome < 6000 THEN "2-Mid (3K-6K)" WHEN MonthlyIncome < 10000 THEN "3-Upper-Mid (6K-10K)" ELSE "4-High (10K+)" END` |
| **Satisfaction Level** | Text | `CASE WHEN JobSatisfaction = 1 THEN "1 - Low" WHEN JobSatisfaction = 2 THEN "2 - Medium" WHEN JobSatisfaction = 3 THEN "3 - High" WHEN JobSatisfaction = 4 THEN "4 - Very High" ELSE "Unknown" END` |

---

## Tools & Technologies

* **Looker Studio (Google Data Studio):** Dashboard design, calculated fields, interactive slicers, conditional formatting.
* **Google Sheets:** Cloud data hosting and live connector.
* **Microsoft Excel:** Initial exploratory pivot analysis (12 analytical questions).

---

## Screenshots

<!-- Add screenshots of your dashboard to an `images/` folder and update the paths below -->
### Page 1: HR Overview Dashboard
![Page 1 Overview](images/page1_overview.png)

### Page 2: Advanced Attrition Analysis
![Page 2 Advanced](images/page2_advanced.png)

---

## How to Replicate

1. Download `HR Analytics Final Dataset.xlsx` from this repository.
2. Upload it to **Google Sheets** (`File` $\rightarrow$ `Import` $\rightarrow$ `Upload`) and rename the `main` tab to `HR Data`.
3. Open [Looker Studio](https://lookerstudio.google.com/), create a **Blank Report**, and connect the `HR Data` worksheet via the **Google Sheets** connector.
4. Add the 5 calculated fields listed above under **Resource** $\rightarrow$ **Manage added data sources** $\rightarrow$ **Edit**.
5. Build the Page 1 and Page 2 visuals and publish with **Anyone with the link can view**.
