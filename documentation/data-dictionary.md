# Data Dictionary & Model Documentation

## Overview

This document describes the dataset structure, column definitions, table relationships, and analytical purpose of the Healthcare Workforce & Operational Analytics project.

The project uses synthetic healthcare operational data covering January to December 2026.

## Dataset Summary

| Attribute | Description |
|---|---|
| Data Source | Healthcare_Operations_Synthetic.xlsx |
| Reporting Period | January - December 2026 |
| Visit Records | 10,000 |
| Staff Members | 100 |
| Clients | 500 |
| Service Areas | 5 |
| Fact Tables | 2 |
| Dimension Tables | 3 |
| Data Columns | 25 |
| Model Relationships | 5 |
| DAX Measures | 10 |

## Data Model Architecture

![Healthcare Data Model](../images/data-model.png)

The analytical model consists of two fact tables and three dimension tables.

### Fact Tables

- Visits
- Capacity

### Dimension Tables

- Staff
- Clients
- Calendar

The Staff and Calendar dimensions are shared across both fact tables, enabling consistent operational and workforce analysis.

---

## 1. Visits Table

### Table Classification

Fact Table

### Description

Contains scheduled healthcare visit records, including visit outcomes, service duration, staff assignments, client information, and cancellation reasons.

### Granularity

One row per scheduled healthcare visit.

### Record Count

10,000 records.

### Column Definitions

| Column | Expected Data Type | Key Type | Description |
|---|---|---|---|
| VisitID | Text | Primary Key | Unique identifier for each scheduled visit |
| VisitDate | Date | Foreign Key | Date associated with the scheduled visit |
| ClientID | Text | Foreign Key | Identifier of the client associated with the visit |
| StaffID | Text | Foreign Key | Identifier of the staff member assigned to the visit |
| ServiceArea | Text | - | Geographic service area associated with the visit |
| Status | Text | - | Outcome classification of the scheduled visit |
| ScheduledMinutes | Whole Number | - | Planned duration of the visit in minutes |
| CompletedMinutes | Whole Number | - | Recorded completed service duration in minutes |
| CancellationReason | Text | - | Reason associated with a cancelled visit |
| PrimaryAssigned | Whole Number | - | Binary indicator of primary caregiver assignment |

### Status Values

| Value | Description |
|---|---|
| Completed | Scheduled visit was completed |
| Cancelled | Scheduled visit was cancelled |
| Missed | Scheduled visit was classified as missed |

### Cancellation Reason Values

| Value | Description |
|---|---|
| Client request | Cancellation initiated by the client |
| Scheduling conflict | Cancellation associated with a scheduling conflict |
| Authorization expired | Cancellation associated with expired service authorization |
| Staff unavailable | Cancellation associated with staff unavailability |
| None | No cancellation reason recorded |

### PrimaryAssigned Values

| Value | Description |
|---|---|
| 1 | Visit assigned to the client's primary caregiver |
| 0 | Visit not assigned to the client's primary caregiver |

The PrimaryAssigned column was inspected in Power BI Table view and confirmed to contain the numeric values 0 and 1.

### Analytical Applications

- Visit volume reporting
- Service delivery performance
- Cancellation analysis
- Missed visit monitoring
- Staff-level performance
- Primary caregiver assignment analysis
- Monthly and regional reporting

---

## 2. Capacity Table

### Table Classification

Fact Table

### Description

Contains available workforce capacity expressed in working minutes for each staff member and reporting month.

### Granularity

One intended record per staff member per reporting month.

### Column Definitions

| Column | Expected Data Type | Key Type | Description |
|---|---|---|---|
| StaffID | Text | Foreign Key | Identifier of the staff member |
| MonthStart | Date | Foreign Key | First day of the reporting month |
| AvailableMinutes | Whole Number | - | Available workforce capacity in minutes |

### Logical Composite Key

StaffID + MonthStart

The combination identifies the intended staff-month reporting grain.

### Analytical Applications

- Workforce capacity analysis
- Staff utilization calculations
- Monthly utilization trends
- Regional resource allocation analysis
- Individual staff utilization reporting

### Calculation Relationship

AvailableMinutes provides the denominator for the Staff Utilization Rate measure.

---

## 3. Staff Table

### Table Classification

Dimension Table

### Description

Contains staff identifiers, workforce roles, and assigned service areas.

### Granularity

One row per staff member.

### Record Count

100 staff members.

### Column Definitions

| Column | Expected Data Type | Key Type | Description |
|---|---|---|---|
| StaffID | Text | Primary Key | Unique identifier for each staff member |
| Role | Text | - | Professional role of the staff member |
| ServiceArea | Text | - | Assigned geographic service area |

### Workforce Roles

| Role | Description |
|---|---|
| PSW | Personal Support Worker |
| Nurse | Nursing staff member |

### Analytical Applications

- Staff-level reporting
- Workforce role analysis
- Regional workforce comparisons
- Staff utilization analysis
- Resource allocation reporting

