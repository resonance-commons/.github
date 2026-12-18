# Component architecture

```mermaid
flowchart LR
  Sources[source-connectors] --> Catalog[music-catalog]
  Catalog --> Pipeline[library-pipeline]
  Audio[audio-analysis] --> Pipeline
  Pipeline --> Models[music-models]
  Models --> Search[music-search]
  Pipeline --> Profile[taste-profile]
  Profile --> Engine[recommendation-engine]
  Search --> Engine
  Engine --> App[music-explorer]
  App -->|explicit feedback| Profile
  Evaluation[recommendation-evaluation] -. measures .-> Engine
```

A component is an independently installable package/CLI, not necessarily a separate running service. JSON artifacts and public APIs carry versioned contracts. Numerical descriptors and neural estimates retain provenance, units and unavailable semantics. Embedding namespaces include model/preprocessing/aggregation identity; dimensions alone do not establish compatibility.

Catalog identity distinguishes recording and edition evidence. ISRC is supporting evidence and metadata-only matches remain inferred. Source collections retain order, null entries and count discrepancies. Home-page recommendations are candidates, not preference events. Profiles support time cutoffs; not_now is neutral. Engines apply exclusions and availability before ranking/diversity and explain actual score contributions.

Evaluation uses temporal holdout and explicit duplicate recording groups. Synthetic fixtures demonstrate execution and invariants; they do not validate personal recommendation quality. The open DSP embedding is a hand-designed baseline. Optional MTG weights have separate non-commercial restrictions.

## Initial delivery sequence

1. Normalize/import observations and establish identity/provenance.
2. Store and adapt analyses with resumable, version-aware jobs.
3. Build a compatible index and private profile, retrieve from each taste centroid, then rank/diversify.
4. Evaluate held-out behavior and collect explicit feedback in the local explorer.

See the music-explorer end-to-end example for executable composition. Each repository documents its own API and failure cases; no private experiment scripts or live provider sessions are required for CI.
