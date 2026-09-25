<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Machine Learning &amp; Classification</h1><h2>Purpose</h2><p>Machine Learning &amp; Classification is one of the core scientific capabilities of ZTF Classifier.</p><p>It provides supervised classification of astronomical transient and variable objects from scientific representations derived from their observations.</p><p>Classification is intentionally implemented as one capability within the broader Astronomical Data Analysis &amp; Discovery Platform.</p><p>The machine-learning layer therefore consumes scientific data products produced by upstream systems rather than owning data acquisition, feature generation, or astronomical interpretation as a whole.</p><hr><h2>Position in the Scientific Architecture</h2><p>The classification path can be represented as:</p><pre><code class="language-text">Astronomical Observations
          │
          ▼
Scientific Data Pipeline
          │
          ▼
Validated Observations
          │
          ▼
Scientific Feature Engine
          │
          ▼
Model-Compatible Feature Representation
          │
          ▼
Model Preprocessing
          │
          ▼
Machine-Learning Model
          │
          ├───────────────┐
          ▼               ▼
Class Probabilities   Diagnostics
          │               │
          └───────┬───────┘
                  ▼
          Classification Result
</code></pre><p>The classification system is therefore a downstream consumer of the scientific data and feature layers.</p><hr><h2>Classification Problem</h2><p>The benchmark classification task assigns an astronomical object to one of a defined set of reference classes.</p><p>The current benchmark contains 15 classes:</p>
Class | Description
-- | --
SNIa | Type Ia supernova
SNIbc | Type Ib/c supernova
SNII | Type II supernova
SLSN | Superluminous supernova
QSO | Quasar
AGN | Active galactic nucleus
Blazar | Blazar
CV/Nova | Cataclysmic variable / nova
YSO | Young stellar object
LPV | Long-period variable
E | Eclipsing variable
DSCT | Delta Scuti variable
RRL | RR Lyrae
CEP | Cepheid
Periodic-Other | Other periodic object

<p>These labels represent the benchmark's reference-label system.</p><p>They should not automatically be interpreted as independent astrophysical ground truth.</p><hr><h2>Reference Labels and Scientific Interpretation</h2><p>The benchmark labels originate from the selected reference-label source.</p><p>Consequently, model performance measures agreement with the benchmark labeling system under the defined dataset construction process.</p><p>This distinction is important when interpreting classification results.</p><p>A model can be statistically accurate relative to a reference-label dataset while still operating within the limitations, biases, and class definitions of that dataset.</p><hr><h2>Production Model</h2><p>The production classification path uses a persisted model artifact rather than retraining a model during inference.</p><p>The artifact represents a versioned computational product containing the information required for reproducible inference.</p><p>The production model path includes:</p><ul><li><p>model parameters;</p></li><li><p>preprocessing information;</p></li><li><p>calibration information;</p></li><li><p>conformal diagnostics;</p></li><li><p>OOD diagnostics;</p></li><li><p>model metadata;</p></li><li><p>artifact provenance;</p></li><li><p>integrity information.</p></li></ul><p>This makes production inference an artifact-consumption process rather than an implicit training process.</p><hr><h2>Historical v0.2 Baseline</h2><p>The immutable <code inline="">v0.2.0</code> baseline remains the historical scientific reference point.</p><p>Its classification pipeline is associated with:</p><ul><li><p>the frozen v0.2 feature contract;</p></li><li><p>the benchmark dataset;</p></li><li><p>the corresponding trained model;</p></li><li><p>the documented preprocessing;</p></li><li><p>the associated evaluation results.</p></li></ul><p>The baseline must remain reproducible independently of future model improvements.</p><pre><code class="language-text">Immutable v0.2.0
      │
      ├── Benchmark Dataset
      ├── 42-Feature Contract
      ├── Model Artifact
      └── Evaluation Context
</code></pre><p>Future improvements must not silently rewrite the historical meaning of this baseline.</p><hr><h2>Model Compatibility</h2><p>A model is compatible only with the feature representation for which it was defined.</p><p>The production inference boundary therefore validates the relationship between:</p><pre><code class="language-text">Feature Schema
      │
      ▼
Model Contract
      │
      ▼
