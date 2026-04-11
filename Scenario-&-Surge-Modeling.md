# ⚡ Scenario & Surge Modeling

This page allows hospital administrators to simulate how "Surge" events (like a flu season or a local emergency) impact the ability to recruit for clinical trials.

## 🧪 The "What-If" Parameter
We have implemented a **Surge Factor Slider** (0% to 50%). Adjusting this slider triggers the following logic:
* **Projected Admissions:** Increases the baseline MIMIC admission rate by the selected percentage.
* **Bed Availability:** Dynamically reduces the "Available Research Beds" based on the projected occupancy.

## 📊 Interpreting the Results
* **Resource Bottlenecks:** The "Bottleneck Alert" visual will turn **Red** if the projected occupancy exceeds 90%.
* **Recruitment Impact:** A line chart compares "Current Recruitment Rate" vs. "Surge-Adjusted Recruitment Rate."

## 🧠 Logic & Formula
The surge impact is calculated using the following DAX logic:
```dax
Adjusted Bed Occupancy = 
[Current Occupancy] * (1 + 'Surge Parameter'[Surge Value])