<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Uncertainty, Calibration &amp; OOD</h1><h2>Overview</h2><p>Uncertainty estimation is a first-class scientific capability of ZTF Classifier.</p><p>A machine-learning prediction is not equivalent to a scientifically certain identification. Astronomical observations may be sparse, noisy, incomplete, or outside the distribution represented by the training data.</p><p>ZTF Classifier therefore treats predictive uncertainty, probability calibration, conformal diagnostics, and out-of-distribution (OOD) analysis as complementary scientific diagnostics.</p><p>These capabilities help distinguish:</p><ul><li><p>what the model predicts</p></li><li><p>how strongly the model supports that prediction</p></li><li><p>whether predicted probabilities are calibrated</p></li><li><p>whether the object is consistent with the reference data distribution</p></li><li><p>whether the model is operating in an unfamiliar region of feature space</p></li></ul><hr><h2>Position in the Platform</h2><p>The uncertainty and OOD layer operates alongside the production classification pipeline:</p><pre><code class="language-text">Normalized Observations
        │
        ▼
Scientific Feature Generation
        │
        ▼
Model Preprocessing
        │
        ▼
Production Model
        │
        ├──────────────► Class Probabilities
        │
        ├──────────────► Calibration
        │
        ├──────────────► Conformal Diagnostics
        │
        └──────────────► OOD / Anomaly Diagnostics
                              │
                              ▼
                    Scientific Interpretation
</code></pre><p>These outputs are complementary rather than interchangeable.</p><hr><h2>Why Uncertainty Matters</h2><p>Astronomical classification is performed under incomplete and noisy observations.</p><p>A model may produce a high-probability class even when:</p><ul><li><p>the object has very few observations</p></li><li><p>the temporal baseline is short</p></li><li><p>measurement uncertainties are large</p></li><li><p>important photometric bands are missing</p></li><li><p>the object has unusual feature values</p></li><li><p>the object differs substantially from the reference population</p></li></ul><p>A probability distribution alone therefore does not provide a complete description of model reliability.</p><p>The platform exposes additional diagnostics so downstream consumers can make more informed scientific interpretations.</p><hr><h2>Probability Outputs</h2><p>The production classifier produces class probabilities for the supported classification taxonomy.</p><p>Conceptually:</p><pre><code class="language-text">Object
  │
  ▼
Feature Vector
  │
  ▼
Production Model
  │
  ▼
┌──────────────────────────────┐
│ Class Probabilities           │
│                              │
│ Class A       0.72           │
│ Class B       0.18           │
│ Class C       0.06           │
│ Other         0.04           │
└──────────────────────────────┘
</code></pre><p>The highest-probability class is the model's predicted class.</p><p>However, the probability values should not automatically be interpreted as empirically calibrated frequencies.</p><p>That is the purpose of probability calibration.</p><hr><h2>Probability Calibration</h2><p>Calibration evaluates whether predicted probabilities correspond reasonably to observed frequencies over an appropriate evaluation population.</p><p>For example, among objects assigned approximately 0.8 probability for a particular class, a well-calibrated model should produce that class at a frequency broadly consistent with the stated probability, subject to sampling uncertainty and evaluation conditions.</p><p>Calibration is therefore distinct from classification accuracy.</p><p>A model can have:</p><ul><li><p>high classification accuracy but poor calibration</p></li><li><p>lower accuracy but useful calibrated probabilities</p></li><li><p>good calibration in one population and poor calibration under distribution shift</p></li></ul><p>Calibration must consequently be evaluated against a defined reference dataset and evaluation protocol.</p><hr><h2>Temperature Scaling</h2><p>The production model uses temperature scaling as part of probability calibration.</p><p>Conceptually:</p><pre><code class="language-text">Raw Model Logits
       │
       ▼
Temperature Scaling
       │
       ▼
