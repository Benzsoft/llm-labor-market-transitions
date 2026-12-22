# LLM Task Exposure and Worker Transitions

**Python research specification | Applied microeconomics / labor economics | Project 2 of 7**

> Status: research design and implementation requirements only. The data pipeline, LLM integrations, dashboard and empirical analyses are **not implemented yet**. No findings, performance scores, trained models or publication claims are asserted.

## Research question

How do employment and occupation transitions differ across workers with different baseline task exposure to LLMs, and how sensitive are these differences to the exposure measurement method?

**Economic mechanism:** Task substitution and complementarity may alter labor demand and the costs of moving to a new occupation; education and task transferability may affect adjustment.

## Review and internship relevance

Keep with a tighter measurement contribution. The substantive question is worker reallocation; the LLM contribution is validated task-level exposure and the sensitivity of economic estimates to that measurement. Do not claim that LLM task ratings measure realized employer adoption.

This project is designed to demonstrate large-dataset preparation, LLM-based text measurement, Python analysis and scientific writing. The current scope is primarily US public data; it does not claim global representativeness. A cross-country extension would require comparable data and a revised design.

## What the LLM contributes

Classify archived occupation-specific task statements by potential automation, assistance or low relevance; extract evidence and aggregate using declared O*NET task weights. Compare multiple prompts and at least two model configurations.

**Candidate paper contribution:** A reproducible link between task-measurement uncertainty and worker-transition estimates. A standalone re-estimation of existing exposure rankings would not establish a new contribution.

**Working paper title:** *Measuring AI Exposure and Occupational Reallocation with Linked Household Surveys*

## Feasible starting scope

Pilot 50 occupations and one year of adjacent-month CPS links; then consider 2019 onward with predeclared pandemic treatment and comparable occupation codes. Use all eligible baseline-employed respondents, not just successfully re-employed people.

- **Unit of analysis:** Baseline-employed person linked to an eligible subsequent CPS interview; exposure at baseline occupation.
- **Primary outcome:** Transition from employment to unemployment in the next eligible adjacent-month interview.
- **Secondary outcomes:** Transition outside the labor force, occupation changes among continuously employed respondents, and sector changes. Analyze earnings only in eligible earnings subsamples with the appropriate weights.
- **Estimated effort:** 8-12 weeks for a pilot; survey linkage and weighting are the main specialist tasks.
- **First implementation task:** Parse two eligible monthly CPS files and document linkage eligibility before collecting a large corpus or calling an LLM.

## Data

| Source | Access / limitations |
| --- | --- |
| [CPS public-use datasets](https://www.census.gov/programs-surveys/cps/data/datasets.html) | Public monthly microdata and year-specific dictionaries. Respect the rotating panel; people are not observed continuously over years. |
| [CPS linkage guidance](https://www.census.gov/programs-surveys/cps/about/faqs.html) | Use documented identifiers and month-in-sample eligibility, with consistency checks and attrition reporting. |
| [O*NET database](https://www.onetcenter.org/database.html) | Task statements, ratings and occupation crosswalks under the source license. |
| [O*NET archived releases](https://www.onetcenter.org/db_releases.html) | Freeze a pre-period task-description version where feasible; do not backcast current tasks without sensitivity checks. |

Public sources have been identified, but dataset coverage and a working end-to-end download have not yet been audited in this repository. No restricted administrative dataset or paid commercial database is assumed for the MVP. Human annotation and compute still have costs.

## Planned Python workflow

```mermaid
flowchart TD
    A["Source snapshots"] --> B["Clean and link records"]
    B --> C["LLM extraction with evidence"]
    C --> D["Human validation"]
    D --> E["Economic analysis"]
    E --> F["Tables, paper and inspection app"]
```

| Layer | Python tools | Purpose |
| --- | --- | --- |
| Acquisition and parsing | httpx, BeautifulSoup, lxml, pdfplumber | Cached source collection and document parsing |
| Data | pandas, PyArrow, DuckDB | Tables, joins, Parquet storage and local analytical queries |
| LLM integration | httpx, Pydantic; optional Transformers | Provider-neutral inference and structured outputs |
| Retrieval | scikit-learn; optional Sentence Transformers | Keyword/TF-IDF baseline and embedding comparison |
| Economics and evaluation | NumPy, SciPy, statsmodels, scikit-learn, linearmodels | Estimation, uncertainty and project-specific analysis |
| Reporting | matplotlib, Streamlit | Reproducible figures and evidence inspection |

Python 3.11 or 3.12 is the initial target. A laptop with roughly 16 GB RAM is a reasonable pilot starting point when inference is hosted and files are processed in chunks; this is a planning estimate, not a benchmark. Local large-model inference has model-specific memory/GPU requirements. No model training from scratch is required.

## Repository contents

| File | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional requirements, acceptance criteria, scope and constraints |
| [docs/RESEARCH_DESIGN.md](docs/RESEARCH_DESIGN.md) | Hypotheses, estimands, methods, validity threats and paper outline |
| [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) | Planned schemas, units, identities and provenance |
| [docs/EVALUATION.md](docs/EVALUATION.md) | Gold-standard annotation, baselines and evaluation protocol |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Milestones and go/no-go criteria |
| [docs/SOURCES.md](docs/SOURCES.md) | Data, methods literature and Python documentation |
| [prompts/extract.md](prompts/extract.md) | Draft evidence-grounded task prompt |
| [schemas/annotation.schema.json](schemas/annotation.schema.json) | Common annotation interchange schema |
| [configs/pilot.json](configs/pilot.json) | Pilot settings; configuration specification, not an executable runner |
| [requirements.txt](requirements.txt) | Proposed base Python dependencies |
| [requirements-llm.txt](requirements-llm.txt) | Optional local-model and embedding dependencies |
| [.env.example](.env.example) | Empty credential/configuration placeholders |

## Preparing a development environment

```bash
git clone https://github.com/Benzsoft/llm-labor-market-transitions.git
cd llm-labor-market-transitions
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. Optional local models/embeddings use `python -m pip install -r requirements-llm.txt`; they can require substantial downloads. Dependencies are proposed ranges, not a tested lockfile. The commands above prepare an environment only; no application or analysis command exists yet. Implementation should begin with [the roadmap](docs/ROADMAP.md).

## Evaluation and limits

- Task-label macro-F1 and agreement
- Occupation-rank stability and rank correlations
- Linkage rate and attrition by subgroup
- Weighted transition estimates, confidence intervals and model-measurement sensitivity

**Feasibility gate:** First reconcile a small linked sample with published CPS guidance and evaluate occupation crosswalk losses. If eligible linkage is poor or transition counts are sparse, expand time coverage or release a cross-sectional measurement study without claiming longitudinal findings.

- Exposure is potential task capability, not observed AI use, and the capability scenario changes over time.
- CPS linkage errors, attrition and occupation-code changes can create spurious transitions.
- CPS public-use samples may not support narrow demographic-by-occupation estimates.
- Training-data contamination and post-period task descriptions can invalidate historical interpretations.

Publication potential is conditional on a demonstrable contribution and honest evaluation. Negative/null results are valid; never tune the sample to force the proposed hypothesis. Data and source documents retain their original terms. No license grant is added in this initial specification; choose a code license before a software release.
