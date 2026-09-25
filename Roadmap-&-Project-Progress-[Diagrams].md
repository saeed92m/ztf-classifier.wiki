<html>
<body>
<!--StartFragment--><h1><span>Roadmap &amp; Project Progress</span></h1><p class="isSelectedEnd"><strong><span>ZTF Classifier — Astronomical Data Analysis &amp; Discovery Platform</span></strong></p><div contenteditable="false"><hr></div><h2><span>1. Purpose</span></h2><p class="isSelectedEnd"><span>This page provides the high-level development roadmap, end-to-end scientific workflow, and implementation progress model for the ZTF Classifier platform.</span></p><p class="isSelectedEnd"><span>The project is evolving from a focused astronomical transient/variable-object classification system into an integrated:</span></p><blockquote><p class="isSelectedEnd"><strong><span>Astronomical Data Analysis &amp; Discovery Platform</span></strong></p></blockquote><p class="isSelectedEnd"><span>Classification remains an important scientific capability, but it is no longer treated as the complete identity of the platform.</span></p><p class="isSelectedEnd"><span>This page is intentionally capability-oriented rather than PR-oriented. Progress should reflect implemented scientific and engineering capabilities, supported by repository evidence, tests, artifacts, and documentation.</span></p><div contenteditable="false"><hr></div><h1><span>2. Platform Evolution</span></h1><pre dir="ltr"><code dir="ltr"><span>Scientific Classification Baseline
                │
                ▼
        Scientific Data Layer
                │
                ▼
     Extensible Feature Engine
                │
                ▼
   Time-Series / Light-Curve Analysis
                │
                ▼
       ML &amp; Classification
                │
                ▼
 Uncertainty / Calibration / OOD
                │
                ▼
      Production Inference
                │
                ▼
      Durable Jobs &amp; API
                │
                ▼
 Scientific Analysis Workbench
                │
                ▼
