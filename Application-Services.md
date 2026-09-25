<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Application Services</h1><h2>Overview</h2><p>Application Services form the orchestration layer between the platform's external interfaces and its scientific and domain capabilities.</p><p>They coordinate complete application workflows without embedding presentation-specific logic inside the scientific subsystems.</p><p>The application layer is therefore responsible for answering questions such as:</p><ul><li><p>What workflow should execute?</p></li><li><p>Which scientific components are required?</p></li><li><p>In what order should they execute?</p></li><li><p>Which infrastructure dependencies are needed?</p></li><li><p>How should a scientific result be assembled for an API, CLI, worker, or user interface?</p></li></ul><p>The application layer does <strong>not</strong> redefine the scientific algorithms themselves.</p><hr><h2>Architectural Position</h2><p>Application Services sit between presentation/operational interfaces and the underlying domain and scientific execution layers.</p><pre><code class="language-text">                 Presentation / Interfaces
             ┌──────────┬──────────┬──────────┐
             │          │          │          │
             ▼          ▼          ▼          ▼
            API        CLI       Worker    Workbench
             │          │          │          │
             └──────────┴──────┬───┴──────────┘
                               │
                               ▼
                     Application Services
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
           Domain       Scientific Execution   Jobs
              │                │                │
              │        ┌───────┼────────┐       │
              │        ▼       ▼        ▼       │
              │     Features  Models   OOD      │
              │                                 │
              └────────────────┬────────────────┘
                               ▼
                       Infrastructure
</code></pre><p>This separation keeps the system modular and allows the same scientific workflow to be reused by different interfaces.</p><hr><h2>Responsibilities</h2><p>Application Services are responsible for workflow orchestration.</p><p>Typical responsibilities include:</p><ul><li><p>validating application-level requests</p></li><li><p>resolving the required scientific workflow</p></li><li><p>coordinating observations and feature generation</p></li><li><p>invoking production inference</p></li><li><p>assembling analytical results</p></li><li><p>coordinating batch operations</p></li><li><p>interacting with durable job infrastructure</p></li><li><p>preserving provenance</p></li><li><p>returning structured application results</p></li></ul><p>They should remain independent of a particular presentation format wherever practical.</p><hr><h2>What Application Services Do Not Do</h2><p>Application Services should not become a second implementation of the scientific layer.</p><p>They should not contain:</p><ul><li><p>model-specific mathematical algorithms</p></li><li><p>duplicated feature calculations</p></li><li><p>UI rendering logic</p></li><li><p>HTTP-specific response construction</p></li><li><p>CLI-specific formatting</p></li><li><p>database-specific business logic</p></li><li><p>ad-hoc scientific transformations</p></li></ul><p>Instead, those concerns belong to their appropriate architectural layer.</p><hr><h2>Scientific Orchestration</h2><p>A typical object-analysis workflow can be represented as:</p><pre><code class="language-text">Object Identifier
       │
       ▼
Observation Retrieval
       │
       ▼
Validation / Normalization
       │
       ▼
Scientific Feature Generation
       │
       ├──────────────► Time-Series Analysis
       │
       ├──────────────► Classification
       │
       ├──────────────► Calibration
       │
       ├──────────────► Conformal Diagnostics
       │
       └──────────────► OOD Diagnostics
                         │
                         ▼
                   Result Assembly
                         │
                         ▼
                 Application Result
</code></pre><p>The application service coordinates this sequence while delegating each scientific operation to its dedicated subsystem.</p><hr><h2>Object Analysis</h2><p>Object analysis is one of the principal application-level workflows.</p><p>It combines the available scientific components into a coherent analysis result for a specific astronomical object.</p><p>A result may include:</p><ul><li><p>object identity</p></li><li><p>source metadata</p></li><li><p>normalized observations</p></li><li><p>temporal diagnostics</p></li><li><p>generated scientific features</p></li><li><p>classification</p></li><li><p>calibrated probabilities</p></li><li><p>conformal diagnostics</p></li><li><p>OOD diagnostics</p></li><li><p>provenance</p></li><li><p>analysis status</p></li></ul><p>The application layer determines which components are required for the requested workflow.</p><hr><h2>Observation Workflow</h2><p>The application layer coordinates access to observations without making external-source protocols part of the higher-level workflow.</p><p>Conceptually:</p><pre><code class="language-text">Application Request
       │
       ▼
Observation Service
       │
       ▼
Source Adapter
       │
       ▼
External Astronomical Source
       │
       ▼
