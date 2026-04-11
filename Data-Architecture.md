# 🗂 Data Architecture
The dashboard integrates multiple tables and measures:

| Table        | Purpose                          | Key Fields |
|--------------|----------------------------------|------------|
| Admissions   | Patient arrivals (anonymized)    | DayName, DayType, HourOfDay, Scenario |
| Beds         | Bed capacity & adjustments       | BedID, Capacity, AdjustedCapacity |
| Staffing     | Simulated staff counts per shift | ShiftBlock, StaffCount |
| Derived      | Calculated measures              | Scenario Arrival, BedDays, WaitingTimeIndex |

Relationships:  
- Admissions → Beds → Staffing  
- Measures connect across tables for scenario modeling.

---