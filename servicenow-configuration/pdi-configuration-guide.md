# PDI configuration guide

## Implementation Status

| Component | Status |
|---|---|
| Reference records configuration | Completed |
| Healthcare CI configuration | Completed |
| Baseline governance assessment | Completed |
| Manual remediation | Completed |
| Functional validation | Completed |
| Platform Analytics dashboard | In Progress |
| Public portfolio release | Pending |

## 1. Create reference records
All navigator: sys_user.list > New. Create Morgan Lab (lab.hc.morgan), Jordan Lab (lab.hc.jordan), Taylor Lab (lab.hc.taylor). Keep active, no unnecessary roles, no real emails or credentials. Submit each.
All navigator: sys_user_group.list > New. Name LAB-HC IT Support. Submit. Optionally add the three test users under Group Members.

## 2. Create CIs (Core UI)
All navigator: cmdb_ci_business_app.list > New. Create LAB-HC-EHR with Owned by Morgan Lab, group LAB-HC IT Support; create LAB-HC-Patient-Portal with blank owner, group LAB-HC IT Support.
All navigator: cmdb_ci_database.list > New. Create LAB-HC-Clinical-DB with blank owner and group. Enter synthetic descriptive values if required.
See data/ci-inventory-planned.csv for reference; it is not an import-ready transform set.
If a field is hidden, use Configure > Form Layout when available and add the existing field. If a field is mandatory or unavailable, do not disable validations or invent duplicate fields: document the limitation and ask for guidance. Core UI creation does not establish IRE-based identification validation.

### Configuration Notes

During the Business Application configuration,
ServiceNow Form Builder was used to add existing
ownership and support group fields to the form.

The following field mappings were verified:

| Display Label | Technical Field Name |
|---|---|
| Name | name |
| Business owner | owned_by |
| Description | short_description |
| Support group | support_group |

The Business Application class displays the owned_by
field as Business owner and the short_description
field as Description.

Additional duplicate ownership and description
fields were not required.

## 3. Baseline
All navigator: cmdb_ci.list. Filter Name starts with LAB-HC-. Run. Expect 3 records. Personalize columns: Name, Class, Owned by, Support group, Updated.
Capture inventory. Add AND Owned by is empty. Run; expect 2. Capture. Remove this condition and add AND Support group is empty; expect 1. Capture. Record actual counts and calculate KPIs.

## 4. Remediate and validate
Open Patient Portal CI > set Owned by Jordan Lab > Update. Open Clinical DB > set Owned by Taylor Lab and group LAB-HC IT Support > Update. Repeat the two deficit filters; expect zero matches. Remove deficit filters; confirm all three remain. Capture evidence. Fill test and remediation templates.
If a filter returns unexpected results, do not mark Pass. Investigate, re-test and document.

## 5. Publish
Review screenshots for sensitive details, populate actual test results, update README, and only then consider sharing the repository publicly. No customer or production data is permitted.
