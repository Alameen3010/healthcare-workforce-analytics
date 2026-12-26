# Validation & Testing Documentation

## 1. Overview

This document outlines the functional testing, KPI validation, data model verification, and quality assurance activities performed during the development of the Healthcare Workforce & Operational Analytics project.

The objective was to ensure that the Power BI report produced consistent calculations, responded correctly to user interactions, and supported reliable operational and workforce analysis.

## 2. Testing Objectives

- Verify the accuracy of KPI calculations.
- Reconcile visit outcome classifications.
- Validate regional and monthly filtering.
- Verify workforce capacity calculations.
- Confirm consistent filter propagation across fact tables.
- Test synchronized slicers.
- Validate dashboard navigation.
- Test filter reset functionality.
- Review conditional formatting.
- Verify individual staff performance reporting.

## 3. Testing Environment

| Component | Description |
|---|---|
| Reporting Tool | Microsoft Power BI Desktop |
| Data Source | Synthetic Excel dataset |
| Reporting Period | January - December 2026 |
| Visit Records | 10,000 |
| Staff Members | 100 |
| Clients | 500 |
| Dashboard Pages | 2 |
| DAX Measures | 10 |
| Model Relationships | 5 |

## 4. Testing Methodology

Testing was performed through a combination of:

- Manual calculation verification
- Expected versus actual result comparisons
- Regional filter testing
- Monthly filter testing
- Interactive dashboard testing
- Data model inspection
- DAX formula review
- Visual inspection
- Regression testing following corrective changes

The testing approach focused on report functionality and analytical consistency.

---

## 5. Operational KPI Validation

### Test Scenario: Overall Operational Performance

**Precondition:** Reporting Month and Service Area slicers are set to All.

| Test ID | KPI | Expected Result | Actual Result | Status |
|---|---|---:|---:|---|
| TC-001 | Total Visits | 10,000 | 10,000 | Pass |
| TC-002 | Completed Visits | 9,044 | 9,044 | Pass |
| TC-003 | Cancelled Visits | 764 | 764 | Pass |
| TC-004 | Missed Visits | 192 | 192 | Pass |
| TC-005 | Visit Completion Rate | 90.44% | 90.44% | Pass |
| TC-006 | Cancellation Rate | 7.64% | 7.64% | Pass |

### Visit Outcome Reconciliation

```text
Completed Visits + Cancelled Visits + Missed Visits

9,044 + 764 + 192 = 10,000
```

**Result:** Pass.

### Visit Completion Rate Verification

```text
Completed Visits / Total Visits

9,044 / 10,000 = 90.44%
```

**Result:** Pass.

### Cancellation Rate Verification

```text
Cancelled Visits / Total Visits

764 / 10,000 = 7.64%
```

**Result:** Pass.

### Supporting Evidence

![Operational Performance Dashboard](../images/operational-performance.png)

---

## 6. Workforce KPI Validation

### Test Scenario: Overall Workforce Performance

**Precondition:** Reporting Month and Service Area slicers are set to All.

| Test ID | KPI | Expected Result | Actual Result | Status |
|---|---|---:|---:|---|
| TC-007 | Active Staff | 100 | 100 | Pass |
| TC-008 | Active Clients | 500 | 500 | Pass |
| TC-009 | Staff Utilization Rate | 82.86% | 82.86% | Pass |
| TC-010 | Primary Assignment Rate | 57.86% | 57.86% | Pass |

### Supporting Evidence

![Workforce Performance Dashboard](../images/workforce-performance.png)

---

## 7. Regional Filter Testing

### Test Scenario: North Service Area

**Test Steps:**

1. Set Reporting Month to All.
2. Select North in the Service Area slicer.
3. Review the Operational Performance dashboard.
4. Navigate to the Workforce Performance dashboard.
5. Verify that the selected service area remains synchronized.
6. Review workforce KPIs and individual staff performance.

### Operational Results

