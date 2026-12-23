
# 🛢️ U.S. Crude Oil Production Analysis

> 📊 A data analytics project exploring production trends, regional
> differences, and the geographic concentration of U.S. crude oil
> production using public data from the U.S. Energy Informationf
> Administration (EIA).

**Status:** 🚧 In progress — Phase 6. National production, growth and concentration dashboards completed.

**Industry:** 🛢️ Oil & Gas · Crude oil production  
**Coverage:** 🌎 United States  
**Frequency:** 📅 Monthly  

---

## 🎯 Project Objective

Analyze **how U.S. crude oil production changes over time**, identify
the geographic areas contributing to its growth or decline, and
assess production concentration.

The project will develop a reproducible workflow covering data
acquisition, preparation, SQL analysis, indicator validation, and
reporting in Power BI.

## 🏭 Business Context

An energy analytics team needs to understand **how much production
changes, where those changes originate, and how production is
distributed across producing areas**.

The analysis will support:

- 📈 **Trend monitoring:** tracking production over time.
- 🌎 **Geographic comparisons:** identifying differences between
  producing areas.
- 🔎 **Change attribution:** measuring each area's contribution
  to changes in national production.
- 🏆 **Production rankings:** tracking changes in the relative
  position of producing areas.
- 🛢️ **Concentration analysis:** measuring the share of production
  accounted for by the leading areas.

The results will provide context for monitoring the sector.
Explanations of the underlying causes will require additional evidence.

## ❓ Analytical Questions

| Focus | Question |
|---|---|
| 📈 Trends | How does production change over time? |
| 📉 Changes | Which areas record the largest increases and decreases? |
| 🔎 Contribution | How much does each area contribute to changes in national production? |
| 🏆 Rankings | How do producing areas move up or down the rankings? |
| 🛢️ Concentration | What share of production comes from the leading areas? |

---

## 🌎 Initial Scope

| Dimension | Definition |
|---|---|
| **Activity** | Crude oil production |
| **Country** | United States |
| **Frequency** | Monthly |
| **Geographic coverage** | States and federal offshore areas available in the source |
| **Regional grouping** | Petroleum Administration for Defense Districts (PADDs), following EIA classifications |
| **Analysis period** | January 2010–July 2026 |
| **Original unit** | Thousand barrels per day (monthly average) |
| **Analytical focus** | Trends, growth and decline, contribution, rankings, and concentration |

> 📌 The product definition and its inclusions will be documented
> using the official notes for the selected series. This version
> focuses on crude oil; natural gas is outside its scope.

## 🗃️ Data Source

**U.S. Energy Information Administration (EIA)**

