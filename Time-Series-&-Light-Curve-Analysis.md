# Time-Series & Light-Curve Analysis

## Overview

Time-series analysis is a first-class scientific capability of ZTF Classifier.

ZTF observations are inherently time-dependent: measurements are collected at different epochs, with irregular cadence, varying uncertainties, observational gaps, and potentially different photometric bands. Scientific interpretation therefore requires more than treating observations as an unordered feature matrix.

The time-series and light-curve analysis layer provides the scientific foundation for understanding how an astronomical object's measured brightness evolves with time.

It supports both downstream machine-learning classification and broader astronomical analysis and discovery workflows.

---

## Role in the Platform

The scientific position of time-series analysis is:

```text
External Astronomical Data
        │
        ▼
Data Acquisition
        │
        ▼
Validation & Quality Control
        │
        ▼
Normalized Observations
        │
        ▼
Time-Series / Light-Curve Analysis
        │
        ├──────────────► Scientific Feature Generation
        │
        ├──────────────► Variability Analysis
        │
        ├──────────────► Periodicity Analysis
        │
        ├──────────────► Transient Analysis
        │
        └──────────────► Object Discovery
                               │
                               ▼
                    Classification / OOD /
                    Scientific Interpretation
```

This layer operates on validated and normalized observations rather than directly on raw external-source responses.

It therefore provides a clear scientific boundary between **data acquisition** and **scientific interpretation**.

---

## Input Data

The primary input is a normalized collection of astronomical observations for an object.

Typical observation fields include:

* object identifier
* observation time
* photometric band
* measured magnitude or flux
* measurement uncertainty
* observational metadata
* quality-control information

The representation must preserve the temporal structure of the observations.

Important properties include:

* observation ordering
* cadence
* time baseline
* gaps
* number of observations
* per-observation uncertainty
* band coverage
* repeated measurements

These properties are scientifically meaningful and should not be discarded during preprocessing.

---

## Temporal Structure

Astronomical time-series data differs from regularly sampled laboratory or sensor data.

ZTF observations may contain:

* irregular sampling
* long observational gaps
* clusters of observations
* different cadences between filters
* heterogeneous measurement uncertainties
* incomplete temporal coverage

Consequently, algorithms must not implicitly assume uniform sampling unless that assumption is explicitly introduced and documented.

The analysis layer should preserve the original observation times and make any derived temporal representation explicit.

---

## Light-Curve Representation

A light curve represents the temporal evolution of an object's observed brightness.

Conceptually:

```text
time ─────────────────────────────────────────►

brightness
    │
    │       •
    │   •       •
    │ •           •
    │              •
    │         •
    │
    └─────────────────────────────────────────
```

For ZTF data, light curves may be represented separately by photometric band or jointly across multiple bands.

A scientifically valid representation should retain:

1. observation time
2. measured brightness
3. measurement uncertainty
4. photometric band
5. quality information

Derived representations must remain traceable to the original normalized observations.

---

## Temporal Quality

Before scientific analysis, the temporal structure should be examined for data-quality issues.

Relevant diagnostics include:

* number of observations
* temporal baseline
* minimum and maximum observation time
* cadence distribution
* median cadence
* large temporal gaps
* duplicate or near-duplicate observations
* band-specific coverage
* uncertainty distribution

These diagnostics help distinguish between:

* genuinely weak or sparse observations
* observational gaps
* missing data
* invalid measurements
* insufficient temporal coverage for a specific analysis

Insufficient temporal coverage should not automatically be interpreted as absence of an astronomical phenomenon.

---

## Variability Analysis

Variability analysis examines whether the observed brightness changes are consistent with measurement uncertainty or indicate intrinsic variability.

Potential scientific measurements include:

* magnitude dispersion
* flux dispersion
* robust scatter
* median absolute deviation
* amplitude estimates
* variability indices
* signal-to-noise characteristics
* band-specific variability