Compatible Representation
</code></pre><p>An incompatible feature schema must result in an explicit failure rather than an implicit prediction.</p><p>This protects against subtle model-serving errors caused by changed feature order, definitions, or preprocessing assumptions.</p><hr><h2>Preprocessing</h2><p>Model preprocessing is distinct from scientific feature generation.</p><p>The scientific feature layer produces a defined representation.</p><p>The model preprocessing layer prepares that representation for a particular trained model.</p><p>Typical preprocessing operations may include:</p><ul><li><p>missing-value handling;</p></li><li><p>numerical transformations;</p></li><li><p>scaling;</p></li><li><p>feature ordering;</p></li><li><p>model-specific representation changes.</p></li></ul><p>These operations are part of the model contract and must be reproduced consistently during inference.</p><hr><h2>Probabilistic Classification</h2><p>The production classification result is not limited to a single predicted class.</p><p>The system can expose class probabilities associated with the model output.</p><p>Conceptually:</p><pre><code class="language-text">Feature Representation
        │
        ▼
      Model
        │
        ▼
┌──────────────────────────┐
│ Class Probability Vector │
├──────────────────────────┤
│ SNIa        → p₁         │
│ SNIbc       → p₂         │
│ SNII        → p₃         │
│ ...                     │
│ Periodic-Other → p₁₅     │
└──────────────────────────┘
        │
        ▼
Predicted Class
</code></pre><p>The predicted class is derived from the model output, while the complete probability distribution provides additional information about model uncertainty and class ambiguity.</p><hr><h2>Probability Calibration</h2><p>Raw model scores are not necessarily calibrated probabilities.</p><p>The production pipeline therefore supports probability calibration.</p><p>The current model path uses temperature scaling for calibration.</p><p>Conceptually:</p><pre><code class="language-text">Raw Model Scores
       │
       ▼
Calibration Layer
       │
       ▼
Calibrated Probabilities
</code></pre><p>Calibration allows probability values to be interpreted more meaningfully as estimates of class likelihood under the assumptions and evaluation conditions of the calibrated model.</p><p>Calibration does not eliminate model uncertainty or dataset shift.</p><hr><h2>Conformal Diagnostics</h2><p>The production classification system also supports conformal diagnostics.</p><p>Conformal methods provide a framework for constructing prediction-set or coverage-related diagnostics under specified assumptions.</p><p>The purpose is not simply to replace the predicted class.</p><p>Instead, conformal information can provide additional context about the reliability or ambiguity of an individual prediction.</p><p>The conformal configuration is part of the model artifact and therefore part of the reproducibility boundary.</p><hr><h2>Out-of-Distribution Diagnostics</h2><p>A high-confidence classification does not necessarily mean that an object is well represented by the model's training distribution.</p><p>The production pipeline therefore includes OOD/anomaly diagnostics.</p><p>The OOD system uses a persisted reference representation and anomaly-scoring process.</p><p>The resulting diagnostics can include:</p><ul><li><p>anomaly score;</p></li><li><p>normality score;</p></li><li><p>percentile;</p></li><li><p>Isolation Forest label;</p></li><li><p>rank;</p></li><li><p>top 1% flag;</p></li><li><p>top 5% flag;</p></li><li><p>top 10% flag.</p></li></ul><p>These diagnostics provide information about whether the input appears unusual relative to the reference distribution used by the OOD subsystem.</p><p>They are not themselves astrophysical class labels.</p><hr><h2>Classification and OOD Are Different Questions</h2><p>The distinction is fundamental:</p><pre><code class="language-text">Classification
"Which reference class is most compatible
 with this feature representation?"

OOD Analysis
"How unusual is this representation
 relative to the reference distribution?"
</code></pre><p>An object can therefore have:</p><ul><li><p>a high-confidence classification and low anomaly score;</p></li><li><p>a high-confidence classification but strong OOD evidence;</p></li><li><p>ambiguous class probabilities;</p></li><li><p>an unusual representation that does not map cleanly to the benchmark classes.</p></li></ul><p>The system should preserve these dimensions rather than collapsing them into one score.</p><hr><h2>Uncertainty Is Multi-Dimensional</h2><p>Classification uncertainty can arise from several sources.</p><p>Examples include:</p><ul><li><p>overlapping class characteristics;</p></li><li><p>limited observations;</p></li><li><p>noisy measurements;</p></li><li><p>incomplete feature information;</p></li><li><p>model uncertainty;</p></li><li><p>calibration limitations;</p></li><li><p>distribution shift;</p></li><li><p>reference-label limitations.</p></li></ul><p>Consequently, the classification result should be interpreted as a structured scientific output rather than a single categorical statement.</p><hr><h2>Inference Contract</h2><p>Production inference requires a defined input contract.</p><p>Conceptually:</p><pre><code class="language-text">Input Observations
       │
       ▼
Validation
       │
       ▼
Feature Generation
       │
       ▼
Schema Validation
       │
       ▼
Preprocessing
       │
       ▼
Model Inference
       │
       ├── Prediction
       ├── Probabilities
       ├── Calibration
       ├── Conformal Diagnostics
       └── OOD Diagnostics
