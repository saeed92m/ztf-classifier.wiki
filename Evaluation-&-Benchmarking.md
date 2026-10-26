# Evaluation & Benchmarking

## Purpose

Evaluation measures software and scientific behavior against explicit, versioned criteria. Benchmarking results are meaningful only when the evaluated population, reference labels, object identity, split strategy, metric definitions, and artifacts are documented.

A benchmark score is evidence about a specified experiment. It is not, by itself, proof of generalization to all ZTF objects or of an object's physical nature.

## Evaluation layers

Keep these evaluation layers distinct:

1. **Data validation:** schema, identity, quality, completeness, and source consistency.
2. **Feature validation:** expected feature names/order, numerical behavior, missingness, and compatibility.
3. **Model evaluation:** class-wise and aggregate predictive performance on a defined held-out population.
4. **Probability evaluation:** calibration and probability quality where applicable.
5. **Uncertainty/OOD evaluation:** behavior under specified assumptions and reference distributions.
6. **Operational evaluation:** latency, memory, failure handling, batch behavior, and artifact loading.
7. **Scientific reproduction:** whether a published/reference result can be reconstructed under a precisely defined protocol.

Passing one layer does not imply that the others pass.

## Frozen baseline

The project documentation and prior project records describe the following baseline, which must be checked against current repository artifacts before publication as a verified inventory:

- 150 benchmark objects;
- 15 ALeRCE classes, with 10 objects per class;
- 42 features in `final_feature_set_v0.2`;
- XGBoost artifact at `model_baseline_v0.2_production/artifact`;
- historical cutoff `59447.224132`;
- schema 1.1 diagnostics.

Treat this as a frozen compatibility baseline unless a separately versioned change is reviewed, validated, and documented. Do not silently change the benchmark population, feature order, class order, cutoff, artifact, or acceptance criteria to improve a reported score.

ALeRCE labels are benchmark/reference labels, not independent physical ground truth. Report performance as agreement with the stated reference labels, and preserve this limitation in summaries and model cards.

## Define the evaluation before running it

Each evaluation must specify:

- scientific question and acceptance criteria;
- dataset release, retrieval identifier, file hashes, and time coverage;
- object inclusion/exclusion rules and unique-object definition;
- reference-label source, version, mapping, and known limitations;
- feature schema and model/diagnostic artifact hashes;
- train/validation/test split, grouping unit, random seed, and leakage controls;
- preprocessing and missing-value policy;
- metric definitions, averaging strategy, and implementation;
- confidence intervals or uncertainty summaries where feasible;
- environment, command/configuration, and output manifest.

Do not tune thresholds, features, preprocessing, or model hyperparameters on the final test set. If the test set influences a decision, it is no longer an untouched final test set.

## Object-level splitting and leakage

For astronomical time-series data, the same object can contribute multiple observation rows. Split and compare at the scientific unit appropriate to the claim—normally the unique object for object-classification evaluation—so observations from the same object cannot leak across train and test partitions.

Audit for leakage through:

- duplicate or aliased object IDs;
- repeated observations or derived rows from the same source;
- cross-match duplicates;
- features computed using future observations relative to a claimed historical cutoff;
- preprocessing or feature selection fitted on held-out data;
- target-derived columns or labels embedded in features;
- repeated benchmark objects across supposedly independent splits;
- time-dependent selection that uses information unavailable at inference time.

Record the grouping and cutoff rules, not merely a random seed.

## Classification metrics

Report the confusion matrix and per-class precision, recall, and F1 alongside aggregate metrics. Macro-F1 is useful when classes should receive equal weight; weighted and micro averages answer different questions and should be labelled explicitly. Include support (number of objects) for each class.

Accuracy alone can conceal poor performance on minority classes. Report undefined metrics and absent classes explicitly rather than silently converting them to zero or dropping them without explanation.

Where feasible, quantify sampling uncertainty using an appropriate object-level procedure. State how confidence intervals were calculated and avoid interpreting small benchmark differences as conclusive without uncertainty analysis.

## Calibration, uncertainty, and OOD

Evaluate these separately from class-label metrics:

