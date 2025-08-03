
# Daniel_Osorno_DataEngTest

## Overview
This repository contains a complete solution for the Data Engineer Technical Test, including automated ingestion of quarterly PDF reports, table extraction and normalization, and a cloud-ready orchestration and AI data architecture proposal.

---

## Repository Structure

```
Daniel_Osorno_DataEngTest/
├── task1/                  # Automated PDF ingestion (notebook/code)
│   └── task1_ingest_pdfs.ipynb
├── task2/                  # Table extraction & normalization (notebook/code)
│   └── task2_extract_table.ipynb
├── task3/                  # Orchestration, architecture, and pipeline strategy
│   └── task3_orches_archit.ipynb
├── presentation.pptx       # 6-slide summary presentation
└── README.md               # (This file)
```

---

## Prerequisites

- Python 3.8+
- [Google Colab](https://colab.research.google.com/) or local Jupyter Notebook
- Required libraries (can be installed in each notebook):

```bash
pip install pandas pyarrow pdfplumber tabula-py requests beautifulsoup4
```

---

## How to Run Each Task

### Task 1: Automated PDF Ingestion (Bronze Layer)

1. **Open** `task1/task1_ingest_pdfs.ipynb` in Google Colab or Jupyter.
2. **Follow the notebook** step by step.
3. The script will:
   - Crawl the [Mineros S.A. Financial Reports](https://www.mineros.com.co/investors/financial-reports) site.
   - Download only the quarterly “Consolidated Financial Statements” PDFs (Q1-Q4, 2021–2025).
   - Store files in `/bronze/<year>_Q<quarter>/Consolidated_Financial_Statements_Q<quarter>_<year>.pdf`
   - Register file metadata (`filename`, `filesize`, `sha256`, `download_timestamp`) in `bronze/metadata_bronze.parquet`.

**Expected output:**  
- `/bronze/metadata_bronze.parquet`
- `/bronze/<year>_Q<quarter>/*.pdf` for each quarter/year found.

---

### Task 2: Table Extraction and Silver Layer

1. **Open** `task2/task2_extract_table.ipynb` in Colab or Jupyter.
2. **Ensure** the file `bronze/2025_Q1/Consolidated_Financial_Statements_Q1_2025.pdf` exists (created by Task 1).
3. **Run all cells** to:
   - Extract all structured tables from the specified PDF.
   - Normalize tables into long format with columns:  
     `table_name`, `row_label`, `column_header`, `value`, `currency`, `page_number`
   - Save the output as `/silver/q1_2025_tables.parquet`

**Expected output:**  
- `/silver/q1_2025_tables.parquet` (normalized, analysis-ready tables)

---

### Task 3: Pipeline Design, Orchestration & LLM-Ready Strategy

1. **Open** `task3/task3_orches_archit.ipynb` in Colab/Jupyter.
2. **Read the markdown explanations and diagrams.**
3. This notebook details:
   - Pipeline orchestration and automation design (e.g., Airflow, Data Factory, Azure cloud).
   - Handling both vector-based and scanned tables (with OCR/LLMs).
   - Gold layer design for ML/LLM consumption.
   - Cloud and security recommendations.
   - Architecture diagram.

---

## How to Reproduce End-to-End

1. Clone or unzip the repo.
2. Run all notebooks in order: **Task 1 → Task 2 → Task 3**.
3. Outputs will be created in the `/bronze` and `/silver` folders in your drive/notebook path.
4. Use `README.md` for troubleshooting or re-execution steps.

---

## Expected Output Folders and Files

```
/bronze/
    metadata_bronze.parquet
    2021_Q1/Consolidated_Financial_Statements_Q1_2021.pdf
    ...
    2025_Q1/Consolidated_Financial_Statements_Q1_2025.pdf

/silver/
    q1_2025_tables.parquet
```

---

## Estimated Runtime

- **Task 1:** ~3–7 min (depends on site and network)
- **Task 2:** ~2–5 min (per PDF, depending on table complexity)
- **Task 3:** Documentation/diagram only



## Ready to run!
*Follow each notebook and you'll have a fully automated, cloud-ready data pipeline for financial PDFs.*