Calibrated Class Probabilities
</code></pre><p>Temperature scaling modifies the relationship between model logits and resulting probabilities without changing the underlying feature representation.</p><p>The learned calibration parameter is part of the production model artifact and its provenance.</p><p>The calibration artifact must therefore remain associated with the model version from which it was derived.</p><hr><h2>Calibration Is Not OOD Detection</h2><p>Calibration and OOD analysis answer different questions.</p><h3>Calibration</h3><p>Asks:</p><blockquote><p>Are the model's probabilities appropriately calibrated for the evaluation population?</p></blockquote><h3>OOD Analysis</h3><p>Asks:</p><blockquote><p>Does this object's feature representation resemble the reference population used by the diagnostic?</p></blockquote><p>These are not interchangeable.</p><p>A model can be well calibrated on an evaluation population while still encountering individual objects that are far outside the reference feature distribution.</p><p>Conversely, an object can be close to the reference distribution while the model's probability estimates are imperfectly calibrated.</p><hr><h2>Conformal Diagnostics</h2><p>The production pipeline also supports conformal prediction diagnostics.</p><p>Conformal methods provide a framework for constructing prediction-related uncertainty information under specified assumptions.</p><p>In this project, conformal diagnostics complement ordinary class probabilities.</p><p>Conceptually:</p><pre><code class="language-text">Production Prediction
        │
        ├── Class Probabilities
        │
        └── Conformal Diagnostics
                    │
                    ▼
             Prediction Uncertainty
</code></pre><p>Conformal outputs should be interpreted according to the assumptions and calibration data associated with the corresponding artifact.</p><p>They should not be presented as unconditional guarantees independent of the underlying data distribution.</p><hr><h2>OOD and Anomaly Analysis</h2><p>Out-of-distribution analysis provides a separate diagnostic of whether an object resembles the reference feature distribution.</p><p>The current production OOD workflow uses an Isolation Forest based anomaly detector.</p><p>Conceptually:</p><pre><code class="language-text">Scientific Features
        │
        ▼
Robust Preprocessing
        │
        ▼
Isolation Forest
        │
        ▼
Anomaly / Normality Diagnostics
</code></pre><p>The detector operates on the configured scientific feature representation rather than directly on raw observations.</p><hr><h2>OOD Preprocessing</h2><p>The production OOD workflow includes preprocessing appropriate for anomaly detection.</p><p>The current implementation uses:</p><ol><li><p>median imputation for missing feature values</p></li><li><p>robust scaling</p></li><li><p>Isolation Forest anomaly detection</p></li></ol><p>This provides a deterministic processing boundary between the scientific feature representation and the anomaly detector.</p><p>The preprocessing configuration is part of the reproducibility boundary of the OOD artifact.</p><hr><h2>OOD Reference Distribution</h2><p>An OOD detector is meaningful only relative to a reference population.</p><p>The reference distribution represents the feature-space population against which new observations are compared.</p><p>Consequently, an anomaly score should be interpreted as:</p><blockquote><p>how unusual this object's feature representation is relative to the configured reference population</p></blockquote><p>It should not automatically be interpreted as:</p><blockquote><p>how scientifically unusual the astronomical object is in the universe</p></blockquote><p>These are different concepts.</p><hr><h2>OOD Output Diagnostics</h2><p>The production OOD result can expose multiple complementary diagnostics.</p><p>These include:</p><ul><li><p>anomaly score</p></li><li><p>normality score</p></li><li><p>anomaly percentile</p></li><li><p>Isolation Forest label</p></li><li><p>anomaly rank</p></li><li><p>top 1% anomaly flag</p></li><li><p>top 5% anomaly flag</p></li><li><p>top 10% anomaly flag</p></li></ul><p>These outputs provide both continuous and threshold-oriented views of the object's position relative to the reference anomaly distribution.</p><hr><h2>Continuous vs Threshold Diagnostics</h2><p>Continuous anomaly scores preserve more information than a binary anomaly label.</p><p>For example:</p><pre><code class="language-text">Reference Population
─────────────────────────────────────────────►

