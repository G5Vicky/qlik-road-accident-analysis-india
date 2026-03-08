# 🚦 Road Accident Analysis in India — Qlik Cloud Analytics

> **Virtual Internship Project** | Business Analytics using Qlik Cloud  
> **Dataset:** Road Accidents in India (2019) | **Source:** Kaggle  
> **Tool Used:** Qlik Sense (Qlik Cloud)

---

## 📌 Project Overview

India faces one of the most severe road safety crises globally, with thousands of accidents occurring annually across all states and Union Territories. This project leverages **Qlik Cloud's Business Analytics** platform to analyze road accident patterns, uncover key risk factors, and derive actionable insights for policymakers, traffic authorities, and infrastructure planners.

The analysis covers **37 States/UTs** across **9 datasets**, examining accidents by traffic control type, weather conditions, age group, gender, vehicle type, and cause of accident.

---

## 🎯 Objectives

- Identify which states/UTs face the highest road accident fatalities
- Analyze the influence of weather conditions on road accidents
- Study the demographic profile (age & gender) of accident victims
- Investigate how traffic control types affect accident severity
- Examine causes of accidents (over-speeding, drunken driving, etc.)
- Build interactive dashboards and data stories using Qlik Sense

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Qlik Cloud (Qlik Sense)** | Data visualization & dashboard creation |
| **Qlik Data Load Editor** | Data ingestion, transformation & association |
| **CSV / Kaggle Dataset** | Source data for all analyses |
| **Qlik Storytelling** | Narrative-based data story presentation |

---

## 📁 Repository Structure

```
qlik-road-accident-analysis/
│
├── 📂 data/                        # Raw CSV datasets (2019 Road Accident data)
│   ├── RA2019_A24.csv             # Accidents by Traffic Control Type
│   ├── RA2019_A25.csv             # Accidents by Weather Conditions
│   ├── RA2019_A26.csv             # Accidents by Road User Type
│   ├── RA2019_A29.csv             # Victims by Gender & Road User
│   ├── RA2019_A29a.csv            # Accidents by Vehicle Type
│   ├── RA2019_A29c.csv            # Fatalities by Vehicle Type
│   ├── RA2019_A32.csv             # Victims by Age Group & Gender
│   ├── RA2019_A33.csv             # Fatalities by Age Group & Gender
│   └── RA2019_A35.csv             # Accidents by Cause (Over-speeding, etc.)
│
├── 📂 reports/                     # Project documentation & analysis reports
│   ├── project_report.pdf         # Full internship project report
│   └── qlik_analysis_report.pdf   # Visualization findings & Q&A analysis
│
├── 📂 screenshots/                 # Dashboard & chart screenshots from Qlik
│   └── (Add your Qlik dashboard screenshots here)
│
├── 📂 docs/                        # Supporting documentation
│   └── data_dictionary.md         # Column descriptions for all datasets
│
├── README.md                       # You are here
├── .gitignore                      # Files to exclude from version control
└── LICENSE                         # MIT License
```

---

## 📊 Datasets Description

| File | Rows | Description |
|------|------|-------------|
| `RA2019_A24.csv` | 37 | Accidents by traffic control type (traffic lights, stop signs, etc.) |
| `RA2019_A25.csv` | 37 | Accidents under different weather conditions (sunny, rainy, foggy) |
| `RA2019_A26.csv` | 37 | Accidents involving different road user types (pedestrians, cyclists) |
| `RA2019_A29.csv` | 37 | Victim demographics by gender across road user categories |
| `RA2019_A29a.csv` | 37 | Accidents broken down by vehicle type |
| `RA2019_A29c.csv` | 37 | Fatalities broken down by vehicle type |
| `RA2019_A32.csv` | 37 | Accident victims grouped by age and gender |
| `RA2019_A33.csv` | 37 | Fatalities grouped by age and gender |
| `RA2019_A35.csv` | 37 | Accidents by cause (over-speeding, drunken driving, etc.) |

---

## 🔍 Key Analysis Questions Answered

1. **Are male road users more likely to be killed than female road users in each state/UT?**  
   → Scatter plot reveals higher male fatalities across most states; Uttarakhand, West Bengal & Maharashtra show notable numbers.

