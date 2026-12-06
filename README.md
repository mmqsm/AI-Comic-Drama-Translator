# AI Comic Drama Translator

**A human-in-the-loop workflow for Chinese comic-drama transcription, English localization, multi-role dubbing, and video QA.**

[简体中文](README_CN.md) · [Workflow](docs/WORKFLOW.md) · [Development status](docs/DEVELOPMENT_STATUS.md) · [Privacy and rights](docs/PRIVACY_AND_RIGHTS.md) · [Pilot demo](docs/PILOT_DEMO.md)

Maintained by [@mmqsm](https://github.com/mmqsm).

> **Project scope:** This is a documentation-first public portfolio, not a standalone application release. The local effort has two related but separate parts: an upstream [pyVideoTrans](https://github.com/jianchang512/pyvideotrans) desktop installation used for GUI experiments, and private stage scripts used for a long-form pilot. This repository documents the workflow; it does not claim a packaged integration with pyVideoTrans. Neither the private scripts, upstream application, model weights, nor media are redistributed.

## Why this project exists

Short-form comic dramas often move quickly between speakers, use jokes and context-dependent references, and display Chinese captions inside the picture. A direct speech-to-translation-to-TTS pass can assign the wrong voice, flatten a joke, read a number in the wrong language, or produce dialogue that does not fit its original timing. Reviewing a long series also needs traceable, restartable batches rather than a single opaque “done” result.

The project explores a practical workflow that preserves dialogue meaning and timing while making English subtitles and dubbed-video candidates easier to review and correct.

## What the workflow does today

| Area | Current state |
| --- | --- |
| Chinese speech recognition and timestamps | Completed for a private 178-episode pilot using a local Faster-Whisper workflow. |
| Transcript correction | A reviewed Chinese SRT is present for each of the 178 pilot episodes. Human listening and context checks remain part of the process. |
| English subtitle drafts | English SRT and structured dialogue outputs are present for all 178 episodes. The translation provider is not consistently recorded in the retained artifacts. |
| Character and speaker mapping | Partially implemented with voice references and human-maintained overrides. Reliable automatic diarization or face-to-voice matching is not established. |
| English voice generation | A local Qwen3-TTS workflow and per-episode generation tracker exist. Most tracked outputs still require listening review; see the dated pilot snapshot. |
| Video rendering and captions | Private rendering scripts use FFmpeg for timing, audio mixing, English captions, and configurable original-caption masks. Mask placement is configured per episode; automatic subtitle-region detection is not implemented. |
| QA and batch recovery | Scripts and state tracking exist for batch preparation, generation, rendering, and review. Full-series final approval and delivery are not complete. |

## Workflow architecture

```mermaid
flowchart LR
    A[Rights-cleared video and audio] --> B[Local ASR and timestamps]
    B --> C[Human transcript and speaker review]
    C --> D[Context-aware English subtitle and spoken-line drafts]
    D --> E[Character-to-voice mapping and overrides]
    E --> F[Local TTS, line by line]
    F --> G[Timing, mix, captions, and configured source-caption mask]
    G --> H[Decode, timing, text, and listening QA]
    H --> I[Reviewed MP4 and English SRT]
    C -. corrections .-> D
    H -. fixes and rerender .-> F
```

The workflow deliberately keeps review checkpoints between stages. It does not currently infer story context from video with a vision-language model, identify a character from their face, or run unattended from raw video to approved final output.

## AI models and tools

| Component | Verified in the local project | Boundary |
| --- | --- | --- |
| ASR | Faster-Whisper with a local `large-v3-turbo` model cache and a transcript-generation workflow. | The public repository contains no model weights or benchmark claim. |
| TTS | Local Qwen3-TTS 0.6B Base and CustomVoice model directories, plus a line-oriented generation workflow. | Candidate generation is not equivalent to approved, consistent performance across every episode. |
| Translation | English subtitle and dialogue artifacts exist for the pilot. | The retained artifacts do not establish one translation model/provider for the entire pilot, so none is claimed here. |
| Media processing | FFmpeg-based extraction, mixing, rendering, and subtitle handling are present in the private workflow. | No media binaries or third-party package source are redistributed. |

The installed pyVideoTrans package supports configurable providers; those upstream capabilities should not be confused with features verified in this project’s pilot. In particular, this repository makes no claim that DeepSeek performs voice cloning or that automatic character recognition is complete.

## Real pilot snapshot

The [privacy-scrubbed pilot summary](docs/PILOT_DEMO.md) reports counts from the actual local progress files, checked on **2026-12-06**. It includes no episode title, dialogue, subtitle text, audio, video, or model files. This is a real workflow snapshot, not a public sample video or a claim of full-series acceptance.

## Current development status

The pilot has complete transcript and English subtitle artifacts across 178 episodes. The dubbing tracker contains 177 episode records: 139 marked `candidate_ready_for_review`, 35 `candidate_reused`, 2 needing shorter spoken English, and 1 with voice generation failure. One episode is absent from that tracker. These are workflow states, not final QA approvals.

See [Development status](docs/DEVELOPMENT_STATUS.md) for the evidence and limitations. Progress metadata was last updated on 2026-12-02; the files were rechecked on 2026-12-06.

## Roadmap

1. Reconcile the missing episode in the dubbing tracker and resolve the two timing issues and failed generation.
2. Complete a human listening and subtitle review for every candidate, recording fixes and approval states separately.
3. Improve consistent speaker assignment using human-confirmed diarization and scene context; evaluate visual character matching only on rights-cleared material.
4. Add repeatable checks for names, idioms, jokes, number reading, subtitle timing, and dialogue coverage.
5. Evaluate expressive delivery and voice consistency without implying that emotion control is already solved.
6. Build a one-click pipeline only after the stage handoffs and QA gates are reproducible.
7. Publish a short media demo only when all included audio, video, scripts, and voices are cleared for redistribution.

## Run and reproduce

This repository is not executable by itself. The local effort includes a Windows pyVideoTrans desktop installation for GUI experiments and separate private stage scripts, models, and project data for the pilot; none of those runtime materials are published. For upstream software information, see [pyVideoTrans](https://github.com/jianchang512/pyvideotrans) and its own documentation. Cloning this repository does not install the private pipeline.

## Privacy, safety, and licensing

- No API keys, account credentials, local configuration, proxy settings, logs, caches, model weights, or personal project paths are included.
- Original drama episodes, novel text, transcripts, subtitles, voice references, generated audio, and rendered videos remain private and are not redistributed here.
- Only use source media and voice references for which you have permission. Review the terms of each model and provider before production use.
- pyVideoTrans is an independent upstream project; its license and terms apply to that software, not to this documentation repository.
- This repository currently has **no license grant**. No reuse rights are offered until a license is added.

This portfolio is prepared for an independent developer-support application. It does not imply affiliation with, approval by, or endorsement from Grok or xAI.
