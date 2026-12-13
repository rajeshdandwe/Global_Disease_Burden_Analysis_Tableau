# 🌍 Global Disease Burden & Health Risk Analysis (1990–2019)

An interactive public health analytics project built in **Tableau Desktop**, exploring global mortality trends, chronic vs. infectious disease burdens, and conflict-related deaths across countries from 1990 to 2019.

## 📊 Key Findings

* **Cardiovascular Diseases Lead Mortality:** Caused **18.55 million deaths** in 2019—nearly **1.84x** more than Neoplasms/Cancers (**10.07 million**).
* **Rapid Rise in Diabetes:** Diabetes deaths more than doubled between 1990 and 2019 (**+134.4%**), outpacing the percentage growth of Cancer (**+75.1%**) and Cardiovascular diseases (**+53.8%**).
* **HIV/AIDS Trajectory:** Peaked in **2004** (1.84 million deaths) before declining to **863,056 deaths** in 2019.
* **Lifestyle Diseases Dominate:** Accounted for **80.6%** (25.55 million) of combined deaths across the three grouped health-risk categories in 2019.
* **Diabetes & Cardiovascular Link:** Country-level 2019 counts show a strong positive correlation ($r \approx +0.84$).
* **Geographic Hotspots (2019):** **India** recorded the highest combined absolute deaths from selected infectious diseases (1.13 million), while **Afghanistan** (24,295) and **Yemen** (13,402) recorded the highest conflict and terrorism deaths.

## 🖥️ Dashboards Overview

The packaged Tableau workbook (`.twbx`) includes **11 worksheets** covering:
1. **Global Disease Burden Dashboard:** Top causes of death, 1990–2019 disease trends, and an interactive world disease map.
2. **Global Violence & Conflict Dashboard:** Breakdown of violence indicators, global conflict map, trend analysis, and dual health-vs-violence burden comparisons.
3. **Health Risk & Correlation Views:** Category comparisons (`Lifestyle`, `Infectious`, `External`), diabetes-cardiovascular scatter plot, and regional infectious disease mapping.

## 🚀 How to Run the Tableau Workbook

This project is saved as a **Tableau Packaged Workbook (`.twbx`)** created in **Tableau Desktop**, meaning the dataset is already embedded inside the file.

### Option 1: Tableau Desktop
1. Download or clone this repository.
2. Double-click the `.twbx` file (`Tableau_PRJ_2_Rajesh-Dandwe_CX-139-JUNE - Evening.twbx`) to open it directly in **Tableau Desktop** (v2020.1 or newer recommended).
3. Use the bottom tabs and dashboard filters (**Year**, **Country**, **Disease**) to explore the data.

### Option 2: Tableau Public (Free)
1. Download and install the free **Tableau Public** desktop app from [public.tableau.com](https://public.tableau.com/) and sign in with a free account.
2. Open the app, click **Open from Computer**, and select the `.twbx` file.
3. *Note:* Tableau Public does not save files locally. If you make edits, save your version online via **File > Save to Tableau Public As...**.

## ⚠️ Data Notes
* Figures represent **absolute death counts**, not age-standardized or per-capita rates.
* The embedded workbook extract (`6,120` rows) differs slightly in schema and row count from the raw reference CSV (`7,273` rows); avoid blending them without aligning country definitions first.

## 👤 Author
**Rajesh Dandwe**