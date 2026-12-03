# CDC PLACES — County-Level Data Processing

## Project Overview

This repository is part of the Healthcare Access Intelligence Platform at AYC IT Healthcare. It focuses on CDC PLACES county-level data cleaning, geographic standardization, data quality assessment, and preparation for downstream data integration.

The processed target dataset covers three California counties: Los Angeles (06037), Orange (06059), and Riverside (06065).

## Author and Role

- **Author:** Wenfei Guo
- **Role:** Data Science Project Lead
- **Contributions:** CDC PLACES data processing, geographic standardization, data quality validation, and technical documentation.

## Repository Contents

| File | Description |
|---|---|
| `CDC_places_county_processing.ipynb` | Python notebook containing the complete data cleaning, standardization, filtering, and validation workflow. |
| `data/places_target_counties.csv` | Processed dataset containing 240 records and 40 health indicators across the three target counties. |
| `docs/CDC_places_indicator_reference_and_data_dictionary.xlsx` | Health indicator definitions, field descriptions, and standardized identifiers. |
| `docs/CDC_PLACES_geographic_identifier_and_coverage_summary.md` | Documentation of geographic identifiers, FIPS standardization, and geographic coverage. |
| `docs/CDC_PLACES_data_quality_and_limitations_report.md` | Data quality assessment, validation results, missing values, and dataset limitations. |

## Data Source

- **Provider:** Centers for Disease Control and Prevention (CDC)
- **Dataset:** PLACES: Local Data for Better Health, County Data
- **Release:** 2025
- **Reference Years:** 2022 and 2023
- **Format:** Long-format CSV

Official resources:

- [CDC PLACES County Data — 2025 Release (Download Page)](https://data.cdc.gov/d/swc5-untb)
- [CDC PLACES Data Portal](https://www.cdc.gov/places/tools/data-portal.html)
- [CDC PLACES Methodology](https://www.cdc.gov/places/methodology/index.html)

The original nationwide dataset and the full cleaned nationwide dataset are not included in this repository due to file size considerations.

## How to Use

### Use the Processed Data

The target county dataset is available in the `data/` directory and can be used directly for county-level analysis and downstream data integration.

Refer to the documentation in the `docs/` directory for field definitions, geographic identifiers, data quality findings, and limitations.

### Reproduce the Data Processing Workflow

1. Clone or download this repository.
2. Download the original long-format CSV from the official CDC dataset page.
3. Place the downloaded CSV in the `data/` directory, ensuring its filename begins with `PLACES`.
4. Install pandas using `pip install pandas` if necessary.
5. Open `CDC_places_county_processing.ipynb` in Jupyter Notebook or Google Colab.
6. Set the working directory to the repository root and run all cells sequentially.

The notebook generates the full cleaned county-level dataset and the target county dataset.

## Related Project

[Healthcare Access Intelligence Platform](https://github.com/ayc-it-healthcare/healthcare-access-intelligence)
