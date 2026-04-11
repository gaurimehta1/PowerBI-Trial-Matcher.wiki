# 📊 MIMIC Dataset Schema
We use a schema inspired by **MIMIC-III** (an anonymized clinical dataset):

- **Admissions Table**
  - `PatientID` (anonymized)
  - `DayName`, `DayType`
  - `HourOfDay`
  - `Scenario` (Normal/Surge)

- **Beds Table**
  - `BedID`
  - `Capacity`
  - `AdjustedCapacity`

- **Staffing Table**
  - `ShiftBlock` (Morning, Evening, Night)
  - `StaffCount`

Derived fields include **Scenario Arrival**, **BedDays**, and **WaitingTimeIndex**.

---