# Module 4: Python for Data Analytics
### Lumen Academy · Digital Munich

This repository contains the datasets for **Module 4: Python for Data Analytics** of the Lumen Academy Data Analytics programme.

You will use these files throughout the module to analyse real NHS England emergency department performance data — cleaning, joining, deriving insights, and producing a stakeholder report.

---

## The Dataset

All data is sourced from **NHS England** and the **NHS Organisation Data Service (ODS)**. No data has been synthetically generated. What you see is what NHS analysts work with.

### Business Context

You are working as a data analyst supporting the Head of A&E Operations at NHS England. Your task is to analyse emergency department performance across NHS Trusts in England from December 2023 to December 2025, identify performance patterns, and produce a report with recommendations.

---

## Files

### 1. `aeqi_open_data_2025_12.csv`
**The core performance dataset.**

| Field | Description |
|---|---|
| `ATTENDANCE_MONTH` | Month of attendance (format: YYYY-MM) |
| `ORG_CODE` | NHS organisation code |
| `ORG_NAME` | Organisation name |
| `MEASURE_ID` | KPI identifier (e.g. AEQI051) |
| `MEASURE_NAME` | KPI short name |
| `MEASURE_VALUE` | Numeric value of the KPI |
| `SUPPRESSION` | 'Y' if data withheld for statistical reasons, blank otherwise |

