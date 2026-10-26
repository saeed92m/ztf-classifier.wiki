# Testing & Quality

## Purpose

Testing & Quality defines the engineering and scientific verification strategy for ZTF Classifier. Software correctness, data integrity, model evaluation, and scientific validity are related but distinct.

A passing unit-test suite does not prove scientific validity. A favorable benchmark score does not prove software correctness. Release decisions must account for both, along with failed, skipped, and unexecuted checks.

## Test layers

### 1. Unit tests

Test isolated functions and contracts, including:

- identifier normalization and validation;
- schema and required-field checks;
- filtering and quality-control rules;
- feature calculations, ordering, units, and missing-value behavior;
- model input/output shape and class-order handling;
- probability and diagnostic output schemas;
- manifest/hash utilities;
- status transitions and error mapping.

Use small, deterministic fixtures with expected values and meaningful edge cases.

### 2. Data-contract tests

Verify data assumptions at boundaries:

- required columns, types, units, and time representation;
- null, duplicate, malformed, and unknown identifiers;
- valid and invalid photometric measurements;
- row counts versus unique-object counts;
- normalization and grouping invariants;
- explicit rejection or quarantine of invalid records;
- stable schema/version metadata.

A schema test must not rely solely on column names if units, semantics, or identity rules also matter.

### 3. Scientific regression tests

Protect established scientific behavior with versioned fixtures and explicit tolerances. Include feature values, cutoff behavior, class order, object-level membership, and documented reference outputs.

The frozen v0.2.0 production contract must not change silently. Project records describe a 42-feature `final_feature_set_v0.2` contract and a production XGBoost artifact; verify their exact names, order, hashes, and location against repository artifacts before treating them as current. Intentional changes require a new version, review, documented rationale, and comparison against the frozen baseline.

### 4. Integration tests

Exercise interactions between data access, normalization, feature generation, model loading, diagnostics, application services, API/CLI, and worker/job execution as applicable. Tests should verify both successful paths and boundary failures.

External services should be mocked or replaced with controlled fixtures when tests need deterministic, cost-free execution. Keep at least a documented path for testing the real integration where authorization and resources permit.

### 5. End-to-end tests

Test representative user workflows from input through result and provenance. Verify that output IDs map to intended inputs, that partial failures remain visible, and that exported results retain schema and provenance metadata.

### 6. Reproducibility tests

Verify that a recorded run can be reconstructed from its inputs, configuration, software/model artifacts, and manifest. Compare outputs using an explicit byte-identical or numerical/scientific equivalence rule. Do not claim reproducibility when inputs or artifact hashes cannot be recovered.

### 7. Leakage and evaluation tests

Test split/grouping logic at the object level. Detect duplicated or aliased IDs across partitions, preprocessing fitted on held-out data, target leakage, and use of observations beyond a declared historical cutoff.

Evaluation code itself requires tests for confusion matrices, class ordering, per-class metrics, averaging rules, empty/absent classes, and missing labels.

### 8. Operational and packaging tests

Where the project claims support, test installation/build, artifact inclusion, command-line/API startup, batch behavior, graceful failures, and supported operating systems/Python versions. Do not claim cross-platform support merely because the architecture is intended to be portable.

### 9. Security and data hygiene

Ensure logs and manifests do not expose tokens, credentials, private keys, or sensitive connection strings. Keep large datasets and generated artifacts out of source control unless explicitly intended and reviewed. Validate untrusted input and avoid unsafe deserialization of untrusted model/artifact files.

## Scientific acceptance gates

The scientific gate should fail closed: a missing required artifact, failed identity check, incompatible schema, leakage concern, or unresolved required validation should not be silently downgraded to a warning just to pass CI.

The CPVS membership discrepancy remains a specific blocker until it is reverified and explained. Previously reported figures were 781,602 parent rows, 730,184 published unique reference IDs, 741,786 reconstructed candidates, 11,602 excess candidates, and zero missing reference IDs. These values are historical reports pending re-verification. Zero missing reference IDs does not explain the excess candidates.

Required validation evidence includes source versions and hashes, ID normalization, row/object counting rules, duplicates, filtering/SNR semantics, grouping and cross-match behavior, per-stage counts, discrepant IDs, reproducible commands, and regression tests. Do not weaken criteria to obtain a green workflow.

## Test results and workflow reporting

Every test/workflow report should distinguish:

- **Passed:** executed and passed the defined assertion.
- **Failed:** executed and did not meet the assertion.
- **Skipped:** intentionally not executed under a documented condition.
- **Not run:** no execution evidence is available.
- **Blocked:** could not run because a dependency, permission, data, or prerequisite was unavailable.
- **Not applicable:** explicitly outside the scope of this run, with rationale.

Do not treat skipped, blocked, or not-run checks as passed. Preserve failure logs and enough metadata to reproduce the result without exposing secrets.

## Test data policy

Use small, versioned fixtures for unit and integration tests. Keep large scientific datasets out of Git unless a specific policy approves them. For external or benchmark data, record source/version, retrieval details, licensing/usage constraints where applicable, hashes, and the transformation used to create a fixture.

Synthetic fixtures are useful for edge cases but do not replace validation on the real scientific reference population.

## CI and release gates

A release workflow should report separate outcomes for:

1. formatting, linting, and static checks;
2. unit tests;
3. data-contract tests;
4. integration/end-to-end tests;
5. scientific regression and leakage checks;
6. benchmark/evaluation gates;
7. packaging and installation checks;
8. provenance and artifact-integrity checks;
9. documentation/link consistency;
10. security and secret-scanning checks where configured.

The exact mandatory set should be declared in the repository's release policy. A green CI status must not be presented as scientific validation unless the required scientific gates actually ran and passed.

## Acceptance criteria

The testing system is ready only when:

- important scientific contracts have regression coverage;
- failure and insufficient-data semantics are tested;
- object-level identity and split integrity are tested;
- baseline compatibility is checked against verified artifacts;
- scientific evaluation criteria are explicit and fail closed;
- test reports expose failures, skips, blocks, and unrun checks;
- reproducibility and artifact provenance are tested;
- documentation reflects the actual workflow configuration.

## Current status

This page defines a verification policy. It does not claim that all test layers exist, that CI currently executes all gates, or that scientific validation has passed. Confirm each claim against workflow files, test inventory, recent run logs, and repository artifacts.
