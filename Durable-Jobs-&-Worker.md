Durable Jobs & Worker
Overview

The Durable Jobs & Worker subsystem provides persistent asynchronous execution for scientific analysis and production inference workflows.

It separates job submission from job execution while preserving job state, execution results, failure information, and scientific provenance in a durable store.

The subsystem is designed for workloads where scientific analysis should not depend on the lifetime of an HTTP request, CLI process, or interactive browser session.

It provides the execution foundation for:

asynchronous object analysis
batch scientific processing
source-backed observation retrieval
feature generation
production inference
anomaly and OOD diagnostics
provenance-aware result persistence
long-running or externally triggered scientific workflows

The worker is therefore an application execution component, not a separate scientific implementation.

Architectural Position

The worker sits between durable job state and the application's scientific execution services.

                    ┌─────────────────────┐
                    │     API / CLI        │
                    │  Workbench / Client  │
                    └──────────┬──────────┘
                               │
                               │ submit job
                               ▼
                    ┌─────────────────────┐
                    │   Application       │
                    │     Services        │
                    └──────────┬──────────┘
                               │
                               │ create job
                               ▼
                    ┌─────────────────────┐
                    │    Job Store        │
                    │      SQLite         │
                    └──────────┬──────────┘
                               │
                         atomic claim
                               │
                               ▼
                    ┌─────────────────────┐
                    │      Worker         │
                    └──────────┬──────────┘
                               │
                               │ execute
                               ▼
                    ┌─────────────────────┐
                    │ Scientific Executor │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
       Observations       Features          Inference
              │                │                │
              └────────────────┼────────────────┘
                               ▼
                    ┌─────────────────────┐
                    │ Persisted Results   │
                    │ + Provenance        │
                    └─────────────────────┘

The worker does not duplicate scientific logic implemented elsewhere in the platform.

Design Goals

The subsystem has five primary goals:

Durability
Job state must survive process termination.
Atomic execution ownership
A job must be claimed safely so that multiple workers do not execute the same job concurrently.
Scientific execution isolation
Worker lifecycle management must remain separate from scientific computation.
Explicit failure semantics
Failures must be represented as structured job outcomes rather than disappearing into process logs.
Reproducibility
Completed jobs should retain sufficient information to identify the scientific execution and its resulting artifacts.
Durable Job Model

A job represents a request for an asynchronous application operation.

Conceptually, a job contains:

Job
├── identity
├── type
├── request payload
├── lifecycle state
├── timestamps
├── execution metadata
├── result reference
├── failure information
└── provenance information

The exact persisted representation is an implementation concern, but the lifecycle semantics are part of the application contract.

Job Lifecycle

The primary lifecycle is:

queued
   │
   ▼
running
   │
   ├──────────────► succeeded
   │
   └──────────────► failed
Queued

The job has been accepted and persisted but has not yet been claimed by a worker.

A queued job represents durable work waiting for execution.

Running

A worker has atomically claimed the job and is responsible for its execution.

Only the worker that successfully claims the job should transition it into active execution.

Succeeded

The scientific operation completed successfully and its resulting state has been persisted.

Failed

Execution terminated unsuccessfully.

Failure information should remain associated with the job so that callers can diagnose the failure without reconstructing it from transient worker logs.

Atomic Job Claiming

Multiple worker processes may observe the same queued job.

Therefore, job claiming must be atomic.

The implementation uses a transactional claim boundary based on:

BEGIN IMMEDIATE

The purpose is to ensure that the transition:

queued → running

is performed under transactional ownership.

Conceptually:

Worker A ──┐
           ├──► atomic claim ──► Job 123
Worker B ──┘

Only one worker should successfully acquire execution ownership.

This is a critical correctness property of the durable job system.

Why SQLite

SQLite provides an appropriate persistence layer for the current deployment model because it provides:

transactional updates
durable local persistence
atomic write operations
zero external database dependency
straightforward deployment
deterministic local behavior
sufficient durability for the current worker architecture

The job store is intentionally isolated behind the job-store abstraction so that a future deployment can replace SQLite with another persistence system without changing scientific execution code.

Worker Responsibilities

The worker is responsible for execution lifecycle management.

Its responsibilities include:

retrieving executable jobs
atomically claiming jobs
transitioning jobs to running
invoking the configured scientific executor
persisting successful results
recording failures
transitioning jobs to terminal state
reporting worker execution status
returning an appropriate process status when failures remain after a drain cycle

The worker is not responsible for implementing:

feature algorithms
model inference algorithms
calibration mathematics
OOD mathematics
observation-source protocols
scientific classification logic

Those responsibilities belong to their respective domain, scientific, or infrastructure components.

