# 📖 User Guide: Clinical Trial Matching Dashboard

This guide explains how to interact with the dashboard to identify eligible patients and monitor hospital resources.

## 🛠 Navigation & Controls
* **Top Ribbon Slicers:** Filter the entire report by **Trial ID**, **Diagnosis Code (ICD-10)**, or **Date Range**.
* **Demographic Panel:** Use the side charts to filter by **Age Group** or **Gender** to ensure diversity in trial recruitment.

## 🔍 How to Identify Candidates
1. **Select a Trial:** Pick a specific study from the "Trial ID" dropdown.
2. **Review Match Scores:** Look at the "Patient Match Probability" chart. 
    * 🟢 **Green (80%+):** High priority candidates.
    * 🟡 **Yellow (50-79%):** Require manual record review.
3. **Analyze Evidence:** Click on a specific Patient ID. The **"AI Evidence Table"** will update to show why the Azure AI matched this patient (e.g., "Patient history of Chronic Kidney Disease aligns with Exclusion Criterion 3").

## 📈 Interactivity Features
* **Drill-Through:** Right-click a Patient ID and select `Drill-through -> Patient Deep Dive` for a full clinical history view.
* **Cross-Highlighting:** Clicking on a "Department" in the bar chart will filter the "Match Results" to only show patients currently in that ward.

---
> **Tip:** If the data seems outdated, check the "Last Refresh Date" in the bottom-right corner of the Executive Summary.