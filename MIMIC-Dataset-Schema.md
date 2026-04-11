# MIMIC Dataset Schema
We have utilized the following tables from the MIMIC-III/IV dataset:

| Table Name | Description | Key Fields Used |
| :--- | :--- | :--- |
| **PATIENTS** | Demographic info | `SUBJECT_ID`, `DOB`, `GENDER` |
| **ADMISSIONS** | Hospital stay records | `HADM_ID`, `ADMITTIME`, `DIAGNOSIS` |
| **LABEVENTS** | Clinical test results | `ITEMID`, `VALUE`, `FLAG` |
| **NOTEEVENTS** | Unstructured notes | `TEXT` (Passed to Azure AI) |