2. **What is the distribution of road fatalities by age and gender in each state/UT?**  
   → State-wise map visualization reveals northern/central states have higher reporting gaps and fatality rates.

3. **What is the distribution of grievous vs. minor injuries across traffic control types?**  
   → Tree map analysis shows uncontrolled intersections account for the majority of severe accidents.

4. **How does fatality risk compare between different age groups and genders?**  
   → Pareto chart shows "Age Not Known - Male" accounts for 400,000+ incidents, highlighting data quality issues.

5. **How do injuries vary across weather conditions?**  
   → Box plot analysis: Most accidents occur in clear/sunny weather; foggy conditions have disproportionate severity.

6. **Which states have the highest fatalities at uncontrolled intersections?**  
   → 184,392 accidents involve cars/LMVs; 92,654 at uncontrolled spots — requiring targeted policy intervention.

7. **What is the impact of drunken driving across age groups?**  
   → Minor injuries dominate but significant outliers exist — alcohol-related accidents have high severity variance.

8. **Which traffic control type is linked to most accidents & fatalities?**  
   → Male fatalities (1,333) far exceed female (546) in pedestrian accidents; UP and West Bengal are high-risk states.

---

## 📈 Visualizations Built in Qlik Sense

- 📍 **Scatter Plot** — Gender-wise accident comparison by state
- 🗺️ **Map Visualization** — State-wise distribution of fatality demographics
- 🌲 **Tree Map** — Vehicle type vs. fatality counts
- 📊 **Bar/Pareto Chart** — Accident causes ranked by frequency
- 📦 **Box Plot** — Injury distribution under drunken driving
- 📉 **Line/Trend Charts** — Temporal and categorical trends
- 🎨 **Interactive Dashboard** — With filters by State, Age, Gender, Cause
- 📖 **Qlik Story** — Narrative walkthrough of key findings

---

## 💡 Key Insights & Recommendations

### 🔴 Critical Findings
- **Uncontrolled intersections** are the deadliest — accounting for the largest share of fatal accidents
- **Over-speeding** is the #1 cause of road accidents across India
- **Males aged 18–35** represent the highest-risk demographic
- **Sunny/Clear weather** sees the most accidents (higher traffic volume)
- **Foggy/Misty** conditions produce proportionally more severe injuries

### ✅ Recommendations
1. **Infrastructure** — Install traffic signals at uncontrolled intersections; improve road signage
2. **Enforcement** — Strengthen speed monitoring and drunk-driving checks
3. **Awareness** — Target campaigns toward young male drivers (18–35 age group)
4. **Data Quality** — Improve age/gender data collection in accident reporting systems
5. **Emergency Response** — Prioritize ambulance coverage in high-accident states (UP, Maharashtra, West Bengal)

---

## 🚀 How to Explore This Project

1. **View the Data** — Open any CSV in the `/data` folder
2. **Read the Report** — See `/reports/project_report.pdf` for full documentation
3. **Explore Qlik Dashboard** — Log into Qlik Cloud and import the datasets to recreate dashboards
4. **View Findings** — See `/reports/qlik_analysis_report.pdf` for visualization-based Q&A

---

## 🧠 Skills Demonstrated

- ✅ Business Analytics & Problem Framing
- ✅ Data Ingestion & Transformation in Qlik Cloud
- ✅ Data Association across multiple tables
- ✅ Dashboard Design & Interactive Filtering
- ✅ Data Storytelling (Qlik Stories)
- ✅ Insight Generation & Recommendations
- ✅ Working with Government/Open datasets

---

## 📜 Internship Details

| Field | Details |
|-------|---------|
| **Internship Type** | Virtual Internship |
| **Project ID** | SI-455-1717145793 |
| **Domain** | Business Analytics / Data Analytics |
| **Platform** | Qlik Cloud (Qlik Sense) |
| **Dataset Year** | 2019 |
| **Data Source** | [Kaggle - Road Accidents in India](https://www.kaggle.com/datasets/aryakittukrishnasai/road-accidents-in-india) |

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Connect

If you found this project useful or want to discuss data analytics, feel free to connect!

> ⭐ **Star this repo** if you found the analysis helpful!
