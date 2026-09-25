# Time-Series & Light-Curve Analysis

## Purpose

Time-Series & Light-Curve Analysis is a core scientific capability of the platform.

It provides the analytical layer for understanding astronomical observations as time-dependent measurements rather than treating them only as inputs to a machine-learning classifier.

The analysis layer operates on validated astronomical observations and may produce measurements, diagnostics, scientific summaries, and derived representations for downstream classification and discovery workflows.

---

## Position in the Scientific Architecture

Time-series analysis operates between validated observations and higher-level scientific applications.

```text
Scientific Data Pipeline
          │
          ▼
Validated Observations
          │
          ├──────────────────────┐
          │                      │
          ▼                      ▼
Scientific Feature Engine   Time-Series Analysis
          │                      │
          └──────────┬───────────┘
                     ▼
             Scientific Results
                     │
          ┌──────────┼───────────┐
          ▼          ▼           ▼
    Classification Discovery  Object Analysis
```

The two subsystems are related but not identical.

The Feature Engine produces defined scientific representations.

The Time-Series Analysis layer provides analysis operations over the temporal structure of the observations.

---

## What Is a Light Curve?

A light curve describes the observed brightness of an astronomical object as a function of time.

For ZTF observations, a light curve can contain measurements from multiple photometric bands.

Conceptually:

```text
Time
 │
 │       •
 │   •       •
 │ •           •
 │      •
 │            •
 └──────────────────────►
        Measurement
```

The temporal ordering of observations is therefore a fundamental part of the scientific data model.

A light curve should not be reduced to an unordered collection of numerical measurements.

---

## Analysis Inputs

The analysis layer operates on normalized and validated observations.

Typical inputs include:

* object identifier;
* observation timestamps;
* photometric measurements;
* measurement uncertainties;
* photometric band;
* observation-quality information;
* source metadata where available.

The analysis layer should preserve the relationship between measurements and their observational context.

---

## Core Analytical Operations

Time-series analysis may include operations such as:

* temporal ordering;
* observation-count analysis;
* temporal baseline calculation;
* cadence analysis;
* gap analysis;
* band-specific analysis;
* variability characterization;
* statistical characterization;
* periodicity analysis;
* transient behavior analysis;
* cross-band analysis.

These operations may be used independently or combined into higher-level scientific analyses.

---

## Temporal Structure

The temporal structure of observations contains scientific information.

Important properties include:

* first observation time;
* last observation time;
* temporal baseline;
* observation cadence;
* distribution of time intervals;
* observational gaps;
* clustering of observations.

A model or analysis that ignores temporal structure may lose information that distinguishes different classes of astronomical behavior.

---

## Observation Cadence

Cadence describes how observations are distributed in time.

Two objects can have similar measured brightness distributions while having very different observation schedules.

Conceptually:

```text
Object A
| • | • | • | • | • | • |

Object B
| •     •       •   •     |
```

Cadence and sampling density can affect the reliability of variability and periodicity measurements.

The analysis layer should therefore expose relevant sampling diagnostics where appropriate.

---

## Temporal Baseline

The temporal baseline is the span between the earliest and latest usable observations.

A longer baseline can provide access to different classes of variability than a short observational window.

For example:

```text
Short baseline
|────────|

Long baseline
|────────────────────────────────|
```

Baseline-dependent interpretation should therefore remain explicit in scientific analysis.

---

## Data Gaps

Astronomical observations are not necessarily continuous.

Gaps can result from:

* observing schedules;
* weather;
* instrument constraints;
* seasonal visibility;
* survey operations;
* filtering or quality-control decisions.

A periodicity or variability analysis must therefore avoid implicitly treating irregular observations as uniformly sampled data.

---

## Variability Analysis

Variability analysis characterizes how the measured brightness changes over time.

Possible measurements include:

* amplitude-related statistics;
* dispersion;
* robust variability measures;
* magnitude or flux distribution properties;
* temporal change statistics.

The exact metrics belong to explicit scientific definitions rather than being assumed to be interchangeable.

---

## Periodicity Analysis

Periodicity analysis searches for repeating temporal behavior.

Conceptually:

```text
Brightness
   │
   │    /\      /\      /\
   │   /  \    /  \    /  \
   │__/    \__/    \__/    \__
   └──────────────────────────► Time
```

Periodicity analysis can support characterization of variable objects such as periodic stellar sources.

However, a detected period is not automatically a scientifically confirmed physical period.

The result depends on:

* observation cadence;
* temporal baseline;
* measurement uncertainty;
* sampling gaps;
* signal strength;
* algorithmic assumptions.

Therefore, periodicity outputs should be treated as analysis results with associated diagnostics rather than unquestioned physical truth.

---

## Transient Analysis

Transient analysis focuses on time-dependent behavior that may be localized in time or substantially different from persistent variability.

Examples of relevant behavior include:

* rapid brightening;
* rapid fading;
* asymmetric temporal evolution;
* localized peaks;
* changes in variability state.

Transient analysis can provide information for both object characterization and candidate discovery.

---

## Cross-Band Analysis

When observations are available in multiple photometric bands, their temporal relationships can provide additional scientific information.

