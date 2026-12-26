# Healthcare Workforce & Operational Analytics

An end-to-end Power BI analytics project designed to evaluate healthcare service delivery, workforce utilization, scheduling efficiency, and continuity of care.

This project transforms synthetic healthcare operational data into an interactive, decision-support dashboard that enables managers to monitor key performance indicators, identify operational gaps, and explore workforce allocation opportunities.

## Project Overview

Healthcare service providers must balance client demand, staff availability, scheduling efficiency, and continuity of care while maintaining reliable service delivery.

This project simulates a healthcare operations reporting environment and addresses the following business questions:

- How effectively are scheduled healthcare visits being completed?
- What are the leading causes of visit cancellations?
- How does operational performance vary across service areas?
- How efficiently is available workforce capacity being utilized?
- How consistently are clients assigned to their primary caregivers?
- What opportunities exist to improve scheduling and resource allocation?

## Tools & Technologies

| Technology | Application |
|---|---|
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and analytical measures |
| Microsoft Excel | Source data and structured datasets |
| Relational Data Modelling | Table relationships and filter propagation |
| GitHub | Project documentation and portfolio hosting |

## Dataset Overview

The project uses a synthetic healthcare dataset representing operations from January to December 2026.

| Metric | Volume |
|---|---:|
| Scheduled Visits | 10,000 |
| Healthcare Staff | 100 |
| Clients | 500 |
| Service Areas | 5 |
| Reporting Period | 12 Months |
| Data Model Tables | 5 |
| DAX Measures | 10 |
| Dashboard Pages | 2 |

The five service areas are Central, East, North, South, and West.

The workforce includes Personal Support Workers (PSWs) and Nurses.

## Dashboard 1: Operational Performance

![Operational Performance Dashboard](images/operational-performance.png)

The Operational Performance dashboard provides an overview of healthcare service delivery, visit outcomes, cancellation patterns, and regional performance.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Visits | 10,000 |
| Completed Visits | 9,044 |
| Visit Completion Rate | 90.44% |
| Cancelled Visits | 764 |
| Missed Visits | 192 |
| Cancellation Rate | 7.64% |

### Analytical Features

- Monthly scheduled and completed visit trends
- Cancellation reason analysis
- Regional service delivery comparisons
- Dynamic reporting month and service area filters
- Colour-coded performance indicators

## Dashboard 2: Workforce Performance

![Workforce Performance Dashboard](images/workforce-performance.png)

The Workforce Performance dashboard evaluates staff capacity utilization, caregiver assignment consistency, and individual staff performance.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Active Staff | 100 |
| Active Clients | 500 |
| Staff Utilization Rate | 82.86% |
| Primary Assignment Rate | 57.86% |

### Analytical Features

- Monthly workforce utilization trends
- Staff utilization comparisons across service areas
- Individual staff performance reporting
- Conditional formatting for performance monitoring
- Interactive staff-level analysis
- Dynamic workforce and client metrics

## Data Preparation & Transformation

Power Query was used to prepare the source dataset for analytical reporting.

The data preparation process included:

- Importing structured Excel datasets
- Reviewing column names and data types
- Preparing date fields for time-based analysis
- Organizing operational and workforce data
- Preparing relationship keys for relational modelling

## Data Model

![Healthcare Data Model](images/data-model.png)

The project uses a dimensional data model with two fact tables and three dimension tables.

### Fact Tables

| Table | Description |
|---|---|
| Visits | Scheduled visits, visit outcomes, service duration, caregiver assignments, and cancellation reasons |
| Capacity | Monthly available working minutes for each staff member |

### Dimension Tables

| Table | Description |
|---|---|
| Staff | Staff identifiers, roles, and service areas |
| Clients | Client identifiers, primary caregiver assignments, and service areas |
| Calendar | Date, month, quarter, year, and reporting period attributes |

### Table Relationships

| Dimension Table | Fact Table | Cardinality |
|---|---|---|
| Staff | Visits | One-to-Many |
| Staff | Capacity | One-to-Many |
| Clients | Visits | One-to-Many |
| Calendar | Visits | One-to-Many |
| Calendar | Capacity | One-to-Many |

Single-direction relationships support consistent filter propagation from dimension tables to fact tables.

Shared Staff and Calendar dimensions allow operational and workforce metrics to respond consistently to regional and monthly filters.

## DAX Measures & KPI Definitions

Ten DAX measures were developed to support dynamic analytical reporting.

| Measure | Definition |
|---|---|
| Total Visits | Total number of visit records |
| Completed Visits | Number of visits with completed status |
| Cancelled Visits | Number of visits with cancelled status |
| Missed Visits | Number of visits with missed status |
| Visit Completion Rate | Completed visits divided by total visits |
| Cancellation Rate | Cancelled visits divided by total visits |
| Active Staff | Distinct staff represented in visit records |
| Active Clients | Distinct clients represented in visit records |
| Staff Utilization Rate | Completed service minutes divided by available staff minutes |
| Primary Assignment Rate | Percentage of visits assigned to the client's primary caregiver |

### Example DAX Calculations

**Staff Utilization Rate**

```dax
Staff Utilization Rate =
DIVIDE(
    SUM(Visits[CompletedMinutes]),
    SUM(Capacity[AvailableMinutes]),
    0
)
```

**Active Staff**

```dax
Active Staff =
DISTINCTCOUNT(Visits[StaffID])
```

These measures respond dynamically to applicable report filters, supporting analysis across reporting periods, service areas, and individual staff members.

