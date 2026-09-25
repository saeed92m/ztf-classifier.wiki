<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scientific Data Pipeline</h1><h2>Purpose</h2><p>The Scientific Data Pipeline is the data foundation of ZTF Classifier.</p><p>It transforms externally sourced astronomical observations into validated, normalized, analysis-ready data that can safely enter downstream scientific feature generation, time-series analysis, and machine-learning workflows.</p><p>The pipeline is designed around explicit validation, reproducibility, provenance, and failure transparency.</p><hr><h2>Pipeline Lifecycle</h2><p>The general data lifecycle is:</p><pre><code class="language-text">External Astronomical Source
          │
          ▼
     Acquisition
          │
          ▼
   Source Validation
          │
          ▼
 Observation Normalization
          │
          ▼
 Quality Control
          │
          ▼
 Local Representation
          │
          ▼
 Scientific Analysis
</code></pre><p>The output of the ingestion layer is not considered scientifically usable merely because the source request succeeded.</p><p>A successful HTTP or API request is only the beginning of the validation process.</p><hr><h2>Data Sources</h2><p>The current benchmark pipeline is based on targeted retrieval of ZTF light-curve observations.</p><p>ALeRCE provides the benchmark classification labels, while ZTF observations provide the underlying photometric time-series data.</p><p>The project deliberately uses targeted retrieval instead of requiring the complete ZTF archive to be downloaded locally.</p><p>This design supports:</p><ul><li><p>object-level experimentation;</p></li><li><p>reproducible benchmark construction;</p></li><li><p>incremental data acquisition;</p></li><li><p>local caching;</p></li><li><p>CPU-oriented development;</p></li><li><p>future scaling toward larger catalogs.</p></li></ul><hr><h2>Targeted Acquisition</h2><p>The pipeline is designed to retrieve data for specific astronomical objects rather than assuming that the complete survey archive is locally available.</p><p>A typical acquisition operation can be represented as:</p><pre><code class="language-text">Object Identifier
      │
      ▼
Source Query
      │
      ▼
Raw Observation Payload
      │
      ▼
Parsing
      │
      ▼
Schema Validation
      │
      ▼
Normalized Observation Table
</code></pre><p>This approach keeps the local data footprint manageable while preserving a path toward large-scale catalog processing.</p><hr><h2>Benchmark Data</h2><p>The current v0.2 benchmark contains:</p>
Property | Value
-- | --
Objects | 150
Classes | 15
Objects per class | 10
Label source | ALeRCE
Observation source | ZTF
Photometric bands | g and r where available
Storage | Per-object Parquet light curves

<p>The benchmark labels are reference labels rather than independent astrophysical ground truth.</p><p>Consequently, benchmark performance must be interpreted as performance relative to the selected reference-label system and dataset construction process.</p><hr><h2>Observation Representation</h2><p>Astronomical observations are represented as time-series measurements associated with an object.</p><p>The scientific pipeline must preserve the information required by downstream analysis, including the temporal structure and relevant observational metadata.</p><p>The representation must support operations such as:</p><ul><li><p>temporal ordering;</p></li><li><p>band-specific analysis;</p></li><li><p>observation-count analysis;</p></li><li><p>quality filtering;</p></li><li><p>feature calculation;</p></li><li><p>cross-band analysis;</p></li><li><p>reproducible serialization.</p></li></ul><p>The pipeline must not discard scientifically relevant information merely to simplify the immediate machine-learning input.</p><hr><h2>Normalization</h2><p>Normalization converts source-specific representations into a consistent internal representation.</p><p>The normalization boundary is important because external astronomical services may expose data using different field names, metadata conventions, missing-value representations, or storage formats.</p><p>The normalized representation provides a stable interface to downstream scientific components.</p><p>Conceptually:</p><pre><code class="language-text">Source Schema
     │
     ▼
Source Adapter
     │
     ▼
Canonical Representation
     │
     ├── Validation
     ├── Quality Control
     └── Scientific Processing
</code></pre><p>Source-specific details should remain isolated at the data-access boundary whenever practical.</p><hr><h2>Validation</h2><p>Validation determines whether acquired observations satisfy the minimum structural and scientific requirements for downstream processing.</p><p>Validation should distinguish between different failure classes rather than treating every invalid input as an undifferentiated error.</p><p>Examples include:</p><ul><li><p>missing required fields;</p></li><li><p>invalid observation values;</p></li><li><p>malformed timestamps;</p></li><li><p>unsupported or invalid photometric measurements;</p></li><li><p>insufficient observations;</p></li><li><p>incompatible schema;</p></li><li><p>empty datasets;</p></li><li><p>source-response failures.</p></li></ul><p>A dataset that cannot satisfy the required scientific contract must not silently continue into model inference.</p><hr><h2>Quality Control</h2><p>Quality control operates after structural parsing and validation.</p><p>Its purpose is to identify observations that may be technically readable but scientifically unsuitable for a particular analysis.</p><p>Quality-control diagnostics may include:</p><ul><li><p>observation counts;</p></li><li><p>band availability;</p></li><li><p>missing-value statistics;</p></li><li><p>temporal coverage;</p></li><li><p>measurement validity;</p></li><li><p>photometric uncertainty characteristics;</p></li><li><p>filtering diagnostics.</p></li></ul><p>Quality-control information should remain available as provenance and diagnostic metadata rather than being reduced to a simple pass/fail state whenever possible.</p><hr><h2>Missing Data</h2><p>Astronomical time-series data naturally contain incomplete observations.</p><p>The pipeline therefore distinguishes between:</p><pre><code class="language-text">Missing because unavailable
        ≠
Missing because invalid
        ≠
Missing because filtered
        ≠
