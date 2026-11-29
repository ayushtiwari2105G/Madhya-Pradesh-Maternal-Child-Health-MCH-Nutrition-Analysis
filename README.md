# <div align="center">🇮🇳 Madhya Pradesh Maternal & Child Health (MCH) and Nutrition Analytics Dashboard | NFHS-5</div>

<div align="center">

### Transforming Public Health Data into District-Level Insights

**An Interactive Business Intelligence Project | Madhya Pradesh, India**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-2874A6?style=flat-square)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-2176AE?style=flat-square)
![NFHS-5](https://img.shields.io/badge/Data-NFHS--5-238636?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Public%20Health%20Analytics-8E44AD?style=flat-square)

**51 Districts | 4 Analytical Dashboards | 1 District-Level Drill-through Page**

---

## 📌 PROJECT OVERVIEW

The **Madhya Pradesh Maternal & Child Health (MCH) and Nutrition Analytics Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI and district-level data from the National Family Health Survey (NFHS-5), 2019–21.

The project integrates multiple dimensions of public health, including maternal healthcare access, child nutrition, anaemia, immunization, women's education, adolescent marriage and health insurance coverage.

The objective is to transform complex survey indicators into meaningful visual insights, identify geographical disparities and develop a district-level intervention prioritization framework.

**The project is designed as a data-driven public health decision-support and analytical prototype.**

---

## 🎯 PROJECT OBJECTIVES

| Objective | Analytical Focus |
|:---:|---|
| 01 | Evaluate maternal healthcare performance across 51 districts. |
| 02 | Examine gaps across the maternal continuum of care. |
| 03 | Analyse child malnutrition, anaemia and immunization indicators. |
| 04 | Investigate relationships between women's education and child marriage. |
| 05 | Compare public and private institutional delivery patterns and expenditure. |
| 06 | Develop a DAX-based district prioritization framework. |
| 07 | Support exploratory, evidence-based public health planning. |

---

## 📊 DASHBOARD AT A GLANCE

| Parameter | Details |
|:---:|:---:|
| Geographical Coverage | 51 Districts of Madhya Pradesh |
| Data Source | NFHS-5 (2019–21) |
| Analytical Pages | 4 |
| Drill-through Page | 1 Hidden District Profile Page |
| BI Platform | Microsoft Power BI |
| Data Transformation | Power Query |
| Analytical Language | DAX |
| Domain | Maternal, Child Health & Nutrition |

---

# 📈 DASHBOARD SHOWCASE

## 01 | EXECUTIVE OVERVIEW

### Maternal & Child Health: State-Level Performance and District Benchmarking

<img src="MP_Health_Analysis_1.png" width="100%" alt="Executive Overview Dashboard"/>

**STATE-LEVEL KEY PERFORMANCE INDICATORS**

| Indicator | State-Level Value |
|:---:|:---:|
| Composite MCH Score | **51.13** |
| Institutional Births | **90.7%** |
| 4+ ANC Visits | **57.8%** |
| Child Stunting (Under 5) | **35.4%** |
| Child Wasting (Under 5) | **19.3%** |
| Child Anaemia | **71.7%** |

**ANALYTICAL PURPOSE**

Identify geographical variations and establish a comparative baseline for maternal and child health performance.

---

## 02 | MATERNAL CONTINUUM OF CARE

### Maternal Healthcare Utilization, Service Delivery and Financial Protection

<img src="MP_Health_Analysis_2.png" width="100%" alt="Maternal Continuum of Care Dashboard"/>

**STATE-LEVEL KEY PERFORMANCE INDICATORS**

| Indicator | State-Level Value |
|:---:|:---:|
| First Trimester ANC | **75.7%** |
| IFA Consumption – 180 Days | **32.5%** |
| 4+ ANC Visits | **57.8%** |
| Maternal PNC | **83.8%** |

**ANALYTICAL PURPOSE**

Explore gaps in maternal healthcare utilization and variations in financial expenditure associated with delivery services.

---

## 03 | CHILD NUTRITION, ANAEMIA & IMMUNIZATION

### District-Level Nutritional Vulnerability and Child Healthcare Benchmarks

<img src="MP_Health_Analysis_3.png" width="100%" alt="Child Nutrition and Anaemia Dashboard"/>

**STATE-LEVEL KEY PERFORMANCE INDICATORS**

| Indicator | State-Level Value |
|:---:|:---:|
| Child Stunting (Under 5) | **35.4%** |
| Child Wasting (Under 5) | **19.3%** |
| Child Anaemia | **71.7%** |
| Full Vaccination | **78.9%** |

**ANALYTICAL PURPOSE**

Examine the distribution of childhood nutritional challenges and compare districts on preventive and essential child healthcare indicators.

---

## 04 | SOCIO-DEMOGRAPHIC DRIVERS & STRATEGIC POLICY ACTION

### Understanding the Relationship Between Social Development and Public Health

<img src="MP_Health_Analysis_4.png" width="100%" alt="Socio-Demographic Analysis Dashboard"/>

**STATE-LEVEL KEY PERFORMANCE INDICATORS**

| Indicator | State-Level Value |
|:---:|:---:|
| Women with 10+ Years of Schooling | **27.9%** |
| Child Marriage (Below 18 Years) | **23.2%** |
| Teen Pregnancy (15–19 Years) | **5.2%** |
| Health Insurance Coverage | **38.5%** |

**ANALYTICAL PURPOSE**

Explore how women's education, social conditions and healthcare access vary across districts and relate to selected public health indicators.

---

## 🧠 DISTRICT-LEVEL INTERVENTION PRIORITIZATION

An important component of the project is a DAX-based rule-driven prioritization framework.

The framework assigns districts to three project-defined analytical categories.

| Priority Category | Interpretation |
|:---:|---|
| 🔴 **P1 – High Priority** | Districts flagged for focused intervention. |
| 🟡 **P2 – Targeted Intervention** | Districts requiring specific improvement measures. |
| 🟢 **P3 – Routine Monitoring** | Districts suitable for continued monitoring and best-practice scaling. |


*These categories and thresholds are project-defined analytical rules, not official government classifications.*

---
---

## 💻 DAX & ANALYTICAL IMPLEMENTATION

<div align="left">

The project leverages **Data Analysis Expressions (DAX)** to develop calculated measures, dynamic KPIs, district-level classifications and automated policy recommendations.

### Example: Automated Policy Recommendation Engine

A rule-based DAX measure developed to generate district-level policy recommendations using socio-demographic and health indicators.

**DAX Measure — `Primary Policy Action`**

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

### Other DAX Applications

- Dynamic KPI calculations and percentage formatting.
- District-level performance classification.
- Conditional policy recommendation logic.
- Average-based health indicator measures.
- Interactive measures responding to district slicers and filters.

</div>

---

## 🔍 KEY ANALYTICAL OBSERVATIONS

<div align="left">

### 01. Women's Education and Child Marriage

The district-level scatter plot explores the relationship between women's educational attainment and child marriage prevalence, helping identify districts that may require targeted educational and social interventions.

### 02. District-Level Outliers

Indore emerges as an interesting observation in the women's education versus child marriage comparison, highlighting the importance of examining district-level variations rather than relying exclusively on aggregate statistics.

### 03. Maternal Healthcare and Financial Protection

Public and private institutional delivery patterns, health insurance coverage and out-of-pocket expenditure provide a framework for examining differences in healthcare access and financial protection across districts.

### 04. Child Diarrhoea Management

ORS and zinc treatment indicators enable district-level comparisons of essential childhood diarrhoea-management interventions.

**Analytical Note:** These observations are exploratory and based on district-level aggregate data. Correlation does not establish causation.

</div>

---

## ⚙️ TECHNICAL CHALLENGES & SOLUTIONS

<div align="center">

| Technical Challenge | Implementation / Solution |
|:---|:---|
| Mixed measurement scales | Secondary Y-axis for expenditure and percentage indicators |
| Chart interpretation | Appropriate visualization selection for different health indicators |
| Scatter plot cross-filtering | Power BI Edit Interactions to preserve district-level observations |
| District prioritization | DAX-based conditional recommendation engine |
| Complex district comparisons | Interactive maps, slicers and drill-through analysis |
| Dashboard readability | KPI cards, data labels, conditional formatting and visual hierarchy |

### POWER BI FEATURES APPLIED

`Interactive Slicers` · `Cross-filtering` · `Drill-through` · `Geographical Mapping`

`DAX Measures` · `Power Query` · `Combo Charts` · `Scatter Plots`

`Conditional Formatting` · `Key Influencers`

</div>

---

## 🛠️ TECHNOLOGY STACK

<div align="center">

| Technology | Application |
|:---:|:---|
| **Microsoft Power BI Desktop** | Interactive dashboard development |
| **Power Query** | Data cleaning and transformation |
| **DAX** | KPI calculations and prioritization logic |
| **Microsoft Excel** | Data preparation |
| **NFHS-5** | Primary public health dataset |

### SKILLS DEMONSTRATED

`Healthcare Analytics` · `Business Intelligence` · `Power BI` · `DAX`

`Power Query` · `Data Modeling` · `Data Visualization` · `Public Health Research` · `Exploratory Data Analysis`

</div>

---

## 📂 REPOSITORY STRUCTURE

<div align="left">

```text
MP-Maternal-Child-Health-Analytics/
│
├── README.md
│
├── MP_MCH_Dashboard.pbix
│
├── MP_Health_Analysis_1.png
├── MP_Health_Analysis_2.png
├── MP_Health_Analysis_3.png
├── MP_Health_Analysis_4.png
│
└── data/
    └── README.md
```

</div>

---

## 🚀 HOW TO EXPLORE THE DASHBOARD

**STEP 01** — Download the Power BI report from this repository.

**STEP 02** — Install Microsoft Power BI Desktop.

**STEP 03** — Open the `.pbix` file.

**STEP 04** — Navigate through the four analytical pages.

**STEP 05** — Use district slicers to explore geographical differences.

**STEP 06** — Right-click a district and select **Drill through → District Profile** to inspect its detailed scorecard.

---

## 📚 DATA SOURCE & REFERENCES

**PRIMARY DATA SOURCE**

National Family Health Survey (NFHS-5), 2019–21.

**INSTITUTIONS**

Ministry of Health and Family Welfare, Government of India.

International Institute for Population Sciences (IIPS), Mumbai.

**OFFICIAL REFERENCES**

- [NFHS Official Website](https://rchiips.org/nfhs/)
- [NFHS-5 India Report](https://rchiips.org/nfhs/NFHS-5Reports/NFHS-5_INDIA_REPORT.pdf)
- [Ministry of Health and Family Welfare](https://mohfw.gov.in/)

**DATASET:** `MP_MCH_Analysis_Ready`

**GEOGRAPHICAL COVERAGE:** 51 Districts of Madhya Pradesh.

*The analysis uses prepared district-level indicators derived from NFHS-5. The survey period is 2019–21 and should not be interpreted as real-time health data.*

---

## 📈 PROJECT IMPACT & LEARNING

This project demonstrates how Business Intelligence tools can be applied to biological and public health data to make complex indicators more accessible and interpretable.

Through four interconnected dashboards, the project brings together maternal healthcare, child nutrition, financial protection and socio-demographic dimensions into a unified analytical environment.

### MAJOR DELIVERABLES

| Deliverable | Description |
|:---:|---|
| 4 Analytical Pages | Interactive Power BI dashboards |
| 1 Drill-through Page | District-level detailed profile |
| District Benchmarking | Maternal and child health comparisons |
| DAX Implementation | KPI calculations and prioritization logic |
| Policy Analysis | Rule-based intervention recommendations |
| Data Visualization | Interactive geographical and statistical visuals |

---

<div align="center">

# 👨‍💻 PROJECT AUTHOR

### Ayush Tiwari

**B.Tech. Bioengineering | VIT Bhopal University**

Interested in Healthcare Analytics, Biotechnology, Bioinformatics and Business Intelligence.

---

**Turning Public Health Data into Meaningful Insights.**

*Independent Portfolio Project*

**Microsoft Power BI | NFHS-5 (2019–21)**

</div>
