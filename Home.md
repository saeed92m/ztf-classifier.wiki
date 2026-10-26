# ZTF Classifier

## Astronomical Data Analysis & Discovery Platform

ZTF Classifier is a CPU-first platform for reproducible analysis of Zwicky Transient Facility (ZTF) data. The scientific core supports a frozen classification baseline and is being extended toward a broader, cross-platform astronomical analysis and discovery product.

## Product and release boundary

- **Current immutable release:** `v1.0.1` (see the [release](https://github.com/saeed92m/ztf-classifier/releases/tag/v1.0.1)).
- **Frozen scientific baseline:** v0.2.0; preserve its 42-feature contract and artifact compatibility.
- **Benchmark interpretation:** the documented 150-object, 15-class ALeRCE benchmark uses reference labels, not independent physical ground truth.
- **Product direction:** a self-contained Windows/macOS/Linux desktop experience is a roadmap goal. Do not infer that every planned GUI, ingestion adapter, discovery, or review feature is already shipped.
- **Scientific validation:** software CI and scientific validation are separate gates. The claim-specific CPVS historical selection-rule reconstruction remains unresolved.

For current code, installation, CLI usage, API endpoints, and release notes, use the [main repository README](https://github.com/saeed92m/ztf-classifier#readme).

## Architecture at a glance

```text
Desktop GUI / CLI / HTTP API
             |
             v
     Application Services
             |
             v
      Stable Core Contracts
             |
             v
        Scientific Core
             |
       +-----+------+
       |            |
       v            v
Data / Features   Models / Diagnostics
       |            |
       +-----+------+
             v
     Results + Provenance
             |
             v
   Scientific review / export
```

The presentation layer must not bypass scientific validation, mutate model artifacts directly, or invent values when data are unavailable.

## Scientific workflow

1. Acquire data from a documented source.
2. Validate, normalize, and quality-control observations.
3. Preserve source IDs and row-to-object lineage.
4. Generate features under a versioned feature contract.
5. Run the explicitly selected production model and available diagnostics.
6. Persist results with model, schema, and source provenance.
7. Evaluate outputs against an explicit reference and validation protocol.
8. Export reports without confusing candidate prioritization with scientific truth.

## Documentation map

### Platform and data

- [[Architecture]]
- [[Scientific Data Pipeline]]
- [[Scientific Feature Engine]]
- [[Time-Series & Light-Curve Analysis]]
- [[Machine Learning & Classification]]
- [[Uncertainty, Calibration & OOD]]

### Runtime and interfaces

- [[API]]
- [[Application Services]]
- [[Durable Jobs & Worker]]
- [[Production Inference & Model Registry]]
- [[Scientific Analysis Workbench]]

### Scientific quality and engineering

- [[Reproducibility & Provenance]]
- [[Evaluation & Benchmarking]]
- [[Testing & Quality]]
- [Roadmap & Project Progress (Diagrams)](Roadmap-&-Project-Progress-%5BDiagrams%5D)

## Scientific baseline and interpretation

The v0.2.0 scientific baseline is a compatibility boundary, not a permanent limit on future feature development. New features or analysis modes require explicit schema/versioning, regression tests, provenance, leakage controls, and scientific validation before they can be described as validated.

Keep the following evidence layers separate:

- independent labeled ground truth;
- external catalog/cross-match evidence;
- independent classifier/reference predictions;
- raw/source-backed observations;
- internal predictions and diagnostics.

OOD is not automatically a scientific anomaly. Discovery ranking prioritizes follow-up; it is not a probability of scientific truth. Human feedback must not silently become ground truth.

## CPVS validation status

Historical project records reported 781,602 parent rows, 730,184 published unique reference IDs, 741,786 reconstructed candidates, 11,602 candidate-only IDs, and zero published-only IDs. These figures must be reverified from versioned artifacts before being treated as current measurements. The candidate-only report is a diagnostic/triage tool, not a resolution of the publisher's historical selection semantics. Zero published-only IDs does not explain the excess candidates. Keep the claim-specific scientific gate blocked until the discrepancy has a reproducible root cause.

See the [CPVS discrepancy report specification](https://github.com/saeed92m/ztf-classifier/blob/main/docs/CPVS_DISCREPANCY_REPORT.md) and the [scientific validation benchmark contract](https://github.com/saeed92m/ztf-classifier/blob/main/docs/SCIENTIFIC_VALIDATION_BENCHMARK.md).

## Canonical technical references

- [v1 API contract](https://github.com/saeed92m/ztf-classifier/blob/main/docs/api/API_V1.md)
- [Persistent analysis worker](https://github.com/saeed92m/ztf-classifier/blob/main/docs/api/ANALYSIS_JOB_WORKER.md)
- [v1 product architecture](https://github.com/saeed92m/ztf-classifier/blob/main/docs/architecture/V1_PRODUCT_ARCHITECTURE.md)
- [Testing strategy](https://github.com/saeed92m/ztf-classifier/blob/main/docs/TESTING_STRATEGY_CUMULATIVE_LEARNING.md)
- [Production acceptance checklist](https://github.com/saeed92m/ztf-classifier/blob/main/docs/PRODUCTION_ACCEPTANCE_CHECKLIST.md)

---

*ZTF Classifier — Astronomical Data Analysis & Discovery Platform*