- **Rows:** 94,720
- **Organisations:** 198
- **KPIs:** 23
- **Date range:** December 2023 – December 2025
- **Source:** [NHS England — Provisional A&E Quality Indicators, December 2025](https://digital.nhs.uk/data-and-information/publications/statistical/provisional-accident-and-emergency-quality-indicators-for-england/december-2025-by-provider)

---

### 2. `aeqi_metadata.csv`
**The data dictionary — describes every KPI in the performance dataset.**

| Field | Description |
|---|---|
| `MEASURE_ID` | KPI identifier — joins to `aeqi_open_data_2025_12.csv` |
| `MEASURE_NAME` | KPI short name |
| `DESCRIPTION` | Full description of what the measure captures |
| `DATA_TYPE` | Integer or Decimal |
| `CAVEATS` | Any known limitations or exclusions |
| `SPECIFICATION` | Technical definition and filters applied |

- **Rows:** 23 (one per KPI)
- **Join key:** `MEASURE_ID`
- **Source:** NHS England — same publication as above

> You cannot interpret the performance data without this file. One of your first tasks is to join them.

---

### 3. `nhs_trust_reference.csv`
**The organisation reference file — maps each NHS Trust to its region and Integrated Care Board.**

| Field | Description |
|---|---|
| `ORG_CODE` | NHS organisation code — joins to `aeqi_open_data_2025_12.csv` |
| `ORG_NAME` | Full Trust name |
| `NHSER_CODE` | NHS England region code (e.g. Y56 = London) |
| `REGION` | NHS England region name |
| `ICB_CODE` | Integrated Care Board code |
| `OPEN_DATE` | Date the Trust was established (format: YYYYMMDD) |
| `CLOSE_DATE` | Date the Trust closed, if applicable — blank for active Trusts |

- **Rows:** 273 (all NHS Trusts, including closed ones)
- **Active Trusts:** 205
- **Regions:** 7 (London, South West, South East, Midlands, East of England, North West, North East and Yorkshire)
- **Join key:** `ORG_CODE`
- **Source:** [NHS Organisation Data Service (ODS)](https://digital.nhs.uk/services/organisation-data-service)

---

## How to Use These Files

### Step 1 — Download
Download `python-nhs-dataset.zip` from the [Lumen GitHub repository](https://github.com/digital-munich/lumen-python-for-data-analytics/raw/main/python-nhs-dataset.zip) and unzip it. You will find the three CSV files inside.

### Step 2 — Upload to Google Drive
Create the following folder structure in your Google Drive:

```
Lumen/
└── python-data-analytics/
    ├── Data/        ← upload the 3 CSV files here
    ├── Scripts/     ← your Colab notebooks go here
    └── Output/      ← exported charts, Excel report, pickle files
```

### Step 3 — Mount Drive in Colab
At the start of every notebook in this module, run:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Then load your files using the consistent path:

```python
import pandas as pd

df_aeqi = pd.read_csv('/content/drive/My Drive/Lumen/python-data-analytics/Data/aeqi_open_data_2025_12.csv')
df_meta  = pd.read_csv('/content/drive/My Drive/Lumen/python-data-analytics/Data/aeqi_metadata.csv')
df_trusts = pd.read_csv('/content/drive/My Drive/Lumen/python-data-analytics/Data/nhs_trust_reference.csv')
```

You upload the files **once**. After that, they are always available whenever you mount Drive — no re-uploading between sessions.

---

## How the Files Relate

```
aeqi_open_data_2025_12.csv
        │
        ├── JOIN on MEASURE_ID ──► aeqi_metadata.csv
        │                          (adds KPI descriptions)
        │
        └── JOIN on ORG_CODE ────► nhs_trust_reference.csv
                                   (adds region, ICB)
```

You will perform these joins in **Lesson 6: Combining & Exporting Data**.

---

## Data Notes

A few things worth knowing before you start:

**Suppression:** 1,041 rows have `SUPPRESSION = 'Y'`. This means NHS England withheld the data for statistical reasons — typically where numbers are too small to publish without risking identification. This is not an error. You will learn how to handle suppressed values in Lesson 5.

**Non-Trust providers:** Not all 198 organisations in the performance file are NHS Trusts. Some are UTC chains, GP cooperatives, walk-in centres, and ICBs. These will not match the trust reference file when you join. You will learn why this happens and how to handle it in Lesson 6.

**The ENGLAND row:** One organisation (`ORG_CODE = ENG`) represents the national aggregate — England as a whole. This is useful for benchmarking but must be separated from Trust-level analysis. You will learn when to include and exclude it.

**Long format:** The performance data is in long format — one row per organisation, per month, per KPI. Most analysis requires pivoting to wide format. You will learn this in Lesson 4.

**Closed Trusts:** The trust reference file includes 68 Trusts with a `CLOSE_DATE`. You will filter these out when building your analytical dataset.

---

## Module Structure

| Lesson | Title | Data used |
|---|---|---|
| 1 | Intro to Programming for Data Analysts | None — setup only |
| 2 | Google Colab & Python Data Types | None — orientation + project brief |
| 3 | Intro to Pandas | `aeqi_open_data_2025_12.csv` |
| 4 | Data Wrangling & Subsetting | `aeqi_open_data_2025_12.csv` |
| 5 | Data Consistency Checks | `aeqi_open_data_2025_12.csv` |
| 6 | Combining & Exporting Data | All 3 files — **the join lesson** |
| 7 | Deriving New Variables | Merged dataset |
| 8 | Grouping & Aggregating | Merged dataset |
| 9 | Intro to Data Visualisation | Merged dataset |
| 10 | Coding Etiquette & Excel Reporting | Merged dataset |
| 11 | AI-Augmented Analytics with Gemini | Merged dataset |
| 12 | Portfolio Project | Full pipeline |
| 13 | Personal Branding | No data |

---

## About Lumen Academy

Lumen Academy is Digital Munich's data analytics bootcamp — an elite, Oxford-standard programme teaching Excel, Tableau, SQL, and Python for Data Analytics. Each module uses real-world data from a different industry sector, teaching technical skills alongside business acumen.

🌐 [digitalmunich.com/lumen](https://digitalmunich.com/lumen)
📦 [GitHub Repository](https://github.com/digital-munich/lumen-python-for-data-analytics)

---

## Licence & Attribution

The NHS performance data (`aeqi_open_data_2025_12.csv` and `aeqi_metadata.csv`) is published by NHS England under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

The trust reference data (`nhs_trust_reference.csv`) is derived from the NHS Organisation Data Service, also published under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

© Crown copyright. Source: NHS England.