normal                         increasingly unusual
  │                                      │
  ▼                                      ▼
  low anomaly score                 high anomaly score
</code></pre><p>Percentiles and ranks provide additional context relative to the reference population.</p><p>Threshold flags such as top 1%, 5%, or 10% are convenient operational diagnostics, but they should not be interpreted as universal scientific boundaries.</p><hr><h2>Classification vs OOD</h2><p>Classification and OOD detection answer different scientific questions.</p>
Capability | Primary question
-- | --
Classification | Which supported class is most compatible with the object?
Probability calibration | How well do predicted probabilities correspond to empirical frequencies?
Conformal diagnostics | What prediction-related uncertainty information is supported under the configured conformal procedure?
OOD analysis | How unusual is the feature representation relative to the reference population?

<p>An object may therefore simultaneously have:</p><ul><li><p>a high-probability classification</p></li><li><p>a well-calibrated probability estimate</p></li><li><p>a valid conformal diagnostic</p></li><li><p>a high OOD/anomaly score</p></li></ul><p>These results are not contradictory.</p><p>They indicate that the model can make a confident classification while the object's feature representation remains unusual relative to the reference population.</p><hr><h2>Scientific Interpretation</h2><p>The platform should avoid collapsing all uncertainty concepts into a single number.</p><p>A scientifically useful interpretation can instead consider multiple dimensions:</p><pre><code class="language-text">                    Model Confidence
                           │
                           │
                           ▼
                    Class Probability
                           │
                           │
            ┌──────────────┴──────────────┐
            │                             │
            ▼                             ▼
       Calibration                 Conformal Diagnostics
            │                             │
            └──────────────┬──────────────┘
                           │
                           ▼
                    OOD / Anomaly
                           │
                           ▼
                 Scientific Context
</code></pre><p>The final interpretation remains dependent on:</p><ul><li><p>observational quality</p></li><li><p>feature validity</p></li><li><p>model provenance</p></li><li><p>calibration population</p></li><li><p>OOD reference population</p></li><li><p>scientific context</p></li></ul><hr><h2>Artifact and Provenance</h2><p>Uncertainty-related outputs must remain connected to the artifacts that produced them.</p><p>Relevant provenance includes:</p><ul><li><p>model identity</p></li><li><p>model version</p></li><li><p>model artifact</p></li><li><p>calibration artifact</p></li><li><p>conformal artifact</p></li><li><p>OOD artifact</p></li><li><p>feature schema</p></li><li><p>feature backend and version</p></li><li><p>preprocessing configuration</p></li><li><p>reference distribution</p></li><li><p>software version</p></li><li><p>dataset identity where applicable</p></li></ul><p>This prevents an uncertainty value from being interpreted independently of the configuration under which it was generated.</p><hr><h2>Compatibility with the Production Model</h2><p>The production inference system maintains compatibility between:</p><pre><code class="language-text">Feature Schema
      │
      ▼
Feature Vector
      │
      ▼
Model Artifact
      │
      ├── Calibration
      │
      ├── Conformal Diagnostics
      │
      └── OOD Diagnostics
