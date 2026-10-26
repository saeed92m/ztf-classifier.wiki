# Scientific Analysis Workbench

## Purpose

The Scientific Analysis Workbench is the user-facing workspace for configuring, running, inspecting, and exporting astronomical analyses. It should present scientific results together with the evidence needed to interpret and reproduce them.

This page describes the intended product contract. A capability is **implemented** only when supported by repository code and verified tests; a design described here is not, by itself, evidence of implementation.

## Scope

The workbench may bring together the platform's existing scientific components:

- source and dataset selection;
- object-level observation inspection;
- time-series and light-curve analysis;
- scientific feature generation;
- production-model inference;
- uncertainty, calibration, conformal, and OOD diagnostics where supported;
- run status, result inspection, and export;
- provenance and validation status.

The workbench must not silently redefine scientific algorithms or bypass the contracts of the data, feature, model, and provenance layers.

## User workflow

A complete analysis workflow should make the following stages explicit:

1. **Choose inputs.** Identify the data source or dataset version, object identifier(s), applicable filters, time range, bands, and any required quality criteria.
2. **Validate inputs.** Check identifiers, schema, units, timestamps, duplicate records, required fields, and data sufficiency before analysis.
3. **Configure analysis.** Select only supported operations and record all parameters that can affect the result.
4. **Execute.** Run synchronously when appropriate or submit a durable job for longer workloads. Show a stable run/job identifier when available.
5. **Inspect results.** Display outputs, warnings, quality diagnostics, uncertainty information, and any partial or failed stages.
6. **Export and reproduce.** Export results with their manifest and provenance, not as an anonymous table detached from its inputs and configuration.

## Input contract

Each run should identify, where applicable:

- source and dataset release/version;
- original object identifier and any normalized/internal identifier;
- observation or record selection;
- time range and photometric bands;
- filters and quality-control policy;
- feature schema and feature-engine version;
- model and diagnostic artifact versions;
- configuration parameters and random seeds, if relevant;
- software version and environment information.

Unknown or unavailable metadata must be marked as unavailable rather than fabricated. A run must not silently substitute a different object, dataset, feature contract, or model artifact.

## Result presentation

The workbench should separate distinct result types:

| Result type | Required interpretation |
|---|---|
| Input and quality diagnostics | What data were accepted, rejected, missing, or flagged |
| Light-curve/time-series results | Measurements and diagnostics derived from the selected observations |
| Feature vector | Feature values, schema, missingness, and feature-generation status |
| Classification | Predicted class and the model/taxonomy version that produced it |
| Probability/calibration | Probability outputs and calibration status; do not imply empirical calibration without evaluation evidence |
| Conformal diagnostics | Method, artifact, assumptions, and applicable limitations |
| OOD/anomaly diagnostics | Score and reference population; do not equate feature-space anomaly with a new astrophysical discovery |
| Execution status | Completed, partial, failed, cancelled, or not run, with an explanation |

Do not collapse all quality, uncertainty, and OOD information into one unexplained confidence score.

## Execution states and failure semantics

A run should distinguish at least:

- `queued` or `pending`, if asynchronous execution is supported;
- `running`;
- `completed`;
- `completed_with_warnings` or an equivalent explicit partial-result state;
- `failed`;
- `cancelled`, if cancellation is supported;
- `not_run`, when validation prevents execution.

Use the repository's canonical status vocabulary if one already exists. Do not introduce incompatible state names without updating the API, worker, tests, and documentation together.

Failures should identify the stage and safe diagnostic context. Missing data, invalid input, incompatible features, missing/corrupt artifacts, infrastructure failure, and scientific computation failure are different conditions and must not be represented as ordinary low-confidence predictions.

## Reproducibility and exports

Every completed or partial run should link to a manifest containing the available input identity, selection/configuration, software and artifact versions, schema/taxonomy, timestamps, run identifier, and hashes for applicable inputs and outputs.

Exports should include:

- machine-readable results (for example, JSON or CSV where supported);
- a provenance/manifest record;
- explicit units and schema/version information;
- warnings, missingness, and failure status;
- a clear distinction between measured values, derived features, model outputs, and interpretation.

The exact export formats are implementation decisions and must be documented against the actual code.

## Scientific safeguards

- Treat object identity as an object-level contract; do not confuse individual light-curve rows with unique astronomical objects.
- Preserve the frozen v0.2.0 production feature/model contract unless a separately versioned and validated change is approved.
- Treat ALeRCE labels as benchmark/reference labels, not independent physical ground truth.
- Do not display an unsupported class, diagnostic, or result as if it were validated.
- Surface the status of scientific validation gates and blockers.
- A green software workflow does not, on its own, establish scientific validity.

## Accessibility and usability

The workbench should support long-running work without requiring a browser session to remain open, where durable jobs are available. It should explain validation failures in actionable language, preserve stable identifiers for runs, and avoid presenting plots without axes, units, sample context, or provenance.

## Acceptance criteria

A workbench capability is ready to be called implemented only when the relevant criteria are evidenced:

1. Input selection and validation follow documented data contracts.
2. Each run has a stable identifier or an explicit documented reason why it does not.
3. Result states distinguish success, partial success, and failure.
4. Results identify the software, schema, model, and configuration that generated them.
5. Exports preserve provenance and failure/warning information.
6. Invalid or insufficient inputs fail explicitly and do not produce misleading scientific results.
7. Tests cover normal, invalid, insufficient-data, artifact-error, and partial/failure paths.
8. Documentation and UI terminology agree with API/service/worker contracts.

## Current status

This page defines the intended workbench contract; it does not certify that a graphical workbench or every listed feature is currently implemented. Update implementation status only after checking the current repository, tests, and shipped interfaces.
