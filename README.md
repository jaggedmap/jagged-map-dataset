# The Jagged Map Dataset

Version 1.1

A curated dataset of 72 measured findings on where AI systems perform well and where they fail, drawn from 25 primary sources. Each row records one result with its metric, value, baseline, sample size where reported, caveats and a link to the original study or evaluation. Coverage includes knowledge work, health, coding, factual accuracy, science, agent safety, cybersecurity and search.

- Findings (rows): 72
- Primary sources: 25

## Files

- `jagged-map-dataset.csv`: the dataset as CSV
- `jagged-map-dataset.json`: the dataset as JSON
- `data-dictionary.md` and `data-dictionary.csv`: definitions for every column

## Schema summary

One row is one measured finding. Empty CSV cells and JSON nulls mean the source does not report the item or it does not apply.

| Column | Type | Required | Definition |
| --- | --- | --- | --- |
| id | string | yes | Stable identifier for the finding, in the form JMD-001. Identifiers are not reused. |
| finding | string | yes | One plain-English sentence stating the result. |
| verdict | category | yes | Editorial reading of the result. brilliant: the system or its users did well. breaks: a failure, harm or regression that matters. mixed: the result cuts both ways or has no single good direction. |
| domain | category | yes | Subject area of the task: Knowledge work; Health; Coding and automation; Factual accuracy; Science and maths; Agent safety; Cybersecurity; Search and the web. |
| task | string | yes | What the system or its users were asked to do. |
| system | string | yes | The AI system, model or monitoring system measured. |
| metric | string | yes | The measure reported by the source. |
| value | number | yes | The reported number. Negative values are decreases. |
| value_qualifier | category | yes | exact: recorded as the source states it. rounded: the source rounds a figure whose underlying counts appear in caveats. |
| unit | category | yes | Unit of value and baseline_value. percent is a share from 0 to 100. percent change is a relative change. percentage points is an absolute difference between two percentages. |
| better_when | category | yes | Direction of the metric: higher, lower, or context when neither direction is clearly better. |
| comparison | string | yes | The baseline, control group or reference point for the value. |
| baseline_value | number | no | Numeric value of the comparison, in the same unit, when the source gives one. |
| sample_size | integer | no | Number of observations behind the value, when the source states it. |
| sample_unit | string | no | What sample_size counts. |
| measurement_period | string | no | When the measurement was made, as an ISO 8601 date or interval, when the source states it. |
| source_title | string | yes | Title of the primary source. |
| source_authors | string | no | Short form of the named authors, when the source names them. |
| source_publisher | string | yes | Journal, repository or organization that published the source. |
| source_url | url | yes | Link to the primary source. A DOI is used where one exists. |
| source_type | category | yes | peer-reviewed, preprint, independent evaluation (run by a party other than the system's developer) or company evaluation (run and reported by the developer). |
| source_date | date | yes | Date the cited version was first published. For a preprint this is the first posting date. |
| source_locator | string | yes | Section, table or figure in the source where the value appears. |
| explainer_url | url | no | Jagged Map explainer that discusses the finding, when one exists. |
| date_added | date | yes | Date the row entered the dataset. |
| last_verified | date | yes | Date the value was last checked against the primary source. |
| caveats | string | yes | Limits, study design and context needed to read the value correctly. |

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

## Citation

Jagged Map (2026). The Jagged Map Dataset: where AI is brilliant and where it breaks (Version 1.1) [Data set]. https://jaggedmap.com/data

When you use a single finding, cite its primary source as well.

## Links

- Dataset page: https://jaggedmap.com/data
- The Jagged Frontier Index: Q4 2026: https://jaggedmap.com/report/2026-q4