### Model Design Note

The Staff dimension filters both the Visits and Capacity fact tables.

Staff[ServiceArea] is used for regional workforce filtering to ensure that completed service minutes and available workforce capacity are filtered consistently.

---

## 4. Clients Table

### Table Classification

Dimension Table

### Description

Contains client identifiers, designated primary caregivers, and assigned service areas.

### Granularity

One row per client.

### Record Count

500 clients.

### Column Definitions

| Column | Expected Data Type | Key Type | Description |
|---|---|---|---|
| ClientID | Text | Primary Key | Unique identifier for each client |
| PrimaryStaffID | Text | Reference Field | Identifier of the client's designated primary caregiver |
| ServiceArea | Text | - | Geographic service area associated with the client |

### Analytical Applications

- Client-level reporting
- Unique client analysis
- Primary caregiver assignment analysis
- Healthcare service coverage analysis

### Model Design Note

PrimaryStaffID references a staff identifier logically but does not have a separate active relationship to the Staff table in the current analytical model.

---

## 5. Calendar Table

### Table Classification

Dimension Table

### Description

Provides standardized date attributes for time-based operational and workforce analysis.

### Granularity

One row per calendar date.

### Reporting Period

January 1, 2026 - December 31, 2026.

### Column Definitions

| Column | Expected Data Type | Key Type | Description |
|---|---|---|---|
| Date | Date | Primary Key | Unique calendar date |
| Month | Text | - | Calendar month name |
| MonthNumber | Whole Number | - | Numeric month used for chronological organization |
| Quarter | Text | - | Calendar quarter classification |
| Year | Whole Number | - | Calendar year |
| YearMonth | Text | - | Reporting month identifier in YYYY-MM format |

### Analytical Applications

- Monthly reporting
- Chronological trend analysis
- Reporting period filtering
- Time-based KPI calculations
- Workforce capacity reporting

### Model Design Note

The Calendar dimension filters visit activity through VisitDate and workforce capacity through MonthStart.

Workforce capacity is recorded at monthly granularity. Consequently, workforce utilization is intended for monthly or broader reporting periods rather than arbitrary daily selections.

---

## Service Area Definitions

The dataset contains five simulated geographic service areas.

| Service Area |
|---|
| Central |
| East |
| North |
| South |
| West |

These service areas support regional comparisons and geographic segmentation of healthcare operational performance.

---

## Table Relationships

| Source Table | Source Column | Target Table | Target Column | Cardinality | Filter Direction |
|---|---|---|---|---|---|
| Staff | StaffID | Visits | StaffID | One-to-Many | Single |
| Staff | StaffID | Capacity | StaffID | One-to-Many | Single |
| Clients | ClientID | Visits | ClientID | One-to-Many | Single |
| Calendar | Date | Visits | VisitDate | One-to-Many | Single |
| Calendar | Date | Capacity | MonthStart | One-to-Many | Single |

## Relationship Design Principles

- Dimension tables provide descriptive attributes and filtering context.
- Fact tables contain operational events and measurable workforce capacity.
- One-to-many relationships connect dimension records to associated fact records.
- Single-direction filtering supports predictable filter propagation.
- Shared dimensions enable analysis across multiple fact tables.
- Fact tables are not directly joined to one another.

## Data Quality Considerations

The following data quality requirements support reliable analytical reporting:

| Quality Dimension | Requirement |
|---|---|
| Uniqueness | Visit, staff, client, and calendar identifiers should be unique within their respective tables |
| Referential Integrity | Fact table identifiers should correspond to valid dimension records |
| Completeness | Required identifiers and reporting dates should not be missing |
| Validity | Visit status values should conform to defined classifications |
| Consistency | Service area classifications should be consistent across related records |
| Numeric Validity | Scheduled, completed, and available minutes should be non-negative |
| Binary Validity | PrimaryAssigned should contain only 0 or 1 |
| Temporal Consistency | Visit and capacity dates should fall within the intended reporting period |
| Capacity Granularity | Each staff-month combination should have one capacity record |

These requirements describe intended data quality constraints. They do not constitute an independently completed audit of every source record.

## Data Type Verification

Column definitions and expected data types are based on the analytical model, visible table structures, and the intended use of each field.

The PrimaryAssigned column was explicitly verified as a Whole Number containing the values 0 and 1.

Other column data types should be confirmed against Power BI Column tools or Power Query metadata when performing a comprehensive source audit.

## Related Documentation

- [DAX Measures & Calculation Documentation](dax-measures.md)
- [Project Overview](../README.md)

## Data Privacy & Limitations

All datasets used in this project are synthetic and intended for educational and portfolio demonstration purposes.

The dataset does not represent actual healthcare patients, employees, or employer operations.

The model supports operational analysis but does not establish clinical outcomes, patient satisfaction, or actual organizational performance.

## Author

Al-Ameen Alliu

Healthcare Workforce & Operational Analytics Project
