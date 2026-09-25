# Scientific Feature Engine

## Purpose

The Scientific Feature Engine is the computational boundary between validated astronomical observations and derived scientific representations.

Its purpose is to transform analysis-ready time-series observations into reproducible scientific features while keeping feature generation independent from any single machine-learning model.

The feature layer is therefore a first-class scientific subsystem rather than a collection of model-specific preprocessing functions.

---

## Position in the Scientific Pipeline

The Feature Engine sits after data validation and before model inference or other downstream scientific analysis.

```text
Scientific Data Pipeline
          │
          ▼
Validated Observations
          │
          ▼
Scientific Feature Engine
          │
          ├──────────────┐
          │              │
          ▼              ▼
   Feature Dataset   Feature Diagnostics
          │
          ▼
 Classification / Analysis / Discovery
```

The same validated observations may therefore be transformed into multiple feature representations for different scientific tasks.

---

## Feature Generation Contract

Feature generation is governed by an explicit contract.

A feature-generation operation should define:

* input observation requirements;
* feature names;
* feature meanings;
* numerical representation;
* missing-value behavior;
* required bands or measurements;
* algorithm/backend identity;
* algorithm/backend version;
* configuration parameters;
* output schema;
* provenance information.

The feature output must be interpretable as the result of a defined scientific computation rather than an anonymous numerical vector.

---

## Frozen v0.2 Feature Contract

The historical `v0.2.0` scientific baseline contains a frozen feature set of **42 features**.

That feature set is part of the reproducibility boundary of the baseline model.

The 42-feature contract must therefore remain stable when reproducing historical v0.2 results.

Conceptually:

```text
v0.2.0 Observations
        │
        ▼
Frozen v0.2 Feature Definition
        │
        ▼
42-Feature Representation
        │
        ▼
Frozen v0.2 Model
```

Changes to the historical feature definitions must not silently alter the meaning of the v0.2 baseline.

---

## 42 Features Are Not the Future Feature-Space Limit

The frozen 42-feature representation is a historical compatibility contract, not an architectural ceiling.

The platform feature space is intentionally extensible.

Future feature families may include additional:

* statistical descriptors;
* variability metrics;
* temporal features;
* periodicity measurements;
* cross-band relationships;
* transient descriptors;
* color-related features;
* robust statistical estimators;
* domain-specific astronomical measurements;
* morphology or contextual features when suitable data become available.

The distinction is:

```text
Historical Contract
42 frozen features
        │
        └── compatibility requirement

Platform Feature Space
Extensible scientific features
        │
        ├── existing features
        ├── new feature families
        └── future scientific modules
```

This separation allows scientific evolution without breaking historical reproducibility.

---

## Feature Backend

Feature generation is implemented behind a backend boundary.

The backend determines how a defined feature representation is actually computed.

The current native backend preserves compatibility with the frozen v0.2 feature contract.

A backend should expose enough metadata to identify the computational implementation used to produce its output.

At minimum, feature provenance should identify:

* backend name;
* backend version;
* feature schema;
* generation parameters;
* normalized observation input identity.

---

## Feature Schema

A feature schema defines the scientific meaning and structural requirements of a feature representation.

A schema should answer questions such as:

* Which features exist?
* What does each feature represent?
* What numerical type is expected?
* Is the feature optional?
* What input observations are required?
* How is missing data represented?
* Which backend produced it?
* Which schema version applies?

The schema is therefore more than a list of column names.

It is part of the scientific contract.

---

## Feature Provenance

Every generated feature representation should be traceable to the observations and computational conditions that produced it.

The feature-generation provenance boundary includes the normalized observation input.

A cryptographic hash of the normalized observation input can be used to establish input identity.

Conceptually:

```text
Normalized Observations
        │
        ├── Input Hash
        │
        ▼
Feature Backend
        │
        ├── Backend Identity
        ├── Backend Version
        ├── Parameters
        └── Feature Schema
        │
        ▼
Generated Features
```

This provides a reproducibility chain between raw scientific observations and derived numerical representations.

---

## Determinism

Feature generation should be deterministic for a fixed:

* normalized observation input;
* feature schema;
* backend implementation;
* backend version;
* configuration.

If a feature algorithm is intentionally stochastic, its stochastic configuration and reproducibility requirements must be explicit.

Determinism is particularly important when comparing:

* model versions;
* benchmark runs;
* scientific experiments;
* feature-engine implementations;
* production inference results.

---

## Missing and Insufficient Observations

Not every astronomical object provides enough observations to calculate every feature.

The Feature Engine must therefore distinguish between:

```text
Feature legitimately unavailable
        ≠
Feature calculation failed
        ≠
Input observations invalid
        ≠
Backend execution failed
```

A missing feature should not automatically imply a broken pipeline.

Likewise, a computational failure must not be silently encoded as an ordinary missing numerical value.

The behavior must be defined by the feature contract.

---

## Multi-Band Features

ZTF observations may contain multiple photometric bands.

The Feature Engine must preserve the distinction between:

* single-band features;
* band-specific features;
* cross-band features.

For example:

```text
Observations
 ├── g band ──► g-specific features
 ├── r band ──► r-specific features
 └── g + r ──► cross-band features
```

