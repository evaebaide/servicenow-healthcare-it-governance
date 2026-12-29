# Healthcare IT Governance & CMDB Analytics

## Project Overview

An independent ServiceNow proof of concept for a fictional
healthcare organization, Evergreen Healthcare, demonstrating
CMDB governance, configuration data quality, business process
consulting, remediation and governance analytics.

## Business Challenge

Incomplete configuration item ownership and support group
information can reduce accountability, affect IT service delivery
and create governance and audit readiness challenges.

## Proposed Solution

Implement a structured healthcare CMDB inventory, establish
ownership and accountability requirements, identify data quality
deficiencies, perform corrective actions and monitor governance
performance through ServiceNow Platform Analytics.

## Technologies and Frameworks

- ServiceNow Personal Developer Instance (PDI)
- Configuration Management Database (CMDB)
- ServiceNow Form Builder
- IT Service Management (ITSM)
- ITIL 4
- Business Process Consulting
- GitHub and Markdown

## Implementation

The proof of concept includes:

- Creation of synthetic healthcare user records.
- Configuration of healthcare IT support groups.
- Business Application and Database CI configuration.
- Business Application form configuration.
- CMDB ownership and support group assessment.
- Governance deficiency identification.
- Manual remediation and functional validation.
- Governance KPI calculations.
- CI classification review and correction
- Live ServiceNow Platform Analytics dashboard
- Configuration of five governance single-score visualizations
- CI class distribution visualization
- Configuration item distribution by owner
- Dynamic multi-select CI class filtering
- Dashboard functional validation
- Before-and-after governance performance assessment

## Implementation Status

| Version | Component | Status |
|---|---|---|
| v0.1 | CMDB Governance MVP | Completed |
| v0.2 | Data Quality Assessment and Remediation | Completed |
| v0.3 | Platform Analytics Dashboard and Dynamic Filtering | Completed |
| v0.3.1 | Performance Analytics Formula Indicators | Planned |
| v0.3.2 | Expanded Dataset and Advanced Analytics | Planned |
| v0.4 | Flow Designer Remediation Automation | Planned |
| v0.5 | Healthcare Risk and Compliance Management | Planned |
| v0.6 | AI Governance and Compliance Agents | Planned |
| v1.0 | Integrated Healthcare Governance POC | Planned |

## Governance Performance

The assessment identified deficiencies in CI ownership,
support group assignment and CI classification.

| Governance Metric | Before | After |
|---|---:|---:|
| Total Configuration Items | 3 | 3 |
| CIs with Assigned Owners | 1 | 3 |
| Missing CI Owners | 2 | 0 |
| CIs with Support Groups | 2 | 3 |
| Missing Support Groups | 1 | 0 |
| Ownership Completeness | 33.3% | 100% |
| Support Group Completeness | 66.7% | 100% |
| Identified CI Classification Errors | 1 | 0 |

The remediation improved ownership accountability,
technical support coverage and CI classification accuracy
within the synthetic healthcare CMDB.

Ownership and support group percentages were calculated
manually and validated against live dashboard counts.

These results represent a controlled three-CI proof of concept
and are not native CMDB Health aggregate scores.

## Platform Analytics Dashboard

The Evergreen Healthcare CMDB Governance Dashboard
provides live visibility into configuration item ownership,
support group coverage and CI classification.

### Implemented Visualizations

- Total Healthcare CIs
- CIs with Assigned Owners
- Missing CI Owners
- CIs with Support Groups
- Missing Support Groups
- Healthcare CI Class Distribution
- Healthcare CIs by Owner

### Interactive Filtering

A dynamic multi-select CI Class filter allows users
to assess Business Applications and Databases
individually or collectively.

### Dashboard Implementation

[Platform Analytics Configuration Guide](platform-analytics/dashboard-configuration.md)

## Business Process Consulting Documentation

- [Business Requirements](business-process-consulting/business-requirements.md)
- [Requirements Traceability](business-process-consulting/requirements-traceability.md)
- [Target Governance Process](business-process-consulting/to-be-process.md)

## CMDB Governance Documentation

- [Governance Policy](cmdb-governance/governance-policy.md)
- [KPI Dictionary](cmdb-governance/kpi-dictionary.md)
- [Remediation Results](cmdb-governance/remediation-results.md)

## Technical Configuration

- [PDI Configuration Guide](servicenow-configuration/pdi-configuration-guide.md)
- [Synthetic CI Dataset](data/ci-inventory-planned.csv)

## Testing and Validation

- [Functional Test Results](testing/uat-results.md)

## Implementation Evidence

### CMDB Governance Dashboard - Initial Governance Deficiencies

The initial dashboard identified missing CI owners,
missing support groups, and a CI classification deficiency.

![Initial Governance Assessment](screenshots/07-dashboard-ci-classification-issue.png)

### CMDB Governance Dashboard - After Remediation

![Post-Remediation Governance Dashboard](screenshots/08-cmdb-governance-dashboard-after.png)

### Interactive Dashboard Validation

- [Database Filter Validation](screenshots/09-dashboard-filter-database.png)
- [Business Application Filter Validation](screenshots/10-dashboard-filter-business-application.png)
- [Multi-Select Filter Validation](screenshots/11-dashboard-filter-multi-select.png)

### CMDB Remediation Evidence

- [Patient Portal Remediation](screenshots/04-patient-portal-remediation.png)
- [Clinical Database Remediation](screenshots/05-clinical-database-remediation.png)
- [Final CMDB Inventory](screenshots/06-cmdb-inventory-after.png)

[View All Implementation Screenshots](screenshots/)

## Future Enhancements

- Performance Analytics formula indicators
- Historical governance KPI collection and trend analysis
- Expanded synthetic healthcare CMDB dataset
- CI owner and support group interactive filters
- Automated remediation through Flow Designer
- Healthcare security control assessments
- NIST and healthcare cybersecurity framework alignment
- AI-powered governance and compliance monitoring
- User training and technical enablement

## Disclaimer

This is an independent learning and portfolio proof of concept.
All organization and system details are fictional. No patient,
employer or production system data is used.

The project does not represent a production healthcare
implementation or certification of regulatory compliance.

## Author

**Eva Okhankhuele, D.Eng.**

Doctor of Engineering in Cybersecurity Analytics

### Professional Certifications

- ServiceNow Certified System Administrator (CSA)
- ITIL 4 Foundation
- CompTIA Security+

### ServiceNow Micro-Certifications

- Configure the CMDB
- CMDB Health
- Flow Designer
- Executive Micro-Certification - Agentic AI

### ServiceNow Career Journey Credentials

- Associate AI System Administrator

### Additional Credentials

- IT Audit & GRC Certificate
- Data Analytics & Visualization Certificate

### Professional Expertise

ServiceNow • IT Governance • Business Process Consulting •
Cybersecurity Analytics • GRC • Intelligent Automation