## Interactive Dashboard Features

- Synchronized reporting month and service area slicers
- Interactive visual cross-filtering
- Page navigation between operational and workforce dashboards
- Reset Filters functionality
- Dynamic KPI calculations
- Conditional performance formatting
- Individual staff performance analysis
- Monthly trend reporting
- Regional performance comparisons

## Key Business Insights

### 1. Service Delivery Performance

The overall visit completion rate was 90.44%, with 9,044 completed visits out of 10,000 scheduled visits.

A total of 956 visits were not completed, consisting of 764 cancellations and 192 missed visits.

### 2. Cancellation Drivers

Client requests and scheduling conflicts were the leading cancellation reasons, followed by authorization expiry and staff unavailability.

These findings highlight opportunities to investigate appointment coordination and scheduling processes.

### 3. Workforce Utilization

Overall staff utilization was 82.86%, which is 2.14 percentage points below the illustrative performance target of 85%.

Monthly utilization peaked in May and declined toward the end of the reporting period.

### 4. Continuity of Care

The primary assignment rate was 57.86%, indicating that a substantial proportion of visits were assigned to caregivers other than the client's designated primary caregiver.

This presents an opportunity to investigate caregiver assignment consistency.

### 5. Regional Performance

| Service Area | Visit Completion Rate | Staff Utilization |
|---|---:|---:|
| North | 92.10% | 83.30% |
| Central | 90.65% | 82.35% |
| West | 90.40% | 82.85% |
| South | 89.60% | 82.93% |
| East | 89.45% | 82.86% |

North recorded the highest visit completion rate and staff utilization rate.

East recorded the lowest visit completion rate, while Central recorded the lowest staff utilization rate.

These differences provide a starting point for further investigation into regional scheduling and resource allocation practices.

## Business Recommendations

| Area | Proposed Recommendation |
|---|---|
| Service Delivery | Investigate missed visits and strengthen backup staff coverage |
| Cancellation Management | Introduce proactive appointment reminders and earlier identification of scheduling conflicts |
| Workforce Utilization | Review workload distribution, staff availability, and scheduling efficiency |
| Continuity of Care | Prioritize primary caregiver assignments where operationally feasible |
| Regional Performance | Investigate differences between service areas and identify transferable practices |
| Performance Monitoring | Establish recurring KPI reviews to identify emerging operational trends |

These recommendations represent proposed improvement opportunities rather than measured business outcomes.

## Validation & Quality Assurance

The dashboard was functionally tested to verify KPI consistency and interactive reporting behaviour.

Validation activities included:

- Reconciling completed, cancelled, and missed visits against total visits
- Verifying visit completion and cancellation rate calculations
- Testing regional and monthly filtering
- Checking workforce KPI responses to service area filters
- Testing synchronized slicers across both report pages
- Verifying page navigation and filter reset functionality
- Reviewing conditional formatting behaviour
- Checking individual staff performance reporting

All tested dashboard interactions produced the expected results.

## Repository Structure

```text
healthcare-workforce-analytics/
|
|-- dashboard/
|   |-- Healthcare_Workforce_Operational_Analytics.pbix
|
|-- data/
|   |-- Healthcare_Operations_Synthetic.xlsx
|
|-- images/
|   |-- operational-performance.png
|   |-- workforce-performance.png
|   |-- data-model.png
|
|-- documentation/
|
|-- README.md
```

## Getting Started

### Requirements

- Microsoft Power BI Desktop

### Instructions

1. Download or clone this repository.
2. Open the Power BI file located in the dashboard folder.
3. Navigate to either dashboard page to explore the report.
4. Use the Reporting Month and Service Area slicers to interact with the data.
5. Use the Reset Filters button to restore the default dashboard view.

If refreshing the dataset produces a source path error:

1. Open Power BI Desktop.
2. Select Transform Data > Data Source Settings.
3. Select the Excel data source and choose Change Source.
4. Browse to the Excel workbook located in the data folder.
5. Apply the changes and refresh the report.

## Skills Demonstrated

- Business Intelligence and Reporting
- Business and Operational Analysis
- Healthcare Workforce Analytics
- Data Preparation and Transformation
- Relational and Dimensional Data Modelling
- DAX Measure Development
- KPI Design and Performance Monitoring
- Interactive Dashboard Development
- Data Visualization and Storytelling
- Functional Testing and Data Validation
- Evidence-Based Business Recommendations
- Technical Documentation

## Data Disclaimer

This project was developed using synthetic healthcare operational data for educational and portfolio demonstration purposes.

It does not contain real patient records, confidential employee information, or proprietary employer data.

Performance thresholds are illustrative and do not represent validated healthcare industry benchmarks.

## Technical Documentation

Additional technical documentation is available for a detailed understanding of the analytical model, calculation logic, and quality assurance process.

| Document | Description |
|---|---|
| [DAX Measures](documentation/dax-measures.md) | All 10 DAX formulas, calculation logic, measure dependencies, and KPI validation |
| [Data Dictionary](documentation/data-dictionary.md) | Definitions of 25 data columns, five relational tables, data types, and model relationships |
| [Validation & Testing](documentation/validation-testing.md) | Manual validation checks, functional testing, defect resolution, and regression testing |

## Author

**Al-Ameen Alliu**

Bachelor of Engineering - Computer Systems Engineering  
Carleton University

Interested in business analysis, data analytics, business intelligence, operational performance, and technology-driven process improvement.

GitHub: [Alameen3010](https://github.com/Alameen3010)
