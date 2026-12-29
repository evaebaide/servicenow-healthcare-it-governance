# Platform Analytics Dashboard Configuration

## Dashboard Name

Evergreen Healthcare - CMDB Governance Dashboard

## Business Objective

Provide live visibility into configuration item
accountability, ownership completeness, technical
support coverage and CI classification.

## Data Source

- Table: Configuration Item [cmdb_ci]
- Scope: Name starts with LAB-HC-
- Dataset: Three synthetic healthcare configuration items

## Visualization Configuration

| Visualization | Type | Aggregation | Additional Condition / Grouping |
|---|---|---|---|
| Total Healthcare CIs | Single Score | Count | None |
| CIs with Assigned Owners | Single Score | Count | Owned by is not empty |
| Missing CI Owners | Single Score | Count | Owned by is empty |
| CIs with Support Groups | Single Score | Count | Support group is not empty |
| Missing Support Groups | Single Score | Count | Support group is empty |
| Healthcare CI Class Distribution | Pie | Count | Group by Class |
| Healthcare CIs by Owner | Vertical Bar | Count | Group by Owned by |

## Interactive Filter Configuration

| Setting | Configuration |
|---|---|
| Filter label | CI Class |
| Filter type | Multiple select |
| Filter element | Pill |
| Filter source | Configuration Item.Class |
| Data to filter | Configuration Item.Class |
| Default values | None |
| Allow user to clear filter | Enabled |

## Functional Validation

The dashboard was tested using individual and combined
CI class selections.

| Filter selection | Expected count | Actual count | Result |
|---|---:|---:|---|
| Business Application | 2 | 2 | Pass |
| Database | 1 | 1 | Pass |
| Business Application and Database | 3 | 3 | Pass |

## Governance Discovery

Dashboard analysis identified an incorrectly classified
clinical database configuration item.

The CI was reclassified from Business Application
to Database.

## Implementation Evidence

[Dashboard Screenshots](../screenshots/)

## Known Limitations

- Three synthetic configuration items.
- The class filter exposes additional CMDB class choices.
- Percentage KPIs are currently calculated manually.
- Historical Performance Analytics indicators have not
  yet been implemented.

## Future Enhancements

- Formula indicators and percentage KPIs
- Scheduled historical score collection
- Expanded synthetic healthcare dataset
- Additional interactive filters