```text
          g band
           │
           ▼
      ┌───────────┐
      │ Temporal  │
      │ Analysis  │
      └─────┬─────┘
            │
      ┌─────┴─────┐
      ▼           ▼
   g-specific   g ↔ r
                relationship
      ▲           ▲
      └─────┬─────┘
            │
            ▼
          r band
```

Cross-band analysis may examine:

* relative brightness;
* temporal correlation;
* color-related behavior;
* band-dependent variability;
* simultaneous or near-simultaneous changes.

Cross-band results require sufficient observations in the relevant bands.

---

## Uncertainty Awareness

Astronomical measurements include observational uncertainty.

Analysis should therefore distinguish between:

```text
Observed variation
        │
        ├── potentially intrinsic variability
        │
        └── potentially measurement uncertainty
```

Statistical analysis that ignores measurement uncertainty may overestimate or mischaracterize variability.

Where an analytical method uses uncertainties, that dependency should be part of its scientific contract.

---

## Irregular Sampling

ZTF light curves are not assumed to be uniformly sampled.

This has direct implications for:

* period searches;
* interpolation;
* frequency-domain methods;
* variability statistics;
* temporal derivatives;
* gap-sensitive analysis.

Algorithms must explicitly state any sampling assumptions.

Interpolation should not be introduced merely to make irregular data appear regular unless the scientific method justifies that transformation.

---

## Relationship to Feature Generation

Some time-series measurements may become reusable scientific features.

The distinction is:

```text
Time-Series Analysis
        │
        ├── analysis result
        │
        └── reusable derived measurement
                         │
                         ▼
                Scientific Feature Engine
```

A calculation becomes a feature when it is formalized as a reusable, versioned scientific representation with a defined schema and provenance.

Not every analysis output needs to become a model feature.

---

## Relationship to Classification

Classification consumes scientific representations derived from observations.

A simplified path is:

```text
Light Curve
    │
    ▼
Validation
    │
    ▼
Scientific Analysis / Feature Generation
    │
    ▼
Model Representation
    │
    ▼
Classification
```

Classification is therefore one downstream consumer of time-series information.

The analysis layer remains useful even when no classifier is executed.

---

## Relationship to Discovery

Time-series analysis also supports discovery-oriented workflows.

Potential outputs include:

* unusual variability;
* candidate transients;
* periodic candidates;
* anomalous temporal behavior;
* objects requiring further investigation.

This makes the analysis layer relevant to astronomical discovery rather than only supervised classification.

---

## Quality and Scientific Validity

Analytical results should be interpreted together with the quality of the underlying observations.

Relevant diagnostics can include:

* number of observations;
* temporal baseline;
* band availability;
* measurement uncertainties;
* sampling density;
* data gaps;
* filtering status.

An analytical result calculated from sparse or poorly sampled observations may have substantially different scientific reliability from one calculated from well-sampled data.

---

## Reproducibility

A time-series analysis should be reproducible from:

```text
Input Observation Identity
        +
Analysis Definition
        +
Algorithm / Method
        +
Configuration
        +
Software Version
```

Where an analysis depends on a particular feature schema or preprocessing stage, those dependencies should also be recorded.

---

## Failure Semantics

Analysis must distinguish between insufficient scientific evidence and computational failure.

Examples:

### Insufficient observations

The available light curve does not contain enough information for a requested analysis.

### Unsupported analysis

The selected analysis method is incompatible with the input representation.

### Invalid input

The observations fail the scientific data contract.

### Computational failure

The method was applicable but execution failed.

These states should not be collapsed into a single generic result.

---

## Analytical Results as Scientific Products

An analysis result should be treated as a scientific product with defined semantics.

A useful result may contain:

* object identity;
* analysis type;
* input identity;
* calculated values;
* units where applicable;
* diagnostics;
* quality indicators;
* method identity;
* method version;
* configuration;
* provenance.

This allows analytical results to become reusable building blocks for higher-level applications.

---

## Extensibility

The time-series layer should support the addition of new analytical methods without changing the fundamental data-access architecture.

Future analytical modules may include:

* advanced period searches;
* transient morphology analysis;
* change-point detection;
* state-transition analysis;
* robust temporal statistics;
* multi-band temporal correlation;
* population-level temporal analysis;
* event candidate generation.

New methods should expose explicit scientific contracts and provenance.

---

## Design Principles

The Time-Series & Light-Curve Analysis layer follows these principles:

1. **Treat astronomical observations as time-dependent scientific data.**
2. **Preserve temporal ordering and sampling information.**
3. **Do not assume uniform sampling.**
4. **Make measurement uncertainty explicit where relevant.**
5. **Separate analysis operations from reusable feature definitions.**
6. **Do not treat classifier inference as the purpose of time-series analysis.**
7. **Expose analytical quality and sampling diagnostics.**
8. **Distinguish insufficient evidence from computational failure.**
9. **Make analytical results reproducible.**
10. **Keep the analysis layer extensible for future discovery workflows.**

Time-Series & Light-Curve Analysis therefore provides the temporal scientific foundation for classification, object characterization, anomaly analysis, and astronomical discovery within the platform.