- **Calibration:** reliability diagrams and suitable calibration error or proper scoring metrics, on a defined evaluation population.
- **Probability quality:** a proper scoring rule such as log loss or Brier score when its assumptions and label encoding are appropriate.
- **Conformal diagnostics:** coverage/set-size or other method-specific metrics under documented assumptions and data separation.
- **OOD/anomaly:** detection behavior against an explicitly defined reference population and evaluation design; an anomaly score is not a probability that an object is a new astrophysical phenomenon.
- **Abstention/unknown behavior:** coverage versus error or another explicit selective-prediction measure if abstention is implemented.

Do not claim calibration quality, conformal validity, or OOD detection quality solely because an artifact exists or a function returns a value.

## CPVS reconstruction validation

The CPVS candidate/reference membership discrepancy is a high-priority scientific validation blocker. Prior reports gave 781,602 parent input rows, 730,184 unique published reference IDs, 741,786 reconstructed candidates, 11,602 candidate-only IDs, and zero reference-only IDs. These figures must be recomputed from versioned source artifacts; they are not certified by this page.

The repository's current CPVS report utility is an evidence/triage tool, not a fix to the historical selection-rule blocker. Candidate-only means absent from the supplied published membership reference, not a new astrophysical discovery. The report's four-field predicate is diagnostic only; it must not silently become the production selection rule. Raw-light-curve and external-cross-match states remain `NOT_ASSESSED` unless explicitly supplied. The publisher's historical selection semantics remain unresolved. The acceptance question is not merely whether all reference IDs were found. The excess 11,602 IDs must be explained. Required work:

1. Verify source versions, file hashes, schemas, and row counts.
2. Establish the canonical object-ID definition and trace every candidate to its original source records.
3. Compare unique object IDs, not raw light-curve row counts.
4. Reproduce normalization, deduplication, grouping, cross-matching, filtering, and SNR semantics stage by stage.
5. Record counts and discrepant IDs after each stage.
6. Run a reproducible diagnostic sample (including reference members and non-members) and then a full comparison when feasible.
7. Calculate false positives and false negatives against an explicit reference definition.
8. Identify a reproducible root cause and add regression coverage before changing methodology.

Zero false negatives under one comparison does not resolve the false-positive/excess-candidate problem. Do not weaken criteria to make CI green.

## Temporal and population robustness

Where the scientific claim requires generalization across time or observing conditions, add time-aware evaluation and stratified analyses. Examine performance by class, number of observations, temporal baseline, photometric band availability, data quality, and relevant survey conditions when those strata are supported by the data.

Keep a clear distinction between frozen historical references and live monitoring. A live data stream can help detect drift but should not silently replace the frozen benchmark.

## Negative results and limitations

Record failed experiments, inconclusive comparisons, skipped metrics, and unsupported strata. For each, explain whether the cause is missing data, insufficient sample size, invalid assumptions, software failure, or a known limitation. Do not omit negative results merely because they weaken a summary.

## Reporting format

Every evaluation report should include:

- experiment ID and timestamp;
- scientific question and predeclared acceptance criteria;
- dataset and artifact identities/hashes;
- population and split counts at object level;
- reference-label caveats;
- metric values, definitions, class support, and uncertainty;
- failed/skipped/not-run checks with reasons;
- leakage and reproducibility checks;
- limitations and unresolved blockers;
- commands/configuration and output manifest.

## Acceptance criteria

An evaluation is accepted only when:

1. Inputs, reference definition, object identity, and split are explicit.
2. Leakage checks pass for the intended scientific claim.
3. Metrics are computed by a tested, documented implementation.
4. Per-class outcomes and relevant uncertainty are reported.
5. Artifact/schema/taxonomy compatibility is verified.
6. Reproduction can be attempted from the recorded manifest.
7. Failed or skipped gates are visible and not treated as passes.
8. CPVS membership validation remains blocked until its excess candidates are explained by reproducible evidence.

## Current status

This page defines the evaluation protocol; it does not report fresh metric values or certify the current baseline. Populate results only from verified artifacts and executed workflows.
