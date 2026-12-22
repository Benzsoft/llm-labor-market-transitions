# Sources and reading list

Prepared 2026-12-22. These are primary-source entry points, not an exhaustive literature review. Verify current terms, schema versions and model documentation at implementation time. Public pages were identified during design; no complete corpus has been downloaded or validated here.

## Data and scope

| Source | Access / limitations |
| --- | --- |
| [CPS public-use datasets](https://www.census.gov/programs-surveys/cps/data/datasets.html) | Public monthly microdata and year-specific dictionaries. Respect the rotating panel; people are not observed continuously over years. |
| [CPS linkage guidance](https://www.census.gov/programs-surveys/cps/about/faqs.html) | Use documented identifiers and month-in-sample eligibility, with consistency checks and attrition reporting. |
| [O*NET database](https://www.onetcenter.org/database.html) | Task statements, ratings and occupation crosswalks under the source license. |
| [O*NET archived releases](https://www.onetcenter.org/db_releases.html) | Freeze a pre-period task-description version where feasible; do not backcast current tasks without sensitivity checks. |

## Related research to review before claiming novelty

| Work | How to use it |
| --- | --- |
| [Canaries in the Coal Mine?](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) | Existing employment-exposure work; distinguish transition and measurement contributions. |
| [How (un)Stable Are LLM Occupational Exposure Scores?](https://www.nber.org/papers/w35110) | Directly relevant prior work; review before claiming novelty in score stability. |
| [Large Language Models: An Applied Econometric Framework](https://www.nber.org/papers/w33344) | Ground the measurement-error and leakage protocol. |

## Python and acquisition documentation

- [SEC automated access and fair-use guidance](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)
- [Python documentation](https://docs.python.org/3/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [DuckDB Python client](https://duckdb.org/docs/stable/clients/python/overview)
- [statsmodels](https://www.statsmodels.org/stable/index.html)
- [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Sentence Transformers](https://sbert.net/)
- [Streamlit documentation](https://docs.streamlit.io/)

The SEC access page currently states a maximum of 10 requests/second and requires a declared User-Agent. This design uses a conservative default of 2 requests/second across a shared collector, caching, retries and bulk downloads. Recheck the rule before running; do not work around access denials.

The dependency list is an initial Python environment proposal. Resolve and test compatible versions for the selected platform, then commit a reproducible lockfile with the first implementation release. Do not cite the dependency proposal as evidence that a full installation or application test has already passed.