The choice of statistic should depend on the scientific question and the properties of the observations.

Robust statistics are particularly useful when measurements contain outliers or non-Gaussian errors.

---

## Periodicity Analysis

Some astronomical objects exhibit approximately periodic or quasi-periodic behavior.

Periodicity analysis may investigate:

* candidate periods
* frequency structure
* phase coherence
* periodic signal strength
* harmonic structure
* folded light curves
* phase-dependent amplitude

Because ZTF observations are generally irregularly sampled, methods designed for irregular time-series data are particularly relevant.

A detected candidate period should be treated as an analytical result rather than automatically interpreted as a confirmed physical period.

Scientific interpretation should consider:

* temporal baseline
* sampling cadence
* aliasing
* number of observations
* signal-to-noise
* uncertainty
* multi-band consistency

---

## Transient Analysis

Transient objects and transient events differ from persistent periodic or variable sources.

Transient-oriented analysis may examine:

* baseline brightness
* emergence of a signal
* rise behavior
* peak brightness
* decline behavior
* duration
* pre-event and post-event behavior
* temporal asymmetry
* multi-band evolution

A useful conceptual representation is:

```text
brightness
    │
    │                 peak
    │                  ▲
    │                 / \
    │                /   \
    │_______________/     \____________
    │
    └──────────────────────────────────► time
                  event
```

The exact measurements depend on the available temporal coverage and the scientific objective.

Sparse observations can limit the reliability of inferred rise or decline characteristics.

---

## Multi-Band Analysis

ZTF observations may contain multiple photometric bands, most importantly `g` and `r` in the benchmark workflow.

Multi-band analysis can examine:

* simultaneous or near-simultaneous measurements
* color information
* band-specific variability
* relative amplitudes
* temporal offsets
* consistency between bands

Cross-band analysis is especially useful because astronomical phenomena can exhibit different temporal behavior in different wavelengths.

However, missing observations in one band should remain explicitly represented as missing data rather than being silently converted into zero-valued measurements.

---

## Uncertainty Awareness

Astronomical measurements contain observational uncertainty.

Time-series analysis should therefore distinguish between:

```text
Observed variation
        │
        ├── Measurement uncertainty
        │
        └── Potential intrinsic variation
```

A large observed scatter does not necessarily imply strong intrinsic variability.

Scientific analysis should incorporate measurement uncertainties whenever the selected method supports them.

Derived quantities should retain sufficient provenance to explain how they were calculated.

---

## Irregular Sampling

Irregular sampling is a fundamental property of astronomical survey data.

Therefore:

* temporal ordering must be preserved
* cadence must not be silently regularized
* interpolation must be explicit
* resampling must be documented
* period-search assumptions must be stated
* temporal gaps must remain distinguishable from non-detections

If a downstream algorithm requires regularly sampled data, the transformation should occur in a clearly defined analytical stage rather than silently inside preprocessing.

---

## Relationship to Scientific Feature Generation

Time-series analysis and feature generation are closely related but conceptually distinct.

### Time-Series Analysis

Answers scientific questions about the temporal behavior of an object.

Examples:

* Is the source variable?
* Is there evidence of periodic behavior?
* What is the temporal baseline?
* How does brightness evolve?
* Is there transient-like behavior?

### Scientific Feature Generation

Transforms scientifically meaningful measurements into a structured feature representation suitable for downstream consumers.

```text
Normalized Observations
          │
          ▼
Time-Series Analysis
          │
          ▼
Scientific Measurements
          │
          ▼
Feature Generation
          │
          ├── Classification
          ├── OOD / Anomaly Analysis
          ├── Discovery
          └── Other Scientific Models
```

This separation prevents the frozen classification feature contract from becoming the definition of the entire scientific analysis layer.

---

## Relationship to Classification

Classification uses information derived from astronomical observations to estimate the compatibility of an object with predefined classes.

