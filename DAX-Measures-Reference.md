# 📈 DAX Measures Reference
Here are the core measures:

```DAX
Scenario Arrival = COUNTROWS(Admissions)

StaffCount =
SWITCH(TRUE(),
    MAX(Admissions[ShiftBlock]) = "Morning", 50,
    MAX(Admissions[ShiftBlock]) = "Evening", 40,
    MAX(Admissions[ShiftBlock]) = "Night", 30,
    BLANK()
)

Staffing Utilization =
DIVIDE([Scenario Arrival], [StaffCount], 0)

Capacity Utilization =
DIVIDE([Scenario Arrival], [Adjusted Beds], 0)

Waiting Time Index =
DIVIDE([Scenario Arrival], [BedCapacityFactor], 0)

Risk Index =
IF([Scenario Arrival] > [StaffCount], "Shortage", "Adequate")