A feature requiring information from multiple bands must explicitly declare that requirement.

This prevents accidental interpretation of incomplete single-band data as a complete multi-band measurement.

---

## Feature Families

The platform should organize features conceptually into scientific families rather than treating the complete feature vector as an opaque block.

Possible families include:

### Statistical Features

Descriptors of the distribution of observed measurements, such as location, dispersion, and robust statistical properties.

### Temporal Features

Descriptors derived from observation times, temporal spacing, baseline, and temporal structure.

### Variability Features

Measurements designed to characterize the amplitude or structure of variability.

### Periodicity Features

Features derived from periodic or quasi-periodic behavior.

### Cross-Band Features

Features describing relationships between measurements obtained in different photometric bands.

### Transient Features

Descriptors relevant to transient behavior, temporal evolution, or event-like structure.

The feature-family abstraction allows the platform to grow without redesigning the entire scientific execution layer.

---

## Feature Computation vs. Model Preprocessing

Scientific feature generation and model preprocessing are separate concerns.

```text
Observations
     │
     ▼
Scientific Feature Engine
     │
     ▼
Scientific Feature Representation
     │
     ▼
Model Preprocessing
     │
     ├── missing-value handling
     ├── scaling
     └── model-specific transformations
     │
     ▼
Model
```

A feature describes a scientific property derived from observations.

A model preprocessing step prepares that representation for a particular statistical or machine-learning model.

These layers must not be conflated.

---

## Compatibility With the Production Model

The production model may require a specific feature schema.

For the historical v0.2-compatible path, the Feature Engine must be able to produce the expected 42-feature representation.

This compatibility requirement is enforced at the boundary between feature generation and model execution.

Conceptually:

```text
Feature Engine
      │
      ▼
Feature Schema Validation
      │
      ├── compatible ──► Model
      │
      └── incompatible ──► explicit failure
```

A model must never silently consume an incompatible feature vector.

---

## Extensibility

The Feature Engine is designed to support new scientific feature implementations without forcing changes to unrelated components.

A new feature implementation should be able to define:

1. its scientific meaning;
2. its input requirements;
3. its computation;
4. its output schema;
5. its missing-data behavior;
6. its provenance;
7. its version;
8. its tests.

This makes feature generation a modular scientific subsystem.

---

## Feature Versioning

Feature definitions are versioned because a change in implementation can change the scientific meaning of an output.

A feature version may need to change when:

* its mathematical definition changes;
* its numerical behavior changes materially;
* its input requirements change;
* its missing-data semantics change;
* its implementation changes in a scientifically relevant way.

Bug fixes that alter numerical results must also be evaluated for their effect on reproducibility.

Feature versioning must therefore be treated as part of the scientific provenance chain.

---

## Testing Strategy

Feature generation requires more than ordinary unit testing.

Testing should cover:

### Structural Tests

Verify that the expected feature schema is produced.

### Numerical Tests

Verify known outputs for controlled observations.

### Edge-Case Tests

Verify behavior for:

* empty inputs;
* insufficient observations;
* missing bands;
* repeated timestamps;
* invalid measurements;
* extreme values.

### Compatibility Tests

Verify that the frozen v0.2 feature contract remains reproducible.

### Provenance Tests

Verify that generated features carry the expected schema, backend, configuration, and input identity.

---

## Scientific Reproducibility

A feature vector without its computational context is incomplete scientific data.

A reproducible feature representation should be associated with:

```text
Observation Identity
        +
Feature Schema
        +
Backend Identity
        +
Backend Version
        +
Parameters
        +
Software Environment
```

This makes it possible to distinguish two numerically similar vectors that were produced under different scientific definitions or implementations.

---

## Relationship to Astronomical Discovery

The Feature Engine is not limited to classification.

The same scientific representations can support:

* object characterization;
* transient analysis;
* variable-object analysis;
* anomaly detection;
* population studies;
* catalog exploration;
* candidate discovery;
* downstream scientific research.

This is a key architectural reason for keeping feature generation independent from the classifier.

---

## Evolution Beyond the Baseline

The long-term architecture is:

```text
                    ┌──────────────────────┐
                    │ Scientific Features  │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
   Classification       Time-Series Analysis   Discovery
          │                    │                    │
          ▼                    ▼                    ▼
   Probabilities        Scientific Metrics     Candidates
```

The classifier is therefore one consumer of the Feature Engine rather than the owner of the feature layer.

---

## Design Principles

The Scientific Feature Engine follows these principles:

1. **Feature generation is a first-class scientific subsystem.**
2. **The v0.2 42-feature set is frozen for historical compatibility.**
3. **The 42-feature baseline is not the architectural limit of the platform.**
4. **Feature definitions must be explicit and versioned.**
5. **Feature generation must be reproducible.**
6. **Feature provenance must identify both input data and computation.**
7. **Scientific features must remain conceptually separate from model preprocessing.**
8. **Incompatible feature schemas must fail explicitly.**
9. **New feature families must be extensible without coupling to a single model.**
10. **The Feature Engine must support scientific analysis beyond classification.**

The Feature Engine therefore provides the extensible scientific representation layer required for the evolution of ZTF Classifier into an Astronomical Data Analysis & Discovery Platform.
