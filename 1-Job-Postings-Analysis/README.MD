# Data & Business Analytics Job Market — Power BI Portfolio Project

An end-to-end interactive Power BI dashboard analyzing **200 job postings** across **74 companies** and **4 major Malaysian job platforms** (Indeed, Hiredly, JobStreet, and LinkedIn) within the **Data & Business Analytics** domain over an 11-week collection period (September – November 2026).

---

## Project Overview

This report helps job seekers, career advisors, and market analysts answer three core questions:
1. **Market Overview:** Which platforms drive the highest volume of Data & Business Analytics opportunities, and when do employers post most actively?
2. **Skills & Tools Demand:** Which technical and analytical tools appear most frequently across job listings, and how do skill requirements differ by platform?
3. **Employer & Job Explorer:** Which companies are hiring the most talent in this field, and how can candidates filter directly to active job links?

---

## Dashboard Previews

### 1. Market Overview & Hiring Trends
![Market Overview](Images\Page_1.png) 
*Tracks overall market volume (**200** total jobs, **74** companies, **5.3** average skills per job), weekly posting momentum, platform distribution, and day-of-week hiring patterns.*

### 2. In-Demand Skills & Tools Analysis
![Skills & Tool Demand](Images\Page_2.png)
*Highlights **1.1K** total skill mentions across postings, ranking the top requested tools (**Excel** leading at **50%** of postings) alongside weekly trend lines and a platform-by-skill breakdown matrix.*

### 3. Employer & Job Explorer
![Employer & Job Explorer](Images\Page_3.png)
*Provides interactive filtering by **Platform**, **Company**, and **Skills**, pairing a Top Hiring Companies ranking with a searchable **Job Listings** directory featuring direct clickable application URLs.*

---

## Key Analytical Insights

* **Platform Dominance:** **Indeed** accounts for the largest share of listings at **44%** (88 postings), followed by **Hiredly** at **33%** (66 postings), while **JobStreet** and **LinkedIn** each represent **11.5%** (23 postings each).
* **Peak Hiring Days & Weekly Surge:** Postings peak mid-week on **Wednesday (42)**, **Tuesday (41)**, and **Thursday (38)**, dropping sharply over the weekend (**13** on Saturday, **17** on Sunday). Weekly volume peaked during the week of **20 Sep** with **51** postings.
* **Core Technical & Analytical Stack:** **Excel** is required in **50%** of all job postings, followed by **SQL (28%)**, **Power BI (25%)**, **Python (19%)**, and **Requirements Gathering (16%)**.
* **Platform Skill Specialization:** **Indeed** leads in Excel (**45** mentions) and Requirements Gathering (**14**), **Hiredly** leads in Power BI (**37**) and SQL (**23**), and **LinkedIn** shows strong demand for Python (**17**)[cite: 7].
* **Top Recruiting Employers:** **Hilti** leads recruitment with **25** postings, followed by **Nvidia (8)**, **TikTok (8)**, and **Versa Asia (7)**].

---

## Data Cleaning & ETL (Power Query)

![Power Query ETL](Images\Power_query.png)

Raw weekly job scraping files were cleaned and transformed in **Power Query** using a structured pipeline[cite: 9]:
* **Consolidation & Filtering:** Combined weekly collection extracts, expanded nested records (`Expanded CleanData`), removed unused columns, and filtered out invalid or blank rows.
* **Standardization:** Trimmed whitespace (`Trimmed Text`), standardized column naming conventions (`Date_Posted`, `Company_Name`, `Job_Link`), and enforced strict data types (Whole Number for `Job_Id`, Date for `Date_Posted`, Text for categorical fields).
* **Normalization:** Split multi-value skill strings per job posting into a dedicated bridge table (`Fact_JobSkills`) and generated clean, deduplicated dimension tables (`Dim_Company`, `Dim_Platform`, `Dim_Date`).

---

## Data Modeling (Star Schema)

![Star Schema Data Model](Images\Star_Schema.png)

The report is built on a clean **Star Schema** optimized for accurate filtering and fast DAX evaluation:
* **Fact Tables:** `Fact_JobPostings` (job-level metadata and links) and `Fact_JobSkills` (many-to-many bridge linking `Job_Id` to individual `Tools_&_Skills`).
* **Dimension Tables:** `Dim_Date`, `Dim_Company`, and `Dim_Platform` connected via `1`-to-`*` single-direction relationships (with bi-directional cross-filtering enabled between `Fact_JobPostings` and `Fact_JobSkills`).
* **DAX Measures Table:** Dedicated `Measures (2)` folder housing explicit calculations (`Total Jobs`, `Total Companies`, `Skill Mentions`, `% of Jobs Requiring Skill`, `AVG Skill Per Job`, `Top Platform`, and `Top Skill`).

---

## Tools Used
* **Power BI Desktop** (Data Modeling, DAX, Interactive Visuals, Page Navigator & Bookmarks)[cite: 5, 6]
**Power Query** (ETL, Data Cleaning & Normalization)[cite: 9]
* **Canva** (1920 × 1080 Full HD Dashboard Canvas & Sidebar Layout Design)