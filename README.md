# Alteryx Automated Data Pipeline

A robust, modular data pipeline built with Alteryx to automate ingestion, cleaning, transformation, and analysis of sales data.

![Workflow Architecture](workflow_architecture.png)

## Architecture Overview
![Architecture Diagram](architecture_diagram.png)

This project is structured around a modular Alteryx agent-based architecture, ensuring scalable and automated data processing:

```text
INPUT AGENT ──► CONNECTION AGENT ──► DATA PROFILING ──► DATA CLEANSING
      │                                                      │
      ▼                                                      ▼
OUTPUT AGENT ◄── AUTOMATION AGENT ◄── VALIDATION ◄── TRANSFORMATION ◄── JOIN & MERGE
      │
      ▼
POWER BI LIVE DASHBOARD
```

### Detailed Pipeline Workflow
![Pipeline Architecture](architecture_diagram.png)

## Features
*   **Automatic Ingestion**: Dynamically picks up new files from the `data/inbox` directory.
*   **Data Integrity**: Performs auto-profiling, deduplication, and standardisation.
*   **Advanced Routing**: Splits valid records from business-rule exceptions.
*   **Analytics-Ready**: Generates summary tables (regions/categories), pivoted data, and running totals.
*   **Operational Logging**: Maintains a timestamped execution log.

## Project Structure
```text
.
├── Alteryx_Agent_Pipeline.yxmd   # Main Alteryx Workflow
├── SETUP.md                      # Quick-start guide
├── data/
│   ├── inbox/                    # Drop .csv files here
│   ├── customers.csv             # Customer master data
│   └── settings.csv              # Business logic config
├── output/                       # Output destination for processed data
└── workflow_architecture.png     # Pipeline Overview
```

## How it works
1.  **Ingestion**: Files from `data/inbox` are unioned with `customers.csv`.
2.  **Cleaning**: Fields are standardized, duplicates are removed, and cancelled orders are filtered out.
3.  **Transformation**: Joined with `settings.csv` to apply business rules and check for unmatched records (exception routing).
4.  **Analysis**: Data is aggregated into multiple formats: clean sales reports, pivoted tables, and running totals.

## Deployment Options
*   **Local Automation**: Use Windows Task Scheduler to run the Alteryx engine via CLI:
    `"C:\Program Files\Alteryx\bin\AlteryxEngineCmd.exe" "Alteryx_Agent_Pipeline.yxmd"`
*   **Analytic App**: Create an Analytic App (.yxwz) with file browse functionality for user-driven uploads.
*   **Server/Cloud**: Upload the workflow to Alteryx Server or Alteryx Cloud and configure scheduled runs.

## License
MIT
