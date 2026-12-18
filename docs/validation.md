# Initial verification evidence

Verified 18 December 2026. Initial implementations and review were AI-assisted. This page records actual execution, not expected CI behavior.

All ten code repositories passed locked environment sync, Ruff lint/format checks, behavioral pytest suites and wheel builds locally. There are 92 tests across the nine new components and 22 baseline audio-analysis tests: 114 passing local tests, with one optional neural test deliberately deselected. No restricted weights were downloaded for this integration.

| Repository | Local tests | GitHub Actions |
| --- | --- | --- |
| [audio-analysis](https://github.com/resonance-commons/audio-analysis) | 22 baseline; 1 neural deselected | [Linux passed; macOS queued](https://github.com/resonance-commons/audio-analysis/actions/runs/50280239248) |
| [library-pipeline](https://github.com/resonance-commons/library-pipeline) | 12 | [success](https://github.com/resonance-commons/library-pipeline/actions/runs/50280073284) |
| [music-catalog](https://github.com/resonance-commons/music-catalog) | 16 | [success](https://github.com/resonance-commons/music-catalog/actions/runs/50280093210) |
| [music-explorer](https://github.com/resonance-commons/music-explorer) | 9 | [success](https://github.com/resonance-commons/music-explorer/actions/runs/50280303114) |
| [music-models](https://github.com/resonance-commons/music-models) | 11 | [success](https://github.com/resonance-commons/music-models/actions/runs/50280128102) |
| [music-search](https://github.com/resonance-commons/music-search) | 11 | [success](https://github.com/resonance-commons/music-search/actions/runs/50280146266) |
| [recommendation-engine](https://github.com/resonance-commons/recommendation-engine) | 7 | [success](https://github.com/resonance-commons/recommendation-engine/actions/runs/50280164310) |
| [recommendation-evaluation](https://github.com/resonance-commons/recommendation-evaluation) | 8 | [success](https://github.com/resonance-commons/recommendation-evaluation/actions/runs/50280183584) |
| [source-connectors](https://github.com/resonance-commons/source-connectors) | 8 | [success](https://github.com/resonance-commons/source-connectors/actions/runs/50280202434) |
| [taste-profile](https://github.com/resonance-commons/taste-profile) | 10 | [success](https://github.com/resonance-commons/taste-profile/actions/runs/50280217881) |

## Cross-repository execution

The music-explorer end-to-end recipe was executed with all installed component CLIs and Python 3.12.14. Twelve deterministic 18-second synthetic signals went through real FFmpeg/Essentia/librosa analysis in signal-only mode, the open 12-dimensional DSP embedding, canonical catalog IDs, pipeline ingestion, vector indexing, a time-bounded taste profile, candidate union across taste centers, ranking/diversity and temporal evaluation. A real leased pipeline job and repeated-enqueue idempotency were checked. The final result contained five recommendations and two scripted held-out likes.

Search, profile, ranking and evaluation were also exercised together with NumPy 1.26.4; their standalone locks use NumPy 2.5.5. The complete publication snapshot is recorded in [ecosystem.lock.json](../ecosystem.lock.json).

These checks establish execution, compatibility and specified invariants. Synthetic preferences do not validate human relevance, fairness or calibrated confidence. The DSP representation is a hand-designed, untrained baseline. Provider connectors currently import explicit offline exports; live OAuth/metadata acquisition and full provider audio access are not included. The explorer persists feedback but displays explicit recommendation snapshots; retraining/recomputation is separate. Optional MTG neural weights in audio-analysis retain non-commercial restrictions and are not part of the open DSP path.

No private account exports, personal recommendation artifacts, credentials or third-party recordings are published in these repositories.

At this verification point, all nine new component CI workflows passed. The original audio-analysis CI passed Linux, while its macOS hosted-runner job remained queued; the local macOS baseline suite passed. Dependency-bot update runs are not used as evidence of the CI workflow.
