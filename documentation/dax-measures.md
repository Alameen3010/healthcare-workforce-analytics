# DAX Measures & Calculation Documentation

## Overview

This document provides the technical specifications for the 10 Data Analysis Expressions (DAX) measures developed for the Healthcare Workforce & Operational Analytics project.

All measures are stored in the Visits table and support dynamic reporting across applicable reporting months, service areas, and staff members.

## Measure Summary

| Measure | Data Format | Overall Result |
|---|---|---:|
| Total Visits | Whole Number | 10,000 |
| Completed Visits | Whole Number | 9,044 |
| Cancelled Visits | Whole Number | 764 |
| Missed Visits | Whole Number | 192 |
| Visit Completion Rate | Percentage | 90.44% |
| Cancellation Rate | Percentage | 7.64% |
| Active Staff | Whole Number | 100 |
| Active Clients | Whole Number | 500 |
| Staff Utilization Rate | Percentage | 82.86% |
| Primary Assignment Rate | Percentage | 57.86% |

Overall results represent the complete reporting period with no report slicer selections applied.

---

## 1. Total Visits

### DAX Formula

```dax
Total Visits = COUNTROWS(Visits)
```

### Calculation Logic

Counts the number of rows in the Visits fact table within the current filter context.

### Business Purpose

Measures total scheduled healthcare visit volume, regardless of visit outcome.

### Validated Result

10,000 visits.

### Dependencies

- Visits table
- COUNTROWS function

---

## 2. Completed Visits

### DAX Formula

```dax
Completed Visits =
CALCULATE(
    [Total Visits],
    Visits[Status] = "Completed"
)
```

### Calculation Logic

Uses CALCULATE to evaluate the Total Visits measure with the visit status restricted to Completed.

### Business Purpose

Measures successfully delivered healthcare visits and supports service delivery performance monitoring.

### Validated Result

9,044 completed visits.

### Dependencies

- Total Visits measure
- Visits[Status]
- CALCULATE function

---

## 3. Cancelled Visits

### DAX Formula

```dax
Cancelled Visits =
CALCULATE(
    [Total Visits],
    Visits[Status] = "Cancelled"
)
```

### Calculation Logic

Evaluates the Total Visits measure with the visit status restricted to Cancelled.

### Business Purpose

Quantifies cancelled appointments and supports investigation into scheduling inefficiencies and cancellation drivers.

### Validated Result

764 cancelled visits.

### Dependencies

- Total Visits measure
- Visits[Status]
- CALCULATE function

---

## 4. Missed Visits

### DAX Formula

```dax
Missed Visits =
CALCULATE(
    [Total Visits],
    Visits[Status] = "Missed"
)
```

### Calculation Logic

Evaluates the Total Visits measure with the visit status restricted to Missed.

### Business Purpose

Identifies scheduled visits that were classified as missed rather than completed or cancelled.

This measure supports service reliability monitoring and investigation into potential coverage gaps.

### Validated Result

192 missed visits.

### Dependencies

- Total Visits measure
- Visits[Status]
- CALCULATE function

---

## 5. Visit Completion Rate

### DAX Formula

```dax
Visit Completion Rate =
DIVIDE([Completed Visits], [Total Visits], 0)
```

### Calculation Logic

Divides completed visits by total visits.

The DIVIDE function returns zero when the denominator is zero or blank.

### Business Purpose

Evaluates the proportion of scheduled healthcare visits that were successfully completed.

### Validated Result

9,044 / 10,000 = 90.44%

### Dependencies

- Completed Visits measure
- Total Visits measure
- DIVIDE function

---

## 6. Cancellation Rate

### DAX Formula

```dax
Cancellation Rate =
DIVIDE([Cancelled Visits], [Total Visits], 0)
```

### Calculation Logic

Divides cancelled visits by total visits.

The DIVIDE function provides safe handling of zero or blank denominators.

### Business Purpose

Monitors appointment cancellation frequency and supports scheduling performance analysis.

### Validated Result

764 / 10,000 = 7.64%

### Dependencies

- Cancelled Visits measure
- Total Visits measure
- DIVIDE function

---

## 7. Active Staff

### DAX Formula

```dax
Active Staff =
DISTINCTCOUNT(Visits[StaffID])
```

### Calculation Logic

Counts distinct staff identifiers represented in the Visits fact table within the current filter context.

### Business Purpose

Measures workforce participation during the selected reporting period.

Unlike counting all records in the Staff dimension, this measure identifies staff represented in visit activity.

### Validated Result

100 staff members.

### Dependencies

- Visits[StaffID]
- DISTINCTCOUNT function

### Interpretation Note

This measure represents staff associated with visit records, including completed, cancelled, and missed visits. It does not exclusively count staff who completed visits.

---

## 8. Active Clients

### DAX Formula

```dax
Active Clients =
DISTINCTCOUNT(Visits[ClientID])
```

### Calculation Logic

Counts distinct client identifiers represented in the Visits fact table within the current filter context.

### Business Purpose

Measures the number of unique clients associated with scheduled healthcare visit activity.

### Validated Result

500 clients.

### Dependencies

- Visits[ClientID]
- DISTINCTCOUNT function

### Interpretation Note

This measure includes clients associated with scheduled visit records regardless of visit outcome.

---

## 9. Staff Utilization Rate

### DAX Formula

