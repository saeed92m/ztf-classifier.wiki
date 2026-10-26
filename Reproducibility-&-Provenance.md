# Reproducibility & Provenance

## Purpose

Reproducibility and provenance make an astronomical result traceable to the inputs, software, scientific contracts, model artifacts, and parameters that produced it. They support integrity checks and reruns; they do not automatically prove that a scientific interpretation is correct.

This page defines the minimum provenance contract for analysis, feature generation, classification, uncertainty diagnostics, and discovery workflows.

## Core principles

1. **Traceability:** identify the original input records and all transformations that affect the result.
2. **Integrity:** use cryptographic hashes for files and artifacts where feasible.
3. **Versioning:** record dataset, software, schema, taxonomy, model, and diagnostic versions.
4. **Explicit uncertainty:** distinguish known metadata from missing or unavailable metadata.
5. **Reproducible execution:** record configuration and relevant randomness.
6. **Scientific honesty:** distinguish computational reproducibility from independent scientific validation.
7. **No silent substitution:** never silently replace an input dataset, identifier, feature contract, or artifact.

## Provenance record

A run manifest should record the following fields where applicable. The exact serialization and required/optional status must align with the repository's existing schema.

| Area | Provenance fields |
|---|---|
| Run identity | run ID, parent/run relationship, creation time, execution status |
| Inputs | source name, release/version, retrieval timestamp, query/selection, file or object identifiers |
| Identity mapping | original source ID, normalized/internal ID, mapping method, cross-match key and match diagnostics |
| Integrity | file hashes, manifest hash, output hashes, hash algorithm |
| Data contract | schema version, units, time system, band mapping, normalization rules, quality-control configuration |
| Transformations | filtering, deduplication, grouping, normalization, row-to-object aggregation, rejected-record reasons |
| Features | feature-set/version, backend/version, feature schema, feature ordering, missing-value policy |
| Model | model name/version, artifact path or immutable identifier, artifact hash, taxonomy/class order |
| Diagnostics | calibration/conformal/OOD artifact versions, preprocessing configuration, reference population identity |
| Evaluation | benchmark version, split definition, random seed, label/reference definition, metric implementation/version |
| Runtime | repository commit, package version, Python/runtime and relevant dependency versions, platform |
| Parameters | configuration, command/API request, random seeds and deterministic settings |
| Outputs | result schema, output location or identifier, output hashes, warnings, failure details |
| Environment | relevant environment details; never store secrets or access tokens |

Do not record credentials, access tokens, private keys, or other secrets in manifests or logs. Redact sensitive infrastructure values while preserving enough non-secret information to reproduce the workflow.

## Object identity and row-level traceability

Astronomical datasets commonly contain multiple observation rows for one object. Object-level comparisons must use a documented canonical identity rule and preserve the relationship between every output candidate and its source records.

For every filtering or aggregation stage, retain enough information to answer:

- Which original input rows contributed to this output object?
- Which rows were rejected, and why?
- How were duplicate IDs, null IDs, aliases, and cross-matches handled?
- Did grouping or normalization alter identifier values?
- Was the final comparison performed at object level or row level?
- Which dataset release and exact input files were used?

Never infer that matching row counts imply matching object membership. Record both row counts and unique-object counts, with the counting rule stated explicitly.

## Hashes and immutable references

Use a cryptographic digest such as SHA-256 for source files, manifests, and model artifacts when those bytes are available. Record the algorithm and the digest; a filename alone is not an integrity check.

For remotely hosted datasets, record stable release/DOI or retrieval identifiers where available, the retrieval date, query parameters, and the local file hash. If upstream content can change, a URL alone is insufficient to identify the exact bytes used.

Hashing a file establishes byte-level identity, not correctness, authenticity of the scientific label, or validity of the analysis.

## Determinism and reruns

For a reproducible rerun, preserve:

- exact inputs or stable references plus verified hashes;
- the command, API request, or configuration;
- software commit/package and relevant dependency versions;
- feature schema and transformation configuration;
- model and diagnostic artifacts;
- random seeds and deterministic execution settings, where applicable;
- split definitions and sample-selection rules;
- expected output schema and a comparison method.

Document which operations are expected to be bitwise deterministic and which may differ because of hardware, library versions, concurrency, floating-point behavior, or remote data changes. In the latter case, define an appropriate tolerance or scientific equivalence test instead of claiming bitwise reproducibility.

## Baseline and benchmark provenance

The documented v0.2.0 baseline is intended to remain frozen. Project records describe a benchmark of 150 objects across 15 ALeRCE classes (10 objects per class), a 42-feature `final_feature_set_v0.2` contract, an XGBoost artifact under `model_baseline_v0.2_production/artifact`, historical cutoff `59447.224132`, and schema 1.1 diagnostics. These values must be verified against the current repository artifacts and manifests before this page is treated as an authoritative inventory.

ALeRCE labels are benchmark/reference labels, not independent physical ground truth. Any result based on them must state that limitation.

## CPVS membership discrepancy: scientific validation blocker

A previously reported comparison described:

- parent dataset: 781,602 input rows;
- published reference membership: 730,184 unique IDs;
- reconstructed candidate set: 741,786 IDs;
- reconstructed candidates absent from the published reference: 11,602;
- published reference IDs missing from the reconstructed set: zero.

These are historical reported figures, **not reverified by this documentation review**. Recompute them from the actual versioned artifacts before using them as current results.

Zero missing reference IDs does not explain the 11,602 excess candidates. The issue remains an explicit claim-specific scientific validation blocker until the discrepancy is explained by reproducible evidence. Required evidence includes dataset versions and hashes, identifier normalization, duplicates, row/object counting rules, filtering and SNR semantics, grouping/cross-match logic, per-stage counts, discrepant IDs, commands, and regression tests.

For each discrepant candidate, provenance must trace the output ID back to its original input ID and source record. Do not change methodology or weaken acceptance criteria merely to force agreement.

## Reproduction levels

Report which level has actually been achieved:

- **Traceable:** the inputs and processing configuration are identified.
- **Integrity-checked:** recorded hashes match the bytes inspected.
- **Computationally reproducible:** a rerun reproduces outputs under the documented equivalence rule.
- **Scientifically validated:** the appropriate independent or explicitly defined scientific acceptance criteria pass.

Do not use these levels interchangeably.

## Failure and missing provenance

If a required provenance field is unavailable, record it as unavailable and explain why. If a hash, artifact, schema, or input reference cannot be verified, mark the run as not fully reproducible. Do not silently fill missing provenance with inferred values.

## Acceptance criteria

1. Every scientific output is linked to its inputs and configuration.
2. Object-level identity mapping and row-to-object aggregation are explicit.
3. Applicable source, model, and output hashes are recorded and verifiable.
4. Model, schema, taxonomy, feature set, and diagnostic versions are traceable.
5. Reproduction instructions and expected comparison rules are documented.
6. Logs and manifests contain no secrets.
7. Regression tests detect identity, filtering, schema, or provenance drift.
8. Scientific blockers remain visible until supported by evidence.

## Current status

This document specifies a provenance contract. It does not claim that all fields are currently emitted by the application or that the CPVS discrepancy has been resolved. Verify implementation against code, manifests, tests, and stored workflow outputs.
