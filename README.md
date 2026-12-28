# Real-World Textile Weaving Production & Quality Analysis

An independent data analytics project using real-world textile weaving production records to explore production performance, rejection, and relationships between manufacturing parameters and production outcomes.

> **Project status:** Dataset acquisition and data audit. The analytical scope and KPI definitions will be finalized only after inspecting the downloaded source files.

## 1. Project overview

This project examines production and rejection data from an industrial textile-weaving operation. It uses Python for data inspection, cleaning, exploratory analysis, and statistical investigation, and Power BI for interactive reporting.

The project is designed to demonstrate transferable skills relevant to production engineering, including:

- Manufacturing data preparation and validation.
- Production and rejection performance analysis.
- Analysis of relationships between product specifications, process parameters, and production outcomes.
- Data visualization and communication of findings.
- Evidence-based identification of potential improvement opportunities.

### Why textile weaving?

The selected dataset comes from an operating textile factory and contains production records and manufacturing-related parameters. It provides a more realistic basis for production and rejection analysis than a fully synthetic dataset.

**Scope note:** This is an industrial textile-weaving case study. It is not a natural-fiber handicraft dataset and does not represent IKEA, its suppliers, or a rattan/bamboo/water-hyacinth production process. The methods explored here may be transferable to other manufacturing contexts, but findings must not be generalized to those contexts without additional evidence.

## 2. Data source and provenance

### Primary dataset

