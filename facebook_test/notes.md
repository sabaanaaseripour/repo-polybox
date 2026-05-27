# Facebook Ads Data Model Documentation

## Data Lineage

For a comprehensive view of how data flows through the Facebook Ads model, see [lineage.md](./lineage.md).

The lineage diagram shows:
- All source tables from Fivetran
- Staging transformations (TMP and clean layers)
- Intermediate business logic transformations
- Final report cubes and their dependencies

## Types of dimension

In our particular data model, most dimensions can be described as:

### Metadata

Data about the connection or data itself. Usually, this is just:

- Schema
- Source
- OrgSlug
- report_id

### Primary keys

Does what a primary key does - ofc

## Types of measures

Measures are usally prefixed with either "total" or "average" to show how they are used.

### Total

Total metrics are additive, with `type: sum` and can be used in pre-aggregations

### Average

These are calculated measures based on the additive measrues. For this reason, they shouldn't be used in pre-aggregations.
