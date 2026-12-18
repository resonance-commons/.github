# Resonance Commons

Open-source building blocks for local music discovery and recommendation. Independently versioned components, designed to work together through explicit JSON contracts.

| Component | Responsibility |
| --- | --- |
| [audio-analysis](https://github.com/resonance-commons/audio-analysis) | Local audio measurements, optional neural estimates and provenance |
| [music-catalog](https://github.com/resonance-commons/music-catalog) | Recording identity and evidence-aware provider matching |
| [source-connectors](https://github.com/resonance-commons/source-connectors) | Explicit collection exports and read-only metadata integrations |
| [library-pipeline](https://github.com/resonance-commons/library-pipeline) | Private, resumable analysis ingestion and artifact storage |
| [music-models](https://github.com/resonance-commons/music-models) | Open DSP embedding baseline and artifact/license governance |
| [music-search](https://github.com/resonance-commons/music-search) | Compatible vector indexing and candidate retrieval |
| [taste-profile](https://github.com/resonance-commons/taste-profile) | Private preference profiles from explicit/contextual feedback |
| [recommendation-engine](https://github.com/resonance-commons/recommendation-engine) | Explainable ranking, exclusions and diversity |
| [recommendation-evaluation](https://github.com/resonance-commons/recommendation-evaluation) | Temporal evaluation and duplicate-group leakage checks |
| [music-explorer](https://github.com/resonance-commons/music-explorer) | Local exploration, recommendations, feedback and official samples |

Code is AGPL-3.0-or-later. Models and data keep their own licenses. The optional MTG weights used by audio-analysis are non-commercial and are **not open source**; they are not required for the open DSP baseline. No account exports, personal histories, credentials or unlicensed audio are distributed here.

Start with the [architecture](https://github.com/resonance-commons/.github/blob/main/docs/architecture.md) and component READMEs. Contributions can be in English or French.
