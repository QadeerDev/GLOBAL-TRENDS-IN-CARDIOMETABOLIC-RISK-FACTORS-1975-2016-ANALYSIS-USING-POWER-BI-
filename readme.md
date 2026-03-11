# 🫀 Global Trends in Cardiometabolic Risk Factors (1975–2016) — Interactive Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Data Source](https://img.shields.io/badge/Data-WHO%20Global%20Health-green.svg)
![Coverage](https://img.shields.io/badge/Countries-200-orange.svg)
![Period](https://img.shields.io/badge/Period-1975–2016-lightblue.svg)
![Indicators](https://img.shields.io/badge/Indicators-3-red.svg)

A fully interactive **Power BI dashboard** that visualizes 40+ years of global cardiometabolic health data across **200 countries**. The report tracks the prevalence of three major risk indicators — **Raised Blood Pressure**, **Obesity (BMI ≥ 30)**, and **Diabetes** — broken down by country, continent, sex, and year. It is structured across **5 report pages**, each designed to answer a different analytical question from global trends down to country-level deep dives and policy insights.

---

## 📸 Dashboard Preview

### Page 1 — Global Health Overview
![Global Health Overview](Dashboard%20Images/01.jpg)

### Page 2 — Comparative Analysis of Cardiometabolic Indicators
![Comparative Analysis](Dashboard%20Images/04.jpg)

### Page 3 — Country Deep Dive Analysis
![Country Deep Dive](Dashboard%20Images/07.jpg)

### Page 4 — Strategic Insights & Policy Implications
![Strategic Insights](Dashboard%20Images/10.jpg)

### Page 5 — Country Risk Breakdown
![Country Risk Breakdown](Dashboard%20Images/13.jpg)

---

## ✨ Dashboard Pages & Features

### 📊 Page 1 — Global Health Overview
A high-level executive summary of all three cardiometabolic indicators at the global level.

- **KPI Cards**: Latest Year (2016), Global Average (0.17), Highest Prevalence (0.38), Highest Prevalence Country (Nauru), Total Countries Covered (200)
- **Line Chart**: Average prevalence trend by year and indicator (1975–2016) — shows Raised Blood Pressure declining while Obesity rises sharply
- **Clustered Bar Chart**: Top 10 countries by average prevalence — Nauru, American Samoa, Cook Islands lead globally
- **Donut Chart**: Total average prevalence split by sex — Men (51.6%) vs Women (48.4%)
- **Stacked Column Chart**: Cardiometabolic risk by continent — compares all 3 indicators across Oceania, Europe, South America, North America, Asia, Africa
- **Slicers**: Filter by Indicator and Year

### 🔬 Page 2 — Comparative Analysis of Cardiometabolic Indicators
Cross-indicator correlation and combined risk analysis.

- **Bubble Scatter Chart — Obesity vs Diabetes** (bubble size = Blood Pressure): Reveals co-occurrence patterns of metabolic conditions across countries
- **Bubble Scatter Chart — Obesity vs Blood Pressure** (bubble size = Diabetes): Highlights divergent risk profiles across high-burden nations
- **Bar Chart**: Top 10 countries by Combined High Risk score — Nauru (1.13) and American Samoa (1.08) are the most at-risk nations globally
- **Slicers**: Filter by Year and Sex

### 🌍 Page 3 — Country Deep Dive Analysis
Drill into individual country performance over time with gender-disaggregated analysis.

- **KPI Cards**: Gender Gap Absolute, Highest Country Rank, Highest Country Prevalence
- **Line Chart — Avg Prevalence by Year and Sex**: Tracks male vs female divergence over time per selected country and indicator
- **Line Chart — Gender Gap Over Time**: Measures the male–female gap with an annotation that positive values indicate higher male prevalence
- **Clustered Column Chart — Disease Composition Across Gender**: Side-by-side comparison of Raised Blood Pressure, Obesity, and Diabetes between men and women
- **Slicers**: Filter by Indicator and Country

### 📈 Page 4 — Strategic Insights & Policy Implications
Trend intelligence for policy planning and comparative ranking of nations.

- **Line Chart — Top 3 Countries' Yearly Rank Trend**: Tracks ranking movements of South Korea, Sri Lanka, and Vietnam over 40 years (lower rank = higher prevalence)
- **Treemap — Top 3 Countries by Average Prevalence (Indicator-wise)**: Nauru, American Samoa, and Cook Islands dominate across Obesity and Raised Blood Pressure; Nauru and American Samoa lead in Diabetes
- **Slicers**: Filter by Indicator and Year

### 🗺️ Page 5 — Country Risk Breakdown
Year-specific risk identification and gender-wise disease distribution.

- **Bar Chart — Top High-Risk Countries Above Global Average**: Highlights all countries exceeding the global average prevalence threshold for the selected year
- **KPI Card — Highest Risk Indicator**: Displays the dominant risk indicator (Raised Blood Pressure)
- **Pie Chart — Disease Prevalence Among Men by Indicator**: Raised Blood Pressure dominates at 85.73% among men
- **Pie Chart — Disease Prevalence Among Women by Indicator**: Raised Blood Pressure at 72.15% among women, with Obesity at 27.85%
- **Slicers**: Filter by Indicator and Year

---

## 🗂️ Project Structure

```
Capstone Project/
├── Source File/
│   └── Dashboard Heart.pbix          # Main Power BI report file
├── Dataset/
│   └── cw1 -dataset.xlsx             # Source data (3 sheets)
├── Dashboard Images/
│   ├── 01.jpg – 15.jpg               # Dashboard page screenshots
│   ├── Appending All tables into one.jpg
│   ├── Adding New Custom Col.jpg
│   ├── Final Combined Dataset.jpg
│   ├── Measure 01.jpg
│   └── Rename The table.jpg
```

---

## 📦 Dataset

**Source:** WHO Global Health Observatory (NCD Risk Factor Collaboration)

| Sheet | Rows | Columns | Description |
|---|---|---|---|
| Raised Blood Pressure | 16,401 | 4 | Prevalence of raised blood pressure by country, sex, year |
| BMI | 16,801 | 4 | Prevalence of obesity (BMI ≥ 30) by country, sex, year |
| Diabetes | 14,001 | 4 | Age-standardised diabetes prevalence by country, sex, year |

**Common Columns across all sheets:**

| Column | Type | Description |
|---|---|---|
| Country/Region/World | Text | Country name or world/regional aggregate |
| Sex | Text | Men or Women |
| Year | Integer | Year of observation (1975–2016) |
| Prevalence | Decimal | Prevalence rate (0–1 scale) |

**Total records after appending:** ~47,000 rows across all three indicators in a single unified `GlobalHealth` table.

---

## 🔧 Data Transformation (Power Query)

The raw data was prepared using **Power Query Editor** before modelling:

1. **Append Tables**: All three indicator sheets (Raised Blood Pressure, BMI, Diabetes) were appended into a single unified table using the *Three or more tables* append option
2. **Rename Table**: The combined table was renamed to `GlobalHealth` for clarity
3. **Add Custom Column**: An `Indicator` column was added to tag each row with its source indicator name (e.g., "Raised Blood Pressure", "Obesity (BMI ≥30)", "Diabetes")
4. **Standardise Column Names**: Prevalence column names were unified into a single `Prevalence` field
5. **Final Combined Dataset**: The resulting clean dataset was used as the single data source for all visuals and DAX measures

---

## 📐 DAX Measures

All calculations were built as DAX measures inside the `GlobalHealth` table:

| Measure | Description |
|---|---|
| `Avg Prevalence` | Average prevalence across filtered context |
| `Global Average` | Overall average prevalence across all countries and years |
| `Highest Country Value` | Maximum average prevalence among all countries |
| `Highest Country Name` | Name of the country with the highest average prevalence |
| `Total Countries` | Count of distinct countries in the dataset |
| `Latest Year` | Most recent year available in the dataset |
| `BP Avg` | Average prevalence filtered to Raised Blood Pressure indicator |
| `Obesity Avg` | Average prevalence filtered to Obesity (BMI ≥30) indicator |
| `Diabetes Avg` | Average prevalence filtered to Diabetes indicator |
| `Men Avg` | Average prevalence for Male sex |
| `Women Avg` | Average prevalence for Female sex |
| `Gender Gap` | Difference between Male and Female average prevalence |
| `Gender Gap Absolute` | Absolute value of the gender gap |
| `Combined Risk` | Sum of BP Avg + Obesity Avg + Diabetes Avg per country |
| `High Risk Flag` | Binary flag identifying countries above global average |
| `Country Rank` | Rank of selected country by average prevalence |
| `Yearly Rank` | Annual rank of each country by prevalence |
| `Highest Indicator` | Indicator with the highest average prevalence in current filter |
| `Prevalence %` | Prevalence formatted as a percentage |
| `Risk Category` | Categorical risk classification based on prevalence thresholds |
| `Selected Indicator Avg` | Average prevalence for the currently selected indicator |

---

## 🚀 How to Open

1. Download and install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
2. Clone or download this repository
3. Open `Source File/Dashboard Heart.pbix` in Power BI Desktop
4. All data is embedded — no additional data connection required
5. Use the slicers on each page to filter by **Indicator**, **Year**, **Country**, and **Sex**

---

## 🔍 Key Findings

- **Raised Blood Pressure** is the dominant cardiometabolic risk globally, consistently the highest-prevalence indicator from 1975 to 2016
- **Obesity has risen sharply** since the 1980s while Raised Blood Pressure has shown a modest decline, suggesting a shifting burden of disease
- **Oceania carries the highest regional burden**, with Nauru (0.38), American Samoa (0.36), and Cook Islands (0.31) as the top three highest-risk nations
- **Men show slightly higher overall prevalence** (51.6%) but women have a growing obesity burden, particularly in Pacific Island nations
- **High-income countries** in Europe and North America show declining blood pressure but rising obesity, reflecting epidemiological transition
- **Combined Risk scoring** reveals that the top 10 high-burden nations are almost exclusively small Pacific Island states and Gulf nations (e.g., Kuwait, Qatar)

---

## 🤝 Contributing

Contributions and suggestions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/your-improvement`)
3. **Commit** your changes (`git commit -m 'Improve X page'`)
4. **Push** to the branch (`git push origin feature/your-improvement`)
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## 🙏 Acknowledgments

- **[NCD Risk Factor Collaboration (NCD-RisC)](http://www.ncdrisc.org/)** — Source of the global cardiometabolic prevalence data
- **[WHO Global Health Observatory](https://www.who.int/data/gho)** — Data dissemination and public health context
- **Microsoft Power BI** — Dashboard development platform

---

<div align="center">

**Built with ❤️ By QadeerDev using Microsoft Power BI**

[⭐ Star this repo](https://github.com/your-username/cardiometabolic-dashboard) • [🐛 Report Bug](https://github.com/your-username/cardiometabolic-dashboard/issues) • [💡 Request Feature](https://github.com/your-username/cardiometabolic-dashboard/issues/new)

</div>
