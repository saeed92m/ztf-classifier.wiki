# Architecture

## Overview

ZTF Classifier is organized as a modular scientific machine-learning pipeline for astronomical light-curve analysis.

The architecture separates data access, preprocessing, feature engineering, model execution, uncertainty diagnostics, application services, and user-facing interfaces so that each layer can be tested and evolved independently.

---

## High-Level Architecture

```text
                    ┌──────────────────────────┐
                    │      User Interfaces     │
                    │                          │
                    │  CLI / API / Batch Jobs  │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │    Application Layer     │
                    │                          │
                    │ Inference / Batch /      │
                    │ Dataset & Model Services │
                    └────────────┬─────────────┘
                                 │
                                 ▼
              ┌────────────────────────────────────┐
              │        Scientific Pipeline          │
              │                                    │
              │ Preprocessing                       │
              │ Feature Engineering                 │
              │ Model Inference                     │
              │ Calibration                         │
              │ Conformal Diagnostics               │
              │ OOD / Anomaly Diagnostics           │
              └────────────────┬───────────────────┘
                               │
                               ▼
              ┌────────────────────────────────────┐
              │       Data & Model Layer            │
              │                                    │
              │ ZTF / ALeRCE Data                   │
              │ Parquet Datasets                    │
              │ Model Artifacts                     │
              │ Feature Schemas                     │
              │ Provenance / Metadata               │
              └────────────────────────────────────┘
```

---

## Repository Architecture

The Python source tree is organized by responsibility:

```text
src/ztf_classifier/
├── application/
│   └── Application and batch inference services
│
├── cli/
│   └── Command-line interfaces
│
├── dataset/
│   └── Dataset construction and validation
│
├── features/
│   └── Scientific feature engineering
│
├── io/
│   └── ZTF / ALeRCE data access and storage
│
├── models/
│   └── Model, calibration, conformal,
│       OOD, and inference components
│
├── pipeline/
│   └── Dataset and model pipelines
│
├── preprocessing/
│   └── Light-curve preprocessing
│
├── reproducibility/
│   └── Environment and reproducibility validation
│
└── uncertainty/
    └── Uncertainty-related components
```

Automated validation is maintained separately:

```text
tests/
```

Frozen benchmark specifications and scientific tables are maintained under:

```text
reports/
```

Additional scientific documentation includes:

```text
docs/
├── DATA_CARD.md
└── MODEL_CARD.md
```

---

## Data Flow

The principal scientific data flow is:

```text
ZTF / ALeRCE Source Data
          │
          ▼
    Data Acquisition
          │
          ▼
    Validation / QC
          │
          ▼
    Light-Curve Preprocessing
          │
          ▼
    Feature Engineering
          │
          ▼
    Feature Matrix
          │
          ▼
    Machine-Learning Model
          │
          ├───────────────┐
          ▼               ▼
 Probability Output   Diagnostic Layers
                          │
                    ┌─────┴─────┐
                    ▼           ▼
               Conformal       OOD
               Diagnostics   Diagnostics
                    │           │
                    └─────┬─────┘
                          ▼
                 Production Output
```

The architecture is intentionally designed so that scientific preprocessing and feature construction occur before model inference, while calibration and diagnostic layers operate on the model's prediction outputs.

---

## Data Access

The project does not require downloading the complete ZTF archive for ordinary development and experimentation.

The current data strategy uses targeted light-curve retrieval and local caching.

The benchmark data are represented as per-object Parquet light curves.

This allows the scientific pipeline to operate on selected astronomical objects without requiring the full archive to be stored locally.

---

## Scientific Feature Layer

Feature engineering is an explicit architectural boundary.

The current frozen scientific model uses a defined feature contract containing 42 features.

The feature layer is responsible for transforming validated astronomical observations into the numerical representation consumed by downstream machine-learning components.

The frozen feature definition is preserved in:

```text
reports/tables/final_feature_set_v0.2.parquet
```

The historical feature contract is treated as part of the reproducible v0.2 scientific baseline.

Future feature development must remain distinguishable from that historical contract so that changes to scientific representation do not silently alter historical model reproducibility.

---

## Model Layer

The model layer contains the components required for production inference.

These include:

* trained machine-learning models;
* preprocessing state;
* model configuration;
* probability calibration;
* conformal diagnostics;
* OOD diagnostics;
* model metadata;
* artifact compatibility information.