Astronomical Data Analysis Platform
                │
                ▼
    Discovery &amp; Advanced Science</span></code></pre><p class="isSelectedEnd"><span>The long-term architecture is therefore additive: new scientific capabilities should extend the platform rather than invalidate the existing classification pipeline.</span></p><div contenteditable="false"><hr></div><h1><span>3. Development Roadmap</span></h1><h2><span>Phase 0 — Scientific Baseline</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Completed</span></p><p class="isSelectedEnd"><span>Primary objective:</span></p><p class="isSelectedEnd"><span>Establish a reproducible and immutable scientific baseline.</span></p><p class="isSelectedEnd"><span>Key outcomes:</span></p><ul data-spread="false"><li><span>Versioned scientific baseline</span></li><li><span>Benchmark dataset</span></li><li><span>Frozen production model</span></li><li><span>Defined class taxonomy</span></li><li><span>Feature contract</span></li><li><span>Reproducible environment</span></li><li><span>Baseline evaluation</span></li><li><span>Scientific provenance</span></li></ul><p class="isSelectedEnd"><span>Reference baseline:</span></p><ul data-spread="false"><li><code dir="ltr"><span>v0.2.0</span></code></li><li><span>Dataset: </span><code dir="ltr"><span>benchmark_v0.2</span></code></li><li><span>Model artifact: </span><code dir="ltr"><span>baseline_v0.2</span></code></li><li><span>Artifact schema: </span><code dir="ltr"><span>1.1</span></code></li></ul><p class="isSelectedEnd"><span>The baseline is treated as an immutable scientific reference and should not be modified retroactively.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 1 — Core Data &amp; Domain</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented / continuously extended</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Scientific domain models</span></li><li><span>Observation representation</span></li><li><span>Data ingestion</span></li><li><span>Validation</span></li><li><span>Quality control</span></li><li><span>Normalization</span></li><li><span>Source-backed observations</span></li><li><span>Dataset contracts</span></li></ul><p class="isSelectedEnd"><span>The data layer establishes a stable boundary between external astronomical data and scientific computation.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 2 — Scientific Feature Engine</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented / extensible</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Introduce a first-class Scientific Feature Engine</span></li><li><span>Preserve compatibility with the frozen baseline feature space</span></li><li><span>Support extensible scientific feature families</span></li><li><span>Record feature provenance</span></li><li><span>Record feature schema/version</span></li><li><span>Record backend identity/version</span></li><li><span>Record normalized observation-input checksum</span></li></ul><p class="isSelectedEnd"><span>The </span><code dir="ltr"><span>native</span></code><span> backend preserves the frozen baseline feature contract.</span></p><p class="isSelectedEnd"><span>The original 42-feature space is a compatibility boundary for the baseline model, </span><strong><span>not a permanent upper limit on future scientific features</span></strong><span>.</span></p><p class="isSelectedEnd"><span>Future feature families may include:</span></p><ul data-spread="false"><li><span>photometric statistics</span></li><li><span>variability metrics</span></li><li><span>morphology</span></li><li><span>periodicity</span></li><li><span>cross-band relationships</span></li><li><span>temporal structure</span></li><li><span>color evolution</span></li><li><span>domain-specific astronomical diagnostics</span></li><li><span>future research features</span></li></ul><div contenteditable="false"><hr></div><h2><span>Phase 3 — Time-Series &amp; Light-Curve Analysis</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented / expanding</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Scientific light-curve representation</span></li><li><span>Time-series diagnostics</span></li><li><span>Variability analysis</span></li><li><span>Periodicity analysis</span></li><li><span>Multi-band analysis</span></li><li><span>Temporal feature extraction</span></li><li><span>Scientific visualization</span></li></ul><p class="isSelectedEnd"><span>This phase provides analysis capabilities that are useful independently of classification.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 4 — Machine Learning &amp; Classification</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Production ML pipeline</span></li><li><span>Model loading</span></li><li><span>Feature preprocessing</span></li><li><span>Class prediction</span></li><li><span>Probability estimation</span></li><li><span>Batch inference</span></li><li><span>Artifact validation</span></li><li><span>Model provenance</span></li></ul><p class="isSelectedEnd"><span>Current production model infrastructure includes the versioned model artifact and production inference service.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 5 — Uncertainty, Calibration &amp; OOD</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented / expanding</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Probability calibration</span></li><li><span>Conformal diagnostics</span></li><li><span>Out-of-distribution detection</span></li><li><span>Anomaly diagnostics</span></li><li><span>Confidence-related scientific outputs</span></li><li><span>Diagnostic provenance</span></li></ul><p class="isSelectedEnd"><span>Current OOD infrastructure includes:</span></p><ul data-spread="false"><li><span>robust preprocessing</span></li><li><span>median imputation</span></li><li><span>robust scaling</span></li><li><span>Isolation Forest</span></li><li><span>persisted reference anomaly scores</span></li><li><span>anomaly score</span></li><li><span>normality score</span></li><li><span>percentile</span></li><li><span>Isolation Forest label</span></li><li><span>rank</span></li><li><span>top 1%, 5%, and 10% indicators</span></li></ul><p class="isSelectedEnd"><span>These outputs are diagnostic signals and should not be interpreted as independent scientific truth.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 6 — Production Inference</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Production inference service</span></li><li><span>Single-object inference</span></li><li><span>Batch inference</span></li><li><span>Model registry</span></li><li><span>Artifact provenance</span></li><li><span>Artifact checksum validation</span></li><li><span>Schema compatibility</span></li><li><span>Reproducible inference</span></li></ul><p class="isSelectedEnd"><span>Production inference connects the scientific model layer to application-level execution.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 7 — Durable Jobs &amp; API</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implemented / expanding</span></p><p class="isSelectedEnd"><span>Objectives:</span></p><ul data-spread="false"><li><span>Durable job persistence</span></li><li><span>Queue management</span></li><li><span>Atomic job claiming</span></li><li><span>Worker execution</span></li><li><span>Retry/failure semantics</span></li><li><span>Stable failure codes</span></li><li><span>Versioned HTTP API</span></li><li><span>Source-backed object analysis</span></li></ul><p class="isSelectedEnd"><span>Current API surface includes:</span></p><pre dir="ltr"><code dir="ltr"><span>/health