Time-series behavior can provide important evidence for this task.

For example, temporal properties may contribute information relevant to distinguishing:

* transient phenomena
* periodic variables
* eruptive variables
* active galactic nuclei
* stellar populations

However, classification is only one consumer of the time-series analysis layer.

The same scientific measurements can support other analytical and discovery workflows.

---

## Relationship to Discovery

A major architectural goal is to make scientific analysis useful even when no classification is requested.

For example:

```text
Object
  │
  ├── Light-Curve Analysis
  ├── Variability Analysis
  ├── Periodicity Analysis
  ├── Transient Analysis
  ├── Cross-Band Analysis
  ├── Feature Generation
  ├── Classification
  └── OOD / Anomaly Analysis
```

This allows the platform to evolve from a classifier-centric application into a broader astronomical data-analysis and discovery platform.

---

## Data Sufficiency

Not every object has enough observations for every analysis.

Examples include:

* too few observations
* insufficient temporal baseline
* only one photometric band
* excessive uncertainty
* large temporal gaps
* insufficient sampling around an event

The analysis layer should therefore distinguish between:

### Valid Result

The available observations satisfy the requirements of the method.

### Insufficient Data

The requested analysis cannot be reliably performed with the available observations.

### Invalid Input

The observations violate the analytical input contract.

### Analytical Failure

The input is valid but the selected method failed during execution.

These states should not be collapsed into a single `null` result.

---

## Reproducibility

Time-series analysis is part of the scientific provenance chain.

A reproducible analytical result should make it possible to identify:

* input observation set
* normalized observation representation
* analysis method
* method/backend version
* parameters
* relevant data-quality decisions
* derived outputs

Where applicable, the normalized observation input can be identified using a deterministic content hash.

This allows downstream results to be connected to the exact scientific input from which they were derived.

---

## Scientific Validity

Time-series results should be interpreted in the context of the available data.

Important limitations include:

* sparse observations
* irregular cadence
* observational gaps
* photometric uncertainty
* survey selection effects
* incomplete band coverage
* aliasing
* finite temporal baseline

A numerical result should therefore not automatically be interpreted as a physical conclusion.

The platform should expose analytical diagnostics and provenance so that users can evaluate the scientific context of each result.

---

## Extensibility

The time-series analysis layer should remain extensible.

Potential future analytical modules include:

* advanced period searches
* phase-folding
* transient morphology
* change-point detection
* flare detection
* burst analysis
* structure-function analysis
* autocorrelation analysis
* cross-band lag analysis
* event characterization
* population-level temporal analysis

These capabilities should be introduced as modular scientific analyses rather than forcing all future functionality into the classification feature vector.

---

## Architectural Principles

The time-series and light-curve subsystem follows these principles:

1. **Preserve temporal information.**
2. **Do not assume regular sampling without explicit justification.**
3. **Keep measurement uncertainty visible.**
4. **Separate analytical measurements from model-specific features.**
5. **Distinguish missing data from physical non-detections.**
6. **Report insufficient data explicitly.**
7. **Make derived results reproducible.**
8. **Keep analytical methods modular and extensible.**
9. **Treat classification as one consumer of scientific analysis.**
10. **Preserve a clear path from observations to scientific interpretation.**

---

## Platform Direction

The long-term architecture is:

```text
                 ZTF / Astronomical Sources
                           │
                           ▼
                Data Acquisition & QC
                           │
                           ▼
                Scientific Data Model
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Time-Series       Feature Engine    Other Analysis
       Analysis              │                │
          │                  │                │
          └──────────┬───────┴────────┬───────┘
                     │                │
                     ▼                ▼
               Classification    Discovery / OOD
                     │                │
                     └───────┬────────┘
                             ▼
                 Scientific Analysis Platform
```

This architecture allows ZTF Classifier to preserve its production classification capability while evolving into a general-purpose astronomical data-analysis and discovery platform.