**Dataset:** `weaving_data`, Version 2  
**Repository:** Mendeley Data  
**Dataset DOI:** [10.17632/6mwgj7tms3.2](https://doi.org/10.17632/6mwgj7tms3.2)  
**Download page:** <https://data.mendeley.com/datasets/6mwgj7tms3/2>

The Version 2 repository provides two CSV files:

| File | Intended use |
|---|---|
| `weaving_dataset_full.csv` | Primary source for the main production and rejection analysis. |
| `weaving_rejection_dataset.csv` | Processed rejection-focused dataset; use for comparison and to understand/reproduce the authors' rejection-data preparation. |

The accompanying data article reports that the final dataset contains **121,148 records and 18 parameters**. The article describes the source as daily production reports collected over nine months, from January to September 2013, at **Evince Textiles Ltd.**, Gazipur, Bangladesh. It reports records from 172 rapier looms and 272 daily production reports.

### Supporting research and preparation materials

- Ahmed, T., & Uddin, S. (2023). *Textile weaving dataset for machine learning to predict rejection and production of a weaving factory*. **Data in Brief, 47**, 108995. [https://doi.org/10.1016/j.dib.2023.108995](https://doi.org/10.1016/j.dib.2023.108995)
- Full weaving dataset (original-data record referenced by the article): <https://data.mendeley.com/datasets/nxb4shgs9h/1>
- Dataset preparation code (Zenodo): <https://zenodo.org/records/7498062>

Please consult the article and dataset record for the original definitions, collection method, and preprocessing details. This project will not assume that a column's meaning or unit is self-evident; each field will be checked during the data-audit stage.

## 3. Research questions

The analysis will address the following questions, subject to the fields and definitions actually present in the downloaded files:

1. How does production volume vary over time?
2. How does actual production compare with required or planned production, where comparable fields are available?
3. What is the volume and rate of rejection or cutting waste, where numerator and denominator definitions can be verified?
4. How do production and rejection outcomes vary across fabric constructions or order characteristics?
5. Are yarn and fabric parameters—such as warp/weft counts, ends per inch (EPI), picks per inch (PPI), or crimp—associated with production or rejection outcomes?
6. Which patterns merit further investigation as potential opportunities for process improvement?

These are exploratory questions. Statistical association will not be interpreted as proof of causation.

## 4. Scope and analytical boundaries

The source is a textile-weaving production dataset, not a detailed quality-inspection log. The project will therefore distinguish between analyses supported by the data and analyses that are outside the available evidence.

### In scope, after data validation

- Production volume and trends over time.
- Production by order or fabric construction, if the corresponding fields are present and reliable.
- Rejection and cutting-related quantities, after confirming their definitions and units.
- Production and rejection comparisons across available product/fabric specifications.
- Exploratory statistical relationships between process/product parameters and production outcomes.
- Power BI dashboards based on validated measures.

### Not assumed to be in scope

- Defect rates by each individual manufacturing stage (e.g., raw-material preparation, weaving, finishing, final inspection).
- Defect-type Pareto analysis, unless defect categories are actually provided.
- Machine-level comparisons, unless a reliable loom identifier is present in the selected file.
- Inspection pass rate, rework rate, or first-pass yield, unless the dataset contains the required inspection-level counts and definitions.
- Direct conclusions about natural-fiber handicrafts, IKEA, or any specific supplier.

A rejection or waste rate will only be calculated after confirming that the numerator and denominator refer to compatible quantities and units. In particular, a field combining rejected material and cut pieces must not automatically be treated as a count of defective finished units.

## 5. Planned workflow

### Phase 1 — Dataset acquisition and audit

- Download the two Version 2 CSV files from Mendeley Data.
- Preserve the original files unchanged in `data/raw/`.
- Inspect row counts, column names, data types, missing values, duplicates, unique values, and ranges.
- Determine the grain of each record (what one row represents).
- Check whether the two files have overlapping records and how the rejection-focused file was derived.
- Verify field definitions, units, missing-value conventions, and possible data-quality issues against the article and preparation code.

### Phase 2 — Data cleaning and preparation

- Standardize column names and data types without losing the source columns.
- Investigate missing values before choosing a treatment; do not apply blanket forward-fill or imputation.
- Check duplicate records and key uniqueness.
- Validate numerical ranges and relationships between production, rejection, and specification fields.
- Create documented analytical fields only when their definitions are supported.
- Save cleaned outputs separately from the source data.

### Phase 3 — Exploratory data analysis

- Summarize production and rejection distributions.
- Examine trends over time.
- Compare available order, fabric-construction, or specification groups.
- Investigate relationships between production parameters and outcomes.
- Document limitations, anomalies, and alternative explanations.

### Phase 4 — Power BI dashboard

The dashboard design will be finalized after the audit. Candidate pages include:

- **Production Overview:** production volume and trends, with available order/fabric filters.
- **Rejection Analysis:** validated rejection and cutting-waste measures, distributions, and comparisons.
- **Parameter Analysis:** exploratory views of production parameters and their relationships with outcomes.

Only KPIs supported by the verified data definitions will be published.

### Phase 5 — Findings and recommendations

- Summarize findings with supporting charts and descriptive statistics.
- Separate observed results from hypotheses and possible explanations.
- Provide cautious, data-backed improvement opportunities.
- State limitations and avoid claiming that observational patterns prove causation.

## 6. Repository structure

```text
Real-World-Textile-Weaving-Analysis/
│
├── data/
│   ├── raw/                  # Original downloaded files; do not edit
│   └── processed/            # Cleaned and analysis-ready data
│
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_analysis.ipynb
│
├── powerbi/
│   └── production_quality_dashboard.pbix
│
├── reports/
│   └── analysis_report.pdf
│
├── visuals/
│   └── dashboard_screenshots/
│
├── references/
│   └── source_notes.md
│
├── README.md
└── requirements.txt
```

Files in this tree are planned deliverables and may not all exist yet.

## 7. Tools and environment

Planned tools:

- **Python** for data inspection, cleaning, analysis, and visualization.
- **Pandas** and **NumPy** for data manipulation and numerical operations.
- **Matplotlib** for exploratory charts.
- **Jupyter Notebook** for reproducible analysis.
- **Power BI Desktop** for interactive dashboards.
- **Excel** for spot checks and supplementary data inspection, where useful.

Python dependencies will be listed in `requirements.txt` after the implementation environment is confirmed.

## 8. Data handling and reproducibility

- Keep downloaded source files unchanged in `data/raw/`.
- Store all transformed datasets in `data/processed/` and document the transformation steps.
- Do not overwrite the original data during cleaning.
- Record assumptions, exclusions, and calculation definitions in notebook markdown cells and the report.
- Make notebooks runnable from top to bottom where practical.
- Fix random seeds only if a later analysis uses randomized procedures; the primary dataset itself is real-world observational data, not a generated simulation.
- Do not upload large raw data files to GitHub unless necessary. Link to the original repository and explain how to obtain the data instead.

## 9. Limitations

1. **Historical data:** The records describe a production operation in 2013 and should not be treated as a description of current factory performance.
2. **Single-factory context:** The data comes from one factory in Bangladesh; findings may not generalize to other factories, product types, countries, or manufacturing systems.
3. **Textile-specific process:** Industrial rapier-loom weaving differs from handcraft production using rattan, bamboo, or water hyacinth.
4. **Data originally created for operations:** Production reports may contain missing values, inherited values, formatting issues, or fields that require contextual interpretation.
5. **Limited quality detail:** Production/rejection records do not necessarily contain inspection-level outcomes, defect categories, defect severity, or stage-by-stage quality records.
6. **Observational analysis:** Relationships between production parameters and rejection do not by themselves establish causal effects.

## 10. Dataset attribution and licensing

The Mendeley Data Version 2 record lists the dataset under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Reuse must follow the terms of that license, including appropriate attribution and indicating changes where applicable.

Suggested dataset citation:

> Ahmed, T. (2023). *weaving_data* (Version 2). Mendeley Data. https://doi.org/10.17632/6mwgj7tms3.2

Suggested article citation:

> Ahmed, T., & Uddin, S. (2023). Textile weaving dataset for machine learning to predict rejection and production of a weaving factory. *Data in Brief, 47*, 108995. https://doi.org/10.1016/j.dib.2023.108995

License reference: <https://creativecommons.org/licenses/by/4.0/>.

The dataset license applies to the source dataset. It does not automatically determine the license for original code, reports, or other materials created in this project; a separate project license should be chosen if those materials are to be redistributed.

## 11. Current status and next steps

- [ ] Download `weaving_dataset_full.csv` and `weaving_rejection_dataset.csv`.
- [ ] Save the source files in `data/raw/` without modification.
- [ ] Complete the schema and record-grain audit.
- [ ] Document the meaning and unit of every selected field.
- [ ] Validate missing values, duplicates, ranges, and key relationships.
- [ ] Confirm which production and rejection KPIs can be calculated reliably.
- [ ] Begin exploratory analysis only after the audit is complete.

---

**Disclaimer:** This is an independent academic portfolio project. It is not affiliated with, endorsed by, or based on confidential data from IKEA or Evince Textiles Ltd.