/ready
/v1/model
/v1/predict
/v1/batch
/v1/objects/{oid}
/v1/objects/{oid}/observations
/v1/objects/{oid}/analysis
/v1/objects/{oid}/jobs
/v1/jobs/{job_id}</span></code></pre><p class="isSelectedEnd"><span>The durable worker provides a persistent execution boundary for scientific analysis.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 8 — Scientific Analysis Workbench</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Implementation audit required</span></p><p class="isSelectedEnd"><span>The Scientific Analysis Workbench is the presentation and interactive analysis layer of the platform.</span></p><p class="isSelectedEnd"><span>Target capabilities include:</span></p><ul data-spread="false"><li><span>Object analysis</span></li><li><span>Light-curve visualization</span></li><li><span>Class probabilities</span></li><li><span>Scientific diagnostics</span></li><li><span>Metadata</span></li><li><span>Provenance</span></li><li><span>Batch/catalog navigation</span></li><li><span>Analysis reports</span></li><li><span>Job status</span></li><li><span>Responsive scientific UI</span></li><li><span>Integration with the versioned API</span></li></ul><p class="isSelectedEnd"><span>The Workbench should expose the scientific platform rather than merely present classification results.</span></p><h3><span>Implementation rule</span></h3><p class="isSelectedEnd"><span>Documentation must reflect the actual implementation.</span></p><p class="isSelectedEnd"><span>Capabilities listed above should therefore be marked according to repository evidence:</span></p><pre dir="ltr"><code dir="ltr"><span>Implemented
Partially Implemented
Planned
Not Yet Implemented</span></code></pre><p class="isSelectedEnd"><span>No capability should be counted as complete solely because it is documented.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 9 — Astronomical Data Analysis &amp; Discovery Platform</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Strategic target</span></p><p class="isSelectedEnd"><span>The platform should evolve beyond a classifier into a unified environment for:</span></p><ul data-spread="false"><li><span>astronomical data analysis</span></li><li><span>transient analysis</span></li><li><span>variable-object analysis</span></li><li><span>light-curve investigation</span></li><li><span>scientific feature generation</span></li><li><span>classification</span></li><li><span>uncertainty analysis</span></li><li><span>anomaly/OOD detection</span></li><li><span>catalog analysis</span></li><li><span>batch analysis</span></li><li><span>reproducible scientific workflows</span></li><li><span>discovery-oriented research</span></li></ul><p class="isSelectedEnd"><span>The platform should support scientific modules as capabilities inside one coherent application rather than as unrelated standalone projects.</span></p><div contenteditable="false"><hr></div><h2><span>Phase 10 — Advanced Scientific Discovery</span></h2><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Future research</span></p><p class="isSelectedEnd"><span>Potential future capabilities include:</span></p><ul data-spread="false"><li><span>anomaly discovery</span></li><li><span>candidate ranking</span></li><li><span>population analysis</span></li><li><span>catalog cross-matching</span></li><li><span>event discovery</span></li><li><span>active learning</span></li><li><span>human-in-the-loop analysis</span></li><li><span>scientific similarity search</span></li><li><span>embedding-based astronomical search</span></li><li><span>advanced temporal models</span></li><li><span>additional astronomical surveys</span></li><li><span>multi-survey analysis</span></li><li><span>research-specific discovery modules</span></li></ul><p class="isSelectedEnd"><span>These capabilities remain future scope until their scientific and engineering requirements are defined.</span></p><div contenteditable="false"><hr></div><h1><span>4. End-to-End Scientific Flow</span></h1><p class="isSelectedEnd"><span>The platform's conceptual scientific flow is:</span></p><pre dir="ltr"><code dir="ltr"><span>                 ┌─────────────────────────┐
                 │ Astronomical Data       │
                 │ ZTF / Catalogs / Sources │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Data Ingestion          │
                 │ Validation / QC         │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Observation Domain      │
                 │ Normalization           │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Scientific Feature     │
                 │ Engine                  │
                 └────────────┬────────────┘
                              │
                 ┌────────────┴────────────┐
                 │                         │
                 ▼                         ▼
       ┌──────────────────┐      ┌──────────────────┐
       │ Time-Series /    │      │ Scientific       │
       │ Light-Curve      │      │ Diagnostics      │
       │ Analysis         │      │                  │
       └────────┬─────────┘      └────────┬─────────┘
                │                         │
                └────────────┬────────────┘
                             │
                             ▼
                 ┌─────────────────────────┐
                 │ ML / Classification     │
                 └────────────┬────────────┘
                              │
               ┌──────────────┼──────────────┐
               │              │              │
               ▼              ▼              ▼
        ┌────────────┐ ┌────────────┐ ┌────────────┐
        │Probability│ │Calibration │ │OOD /       │
        │Estimation │ │Diagnostics │ │Anomaly     │
        └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
                             ▼
                 ┌─────────────────────────┐
                 │ Scientific Result       │
                 │ + Provenance            │
                 └────────────┬────────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────────┐  ┌──────────┐
        │ API      │   │ Analysis     │  │ Reports  │
        │          │   │ Workbench    │  │          │
        └────┬─────┘   └──────┬───────┘  └────┬─────┘
             │                │               │
             └────────────────┼───────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Scientific Analysis &amp;   │
                 │ Discovery Platform      │
                 └─────────────────────────┘</span></code></pre><div contenteditable="false"><hr></div><h1><span>5. Execution Flow</span></h1><p class="isSelectedEnd"><span>A production scientific analysis may be represented as:</span></p><pre dir="ltr"><code dir="ltr"><span>Request
   │
   ▼