Production artifacts therefore represent more than the serialized classifier itself: they contain the state required to reproduce the corresponding inference contract.

---

## Calibration and Uncertainty

Prediction probabilities and uncertainty-related diagnostics are treated as separate scientific concerns.

### Calibration

Calibration provides probability estimates that are adjusted using the persisted calibration configuration associated with the production artifact.

### Conformal Diagnostics

The conformal layer provides set-valued prediction diagnostics, including:

* significance level;
* conformal threshold;
* prediction set;
* prediction-set size.

### OOD Diagnostics

The OOD layer uses:

* median imputation;
* robust scaling;
* Isolation Forest;
* persisted reference anomaly scores.

Its output includes anomaly and normality information together with percentile, rank, and threshold-based flags.

---

## Application Layer

The application layer provides services that connect scientific components to operational interfaces.

It is responsible for coordinating:

```text
Input
  ↓
Validation
  ↓
Model / Pipeline Selection
  ↓
Scientific Execution
  ↓
Diagnostics
  ↓
Output Serialization
```

This separation prevents command-line and API interfaces from becoming tightly coupled to the internal scientific implementation.

---

## Command-Line Interface

The primary CLI exposes explicit production inference modes.

Single-object inference:

```bash
ztf-classifier predict \
  --artifact PATH_TO_ARTIFACT \
  --input INPUT.parquet \
  --output OUTPUT.json
```

Registry-backed inference:

```bash
ztf-classifier predict \
  --registry-dir PATH_TO_REGISTRY \
  --model-version baseline_v0.2 \
  --input INPUT.parquet \
  --output OUTPUT.json
```

Batch inference follows the same model-selection contract.

The application rejects ambiguous model selection rather than silently choosing between an explicit artifact and a registry-backed model.

---

## API and Operational Interfaces

The package exposes dedicated application entry points for:

```text
ztf-classifier
ztf-classifier-api
ztf-classifier-worker
```

The API and worker layers are intended to provide operational access to the same underlying scientific contracts used by the CLI.

The scientific execution layer should remain independent of the transport mechanism so that the same analysis can be invoked through different interfaces without changing its scientific semantics.

---

## Reproducibility Boundary

Reproducibility is an architectural requirement rather than a final reporting step.

The repository maintains explicit information about:

* software version;
* Python environment;
* dataset identity;
* feature schema;
* model version;
* artifact identity;
* calibration configuration;
* conformal configuration;
* OOD configuration;
* checksums and provenance.

The production artifact schema is versioned independently from the software package version.

The immutable scientific baseline is:

```text
v0.2.0
```

while the production model artifact remains:

```text
baseline_v0.2
```

These identifiers must not be conflated with the software release version.

---

## Testing Architecture

The test suite validates both scientific and operational contracts.

Important validation areas include:

* artifact loading;
* schema compatibility;
* calibration;
* conformal diagnostics;
* OOD diagnostics;
* production inference;
* CLI output;
* batch Parquet output;
* metadata contracts;
* schema and flag validation;
* empty-output rejection.

The repository's CI pipeline additionally validates installation, dependency consistency, formatting, tests, package building, wheel installation, importability, and dependency security auditing.

---

## Architectural Principles

### Separation of Concerns

Data acquisition, scientific transformation, model inference, diagnostics, and presentation remain distinct responsibilities.

### Explicit Contracts

Important scientific and operational interfaces are versioned and validated rather than inferred implicitly.

### Reproducibility

Historical scientific results must remain reproducible even as the platform evolves.

### Extensibility

New scientific capabilities should be introduced through explicit boundaries instead of modifying historical contracts invisibly.

### CPU-First Execution

The platform is designed around practical CPU-oriented execution while retaining compatibility with heterogeneous computing environments.

### Fail Explicitly

Ambiguous model selection, invalid data, incompatible artifacts, and invalid output states should produce explicit failures rather than silent fallback behavior.

---

## Evolution

The architecture is intended to evolve from the current validated classification pipeline toward a broader astronomical data analysis and discovery platform.

The historical classification pipeline remains a reproducible scientific foundation within that evolution.

New capabilities should therefore be added as explicit scientific or application subsystems rather than by weakening existing contracts.
