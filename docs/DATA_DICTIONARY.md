# Data dictionary and provenance

This is a planned schema; field names may be refined after the pilot. Record all changes in a versioned migration note.

## Analysis unit

Baseline-employed person linked to an eligible subsequent CPS interview; exposure at baseline occupation.

## Project fields

| Field | Type | Definition / constraint |
| --- | --- | --- |
| person_key | string | Local research linkage key; source identifiers documented privately where necessary |
| month | YYYY-MM | Baseline interview month |
| month_in_sample | integer | Rotation eligibility field |
| occupation_baseline | string | Baseline CPS occupation code with vintage |
| occupation_next | nullable string | Subsequent occupation when observed |
| labor_status_next | enum | employed / unemployed / not_in_labor_force / unobserved |
| analysis_weight | nullable float | Documented longitudinal construction or sensitivity weight |
| task_version | string | Archived O*NET release |
| exposure_score | nullable float | Weighted potential task exposure; not observed use |
| link_quality | enum | accepted / ambiguous / rejected / attrited |

## Common source/annotation fields

| Field | Type | Meaning |
| --- | --- | --- |
| source_id | string | Stable source record identity, independent of local path |
| source_url | URI | Exact public source or authorized data endpoint |
| available_at | UTC datetime or explicit unknown | When the information became publicly available; not download time |
| downloaded_at | UTC datetime | Acquisition timestamp |
| source_version | string | Filing accession, database release or archive version |
| content_checksum | string | Integrity identifier for the stored snapshot |
| passage_id | string | Source and deterministic passage locator |
| start_offset / end_offset | integer | Offsets into the preserved source representation |
| label | enum | Task label or explicit abstention |
| evidence | list | Source ID, passage ID and exact supporting quotation |
| attributes | object | Project-specific extracted terms defined above; version and validate before production |
| model_id / model_revision | string | Actual model and immutable revision when available |
| prompt_version | string | Versioned prompt identifier |
| run_id | string | Execution configuration and manifest identifier |
| review_status | enum | unreviewed / accepted / corrected / rejected |

## Storage conventions

- Raw snapshots: local `data/raw/`, immutable and excluded from Git.
- Intermediate tables: local `data/interim/`, typed Parquet with schema version.
- Analysis tables: local `data/processed/`, frozen manifest and explicit primary key.
- Model-response cache: local `data/cache/`, configuration/model-version aware, excluded from Git.
- Outputs: local `outputs/`, reproducible tables, figures and run manifests; publish only reviewed artifacts.
- Human reference labels: separate development/test splits with an adjudication ledger; publish only when source terms permit.

## Join and missingness rules

Identifiers are strings, with no silent removal of leading zeros. Specify whether each join is one-to-one, one-to-many or many-to-one and report unmatched rows. Null means unknown/missing; false and zero are observed values. Absence of a disclosure is not automatically absence of the economic condition. Keep `abstain`, `not_applicable`, `parse_failure` and `source_unavailable` distinguishable in quality reports.

Dates use ISO 8601 and explicit time zones. Store original and normalized monetary/rate units together. Preserve original publication versions; a later amendment cannot retroactively supply a historical predictor. Never merge current labels into historical outcomes without a defensible availability date.

## Data sources

| Source | Access / limitations |
| --- | --- |
| [CPS public-use datasets](https://www.census.gov/programs-surveys/cps/data/datasets.html) | Public monthly microdata and year-specific dictionaries. Respect the rotating panel; people are not observed continuously over years. |
| [CPS linkage guidance](https://www.census.gov/programs-surveys/cps/about/faqs.html) | Use documented identifiers and month-in-sample eligibility, with consistency checks and attrition reporting. |
| [O*NET database](https://www.onetcenter.org/database.html) | Task statements, ratings and occupation crosswalks under the source license. |
| [O*NET archived releases](https://www.onetcenter.org/db_releases.html) | Freeze a pre-period task-description version where feasible; do not backcast current tasks without sensitivity checks. |

Public availability does not automatically grant unrestricted redistribution. Publish download manifests, allowed small examples and derived measurements as permitted by each source. Use synthetic fixtures only for functional tests and mark them explicitly as synthetic.