| Test ID | KPI | Expected Result | Actual Result | Status |
|---|---|---:|---:|---|
| TC-011 | Total Visits | 2,000 | 2,000 | Pass |
| TC-012 | Completed Visits | 1,842 | 1,842 | Pass |
| TC-013 | Cancelled Visits | 124 | 124 | Pass |
| TC-014 | Missed Visits | 34 | 34 | Pass |
| TC-015 | Visit Completion Rate | 92.10% | 92.10% | Pass |
| TC-016 | Cancellation Rate | 6.20% | 6.20% | Pass |

### Workforce Results

| Test ID | KPI | Expected Result | Actual Result | Status |
|---|---|---:|---:|---|
| TC-017 | Active Staff | 20 | 20 | Pass |
| TC-018 | Active Clients | 100 | 100 | Pass |
| TC-019 | Staff Utilization Rate | 83.30% | 83.30% | Pass |
| TC-020 | Primary Assignment Rate | 59.15% | 59.15% | Pass |

### Regional Reconciliation

```text
1,842 + 124 + 34 = 2,000
```

**Result:** Pass.

The selected service area correctly filters operational and workforce metrics.

---

## 8. Monthly Filter Testing

### Test Scenario: January 2026

**Test Steps:**

1. Set Service Area to All.
2. Select 2026-01 in the Reporting Month slicer.
3. Navigate to the Operational Performance dashboard.
4. Review the operational KPIs.

| Test ID | KPI | Expected Result | Actual Result | Status |
|---|---|---:|---:|---|
| TC-021 | Total Visits | 856 | 856 | Pass |
| TC-022 | Completed Visits | 779 | 779 | Pass |
| TC-023 | Cancelled Visits | 63 | 63 | Pass |
| TC-024 | Missed Visits | 14 | 14 | Pass |
| TC-025 | Visit Completion Rate | 91.00% | 91.00% | Pass |
| TC-026 | Cancellation Rate | 7.36% | 7.36% | Pass |

### Monthly Reconciliation

```text
779 + 63 + 14 = 856
```

**Result:** Pass.

The Reporting Month slicer correctly restricts operational reporting to the selected period.

---

## 9. Interactive Functionality Testing

| Test ID | Feature | Expected Behaviour | Status |
|---|---|---|---|
| TC-027 | Reporting Month Slicer | Updates applicable report visuals | Pass |
| TC-028 | Service Area Slicer | Updates regional operational and workforce metrics | Pass |
| TC-029 | Synchronized Slicers | Preserves selected filters across report pages | Pass |
| TC-030 | Operational Navigation Button | Opens Operational Performance page | Pass |
| TC-031 | Workforce Navigation Button | Opens Workforce Performance page | Pass |
| TC-032 | Operational Reset Filters | Restores default slicer selections | Pass |
| TC-033 | Workforce Reset Filters | Restores default slicer selections | Pass |
| TC-034 | Individual Staff Selection | Updates applicable workforce visuals | Pass |
| TC-035 | Staff Utilization Formatting | Displays configured performance colours | Pass |
| TC-036 | Primary Assignment Formatting | Displays configured performance colours | Pass |

---

## 10. Data Model Verification

The data model was visually inspected to verify the relationship architecture.

| Test ID | Relationship | Expected Cardinality | Status |
|---|---|---|---|
| TC-037 | Staff to Visits | One-to-Many | Pass |
| TC-038 | Staff to Capacity | One-to-Many | Pass |
| TC-039 | Clients to Visits | One-to-Many | Pass |
| TC-040 | Calendar to Visits | One-to-Many | Pass |
| TC-041 | Calendar to Capacity | One-to-Many | Pass |

All five relationships use single-direction filtering from dimension tables to fact tables.

### Supporting Evidence

![Healthcare Data Model](../images/data-model.png)

---

## 11. Data Column Verification

### Test Scenario: PrimaryAssigned Indicator

| Test ID | Validation Check | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-042 | Data Type | Whole Number | Whole Number | Pass |
| TC-043 | Available Values | 0 and 1 | 0 and 1 | Pass |

The column was inspected using Power BI Table view and Column tools.

This verification supports the calculation logic used in the Primary Assignment Rate measure.

---

## 12. Issue Identification & Resolution

### Issue ID: DEF-001

**Title:** Incorrect regional staff utilization caused by inconsistent filter propagation.

**Category:** Data Modelling / Calculation Context

