# Target CMDB governance process
Status: Draft, manual MVP; automation is planned.
```mermaid
flowchart TD
 A[Register CI] --> B[Validate owner and support group]
 B --> C{Both present?}
 C -->|No| D[Record deficiency]
 D --> E[Confirm owner and support team]
 E --> F[Remediate CI]
 F --> B
 C -->|Yes| G[Record validation]
 G --> H[Report governance KPIs]
```
AS-IS: incomplete CI records and inconsistent accountability (fictional scenario).
TO-BE: record ownership, assess against policy, resolve gaps, verify and report.
Roles: CI Owner (accountable for CI data), Support Group (technical support), CMDB Manager (quality and remediation coordination), IT Governance Manager (oversight).