</code></pre><p>Every stage should either produce a valid downstream representation or fail explicitly.</p><hr><h2>Batch Classification</h2><p>The same inference architecture supports both individual-object and batch workflows.</p><h3>Single-object inference</h3><pre><code class="language-text">Object
  │
  ▼
Analysis
  │
  ▼
Prediction
</code></pre><h3>Batch inference</h3><pre><code class="language-text">Object Catalog
     │
     ▼
Batch Acquisition / Loading
     │
     ▼
Validation
     │
     ▼
Feature Generation
     │
     ▼
Batch Inference
     │
     ▼
Classification Results
</code></pre><p>Batch processing must preserve object identity and result provenance for each object.</p><hr><h2>Artifact Integrity</h2><p>Production model artifacts are scientific and operational dependencies.</p><p>Artifact loading should therefore include integrity checks.</p><p>A model artifact should be identifiable through metadata such as:</p><ul><li><p>artifact version;</p></li><li><p>model identity;</p></li><li><p>feature schema;</p></li><li><p>dataset reference;</p></li><li><p>software context;</p></li><li><p>checksum or integrity metadata.</p></li></ul><p>The objective is to prevent an unknown or silently modified artifact from becoming the effective production model.</p><hr><h2>Model Provenance</h2><p>A reproducible classification result should be traceable to:</p><pre><code class="language-text">Input Data
    +
Feature Schema
    +
Feature Backend
    +
Preprocessing
    +
Model Artifact
    +
Calibration
    +
Conformal Configuration
    +
OOD Configuration
</code></pre><p>This provenance chain allows a prediction to be interpreted in the context in which it was generated.</p><hr><h2>Evaluation</h2><p>Model evaluation must remain separate from inference.</p><p>Evaluation asks how a model behaves over a defined benchmark or test population.</p><p>Inference asks what the model produces for a particular input.</p><p>The evaluation context should document:</p><ul><li><p>dataset identity;</p></li><li><p>class distribution;</p></li><li><p>reference labels;</p></li><li><p>feature contract;</p></li><li><p>model version;</p></li><li><p>metrics;</p></li><li><p>evaluation configuration.</p></li></ul><p>Historical evaluation results should not be silently reinterpreted as performance on future datasets.</p><hr><h2>Limitations</h2><p>Classification results are constrained by the data and model assumptions.</p><p>Important limitations include:</p><ul><li><p>finite benchmark size;</p></li><li><p>reference-label limitations;</p></li><li><p>class-definition limitations;</p></li><li><p>observational incompleteness;</p></li><li><p>measurement uncertainty;</p></li><li><p>feature limitations;</p></li><li><p>distribution shift;</p></li><li><p>OOD detection limitations;</p></li><li><p>calibration limitations.</p></li></ul><p>The presence of probability or uncertainty diagnostics does not remove these limitations.</p><hr><h2>Extension Beyond Classification</h2><p>The machine-learning infrastructure is designed to support future scientific tasks beyond the current classification problem.</p><p>Potential extensions include:</p><ul><li><p>regression;</p></li><li><p>representation learning;</p></li><li><p>anomaly detection;</p></li><li><p>ranking;</p></li><li><p>candidate prioritization;</p></li><li><p>clustering;</p></li><li><p>population-level modeling.</p></li></ul><p>Such extensions should reuse the existing scientific data and feature contracts where appropriate rather than introducing independent data pipelines.</p><hr><h2>Design Principles</h2><p>The Machine Learning &amp; Classification layer follows these principles:</p><ol><li><p><strong>Classification is a platform capability, not the entire platform identity.</strong></p></li><li><p><strong>The v0.2.0 baseline remains immutable and reproducible.</strong></p></li><li><p><strong>Models consume explicit feature contracts.</strong></p></li><li><p><strong>Scientific feature generation is separate from model preprocessing.</strong></p></li><li><p><strong>Predictions should preserve class probabilities where available.</strong></p></li><li><p><strong>Calibration is distinct from raw model output.</strong></p></li><li><p><strong>Conformal diagnostics and OOD diagnostics answer different questions from classification.</strong></p></li><li><p><strong>Model artifacts must be versioned and integrity-checked.</strong></p></li><li><p><strong>Inference must be reproducible from explicit provenance.</strong></p></li><li><p><strong>Future machine-learning capabilities should build on the same scientific data foundation.</strong></p></li></ol><p>The result is a production-oriented machine-learning layer that can provide classification and uncertainty-aware diagnostics while remaining one component of the broader astronomical analysis and discovery platform.</p></body></html><!--EndFragment-->
</body>
</html>