Scientific Execution Boundary

The worker invokes a scientific executor through an explicit execution boundary.

This prevents worker lifecycle code from becoming tightly coupled to individual scientific algorithms.

Conceptually:

Worker
  │
  ▼
Scientific Executor
  │
  ├── acquire observations
  ├── validate / normalize
  ├── generate features
  ├── execute model
  ├── calculate diagnostics
  ├── assemble result
  └── persist scientific state

This boundary is important because the same scientific execution path can be used by different application interfaces.

For example:

API request
      │
      ▼
Application Service
      │
      ▼
Job
      │
      ▼
Worker
      │
      ▼
Scientific Executor

The worker therefore provides asynchronous orchestration without creating a second scientific pipeline.

Dependency Injection

The worker should depend on abstractions for scientific execution rather than constructing scientific components internally.

This enables:

deterministic testing
executor substitution
controlled integration testing
isolation from external data providers
future execution backends
clearer application boundaries

The production worker can therefore receive a configured executor while tests can inject a deterministic or mocked implementation.

Source-Backed Execution

For object-analysis jobs, execution may require observations from an external astronomical source.

The worker must treat source acquisition as part of the scientific execution contract rather than assuming that data already exists locally.

A typical execution sequence is:

Job
 │
 ▼
Object identifier
 │
 ▼
Observation acquisition
 │
 ▼
Validation / normalization
 │
 ▼
Scientific feature generation
 │
 ▼
Production inference
 │
 ▼
Uncertainty / OOD diagnostics
 │
 ▼
Result assembly
 │
 ▼
Persistence

This allows an asynchronous job to represent a complete source-backed scientific analysis.

Persisted Scientific State

A successful job may produce multiple related scientific artifacts.

Depending on the operation, these can include:

normalized observations
feature vectors
feature metadata
model prediction
calibrated probabilities
conformal diagnostics
OOD/anomaly diagnostics
model identity
feature schema identity
source metadata
provenance
execution metadata

The job system therefore acts as an execution and persistence boundary rather than merely a queue.

Failure Semantics

Failures are explicit application outcomes.

A failed job should preserve enough information to distinguish categories such as:

validation failure
source acquisition failure
insufficient observations
feature generation failure
model compatibility failure
inference failure
persistence failure
unexpected execution failure

The exact failure code is part of the application's stable failure contract where applicable.

The worker must not silently convert a scientific failure into an apparently successful job.

Failure Isolation

A single failed job should not inherently terminate the entire worker lifecycle.

Conceptually:

Job A ──► succeeded
Job B ──► failed
Job C ──► succeeded

The worker can continue processing independent jobs.

This is particularly important for batch workloads where one malformed object or unavailable external source should not invalidate unrelated objects.

Worker Exit Semantics

The worker distinguishes between:

successfully draining available work
encountering failed jobs during execution
unrecoverable worker-level conditions

When a worker performs a finite drain operation, the process status can communicate whether failures occurred.

This allows:

shell automation
CI jobs
operational supervisors
batch scripts

to detect that execution completed with failures even when the worker itself remained operational.

Idempotency and Re-execution

Durable job systems must consider the possibility of:

process interruption
machine restart
network failure
external-source failure
partial execution
worker termination

The job lifecycle therefore separates persisted state from transient process state.

Re-execution semantics should be defined at the application level for each job type.

A job should not be considered successful merely because a worker process reached the end of an execution function; successful completion requires the appropriate result state to have been persisted.

Provenance

Asynchronous execution must preserve scientific provenance just as synchronous execution does.

Relevant provenance can include:

software version
dataset identity
feature schema
feature backend/version
model artifact
model checksum
observation input checksum
execution parameters
source information

The exact provenance payload depends on the scientific operation.

The important principle is:

Asynchronous execution must not weaken reproducibility.

A result produced by the worker should remain scientifically traceable to the same execution inputs and artifacts as a result produced through another supported application path.

Relationship to Application Services

Application Services define what operation the platform performs.

The Worker defines how an asynchronous operation is executed durably.

For example:

Application Service
    │
    ├── validates request
    ├── creates job
    └── returns job identity
             │
             ▼
          Job Store
             │
             ▼
           Worker
             │
             ▼
     Scientific Executor

This separation prevents the API or worker from becoming the owner of scientific business logic.

Relationship to the API

The API can expose job-oriented operations without implementing worker behavior itself.

A typical lifecycle is:

POST /v1/objects/{oid}/jobs
        │
        ▼
   create durable job
        │
        ▼
    return job ID
        │
        ▼
GET /v1/jobs/{job_id}
        │
        ▼
inspect lifecycle/result/failure