API / CLI
   │
   ▼
Application Service
   │
   ▼
Job / Direct Execution
   │
   ▼
Data Source
   │
   ▼
Observations
   │
   ▼
Validation + Normalization
   │
   ▼
Scientific Feature Engine
   │
   ├── Time-Series Analysis
   ├── Scientific Features
   └── Diagnostics
   │
   ▼
Production Inference
   │
   ├── Classification
   ├── Probability
   ├── Calibration
   └── OOD / Anomaly
   │
   ▼
Provenance + Result Persistence
   │
   ▼
API / Workbench / Report</span></code></pre><div contenteditable="false"><hr></div><h1><span>6. Project Progress Model</span></h1><h2><span>6.1 Progress Principles</span></h2><p class="isSelectedEnd"><span>Project progress is measured by </span><strong><span>capability completion</span></strong><span>, not by:</span></p><ul data-spread="false"><li><span>number of commits</span></li><li><span>number of files</span></li><li><span>number of PRs</span></li><li><span>amount of documentation</span></li><li><span>lines of code</span></li></ul><p class="isSelectedEnd"><span>A capability is considered complete only when the relevant implementation, tests, integration, and documentation provide sufficient evidence.</span></p><div contenteditable="false"><hr></div><h2><span>6.2 Current Progress Dashboard</span></h2><blockquote><p class="isSelectedEnd"><strong><span>Important:</span></strong><span> Percentages marked </span><code dir="ltr"><span>TBD</span></code><span> are intentionally not estimated until the corresponding implementation audit is completed.</span></p></blockquote><pre dir="ltr"><code dir="ltr"><span>ZTF CLASSIFIER
Astronomical Data Analysis &amp; Discovery Platform

OVERALL PLATFORM READINESS

0% ├────────────────────────────────────────┤ 100%
                         TBD


Core Scientific Infrastructure
████████████████████████████████░░░░░░░░░░  TBD%

Scientific Data Pipeline
████████████████████████████████░░░░░░░░░░  TBD%

Scientific Feature Engine
████████████████████████████████░░░░░░░░░░  TBD%

Time-Series &amp; Light-Curve Analysis
████████████████████████████░░░░░░░░░░░░░░  TBD%

Machine Learning &amp; Classification
████████████████████████████████████░░░░░░  TBD%

Uncertainty / Calibration / OOD
██████████████████████████████░░░░░░░░░░░░  TBD%

Production Inference
██████████████████████████████████░░░░░░░░  TBD%

Durable Jobs &amp; Worker
████████████████████████████████░░░░░░░░░░  TBD%

API
████████████████████████████████░░░░░░░░░░  TBD%

Scientific Analysis Workbench
████████████████████░░░░░░░░░░░░░░░░░░░░░░  TBD%

Reproducibility &amp; Provenance
██████████████████████████████████░░░░░░░░  TBD%

Evaluation &amp; Benchmarking
██████████████████████████████████░░░░░░░░  TBD%

Testing &amp; Quality
██████████████████████████████████░░░░░░░░  TBD%

