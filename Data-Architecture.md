# Data Architecture & Integration
This project integrates the **MIMIC-III/IV Dataset** with **Azure AI Health Insights**.

## Data Flow
1. **Source:** Patient EHR data from the MIMIC dataset.
2. **AI Layer:** Data is processed via the [Azure Trial Matcher API](https://learn.microsoft.com/en-us/azure/ai-services/health-insights/trial-matcher/overview).
3. **Visualization:** The output is ingested into Power BI via Power Query.

## Azure Configuration
* **Service:** Azure Health Insights
* **Model:** Trial Matcher
* **Input:** JSON formatted patient clinical info.