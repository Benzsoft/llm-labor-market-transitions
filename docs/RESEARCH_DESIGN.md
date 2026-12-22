# Research design

## Question, mechanism and unit

How do employment and occupation transitions differ across workers with different baseline task exposure to LLMs, and how sensitive are these differences to the exposure measurement method?

Task substitution and complementarity may alter labor demand and the costs of moving to a new occupation; education and task transferability may affect adjustment.

Unit: **Baseline-employed person linked to an eligible subsequent CPS interview; exposure at baseline occupation**.

Primary outcome: **Transition from employment to unemployment in the next eligible adjacent-month interview**.

Secondary outcomes: Transition outside the labor force, occupation changes among continuously employed respondents, and sector changes. Analyze earnings only in eligible earnings subsamples with the appropriate weights.

## Testable hypotheses

- Transition patterns vary with baseline task exposure and educational attainment.
- Different LLM exposure measures produce economically meaningful differences in estimated associations; stability is an empirical question.

These are hypotheses, not findings. Register primary definitions and any confirmatory analysis before inspecting its final outcomes; label subsequent exploration separately.

## Estimation and design

- Build checked adjacent-month links respecting the 4-8-4 CPS rotation. Keep baseline occupation fixed for exposure assignment, including respondents who later become unemployed.
- Use survey-weighted descriptive transition rates and regression-adjusted associations. Document the target population, weighting construction for linked samples and sensitivity to attrition; cross-sectional weights are not automatically valid longitudinal weights.
- Account for repeated respondents and common occupation-level exposure when estimating uncertainty. Report the limitations of public-use design variables and avoid overstating design-based precision.
- Compare high/low exposure and continuous exposure specifications with calendar controls, baseline characteristics, occupation crosswalk sensitivity and pre-period trend plots. A post-2022 interaction is not automatically a causal AI effect.

## Comparison designs

- Published occupational exposure measures where openly licensed
- Human-coded task ratings
- Keyword/rule task taxonomy
- Alternative LLM models and prompt variants

Retain simple baselines even if an LLM performs worse. Report sample alignment and computational budgets for fair comparison. Correct arithmetic in Python; do not ask an LLM to invent missing economic observations or calculate the final regression.

## Contribution and novelty audit

A reproducible link between task-measurement uncertainty and worker-transition estimates. A standalone re-estimation of existing exposure rankings would not establish a new contribution.

Before implementation, review at least 10 closely related papers and record their question, data, method, identification, result and limitations in a literature matrix. The sources in [SOURCES.md](SOURCES.md) are starting points, not an exhaustive review or certification of novelty. Identify the specific difference in economic question or validated measurement, not simply the use of a newer model.

## Validity threats

- Exposure is potential task capability, not observed AI use, and the capability scenario changes over time.
- CPS linkage errors, attrition and occupation-code changes can create spurious transitions.
- CPS public-use samples may not support narrow demographic-by-occupation estimates.
- Training-data contamination and post-period task descriptions can invalidate historical interpretations.

Separate model-measurement error from economic sampling uncertainty. Use a probability validation subsample or explicitly weighted validation design when estimating population error; rare-class enrichment alone is not representative. Propagate uncertainty through aggregation and analysis where practical and report human-only sensitivity results.

For historical forecasting, document the model's training cutoff and the public availability of every feature. A chronological train/test split is necessary but does not eliminate knowledge already present in model weights. A frozen-model prospective evaluation is the strongest practical fallback when training data are unknown.

## Paper outline

Working title: **Measuring AI Exposure and Occupational Reallocation with Linked Household Surveys**

1. Introduction: economic problem, mechanism, contribution and scope.
2. Related work: closest economics and text-as-data papers, including differences from this design.
3. Data: sampling, source coverage, joins, timing, exclusions and access.
4. LLM measurement: taxonomy, prompts, model versions, human validation, cost and errors.
5. Empirical strategy: estimand, assumptions, baselines and uncertainty.
6. Results: primary outcome, comparison methods, economic magnitude and null findings when applicable.
7. Robustness: prompt/model sensitivity, missingness, alternative definitions and leakage checks.
8. Discussion: economic interpretation, limits, generalizability and next research steps.
9. Reproducibility appendix: code version, manifests, configurations, data dictionary and annotation rubric.

## Planned tables and figures

- Sample-flow and coverage table, including missing/abstained observations.
- Human-label agreement and LLM confusion/extraction-error table.
- Baseline-versus-LLM comparison with confidence intervals.
- Primary economic result and sensitivity figure.
- Cost/coverage and model/prompt robustness appendix.

No results exist yet. Choose the target journal or workshop only after evaluating the contribution; do not imply that a general software demo is already a scientific paper.
