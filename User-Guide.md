Clinical Trial Matching Dashboard
This guide explains how to navigate and interpret the Power BI dashboard developed for the University of Limerick internship project.

1. Getting Started
Data Source: The dashboard visualizes patient data from the MIMIC-III/IV database.

AI Engine: Patient matching is processed via Azure AI Health Insights (Trial Matcher).

Access: Open the .pbix file in Power BI Desktop or access via the Power BI Service link provided in the repository README.

2. Navigation & Layout
The report is divided into three primary views:

A. Executive Overview
Total Patients: High-level count of the current patient cohort.

Matching Funnel: A visual showing the drop-off from "Total Patients" to "Potentially Eligible" to "Highly Matched."

Top Trials: A bar chart showing which clinical trials have the most eligible candidates.

B. Patient Pathway (Clinical View)
Timeline Visual: Shows the journey of a patient from admission to trial eligibility.

Demographic Slicers: Filter by Age, Gender, and Ethnicity to check for diversity in trial recruitment.

C. Azure AI Match Evidence
Match Score (0-100%): How closely the patient's record aligns with trial criteria.

Evidence Text: A table showing the specific clinical notes that triggered a "Match" or "Inclusion/Exclusion" conflict.

3. How to Use the Dashboard
To get the most out of the data, follow these interaction steps:

🔍 Filtering for Specific Trials
Locate the "Trial ID" slicer on the right-hand side.

Select a specific trial (e.g., NCT01234567).

The dashboard will update to show only the patients that the Azure Trial Matcher has flagged for that specific study.

📈 Drilling Down into Patient Details
Action: Right-click on a Patient ID in any table.

Result: Select "Drill-through -> Patient Deep Dive".

Insight: This takes you to a hidden page showing that specific patient's lab results, diagnoses, and the detailed JSON response from the Azure AI.

4. Understanding the AI Indicators
We use a "Traffic Light" system for quick decision-making:

🟢 Green (80-100%): Highly eligible. Immediate recruitment recommended.

🟡 Yellow (50-79%): Partial match. Requires manual review of medical notes.

🔴 Red (<50%): Not eligible based on current clinical data.

5. Frequently Asked Questions (FAQ)
Q: Why is a patient's match score low?

A: The Azure Trial Matcher may have found a "Exclusion Criterion" in the MIMIC discharge notes (e.g., a pre-existing condition that disqualifies them).

Q: How often is the data updated?

A: Currently, this is a static demonstration using the MIMIC dataset. In a production environment, this would refresh daily via the Azure Data Factory pipeline.