The API therefore remains stateless with respect to execution progress.

Durable state belongs to the job store.

Relationship to the Scientific Analysis Workbench

The Workbench can use the same job model to represent long-running analysis.

A browser session can therefore:

submit an analysis job
receive a job identifier
monitor its state
retrieve the completed scientific result
inspect observations, features, predictions, diagnostics, and provenance

The Workbench does not need to remain connected to the worker process.

Batch Processing

The durable worker model is particularly useful for batch scientific workloads.

For example:

Catalog
   │
   ▼
Job creation
   │
   ├── Object A
   ├── Object B
   ├── Object C
   └── ...
        │
        ▼
   Durable queue
        │
        ▼
      Worker
        │
        ▼
 Scientific results

Each object can have an independently inspectable execution state.

This provides a foundation for future catalog-scale processing without changing the scientific contracts.

Concurrency

The current architecture provides safe ownership of queued jobs through transactional claiming.

Concurrency should remain constrained by the characteristics of the scientific workload.

Potential future execution models include:

multiple worker processes
configurable worker pools
process-based parallelism
distributed job stores
external queue systems
scheduled catalog processing

These should preserve the same application-level job lifecycle and scientific execution boundaries.

Observability

Durable jobs provide an operational record of scientific execution.

Useful observable information includes:

job identity
job type
lifecycle state
creation time
start time
completion time
execution duration
failure code
failure message
result reference
scientific provenance

This creates an operational trail that complements application logs.

Security and Isolation Considerations

Job payloads should be treated as application input.

The worker should:

validate job payloads
avoid executing arbitrary commands from job data
constrain external resource access through configured adapters
preserve deterministic execution boundaries
avoid leaking sensitive implementation details through public failure messages

Scientific source access should remain mediated by the configured source/infrastructure layer.

Testing Strategy

The durable worker subsystem should be tested at several levels.

Job Store Tests

Verify:

job creation
state transitions
atomic claiming
concurrent claim behavior
persistence
result storage
failure storage
Worker Tests

Verify:

queued job execution
successful completion
failed execution
multiple jobs
continued processing after an individual failure
worker exit semantics
Executor Tests

Verify:

scientific execution integration
dependency injection
source-backed workflows
result persistence
provenance propagation
Integration Tests

Verify the complete path:

API / Application Service
        ↓
     Job Store
        ↓
      Worker
        ↓
Scientific Executor
        ↓
Persisted Result

The objective is to validate both lifecycle correctness and scientific correctness.

Reproducibility Requirements

A durable job is scientifically useful only if its result remains interpretable.

The execution record should therefore be compatible with the platform's broader reproducibility model.

At minimum, scientifically meaningful jobs should be traceable to:

software version
feature schema
feature implementation
model artifact
dataset or observation source
relevant execution parameters

This connects the worker subsystem directly to the platform's Reproducibility & Provenance layer.

Extensibility

The durable worker architecture is intentionally designed to evolve beyond the current local SQLite implementation.

Potential future capabilities include:

Multiple Job Types

Examples:

object analysis
batch inference
feature extraction
periodicity analysis
anomaly discovery
catalog processing
report generation
Scheduled Jobs

The same lifecycle can support scheduled scientific analyses.

Distributed Execution

The job-store abstraction can eventually be backed by a service suitable for multi-node execution.

Priority Queues

Future workloads may distinguish between:

interactive analysis
batch processing
background discovery
scheduled maintenance
Retry Policies

Transient source failures can eventually support controlled retry policies without changing the scientific execution contract.

Current Architectural Contract

The current subsystem establishes the following principles:

Jobs are durable.
Job claiming is atomic.
Job lifecycle is explicit.
Worker execution is separated from scientific algorithms.
Scientific execution is injected through an explicit boundary.
Failures are persisted and observable.
Successful execution requires durable result state.
Provenance remains part of asynchronous execution.
API clients do not own worker state.
A failed job does not inherently invalidate independent jobs.
SQLite is an implementation detail behind the durable job abstraction.
The architecture can evolve toward larger-scale execution without redesigning the scientific layer.
Platform Role

The Durable Jobs & Worker subsystem turns the platform from a purely request/response scientific application into an execution system capable of durable asynchronous analysis.

It provides the bridge between:

Interactive Scientific Analysis
            │
            ▼
      Application Services
            │
            ▼
       Durable Jobs
            │
            ▼
          Worker
            │
            ▼
 Scientific Execution Pipeline
            │
            ▼
 Reproducible Scientific Results

This is an important step toward a full Astronomical Data Analysis & Discovery Platform in which analysis can be interactive, asynchronous, reproducible, and eventually scalable across larger datasets and workloads.