- 🛢️ [Crude Oil Production](https://www.eia.gov/dnav/pet/pet_crd_crpdn_adc_mbblpd_m.htm)
- 🌐 [Petroleum & Other Liquids Data](https://www.eia.gov/petroleum/data.php)
- 📚 [Project Source Register](https://github.com/JuanIgnacioPal/us-crude-oil-production-analysis/blob/main/sources/sources.md)

An unmodified copy of the original file is preserved in data/raw/.
The documentation will record:

- Download date.
- Temporal and geographic coverage.
- Product definition and measurement units.
- Special codes and missing values.
- Applied transformations.
-
---

## ⚙️ Tools and Analytical Workflow

| Tool | Planned Use |
|---|---|
| **Excel and Power Query** | Data inspection, cleaning, and transformation |
| **MySQL Workbench and SQL** | Queries, quality checks, and indicator validation |
| **Power BI and DAX** | Data modeling, measures, and visualizations |
| **GitHub** | Version control, documentation, and publication |

### 🧭 Project Workflow

**EIA Data → Preparation → SQL → KPIs → Power BI → Validation → Findings**

Each phase will be divided into manageable blocks with
**expected outputs and validation checks before proceeding**.

<details>
<summary><strong>📋 Project Phases</strong></summary>

1. **Project definition and organization:** objectives, scope,
   analytical questions, and repository setup.
2. **Data acquisition and cleaning:** original file preservation,
   data preparation, and data dictionary.
3. **SQL analysis:** data loading, quality checks, and exploratory
   analysis.
4. **KPI definition and validation:** formulas, units, and
   aggregation rules.
5. **Data modeling:** tables, calendar, relationships, and model
   validation in Power BI.
6. **Measures and dashboards:** DAX calculations, visualizations,
   and comparison with SQL results.
7. **Data quality audit:** consolidation of checks, reconciliations,
   and limitations.
8. **Publication and project closure:** conclusions, final README,
   dashboard previews, and report demonstration.

Quality checks will take place throughout the project.
Phase 7 will consolidate the supporting evidence.

</details>

## 🧪 Data Quality Principles

| Check | Purpose |
|---|---|
| **Uniqueness** | Verify one observation per period and geographic area in the analytical table |
| **Time coverage** | Detect missing months within the selected period |
| **Special values** | Distinguish zero production from unavailable data and other source codes |
| **Geographic consistency** | Avoid overlapping areas or adding components together with their subtotals |
| **Units and aggregation** | Distinguish monthly volumes from average daily production rates |
| **Reconciliation** | Compare aggregated values with source reference totals |
| **Cross-validation** | Compare Power BI indicators with SQL results |
| **Traceability** | Document transformations, source revisions, and rounding differences |

> 🔎 Daily production rates will not be summed across months as
> though they were monthly volumes. Calculation and aggregation
> rules will be defined before the indicators are built.

---

## 🧪 Data Model Validation

Date and geography dimensions connect to the monthly production
fact table through two active one-to-many relationships,
with single-direction filtering.

| Check | Result |
|---|---:|
| Production records | 8,358 |
| Duplicate month–series records | 0 |
| Unmatched geographic keys | 0 |
| Unmatched dates | 0 |
| Month and geography filtering tests | 4 of 4 passed |

![Unfiltered model-validation page](images/qa_model.png)

<details>
<summary>View model relationships</summary>

![Data model relationships](images/model_relationships.png)

</details>

📁 [Download Power BI file](powerbi/us_crude_oil_production.pbix)

> These checks validate model structure and filtering.
> Reviewed DAX validation cases are documented in
> [Power BI KPI Validation](docs/bi_kpi_validation.md).
> SQL execution confirmation remains tracked separately.

---

## 📊 National Production & Growth Dashboards

Two linked Power BI pages examine U.S. crude oil production:

- **D1A — National production:** monthly production levels and historical trends.
- **D1B — National growth:** year-over-year growth and contraction.

The reporting-month selector updates the headline cards.
Historical charts retain their time series for context.

### July 2026 Snapshot

| Indicator | Result |
|---|---:|
| U.S. production | 13,948 kbpd |
| Month-over-month change | +104 kbpd |
| Year-over-year growth | +1.63% |
| YTD year-over-year growth | +1.98% |

*kbpd = thousand barrels per day. YTD growth compares
day-weighted averages for January–July in both years.*

### National Production

![National production dashboard — June 2026](images/d1a_national_production.png)

<details>
<summary><strong>View the national growth dashboard</strong></summary>

![National growth dashboard — June 2026](images/d1b_national_growth.png)

</details>

**Validation:** numerical checkpoints match independent CSV
recalculations. Navigation and chart exploration were reviewed;
final adjustments and interaction checks were confirmed by
the report author.

📄 [Dashboard validation and evidence](docs/bi_national_trends_validation.md)

---

### Production concentration

In July 2026, the five leading areas produced **11,831 of 13,948 kbpd** in the U.S. (**84.82%**). Texas and New Mexico alone accounted for **58.70%** of national output. The top five share rose from about 77% in early 2010 to 84.82% in July 2026.

![Production concentration dashboard — July 2026](images/d2a_production_concentration.png)

<details>
<summary><strong>View production concentration history</strong></summary>

![Production concentration history](images/d2b_concentration_history.png)

</details>

📄 [Dashboard validation and evidence](docs/bi_production_concentration_validation.md)


---

## 📦 Planned Deliverables

- [x] Original and prepared datasets.
- [x] Data dictionary and transformation log.
- [x] SQL analysis and validation scripts.
- [x] KPI catalog and calculation rules.
- [x] Power BI data model and filtering validation.
- [x] DAX production measures — documented validation checkpoints completed.
- [x] National production and growth dashboards — D1A and D1B.
- [x] National dashboard previews and validation documentation.
- [x] Production concentration dashboard.
- [ ] Contribution to national growth dashboard.
- [ ] Data quality audit.
- [ ] Findings, conclusions, and limitations.
- [ ] Dashboard previews and report demonstration.

## ⚠️ Analytical Limitations

- Geographic aggregates cannot be used to evaluate the performance
  of **individual wells, equipment, or companies**.
- A regional production decline does not, by itself, demonstrate
  reservoir depletion or an operational failure.
- This source alone does not support estimates of **reserves,
  profitability, or equipment efficiency**.
- Findings and recommendations will be added after the analysis
  has been completed and validated.

---

<details>
<summary><strong>🗂️ Current Repository Structure</strong></summary>

```text
us-crude-oil-production-analysis/
├── README.md
├── data/
│   ├── raw/
│   │   ├── PET_CRD_CRPDN_ADC_MBBLPD_M.xls
│   │   └── README.md
│   └── processed/
│       ├── us_crude_oil_preparation.xlsx
│       ├── geography_lookup.csv
│       ├── production_monthly.csv
│       └── README.md
├── images/
│   ├── d2a_production_concentration.png
│   ├── d2b_concentration_history.png
│   ├── d1a_national_production.png
│   ├── d1b_national_growth.png
│   ├── qa_model.png
│   └── model_relationships.png
├── docs/
│   ├── bi_national_trends_validation.md
│   ├── bi_production_concentration_validation.md
│   ├── bi_national_trends_validation.md
│   ├── data_dictionary.md
│   ├── data_preparation.md
│   ├── sql_exploratory_findings.md
│   ├── sql_quality_reconciliation.md
│   ├── sql_import_validation.md
│   ├── kpi_catalog.md
│   ├── sql_kpi_validation.md
│   ├── bi_model_validation.md
│   ├── bi_kpi_validation.md
│   └── README.md
├── powerbi/
│   ├── us_crude_oil_production.pbix
├── sources/
│   └── sources.md
└── sql/
    ├── 01_created_schema.sql
    ├── 02_validated_import.sql
    ├── 03_data_quality_reconciliation.sql
    ├── 04_exploratory_analysis.sql
    ├── 05_kpi_validation.sql
    └── README.md
```

</details>
