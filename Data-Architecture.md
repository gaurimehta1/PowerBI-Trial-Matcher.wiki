# Technical Architecture
The system utilizes a 3-layer data pipeline:

1. **Ingestion Layer:** Raw CSV/SQL data from the **MIMIC Database**.
2. **AI Logic Layer:** Python-based calls (or Power Query Web.Contents) to the **Azure Trial Matcher API**.
3. **Visualization Layer:** Power BI Desktop using a **Star Schema** data model for optimal performance.

> **Note:** We utilize the Trial Matcher NLP model to identify patients that traditional SQL queries might miss (e.g., identifying conditions mentioned only in discharge summaries).