Normalized Observations
</code></pre><p>This allows external data-source implementations to change without forcing the application workflow to change.</p><hr><h2>Feature Workflow</h2><p>Feature generation is invoked through its scientific contract.</p><p>The application layer should not need to know the mathematical details of individual feature families.</p><p>Instead:</p><pre><code class="language-text">Application Service
       │
       ▼
Scientific Feature Engine
       │
       ├── Basic Features
       ├── Cross-Band Features
       ├── Morphology
       └── Periodicity
</code></pre><p>This preserves the Scientific Feature Engine as a first-class subsystem.</p><hr><h2>Classification Workflow</h2><p>When classification is requested, the application service coordinates:</p><ol><li><p>observation acquisition</p></li><li><p>validation and normalization</p></li><li><p>feature generation</p></li><li><p>model resolution</p></li><li><p>production inference</p></li><li><p>uncertainty diagnostics</p></li><li><p>result assembly</p></li></ol><p>The service does not implement the classifier itself.</p><p>This keeps production model logic within the production inference subsystem.</p><hr><h2>Batch Workflow</h2><p>The application layer also coordinates batch analysis.</p><p>A batch request can be represented as:</p><pre><code class="language-text">Batch Input
    │
    ▼
Application Service
    │
    ├── Object A ──► Scientific Workflow
    ├── Object B ──► Scientific Workflow
    ├── Object C ──► Scientific Workflow
    └── ...
            │
            ▼
      Batch Result
</code></pre><p>Batch processing should preserve object-level identity so that each result remains independently traceable.</p><hr><h2>Jobs Integration</h2><p>Long-running or asynchronous workflows can be delegated to the durable job subsystem.</p><p>The application layer creates or coordinates the logical operation while the job infrastructure provides persistence and execution lifecycle management.</p><pre><code class="language-text">Application Service
       │
       ▼
Durable Job
       │
       ▼
Worker
       │
       ▼
Scientific Executor
       │
       ▼
Persisted Result
</code></pre><p>This separation allows the same scientific workflow to be executed synchronously or asynchronously without duplicating the scientific implementation.</p><hr><h2>Result Assembly</h2><p>Application Services are responsible for assembling outputs from multiple subsystems into a coherent application result.</p><p>For example:</p><pre><code class="language-text">Observations
    │
    ├── Feature Result
    ├── Time-Series Result
    ├── Classification Result
    ├── Uncertainty Result
    ├── OOD Result
    └── Provenance
             │
             ▼
      Application Result
</code></pre><p>Result assembly should preserve the identity and provenance of the underlying scientific products.</p><hr><h2>Provenance</h2><p>Application workflows must not break the provenance chain established by lower-level scientific components.</p><p>Relevant information can include:</p><ul><li><p>object identifier</p></li><li><p>source</p></li><li><p>observation identity</p></li><li><p>feature schema</p></li><li><p>feature backend/version</p></li><li><p>model identity</p></li><li><p>model version</p></li><li><p>artifact checksum</p></li><li><p>analysis configuration</p></li><li><p>software version</p></li><li><p>job identity where applicable</p></li></ul><p>The application result should therefore remain traceable to its scientific inputs and execution configuration.</p><hr><h2>Dependency Injection</h2><p>Application Services should receive their scientific and infrastructure dependencies through explicit interfaces or dependency injection where appropriate.</p><p>Conceptually:</p><pre><code class="language-text">Application Service
       │
       ├── Observation Provider
       ├── Feature Engine
       ├── Production Inference
       ├── Job Store
       └── Result Persistence
</code></pre><p>This reduces coupling and makes individual workflows easier to test.</p><p>It also allows infrastructure implementations to be replaced without rewriting the application workflow.</p><hr><h2>Synchronous and Asynchronous Execution</h2><p>The application architecture supports different execution modes.</p><h3>Synchronous</h3><p>The request executes the scientific workflow directly and returns the resulting analysis.</p><pre><code class="language-text">Request → Application Service → Scientific Execution → Result
</code></pre><h3>Asynchronous</h3><p>The request creates a durable job that is later executed by a worker.</p><pre><code class="language-text">Request
   │
   ▼
Application Service
   │
   ▼
Job Store
   │
   ▼
Worker
   │
   ▼
Scientific Execution
   │
   ▼
Persisted Result
</code></pre><p>Both modes should converge on the same underlying scientific execution boundaries.</p><hr><h2>Error Handling</h2><p>Application Services translate lower-level failures into meaningful application-level states without hiding the underlying cause.</p><p>Relevant states include:</p><ul><li><p>invalid request</p></li><li><p>invalid scientific input</p></li><li><p>insufficient observations</p></li><li><p>feature-generation failure</p></li><li><p>model/artifact failure</p></li><li><p>external-source failure</p></li><li><p>job failure</p></li><li><p>persistence failure</p></li></ul><p>Stable failure semantics allow API, CLI, and worker interfaces to present consistent behavior.</p><hr><h2>API Integration</h2><p>The API layer is responsible for HTTP concerns.</p><p>Application Services provide the underlying workflow.</p><pre><code class="language-text">HTTP Request
     │
     ▼
