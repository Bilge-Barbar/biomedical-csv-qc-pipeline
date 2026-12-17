# biomedical-csv-qc-pipeline
# Biomedical CSV Quality Control (QC) Pipeline

A lightweight, command-line Python pipeline that validates, cleans, and standardizes messy clinical and biomedical CSV datasets—while generating a **traceable JSON audit log** for every run.

Designed for biotech startups, clinical research teams, and academic labs that need reproducible, audit-ready data preprocessing instead of error-prone manual Excel cleanup.

---

## Why This Matters
Manual spreadsheet cleaning breaks reproducibility and leaves no record of what changed or why rows were removed. This pipeline replaces ad-hoc edits with a documented, repeatable workflow aligned with **quality-management and data-integrity principles** (such as traceability and versioned audit records).

## Key Features
* **Categorical Standardization:** Normalizes inconsistent text labels (e.g., `"m"`, `"female"`, whitespace variations) into controlled values (`"M"` / `"F"`).
* **Date Normalization:** Converts mixed date formats (e.g., `YYYY/MM/DD` and `YYYY-MM-DD`) into standard **ISO 8601 (`YYYY-MM-DD`)**.
* **Duplicate Record Removal:** Detects and removes duplicate `patient_id` entries while logging exact counts.
* **Missing Value Screening:** Flags and filters records with missing critical measurements.
* **Biological Range Validation:** Checks numeric columns against configurable physiological bounds (`age`: 0–120 years, `glucose_mg_dl`: 30–500 mg/dL) to catch data-entry errors and impossible outliers.
* **Automated Audit Logging:** Exports a timestamped UTC **JSON audit report** documenting input file metadata, detected issues, actions taken, and before/after row counts.
* **CLI-Ready:** Supports custom file paths via command-line flags (`--input`, `--output`, `--audit`) for easy integration into automated workflows.

---

## Project Structure
```text
biomedical-csv-qc-pipeline/
├── generate_sample_data.py   # Generates a mock clinical CSV with intentional QC faults
├── qc_pipeline.py            # Core validation, cleaning, and JSON audit-logging CLI
├── requirements.txt          # Python dependency specification (pandas>=2.0.0)
├── LICENSE                   # MIT License
└── README.md                 # Project documentation
```

---

## Before & After Example

### Input: `raw_clinical_data.csv` (7 rows with intentional faults)
| patient_id | age | sex | glucose_mg_dl | sample_date | QC Issue |
|---|---|---|---|---|---|
| PT-001 | 34 | F | 92.5 | 2026-01-10 | Valid |
| PT-002 | 58 | `m` | 110.2 | 2026-01-11 | Lowercase label (standardized) |
| PT-002 | 58 | M | 110.2 | 2026-01-11 | Duplicate `patient_id` (removed) |
| PT-003 | `-5` | F | 88.0 | 2026-01-12 | Impossible age value (removed) |
| PT-004 | 45 | F | *(empty)* | 2026-01-13 | Missing lab value (removed) |
| PT-005 | 62 | M | `999.0` | 2026-01-14 | Out-of-range outlier (removed) |
| PT-006 | 29 | `female` | 85.4 | `2026/01/15` | Label & date format mismatch (standardized) |

### Output: `cleaned_data.csv` (3 valid, standardized rows)
```csv
patient_id,age,sex,glucose_mg_dl,sample_date
PT-001,34,F,92.5,2026-01-10
PT-002,58,M,110.2,2026-01-11
PT-006,29,F,85.4,2026-01-15
```

---

## Sample Terminal & Audit Log Output

### Terminal Output
```text
QC Complete: 7 -> 3 valid rows.
Cleaned CSV saved to : cleaned_data.csv
Audit log saved to   : qc_audit_log.json
```

### Audit Log: `qc_audit_log.json`
```json
{
  "timestamp_utc": "2026-12-17T16:52:00.000000+00:00",
  "input_file": "raw_clinical_data.csv",
  "initial_row_count": 7,
  "issues_detected": {
    "duplicate_ids": 1,
    "rows_with_missing_values": 1,
    "out_of_range_values": 2
  },
  "actions_taken": [
    "Standardized 'sex' values to 'M'/'F'.",
    "Normalized 'sample_date' to ISO 8601 (YYYY-MM-DD).",
    "Removed 1 duplicate patient_id row(s).",
    "Removed 1 row(s) with missing values.",
    "Filtered out 2 biologically out-of-range row(s)."
  ],
  "final_row_count": 3,
  "rows_removed_total": 4
}
```

---

## Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Generate Sample Dataset
```bash
python generate_sample_data.py
```

### 3. Run the QC Pipeline
```bash
python qc_pipeline.py --input raw_clinical_data.csv --output cleaned_data.csv --audit qc_audit_log.json
```

---

## Adapting for Custom Datasets
The validation logic can be adapted for client-specific schemas—such as LIMS exports, clinical trial CRFs, or ELISA/PCR assay sheets—including custom reference intervals, quarantine exports (saving rejected rows to a separate CSV
