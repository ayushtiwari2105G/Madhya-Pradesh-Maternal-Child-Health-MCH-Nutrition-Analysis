# Madhya Pradesh Maternal & Child Health (MCH) and Nutrition Analytics Dashboard | NFHS-5

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-blue)
![Healthcare Analytics](https://img.shields.io/badge/Domain-Healthcare%20Analytics-2E7D32)
![Dataset](https://img.shields.io/badge/Data-NFHS--5-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Project Overview

The **Madhya Pradesh Maternal & Child Health (MCH) and Nutrition Analytics Dashboard** is a multi-page Business Intelligence project developed using Microsoft Power BI and district-level data from the **National Family Health Survey (NFHS-5)**.

The project analyzes maternal healthcare access, child malnutrition, anaemia, immunization, women's education, adolescent marriage, and health insurance coverage across 51 districts of Madhya Pradesh.

The objective is to transform public health survey data into interactive, decision-oriented dashboards that help identify regional healthcare disparities, assess social determinants of health, and prioritize districts requiring targeted public health interventions.

### Business Objectives

- Benchmark district-level performance across maternal healthcare and child nutrition indicators.
- Identify geographical disparities in maternal and child health outcomes.
- Examine relationships between women's education, child marriage, adolescent pregnancy, and healthcare access.
- Analyze public versus private institutional delivery and associated out-of-pocket expenditure.
- Develop a DAX-driven district prioritization framework to support evidence-based policy planning.
- Present complex public health indicators through interactive visualizations and district-level drill-through analysis.

---

## 2. Dashboard Architecture

The dashboard consists of **four analytical pages and one hidden district-level drill-through page**.

### Page 1: Executive Overview

**Purpose:** Provide a high-level overview of Madhya Pradesh's maternal and child health status.
## Dashboard Preview
![Executive Overview Dashboard](MP_Health_Analysis_1.png)

### Page 1: Executive Overview
Key visualizations:
- Executive KPI cards displaying 4+ ANC visits, institutional births, under-five stunting, and child anaemia.
- Interactive district-level choropleth map.
- District comparison using composite vulnerability and priority categories.
- Interactive district slicer.
- Navigation buttons connecting all analytical pages.

### Page 2: Maternal Continuum of Care

**Purpose:** Evaluate maternal healthcare utilization, service delivery gaps, and financial protection.
![Executive Overview Dashboard](MP_Health_Analysis_2.png)
Key visualizations:
- Maternal healthcare continuum:
  - First-trimester ANC registration.
  - Four or more ANC visits.
  - IFA consumption for 180+ days.
  - Institutional deliveries.
  - Postnatal care.
- Public versus private institutional delivery comparison.
- District-wise out-of-pocket delivery expenditure.
- Secondary-axis combination chart to compare healthcare utilization (%) with expenditure (₹).

**Analytical focus:** Identify districts experiencing gaps in maternal healthcare utilization and higher financial burdens associated with private healthcare services.

### Page 3: Child Nutrition and Healthcare

**Purpose:** Monitor child malnutrition, anaemia, immunization, and essential healthcare interventions.
![Executive Overview Dashboard](MP_Health_Analysis_3.png)
Key visualizations:
- Under-five stunting.
- Under-five wasting.
- Severe wasting.
- Child anaemia (6–59 months).
- ORS treatment for childhood diarrhoea.
- Zinc co-treatment coverage.
- Full immunization and basic vaccination benchmarks.

**Analytical focus:** Compare nutritional vulnerabilities with preventive and clinical healthcare interventions to identify areas requiring improved nutrition and child healthcare services.

### Page 4: Socio-Demographic Drivers and Policy Insights

**Purpose:** Explore relationships between social determinants and maternal and child health outcomes.
![Executive Overview Dashboard](MP_Health_Analysis_4.png)
Key visualizations:

**1. Socio-Demographic KPI Cards**

- Women with 10+ years of schooling.
- Child marriage (women married before age 18).
- Teen pregnancy (15–19 years).
- Health insurance coverage.

**2. District-Level Correlation Analysis**

Scatter plot comparing:
- X-axis: Women with 10+ years of schooling (%).
- Y-axis: Child marriage before age 18 (%).
- District-level observations.
- State-average reference lines.

The visualization helps investigate the relationship between female education and child marriage across districts.

**3. Key Influencers Visual**

Power BI Key Influencers visual to explore factors associated with variations in:
- Child anaemia.
- Four or more ANC visits.

**4. Strategic Policy Action Matrix**

A conditional-formatting matrix that assigns automated district priority categories:

| Priority | Policy Interpretation |
|---|---|
| P1 | High-priority intervention |
| P2 | Targeted public health intervention |
| P3 | Routine monitoring and best-practice scaling |

### Hidden Page: District Profile

**Purpose:** Provide a detailed district-level health and nutrition scorecard.

Features:
- Right-click district selection.
- Drill-through functionality from maps, scatter plots, and matrices.
- District-specific maternal healthcare indicators.
- Child nutrition and anaemia indicators.
- Socio-demographic indicators.
- Policy priority classification.

---

## 3. Technology Stack

| Technology | Application |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and policy prioritization |
| Data Modeling | Relationship management and analytical structure |
| NFHS-5 | Primary public health dataset |
| Power BI Key Influencers | Exploratory driver analysis |
| Conditional Formatting | District-level risk classification |

**Core Skills Demonstrated:**

- Healthcare Data Analytics
- Business Intelligence
- Data Visualization
- DAX Measures and Calculated Logic
- Data Cleaning and Transformation
- Statistical Correlation Analysis
- KPI Development
- Interactive Dashboard Design
- Drill-Through and Cross-Filtering
- Public Health Data Interpretation

---

## 4. Data Model and Indicators

**Dataset:** `MP_MCH_Analysis_Ready`

**Geographical coverage:** 51 districts of Madhya Pradesh.

**Data grain:** One record per district.

The dataset uses standardized indicator prefixes to organize the analytical variables.

| Prefix | Indicator Category |
|---|---|
| ANC_ | Antenatal and maternal healthcare |
| Child_ | Child nutrition, anaemia, and healthcare |
| Women_ | Women's education and socio-demographic indicators |
| OOP_ | Out-of-pocket healthcare expenditure |
| Health_ | Health insurance coverage |

### Major Indicators

**Maternal Healthcare**
- First-trimester registration.
- Four or more ANC visits.
- IFA consumption for 180+ days.
- Institutional delivery.
- Postnatal care.
- Public and private facility delivery.
- Average out-of-pocket delivery expenditure.

**Child Health and Nutrition**
- Under-five stunting.
- Under-five wasting.
- Severe wasting.
- Child anaemia (6–59 months).
- ORS treatment.
- Zinc co-treatment.
- Full immunization.

**Socio-Demographic Indicators**
- Women's schooling (10+ years).
- Child marriage (before 18 years).
- Teen pregnancy (15–19 years).
- Health insurance coverage.

---

## 5. DAX Measures and Analytical Logic

### A. Formatted KPI Measures

**Women with 10+ Years of Schooling**

```dax
KPI Women Schooling =
FORMAT(
    AVERAGE(
        MP_MCH_Analysis_Ready[Women_10Plus_Schooling_Pct]
    ),
    "0.0"
) & "%"
```

**Child Marriage**

```dax
KPI Child Marriage =
FORMAT(
    AVERAGE(
        MP_MCH_Analysis_Ready[Child_Marriage_Under18_Pct]
    ),
    "0.0"
) & "%"
```

**Teen Pregnancy**

```dax
KPI Teen Pregnancy =
FORMAT(
    AVERAGE(
        MP_MCH_Analysis_Ready[Teen_Pregnancy_15_19_Pct]
    ),
    "0.0"
) & "%"
```

**Health Insurance Coverage**

```dax
KPI Health Insurance =
FORMAT(
    AVERAGE(
        MP_MCH_Analysis_Ready[Health_Insurance_Pct]
    ),
    "0.0"
) & "%"
```

### B. Automated District Policy Recommendation Engine

A DAX-based prioritization framework was developed to assign policy recommendations based on district-level indicators.

```dax
Primary Policy Action =
VAR Schooling =
    AVERAGE(
        'MP_MCH_Analysis_Ready'[Women_10Plus_Schooling_Pct]
    )

VAR ChildMarriage =
    AVERAGE(
        'MP_MCH_Analysis_Ready'[Child_Marriage_Under18_Pct]
    )

VAR Insurance =
    AVERAGE(
        'MP_MCH_Analysis_Ready'[Health_Insurance_Pct]
    )

VAR Stunting =
    AVERAGE(
        'MP_MCH_Analysis_Ready'[Stunting_U5_Pct]
    )

RETURN
SWITCH(
    TRUE(),

    ChildMarriage >= 30 && Schooling < 22,
    "P1: Adolescent Retention & Anti-Child Marriage Drive",

    Insurance < 30,
    "P1: PM-JAY / Ayushman Enrolment & OOP Financial Shield",

    Stunting >= 40,
    "P2: POSHAN 2.0 Intensive Nutrition & WASH Convergence",

    "P3: Routine Monitoring & Best-Practice Scaling"
)
```

**Policy interpretation:**

- P1: Prioritize districts with high child marriage, low women's schooling, or inadequate health insurance coverage.
- P2: Focus on districts with elevated child stunting.
- P3: Continue routine monitoring and scale effective practices.

*Note: These thresholds and recommendations are project-defined analytical rules, not official government risk classifications.*

---

## 6. Key Analytical Findings

The following observations were explored through district-level visualizations and comparisons.

### 1. Women's Education and Child Marriage

The district-level scatter plot indicates an inverse relationship between women's educational attainment and child marriage.

Districts with lower female schooling, including Sheopur, Jhabua, and Rajgarh, show comparatively higher child marriage prevalence, while districts such as Bhopal and Balaghat demonstrate lower prevalence.

**Public health implication:** Strengthening girls' secondary education, school retention, and adolescent awareness programs can be important components of child marriage prevention strategies.

### 2. Urban Outlier Analysis

Indore demonstrates comparatively high female educational attainment, yet its child marriage indicator remains higher than some other districts with lower educational attainment.

**Public health implication:** Educational attainment alone may not explain all district-level differences. Migration, socioeconomic conditions, and intra-district inequalities should also be investigated.

### 3. Financial Protection and Healthcare Expenditure

District-level comparisons of health insurance coverage, institutional delivery patterns, and out-of-pocket expenditure help identify potential financial protection gaps.

**Public health implication:** Strengthening awareness and enrollment under schemes such as Ayushman Bharat PM-JAY and improving access to eligible maternal healthcare entitlements can support financial protection.

### 4. ORS and Zinc Treatment Gap

The comparison between ORS utilization and zinc co-treatment highlights differences in the adoption of essential diarrhoea management interventions.

**Public health implication:** Improving awareness among ASHA and ANM workers and strengthening the availability and use of ORS and zinc can support better childhood diarrhoea management.

*Analytical note: District-level associations are exploratory and do not establish causation. District averages may also conceal differences within districts.*

---

## 7. Technical Challenges and Solutions

During dashboard development, several practical Power BI challenges were addressed.

### Challenge 1: Mixed-Scale Visual Distortion

**Problem:** Combining out-of-pocket expenditure (₹) with healthcare indicators (%) caused percentage values to appear compressed because the two measures have different scales.

**Solution:**
- Used a Line and Stacked Column Chart.
- Configured a secondary Y-axis for expenditure.
- Maintained the primary percentage axis within a 0–100% range.

**Learning:** Handling multiple measurement scales in a single analytical visualization.

### Challenge 2: Misleading Pie-Chart Proportions

**Problem:** Independent prevalence indicators such as anaemia, stunting, and wasting do not represent parts of a common whole and therefore should not be presented as pie-chart proportions.

**Solution:**
- Replaced pie charts with clustered bar and column charts.
- Applied semantic color coding.
- Added direct data labels for easier comparison.

**Learning:** Selecting appropriate visualizations based on the statistical meaning of the underlying data.

### Challenge 3: Scatter Plot Cross-Filtering

**Problem:** Applying the global district slicer to the correlation scatter plot reduced the visualization to a single district observation.

**Solution:**
- Used Power BI's Edit Interactions functionality.
- Disabled the district slicer's interaction with the correlation scatter plot.
- Retained slicer functionality for other dashboard visuals.

**Learning:** Managing visual interactions to preserve analytical context while maintaining dashboard interactivity.

### Challenge 4: District-Level Policy Prioritization

**Problem:** Comparing multiple health and socio-demographic indicators manually makes district-level prioritization difficult.

**Solution:**
- Developed a DAX-based conditional recommendation engine.
- Created P1, P2, and P3 priority classifications.
- Used conditional formatting to communicate intervention priorities.

**Learning:** Translating healthcare indicators into actionable, rule-based analytical outputs.

---

## 8. Potential Public Health Applications

The dashboard can support exploratory decision-making in the following areas:

- Identifying districts requiring stronger maternal healthcare interventions.
- Monitoring child nutrition and anaemia burdens.
- Understanding the relationship between education and adolescent health.
- Examining district-level healthcare expenditure disparities.
- Supporting evidence-based prioritization of nutrition and maternal health programs.
- Identifying geographical gaps in healthcare coverage.

The dashboard is intended as a public health analytics and decision-support prototype, not a substitute for official government monitoring systems or clinical decision-making.

---

## 9. How to Run the Project
1. Clone or download this GitHub repository.
2. Download the Power BI file: `MP_MCH_Dashboard.pbix`.
3. Install Microsoft Power BI Desktop.
4. Open the `.pbix` file.
5. Navigate through the four analytical pages using the dashboard navigation buttons.
6. Use district slicers to explore geographical differences.
7. Right-click a district and select **Drill through → District Profile** to view its detailed scorecard.

---

## 10. Data Source and References
Download Interactive Power BI Report (mp_child_maternal_analysis.pbit) | View Cleaned NFHS-5 Dataset (MP_MCH_Analysis_Ready.csv)
**Primary Data Source:**

National Family Health Survey (NFHS-5), 2019–21.

Ministry of Health and Family Welfare, Government of India.

International Institute for Population Sciences (IIPS), Mumbai.

- [NFHS Official Website](https://rchiips.org/nfhs/)
- [NFHS-5 India Report](https://rchiips.org/nfhs/NFHS-5Reports/NFHS-5_INDIA_REPORT.pdf)
- [Ministry of Health and Family Welfare](https://mohfw.gov.in/)

District-level indicators were used to construct the analytical dataset for Madhya Pradesh.

---

## 11. Project Outcome

This project demonstrates the application of Business Intelligence and data analytics to real-world public health challenges.

By integrating maternal healthcare, child nutrition, financial protection, and socio-demographic indicators into an interactive Power BI environment, the project transforms district-level survey data into accessible analytical insights.

**Key Deliverables:**
- Four interactive analytical dashboard pages.
- One hidden district-level drill-through page.
- District-level maternal and child health benchmarking.
- DAX-based KPI calculations.
- Automated policy prioritization framework.
- Socio-demographic correlation analysis.
- Interactive geographical and comparative visualizations.

---

## 12. Author

**Ayush Tiwari**

B.Tech – Bioengineering  
VIT Bhopal University

**Areas of Interest:**
- Healthcare Analytics
- Bioinformatics
- Public Health Data Analysis
- Business Intelligence
- Data Visualization
- Biotechnology and Data Science

---

*Developed as an independent portfolio project using publicly available NFHS-5 data and Microsoft Power BI.*