Missing because acquisition failed
</code></pre><p>This distinction is important for scientific interpretation and reproducibility.</p><p>Downstream components must not silently convert an acquisition or validation failure into an ordinary missing-value condition.</p><hr><h2>Data Storage</h2><p>The current benchmark workflow uses Parquet representations for local per-object light curves.</p><p>Parquet provides a columnar representation suitable for:</p><ul><li><p>efficient local access;</p></li><li><p>preservation of tabular structure;</p></li><li><p>batch processing;</p></li><li><p>reproducible dataset construction;</p></li><li><p>interoperability with the Python scientific ecosystem.</p></li></ul><p>The local cache is an implementation detail and should not be confused with the scientific identity of the dataset itself.</p><p>Dataset identity must remain associated with explicit provenance and benchmark specifications.</p><hr><h2>Ingestion Diagnostics</h2><p>Ingestion is expected to produce diagnostic information alongside the scientific observations.</p><p>Useful diagnostics include:</p><ul><li><p>source identity;</p></li><li><p>object identifier;</p></li><li><p>retrieval status;</p></li><li><p>observation count;</p></li><li><p>available bands;</p></li><li><p>validation status;</p></li><li><p>filtering statistics;</p></li><li><p>failure information;</p></li><li><p>provenance metadata.</p></li></ul><p>This allows downstream users to distinguish:</p><pre><code class="language-text">No observations
</code></pre><p>from:</p><pre><code class="language-text">Observations exist but failed validation
</code></pre><p>and from:</p><pre><code class="language-text">The source could not be queried
</code></pre><p>These are scientifically and operationally different states.</p><hr><h2>Failure Semantics</h2><p>The pipeline follows an explicit failure philosophy.</p><h3>Recoverable conditions</h3><p>A recoverable condition may allow processing to continue when the scientific contract remains satisfied.</p><p>Examples can include limited band availability or non-critical missing observations.</p><h3>Invalid scientific input</h3><p>If required scientific information is absent or invalid, the pipeline must reject the input rather than producing an apparently valid result.</p><h3>Infrastructure failure</h3><p>Source outages, malformed responses, connectivity problems, or storage failures must remain distinguishable from scientific-data failures.</p><p>This separation makes operational debugging and scientific interpretation substantially more reliable.</p><hr><h2>Reproducibility</h2><p>A dataset used for scientific analysis must be identifiable beyond its filename.</p><p>Reproducibility therefore depends on recording information such as:</p><ul><li><p>source;</p></li><li><p>object identifiers;</p></li><li><p>retrieval context;</p></li><li><p>dataset version;</p></li><li><p>schema;</p></li><li><p>software version;</p></li><li><p>processing configuration;</p></li><li><p>feature schema where applicable;</p></li><li><p>artifact relationships.</p></li></ul><p>The pipeline should make it possible to determine how an analysis input was produced.</p><hr><h2>Scientific Data Contract</h2><p>The data pipeline establishes a contract between external observations and downstream scientific execution.</p><p>Conceptually:</p><pre><code class="language-text">External Data
     │
     ▼
[ Acquisition Contract ]
     │
     ▼
[ Normalization Contract ]
     │
     ▼
[ Validation Contract ]
     │
     ▼
[ Quality Contract ]
     │
     ▼
[ Analysis-Ready Data ]
</code></pre><p>Only data satisfying the required downstream contract should enter feature generation or inference.</p><p>This boundary prevents scientific components from having to independently understand every external source representation.</p><hr><h2>Relationship to Feature Engineering</h2><p>The data pipeline ends at a validated and analysis-ready observational representation.</p><p>Feature engineering begins from that representation.</p><pre><code class="language-text">Scientific Data Pipeline
          │
          ▼
Validated Observations
          │
          ▼
Scientific Feature Engine
</code></pre><p>This separation allows the same validated observations to support multiple scientific analyses without coupling data acquisition to one specific feature set or model.</p><hr><h2>Relationship to the Historical Baseline</h2><p>The immutable <code inline="">v0.2.0</code> scientific baseline provides the historical reference point for the current benchmark pipeline.</p><p>The baseline remains reproducible while the platform architecture evolves.</p><p>Future improvements to acquisition, validation, normalization, or quality control must preserve the ability to identify the data contract and processing conditions associated with historical results.</p><hr><h2>Future Expansion</h2><p>The data architecture is intentionally extensible toward broader astronomical analysis.</p><p>Potential future directions include:</p><ul><li><p>additional survey data sources;</p></li><li><p>cross-survey object association;</p></li><li><p>larger catalog processing;</p></li><li><p>asynchronous acquisition;</p></li><li><p>persistent data products;</p></li><li><p>catalog-level analysis;</p></li><li><p>event-stream integration;</p></li><li><p>scalable distributed processing.</p></li></ul><p>These extensions should build on explicit source adapters and canonical scientific data contracts rather than coupling downstream analysis directly to individual external services.</p><hr><h2>Design Principles</h2><p>The Scientific Data Pipeline follows these principles:</p><ol><li><p><strong>Validate before analysis.</strong></p></li><li><p><strong>Preserve temporal and observational information.</strong></p></li><li><p><strong>Separate source-specific details from scientific representations.</strong></p></li><li><p><strong>Distinguish scientific invalidity from infrastructure failure.</strong></p></li><li><p><strong>Preserve diagnostic information.</strong></p></li><li><p><strong>Make dataset construction reproducible.</strong></p></li><li><p><strong>Do not silently convert failures into missing data.</strong></p></li><li><p><strong>Keep ingestion independent from any single machine-learning model.</strong></p></li></ol><p>The result is a data foundation that can support classification, time-series analysis, anomaly detection, and future astronomical discovery workflows without making any one downstream capability the definition of the data layer.</p></body></html><!--EndFragment-->
</body>
</html>