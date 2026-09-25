# ZTF Classifier

## Astronomical Data Analysis & Discovery Platform

ZTF Classifier is a cross-platform, CPU-first astronomical data analysis and discovery platform built around ZTF data and designed for reproducible scientific workflows.

The platform integrates astronomical data ingestion, validation and quality control, scientific feature generation, time-series analysis, machine-learning classification, anomaly and out-of-distribution diagnostics, object-level analysis, automated discovery workflows, scientific provenance, and production inference into a unified system.

---

## Platform

The platform is organized around the following scientific and engineering capabilities:

* **Data Pipeline** — ingestion, normalization, validation, quality control, and source diagnostics.
* **Scientific Feature Engine** — extensible generation of scientifically meaningful features with explicit schemas and provenance.
* **Time-Series Analysis** — analysis of astronomical light curves and temporal behavior.
* **Object Analysis** — source-backed analysis of individual astronomical objects and their observations.
* **Machine Learning** — classification, calibrated probabilities, model inference, and model provenance.
* **OOD & Anomaly Detection** — diagnostics for unusual or distribution-shifted observations.
* **Automated Discovery** — workflows for identifying objects and behaviors requiring further scientific analysis.
* **Production Services** — API, durable jobs, worker execution, batch inference, and operational interfaces.
* **Scientific Workbench** — interactive presentation and exploration of analysis results.
* **Reproducibility** — versioned datasets, models, features, software, artifacts, and execution provenance.

---

## Architecture

The platform follows a layered architecture:

```text
Presentation
    │
    ├── Scientific Workbench
    ├── HTTP API
    └── CLI
          │
          ▼
Application Services
          │
          ▼
Domain & Scientific Execution
          │
          ├── Data Processing
          ├── Feature Generation
          ├── Time-Series Analysis
          ├── ML Inference
          ├── OOD / Anomaly Analysis
          └── Discovery Workflows
          │
          ▼
Infrastructure
          │
          ├── Persistence
          ├── Model / Artifact Registry
          ├── External Data Sources
          └── Reproducibility Metadata
```

---

## Scientific Workflow

The general analysis lifecycle is:

```text
Astronomical Source Data
        ↓
Ingestion
        ↓
Validation & Quality Control
        ↓
Normalization
        ↓
Scientific Feature Generation
        ↓
Time-Series / Object Analysis
        ↓
Classification & Diagnostics
        ↓
Discovery / Scientific Interpretation
        ↓
Persisted Results + Provenance
```

Each stage is designed to remain independently testable and extensible.

---

## Documentation Map

Detailed documentation will be organized into the following areas:

### Scientific Platform

* [[Platform Architecture](https://chatgpt.com/c/Architecture)](Architecture)
* [[Scientific Data Pipeline](https://chatgpt.com/c/Data-Pipeline)](Data-Pipeline)
* [[Scientific Feature Engine](https://chatgpt.com/c/Scientific-Feature-Engine)](Scientific-Feature-Engine)
* [[Time-Series Analysis](https://chatgpt.com/c/Time-Series-Analysis)](Time-Series-Analysis)
* [[Object & Transient Analysis](https://chatgpt.com/c/Object-Analysis)](Object-Analysis)
* [[Automated Discovery](https://chatgpt.com/c/Automated-Discovery)](Automated-Discovery)

### Machine Learning

* [[Machine Learning & Classification](https://chatgpt.com/c/Machine-Learning)](Machine-Learning)
* [[OOD & Anomaly Detection](https://chatgpt.com/c/OOD-and-Anomaly-Detection)](OOD-and-Anomaly-Detection)

### Data & Infrastructure

* [[Data Sources & Surveys](https://chatgpt.com/c/Data-Sources)](Data-Sources)
* [[API & Worker](https://chatgpt.com/c/API-and-Worker)](API-and-Worker)
* [[Scientific Analysis Workbench](https://chatgpt.com/c/Scientific-Workbench)](Scientific-Workbench)

### Engineering & Reproducibility

* [[Reproducibility & Provenance](https://chatgpt.com/c/Reproducibility)](Reproducibility)
* [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)
* [[Testing & Validation](https://chatgpt.com/c/Testing-and-Validation)](Testing-and-Validation)
* [[Release & Versioning](https://chatgpt.com/c/Release-and-Versioning)](Release-and-Versioning)

---

## Scientific Baseline

The project maintains explicit version boundaries between historical scientific baselines and subsequent platform development.

The immutable `v0.2.0` scientific baseline remains preserved while the platform evolves beyond the original classification-only scope.

Historical model contracts remain reproducible and are treated separately from the extensible future scientific feature space.

---

## Project Principles

The platform is developed around four principles:

1. **Scientific correctness** — analytical results must have explicit assumptions, contracts, and provenance.
2. **Reproducibility** — datasets, models, features, software, and execution context must be traceable.
3. **Extensibility** — scientific capabilities must be expandable without turning historical model contracts into permanent architectural limits.
4. **Practical execution** — the platform should remain usable on CPU-first and heterogeneous computing environments.

---

## Project Status

The Wiki documents the architecture, scientific methodology, engineering contracts, and development practices of the evolving ZTF Classifier platform.

For the current product overview, capabilities, installation, usage, API surface, and release information, see the repository [[README](https://chatgpt.com/)](../).

---

*ZTF Classifier — Astronomical Data Analysis & Discovery Platform*