API Endpoint
     │
     ▼
Application Service
     │
     ▼
Scientific Workflow
     │
     ▼
Application Result
     │
     ▼
API Response
</code></pre><p>This prevents HTTP-specific behavior from leaking into scientific execution.</p><hr><h2>CLI Integration</h2><p>The same principle applies to the command-line interface.</p><pre><code class="language-text">CLI Command
     │
     ▼
Application Service
     │
     ▼
Scientific Workflow
     │
     ▼
Structured Result
     │
     ▼
CLI Presentation
</code></pre><p>This allows CLI and API workflows to share the same scientific implementation.</p><hr><h2>Workbench Integration</h2><p>The Scientific Analysis Workbench is another consumer of application-level results.</p><p>The Workbench should not independently reconstruct the scientific pipeline.</p><p>Instead:</p><pre><code class="language-text">Scientific Workflow
       │
       ▼
Application Result
       │
       ▼
Scientific Analysis Workbench
</code></pre><p>This keeps scientific semantics consistent between programmatic and visual interfaces.</p><hr><h2>Testing Strategy</h2><p>Application Services should be tested independently from presentation concerns.</p><p>Testing should verify:</p><ul><li><p>workflow orchestration</p></li><li><p>dependency injection</p></li><li><p>correct scientific component invocation</p></li><li><p>result assembly</p></li><li><p>error propagation</p></li><li><p>provenance preservation</p></li><li><p>synchronous behavior</p></li><li><p>asynchronous/job integration</p></li><li><p>batch behavior</p></li></ul><p>Scientific algorithms themselves should be tested within their respective scientific modules.</p><hr><h2>Separation of Concerns</h2><p>The architecture maintains a clear separation:</p>
Layer | Responsibility
-- | --
API | HTTP transport and request/response handling
CLI | Command-line interaction and presentation
Workbench | Scientific user interface
Application | Workflow orchestration
Domain | Scientific/domain contracts and models
Scientific subsystems | Scientific computation
Jobs | Durable execution lifecycle
Infrastructure | External sources and persistence

<p>This separation is essential as the project grows beyond a single classification workflow.</p><hr><h2>Extensibility</h2><p>The application layer is intentionally designed to support additional scientific workflows.</p><p>Future workflows may include:</p><ul><li><p>catalog analysis</p></li><li><p>population-level analysis</p></li><li><p>candidate discovery</p></li><li><p>anomaly investigation</p></li><li><p>batch feature generation</p></li><li><p>custom scientific analysis pipelines</p></li><li><p>report generation</p></li><li><p>comparative object analysis</p></li></ul><p>These capabilities can be added as application workflows while reusing the underlying scientific subsystems.</p><hr><h2>Design Principles</h2><p>Application Services follow these principles:</p><ol><li><p><strong>Orchestrate; do not reimplement scientific algorithms.</strong></p></li><li><p><strong>Keep presentation concerns outside the application layer.</strong></p></li><li><p><strong>Use explicit scientific and infrastructure boundaries.</strong></p></li><li><p><strong>Preserve provenance across workflow boundaries.</strong></p></li><li><p><strong>Support both synchronous and asynchronous execution.</strong></p></li><li><p><strong>Reuse the same scientific execution path across API, CLI, worker, and Workbench.</strong></p></li><li><p><strong>Keep dependencies explicit and testable.</strong></p></li><li><p><strong>Translate failures without hiding their underlying meaning.</strong></p></li><li><p><strong>Keep application workflows independent of specific infrastructure implementations.</strong></p></li><li><p><strong>Allow new scientific workflows to be composed from existing platform capabilities.</strong></p></li></ol><hr><h2>Platform Role</h2><p>Application Services provide the orchestration backbone of the platform.</p><p>They connect external interfaces to the scientific execution layer while keeping responsibilities separated:</p><pre><code class="language-text">Interfaces
    │
    ▼
Application Services
    │
    ▼
Scientific Platform
    │
    ├── Data
    ├── Features
    ├── Time-Series Analysis
    ├── Classification
    ├── Uncertainty / OOD
    └── Provenance
</code></pre><p>This architecture allows ZTF Classifier to evolve from a collection of scientific components into a coherent, reusable Astronomical Data Analysis &amp; Discovery Platform.</p></body></html><!--EndFragment-->
</body>
</html>