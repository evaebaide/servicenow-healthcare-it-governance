# CMDB Governance KPI Dictionary

## Purpose

Measure healthcare configuration item ownership and
support group completeness before and after remediation.

## Assessment Scope

- ServiceNow Personal Developer Instance
- Configuration Item table: cmdb_ci
- Filter: Name starts with LAB-HC-
- Three synthetic healthcare configuration items

## KPI Definitions

| KPI ID | KPI | Calculation | Target |
|---|---|---|---|
| KPI-001 | Ownership Completeness | CIs with owners / Total CIs x 100 | 100% |
| KPI-002 | Support Group Completeness | CIs with support groups / Total CIs x 100 | 100% |
| KPI-003 | Missing CI Owners | Count of CIs without owners | 0 |
| KPI-004 | Missing Support Groups | Count of CIs without support groups | 0 |

## Assessment Results

| Metric | Before Remediation | After Remediation |
|---|---:|---:|
| Total Configuration Items | 3 | 3 |
| CIs with Assigned Owners | 1 | 3 |
| CIs without Owners | 2 | 0 |
| CIs with Support Groups | 2 | 3 |
| CIs without Support Groups | 1 | 0 |
| Ownership Completeness | 33.3% | 100% |
| Support Group Completeness | 66.7% | 100% |

## Business Value

The remediation exercise improves accountability for
healthcare IT configuration items by identifying designated
owners and support teams.

## Measurement Method

Results are calculated using ServiceNow configuration item
list filters and manually calculated percentages.

## Limitations

The dataset contains three synthetic records.
These are custom governance completeness KPIs, not the
ServiceNow native CMDB Health aggregate score.

Platform Analytics dashboard integration is in progress.