Discovery Platform
██████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░  TBD%</span></code></pre><p class="isSelectedEnd"><span>The visual bars above are structural placeholders until evidence-based percentages are calculated.</span></p><div contenteditable="false"><hr></div><h1><span>7. Capability Status Matrix</span></h1>
Capability | Status | Evidence Required | Progress
-- | -- | -- | --
Scientific baseline | Completed | Baseline/tag/artifacts/tests | 100%
Data ingestion | Audit | Implementation + tests | TBD
Data validation / QC | Audit | Implementation + tests | TBD
Domain models | Audit | Domain package + tests | TBD
Scientific Feature Engine | Implemented / Audit | Engine + contracts + tests | TBD
Time-series analysis | Audit | Analysis implementation + tests | TBD
Light-curve visualization | Audit | Workbench/visualization implementation | TBD
ML classification | Implemented | Production model + inference | TBD
Probability estimation | Implemented | Production inference | TBD
Calibration | Implemented | Calibration artifact/diagnostics | TBD
Conformal diagnostics | Implemented | Conformal implementation/tests | TBD
OOD / anomaly detection | Implemented | OOD implementation/artifacts/tests | TBD
Model registry | Implemented | Registry + provenance | TBD
Production inference | Implemented | Inference service + tests | TBD
Durable jobs | Implemented | Job store + worker + tests | TBD
API | Implemented / Audit | Routes + integration tests | TBD
Scientific Workbench | Audit required | web/ implementation | TBD
Provenance | Implemented / expanding | Manifest/checksum/provenance | TBD
Reproducibility | Implemented / expanding | Lockfile + validation + CI | TBD
Benchmarking | Implemented / expanding | Benchmark + evaluation | TBD
Testing | Implemented / expanding | Full test suite + CI | TBD
Discovery capabilities | Future / partial | Scientific modules | TBD

<div contenteditable="false"><hr></div><h1><span>8. Progress Classification</span></h1><p class="isSelectedEnd"><span>Each capability should use one of the following states:</span></p><h3><code dir="ltr"><span>Completed</span></code></h3><p class="isSelectedEnd"><span>Implementation, tests, integration, and documentation are sufficiently complete for the defined scope.</span></p><h3><code dir="ltr"><span>Implemented</span></code></h3><p class="isSelectedEnd"><span>The capability exists in the repository and is operational, but may still be expanding or receiving hardening.</span></p><h3><code dir="ltr"><span>Partial</span></code></h3><p class="isSelectedEnd"><span>A meaningful implementation exists, but one or more required components remain incomplete.</span></p><h3><code dir="ltr"><span>Audit Required</span></code></h3><p class="isSelectedEnd"><span>The capability may exist, but the current implementation must be verified against the documentation and acceptance criteria.</span></p><h3><code dir="ltr"><span>Planned</span></code></h3><p class="isSelectedEnd"><span>The capability has been architecturally defined but is not yet implemented.</span></p><h3><code dir="ltr"><span>Future Research</span></code></h3><p class="isSelectedEnd"><span>The capability is part of the long-term scientific direction but does not yet have a committed implementation scope.</span></p><div contenteditable="false"><hr></div><h1><span>9. Evidence-Based Progress</span></h1><p class="isSelectedEnd"><span>Every future progress update should be traceable to repository evidence.</span></p><p class="isSelectedEnd"><span>Recommended evidence sources:</span></p><pre dir="ltr"><code dir="ltr"><span>Source Code
    │
    ├── Implementation
    ├── Interfaces / Contracts
    └── Integration
          │
Tests ────┤
          │
CI ───────┤
          │
Artifacts ┤
          │
Docs ─────┤
          ▼
     Capability Status
          │
          ▼
     Progress Score</span></code></pre><p class="isSelectedEnd"><span>A documentation-only capability must not be counted as fully implemented.</span></p><div contenteditable="false"><hr></div><h1><span>10. Progress Update Policy</span></h1><p class="isSelectedEnd"><span>The progress dashboard should be updated when a major capability changes state, for example:</span></p><ul data-spread="false"><li><span>a scientific subsystem becomes operational</span></li><li><span>a Workbench feature is completed</span></li><li><span>a new API capability is integrated</span></li><li><span>a new model artifact is released</span></li><li><span>a major test/integration milestone is reached</span></li><li><span>a discovery module is introduced</span></li></ul><p class="isSelectedEnd"><span>Historical progress should remain understandable.</span></p><p class="isSelectedEnd"><span>Recommended format:</span></p><pre dir="ltr"><code dir="ltr"><span>2026-09-XX
Platform Progress Update

Overall:
TBD

Major changes:
- ...
- ...
- ...

Newly completed:
- ...

In progress:
- ...

