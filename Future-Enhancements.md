# 🚀 Future Enhancements & Roadmap

This page outlines the strategic vision for the **Clinical Trial Matching System**. These enhancements aim to transition the project from a research-based proof-of-concept into a production-grade clinical decision support tool.

---

### 1. Transition to Real-Time Data Pipelines
* **Current State:** Utilizes static CSV/SQL exports from the **MIMIC-III/IV** database.
* **Future Goal:** Implement **Azure Health Data Services (FHIR)**. 
* **Impact:** This would allow the dashboard to ingest live Electronic Health Record (EHR) data, enabling "Live Matching" the moment a patient is admitted to a ward.

### 2. Integration of Medical Large Language Models (LLMs)
* **Current State:** Uses standard Azure AI Health Insights NLP.
* **Future Goal:** Integrate **Med-PaLM 2** or **BioGPT** via Azure OpenAI. 
* **Impact:** These models can handle "Medical Reasoning"—understanding nuances in physician notes that standard keyword matching might miss (e.g., inferring a condition from lab trends even if the diagnosis isn't explicitly written).

### 3. Automated Researcher Alerts (Power Automate)
* **Feature:** Push Notification System.
* **Functionality:** When a patient is identified with a **Match Score > 90%**, an automated alert is triggered via **Microsoft Teams** or **Email** to the Lead Researcher.
* **Impact:** Significantly reduces "Time-to-Recruit" by removing the need for researchers to manually check the dashboard.

### 4. Predictive Resource Analytics
* **Feature:** Machine Learning-based **Length of Stay (LoS)** prediction.
* **Functionality:** Train a model on historical MIMIC data to predict how long a specific trial candidate is likely to occupy a bed.
* **Impact:** Refines the **Scenario & Surge Modeling** by predicting future bed availability rather than just showing current status.

### 5. Multi-Center Research Command Center
* **Feature:** Global Dashboard View.
* **Functionality:** Scaling the architecture to support multiple hospital locations simultaneously.
* **Impact:** Allows the **University of Limerick** to monitor trial recruitment across different geographic locations from a single central command center.

---

## 📅 Projected Implementation Timeline

| Phase | Milestone | Focus Area | Estimated Completion |
| :--- | :--- | :--- | :--- |
| **Phase 2** | FHIR Integration | Real-time Data Ingestion | Q4 2026 |
| **Phase 3** | LLM Reasoning Layer | Advanced NLP & Med-AI | Q1 2027 |
| **Phase 4** | Automation & Alerts | Power Automate Workflows | Q2 2027 |

---

> ### 💡 Strategic Alignment
> These enhancements are designed to align with the **Digital Health Transformation** goals of modern healthcare providers, focusing on data-driven research and interoperability.

---
*Developed by: Gauri Mehta* *Project: Clinical Trial Matching & Hospital Ops Dashboard*