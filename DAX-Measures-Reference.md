# 📈 DAX Measures Reference
This section documents the **core measures** used in the Patient Pathway Dashboard. Each measure is designed to highlight operational insights.

| Measure | Formula | Purpose | Example Insight |
|---------|---------|---------|-----------------|
| **Scenario Arrival** | `COUNTROWS(Admissions)` | Counts arrivals per scenario | Total arrivals in Surge vs Normal |
| **StaffCount** | `SWITCH(TRUE(), ShiftBlock="Morning",50, "Evening",40, "Night",30)` | Baseline staff per shift | Evening shift has fewer staff |
| **Staffing Utilization** | `DIVIDE([Scenario Arrival], [StaffCount], 0)` | Demand per staff member | >1.0 means staff overloaded |
| **Capacity Utilization** | `DIVIDE([Scenario Arrival], [Adjusted Beds], 0)` | Demand vs bed capacity | >1.0 means beds exceeded |
| **Waiting Time Index** | Derived from arrivals vs beds | Shows bottleneck hours | Surge peaks at 7–8 AM |
| **Risk Index** | `IF([Scenario Arrival] > [StaffCount], "Shortage","Adequate")` | Flags shortages | Evening shift shortage |

---