Next milestone:
- ...</span></code></pre><div contenteditable="false"><hr></div><h1><span>11. Architectural Direction</span></h1><p class="isSelectedEnd"><span>The long-term platform should converge toward the following model:</span></p><pre dir="ltr"><code dir="ltr"><span>                    ZTF Classifier
                           │
                           ▼
          Astronomical Data Analysis Platform
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       ▼                   ▼                   ▼
   Analysis           Classification       Discovery
       │                   │                   │
       ├── Time Series     ├── ML             ├── Anomaly
       ├── Light Curves    ├── Probability    ├── Search
       ├── Features        ├── Calibration    ├── Ranking
       └── Diagnostics     └── OOD             └── Population
       │                   │                   │
       └───────────────────┼───────────────────┘
                           ▼
                 Scientific Results
                           │
                           ▼
                 Provenance / Reproducibility
                           │
                           ▼
                  Workbench / API / CLI</span></code></pre><p class="isSelectedEnd"><span>The platform is therefore designed as a </span><strong><span>unified scientific application</span></strong><span>, not as a collection of disconnected experiments.</span></p><div contenteditable="false"><hr></div><h1><span>12. Roadmap Governance</span></h1><p class="isSelectedEnd"><span>The roadmap is evidence-driven.</span></p><p class="isSelectedEnd"><span>A roadmap item may move from:</span></p><pre dir="ltr"><code dir="ltr"><span>Planned
   ↓
In Progress
   ↓
Implemented
   ↓
Validated
   ↓
Completed</span></code></pre><p class="isSelectedEnd"><span>A feature should not be marked </span><code dir="ltr"><span>Completed</span></code><span> solely because its code exists.</span></p><p class="isSelectedEnd"><span>Scientific correctness, reproducibility, integration, tests, and documentation must be considered together.</span></p><div contenteditable="false"><hr></div><h1><span>13. Next Major Milestone</span></h1><p class="isSelectedEnd"><span>The immediate engineering milestone is:</span></p><blockquote><p class="isSelectedEnd"><strong><span>Audit the existing repository implementation against the documented Scientific Analysis Workbench and platform architecture, resolve documentation/implementation gaps, and establish an evidence-based 0–100% progress baseline.</span></strong></p></blockquote><p class="isSelectedEnd"><span>This audit should include:</span></p><ol data-spread="false" start="1"><li><code dir="ltr"><span>web/</span></code></li><li><span>visualization components</span></li><li><span>API integration</span></li><li><span>object-analysis flow</span></li><li><span>scientific result rendering</span></li><li><span>provenance presentation</span></li><li><span>batch/catalog workflows</span></li><li><span>job monitoring</span></li><li><span>responsive behavior</span></li><li><span>automated tests</span></li><li><span>CI status</span></li><li><span>documentation consistency</span></li></ol><p class="isSelectedEnd"><span>After this audit, the </span><code dir="ltr"><span>TBD</span></code><span> progress values on this page should be replaced with measured values.</span></p><div contenteditable="false"><hr></div><h1><span>14. Definition of Platform Completion</span></h1><p class="isSelectedEnd"><span>The platform should not be considered complete merely because the classifier works.</span></p><p class="isSelectedEnd"><span>A mature platform should provide an integrated path from:</span></p><pre dir="ltr"><code dir="ltr"><span>Astronomical Data
      ↓
Ingestion
      ↓
Validation
      ↓
Scientific Representation
      ↓
Feature Generation
      ↓
Time-Series Analysis
      ↓
Scientific Diagnostics
      ↓
Classification / ML
      ↓
Uncertainty / OOD
      ↓
Reproducible Results
      ↓
Interactive Analysis
      ↓
Discovery</span></code></pre><p class="isSelectedEnd"><span>with each stage:</span></p><ul data-spread="false"><li><span>versioned where appropriate</span></li><li><span>testable</span></li><li><span>reproducible</span></li><li><span>observable</span></li><li><span>provenance-aware</span></li><li><span>exposed through stable interfaces</span></li><li><span>documented according to the actual implementation</span></li></ul><div contenteditable="false"><hr></div><h2><span>15. Related Documentation</span></h2><ul data-spread="false"><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Home]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Architecture]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Scientific Data Pipeline]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Scientific Feature Engine]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Time-Series &amp; Light-Curve Analysis]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Machine Learning &amp; Classification]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Uncertainty, Calibration &amp; OOD]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Production Inference &amp; Model Registry]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Application Services]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Durable Jobs &amp; Worker]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[API]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Scientific Analysis Workbench]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Reproducibility &amp; Provenance]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Evaluation &amp; Benchmarking]</span>]</span></li><li><span>[<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[Testing &amp; Quality]</span>]</span></li></ul><!--EndFragment-->
</body>
</html>