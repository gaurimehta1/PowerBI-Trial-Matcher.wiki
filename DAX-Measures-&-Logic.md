# Technical Implementation
Below are the primary DAX measures used to calculate matching efficiency.

### 1. Match Rate Percentage
```dax
Match Rate % = 
DIVIDE(
    COUNTROWS(FILTER('Matches', 'Matches'[Status] = "Qualified")),
    COUNTROWS('Patients')
)