```dax
Staff Utilization Rate =
DIVIDE(
    SUM(Visits[CompletedMinutes]),
    SUM(Capacity[AvailableMinutes]),
    0
)
```

### Calculation Logic

Aggregates completed service minutes from the Visits fact table and divides them by available staff minutes from the Capacity fact table.

### Business Purpose

Evaluates the proportion of available workforce capacity utilized for completed healthcare service delivery.

This measure supports workforce planning, workload allocation, and scheduling efficiency analysis.

### Validated Result

82.86%

### Dependencies

- Visits[CompletedMinutes]
- Capacity[AvailableMinutes]
- SUM function
- DIVIDE function
- Staff dimension
- Calendar dimension

### Data Modelling Considerations

This measure combines information from two separate fact tables.

The Staff and Calendar dimensions provide shared filtering across both Visits and Capacity.

Using Staff[ServiceArea] for regional workforce analysis ensures that both completed service minutes and available staff minutes are filtered consistently.

Using Visits[ServiceArea] alone would filter the numerator without necessarily filtering the denominator, potentially producing misleading utilization results.

### Interpretation Note

Utilization measures completed service minutes relative to available capacity. It does not directly measure employee productivity, care quality, or non-visit responsibilities.

---

## 10. Primary Assignment Rate

### DAX Formula

```dax
Primary Assignment Rate =
DIVIDE(
    SUM(Visits[PrimaryAssigned]),
    [Total Visits],
    0
)
```

### Calculation Logic

Aggregates the PrimaryAssigned indicator and divides the result by total visits.

The indicator is interpreted as a binary assignment flag, where 1 represents a primary caregiver assignment and 0 represents a non-primary assignment.

### Business Purpose

Measures caregiver assignment consistency and supports continuity-of-care analysis.

### Validated Result

57.86%

### Dependencies

- Visits[PrimaryAssigned]
- Total Visits measure
- SUM function
- DIVIDE function

### Interpretation Note

The denominator includes all scheduled visits, not exclusively completed visits.

This measure is an assignment-based indicator of continuity of care rather than a direct measurement of patient satisfaction or clinical outcomes.

---

## Measure Dependency Structure

```text
Total Visits
|
|-- Completed Visits
|   |-- Visit Completion Rate
|
|-- Cancelled Visits
|   |-- Cancellation Rate
|
|-- Missed Visits
|
|-- Primary Assignment Rate

Independent Measures
|
|-- Active Staff
|-- Active Clients
|-- Staff Utilization Rate
```

## DAX Functions Demonstrated

| Function | Application |
|---|---|
| COUNTROWS | Counts fact table records |
| CALCULATE | Evaluates measures under modified filter context |
| DIVIDE | Performs safe division |
| DISTINCTCOUNT | Counts unique staff and client identifiers |
| SUM | Aggregates service minutes, capacity, and assignment indicators |

## Filter Context & Dynamic Reporting

The measures respond to applicable report filters through the dimensional data model.

### Reporting Month

The Calendar dimension filters:

- Visit activity through VisitDate
- Workforce capacity through MonthStart

### Service Area

The Staff dimension filters:

- Visit activity associated with staff
- Available workforce capacity

### Individual Staff

Staff identifiers support staff-level analysis of:

- Total visits
- Completed visits
- Staff utilization
- Primary assignment rate

Shared dimension tables support consistent filtering across the two fact tables.

## Conditional Formatting

Illustrative performance thresholds were implemented to support visual performance monitoring.

### Staff Utilization Rate

| Performance Range | Colour |
|---|---|
| Below 75% | Red |
| 75% to below 85% | Amber |
| 85% and above | Green |

### Primary Assignment Rate

| Performance Range | Colour |
|---|---|
| Below 50% | Red |
| 50% to below 70% | Amber |
| 70% and above | Green |

Percentage measures are stored as decimal values. Conditional formatting rules therefore use numeric thresholds such as 0.75 and 0.85.

These thresholds are illustrative and are not validated healthcare industry benchmarks.

## Calculation Validation

### Overall Visit Reconciliation

```text
Completed Visits + Cancelled Visits + Missed Visits
= 9,044 + 764 + 192
= 10,000
```

Result: Passed.

### Visit Completion Rate

```text
9,044 / 10,000 = 90.44%
```

Result: Passed.

### Cancellation Rate

```text
764 / 10,000 = 7.64%
```

Result: Passed.

### North Service Area Filter

| Measure | Validated Result |
|---|---:|
| Total Visits | 2,000 |
| Completed Visits | 1,842 |
| Cancelled Visits | 124 |
| Missed Visits | 34 |
| Visit Completion Rate | 92.10% |
| Cancellation Rate | 6.20% |
| Active Staff | 20 |
| Active Clients | 100 |
| Staff Utilization Rate | 83.30% |
| Primary Assignment Rate | 59.15% |

Result: Passed.

## Calculation Limitations

- All results are based on synthetic healthcare operational data.
- Utilization is based on completed visit minutes rather than all employee responsibilities.
- Active staff and active clients are defined by visit records rather than employment or enrolment status.
- Primary assignment rate includes all scheduled visit records.
- DIVIDE returns zero when the denominator is zero or blank, which may require additional interpretation in periods without activity.
- Performance thresholds are illustrative.
- Functional validation confirms tested report behaviour but does not constitute an independent audit of the underlying dataset.

## Author

Al-Ameen Alliu

Healthcare Workforce & Operational Analytics Project