</code></pre><p>The frozen <code inline="">v0.2</code> model uses its established 42-feature contract.</p><p>The 42-feature representation is a compatibility boundary for that model artifact, not a permanent limit on the platform's scientific feature space.</p><p>Future scientific analyses may introduce additional features without silently changing the frozen production model contract.</p><hr><h2>Failure and Insufficient-Data Semantics</h2><p>Uncertainty and OOD diagnostics depend on valid upstream scientific inputs.</p><p>The platform should distinguish between:</p><h3>Valid Diagnostic</h3><p>The required inputs and artifacts are available and the diagnostic completed successfully.</p><h3>Insufficient Data</h3><p>The object does not contain sufficient valid information for the requested diagnostic.</p><h3>Invalid Input</h3><p>The input violates the required scientific or schema contract.</p><h3>Artifact Error</h3><p>A required model, calibration, conformal, or OOD artifact is missing or invalid.</p><h3>Analytical Failure</h3><p>The configured diagnostic could not complete despite valid inputs.</p><p>These conditions should not be silently represented as ordinary low-confidence predictions.</p><hr><h2>Reproducibility</h2><p>Uncertainty outputs are reproducible scientific products.</p><p>A reproducible result should identify:</p><ul><li><p>input observations</p></li><li><p>normalized observations</p></li><li><p>generated feature representation</p></li><li><p>feature schema</p></li><li><p>preprocessing configuration</p></li><li><p>model artifact</p></li><li><p>calibration artifact</p></li><li><p>conformal artifact where applicable</p></li><li><p>OOD artifact where applicable</p></li><li><p>software version</p></li><li><p>relevant parameters</p></li></ul><p>Deterministic hashing and artifact manifests provide an integrity boundary for these dependencies.</p><hr><h2>Limitations</h2><p>The following limitations remain important:</p><ul><li><p>calibration quality depends on the evaluation population</p></li><li><p>conformal diagnostics depend on their underlying assumptions and calibration data</p></li><li><p>OOD scores are relative to a reference distribution</p></li><li><p>anomaly detection does not automatically identify new astrophysical phenomena</p></li><li><p>sparse or poor-quality observations can limit scientific interpretation</p></li><li><p>probability values do not constitute physical certainty</p></li><li><p>distribution shift can affect both model predictions and uncertainty diagnostics</p></li></ul><p>These limitations should remain visible to users of the scientific platform.</p><hr><h2>Future Extensions</h2><p>The architecture allows future uncertainty capabilities without changing the core classification contract.</p><p>Potential extensions include:</p><ul><li><p>class-conditional calibration diagnostics</p></li><li><p>reliability diagrams</p></li><li><p>calibration error metrics</p></li><li><p>alternative conformal methods</p></li><li><p>ensemble-based uncertainty</p></li><li><p>Bayesian or approximate Bayesian methods</p></li><li><p>density-based OOD detection</p></li><li><p>distance-based novelty detection</p></li><li><p>feature-space visualization</p></li><li><p>population-level uncertainty analysis</p></li><li><p>active-learning and human-review workflows</p></li></ul><p>These should be introduced as modular scientific capabilities with explicit provenance and evaluation protocols.</p><hr><h2>Design Principles</h2><p>The uncertainty and OOD subsystem follows these principles:</p><ol><li><p><strong>Separate prediction from uncertainty.</strong></p></li><li><p><strong>Separate calibration from OOD detection.</strong></p></li><li><p><strong>Treat conformal diagnostics as a distinct uncertainty mechanism.</strong></p></li><li><p><strong>Interpret anomaly scores relative to an explicit reference population.</strong></p></li><li><p><strong>Preserve continuous diagnostic information where possible.</strong></p></li><li><p><strong>Keep model and diagnostic artifacts versioned and traceable.</strong></p></li><li><p><strong>Do not confuse model confidence with scientific certainty.</strong></p></li><li><p><strong>Expose insufficient-data and failure states explicitly.</strong></p></li><li><p><strong>Preserve compatibility with the frozen production model.</strong></p></li><li><p><strong>Allow the scientific uncertainty layer to evolve independently of the classification feature contract.</strong></p></li></ol><hr><h2>Platform Role</h2><p>Uncertainty, calibration, conformal diagnostics, and OOD analysis transform the platform from a system that merely returns a class label into a system that can also communicate important information about the reliability and context of that prediction.</p><p>Together with scientific feature generation, time-series analysis, production inference, and provenance, these capabilities form part of the scientific foundation of the broader Astronomical Data Analysis &amp; Discovery Platform.</p></body></html><!--EndFragment-->
</body>
</html>