**Impact:** High analytical impact.

### Issue Description

During dashboard development, regional staff utilization values were unexpectedly low, approximately 16%.

The Staff Utilization Rate measure combined completed service minutes from the Visits table with available workforce minutes from the Capacity table.

However, the regional visual initially used the ServiceArea field from the Visits fact table.

### Root Cause

Filtering through Visits[ServiceArea] restricted the completed service minutes in the numerator without applying the same regional filter to the available workforce minutes in the denominator.

The result compared regional visit activity against a broader workforce capacity total.

### Corrective Action

The regional workforce visual and synchronized service area slicers were configured to use Staff[ServiceArea] instead.

The Staff dimension has active relationships with both Visits and Capacity, allowing regional filters to propagate consistently to both fact tables.

### Calculation Used

```dax
Staff Utilization Rate =
DIVIDE(
    SUM(Visits[CompletedMinutes]),
    SUM(Capacity[AvailableMinutes]),
    0
)
```

The DAX formula did not require modification. The issue was resolved by correcting the filter context.

### Post-Resolution Results

| Service Area | Staff Utilization Rate |
|---|---:|
| North | 83.30% |
| South | 82.93% |
| East | 82.86% |
| West | 82.85% |
| Central | 82.35% |

### Regression Testing

Following the corrective change:

- Regional workforce utilization was retested.
- Overall workforce utilization was reviewed.
- Regional operational KPIs were checked.
- Slicer synchronization was tested.
- Individual staff reporting was reviewed.

**Resolution Status:** Resolved.

### Lessons Learned

When a DAX measure combines values from multiple fact tables, filters should be applied through appropriate shared dimensions.

A mathematically correct DAX formula can still produce misleading results when evaluated under an inconsistent filter context.

---

## 13. Testing Summary

| Testing Category | Checks Documented | Result |
|---|---:|---|
| Operational KPI Validation | 6 | Pass |
| Workforce KPI Validation | 4 | Pass |
| Regional Filter Testing | 10 | Pass |
| Monthly Filter Testing | 6 | Pass |
| Interactive Functionality | 10 | Pass |
| Data Model Verification | 5 | Pass |
| Data Column Verification | 2 | Pass |
| Total | 43 | Pass |

### Summary Results

- Documented checks: 43
- Checks passed: 43
- Outstanding failures among documented checks: 0
- Documented technical issues resolved: 1

The documented checks consolidate manual verification and functional testing activities performed during report development.

---

## 14. Acceptance Criteria

| Acceptance Criterion | Status |
|---|---|
| Operational KPIs display expected values | Met |
| Workforce KPIs display expected values | Met |
| Visit outcome totals reconcile | Met |
| Regional filtering operates correctly | Met |
| Monthly filtering operates correctly | Met |
| Shared dimensions support workforce calculations | Met |
| Report navigation functions correctly | Met |
| Slicers remain synchronized | Met |
| Reset Filters functionality operates correctly | Met |
| Dashboard screenshots are available in the repository | Met |
| DAX measures are documented | Met |
| Data model and column definitions are documented | Met |

## 15. Testing Limitations

- Testing was conducted using synthetic healthcare operational data.
- Expected KPI values were established through manual calculations and previously observed report outputs.
- Matching expected report outputs confirms functional consistency but does not independently establish source data accuracy.
- A comprehensive source-level audit of every record was not performed.
- Automated regression testing was not implemented.
- Exhaustive testing of every possible filter combination was not performed.
- Performance and load testing were outside the project scope.
- Clinical outcomes and real-world operational improvements were not evaluated.

## 16. Conclusion

The documented functional checks demonstrate that the Power BI report supports consistent KPI reporting, interactive filtering, workforce utilization analysis, and operational performance monitoring within the tested scenarios.

The project also demonstrates practical troubleshooting through the identification and resolution of a filter-context issue affecting workforce utilization calculations.

## Related Documentation

- [Project Overview](../README.md)
- [DAX Measures & Calculation Documentation](dax-measures.md)
- [Data Dictionary & Model Documentation](data-dictionary.md)

## Author

Al-Ameen Alliu

Healthcare Workforce & Operational Analytics Project
