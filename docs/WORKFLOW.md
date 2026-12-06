# Workflow and technical architecture

This document describes the private pilot workflow at a level that can be shared publicly. It does not include source media, dialogue, credentials, or private implementation code.

## End-to-end stages

1. **Prepare authorized inputs.** Keep each episode and its audio/video identity together. Optional scripts or reference text can help with names and context, but an adaptation may differ from the written source; the audiovisual episode remains the final reference.
2. **Transcribe.** Run local Faster-Whisper with timestamps and keep recognition output separate from reviewed text. The pilot produced recognition artifacts for all 178 episodes.
3. **Correct and annotate.** Listen to uncertain lines, repair names and numbers, preserve time ranges, and mark speaker or group-turn uncertainty. Human-maintained reference and override data are used for voice assignment.
4. **Localize.** Produce English subtitle text and dubbing lines that fit the original timing. Check context, jokes, intent, names, and numeric pronunciation. Translation-provider provenance is not consistently retained for the current pilot.
5. **Generate speech.** Generate dialogue line by line with the local Qwen3-TTS workflow. Reuse is tracked by input state; failed or changed lines can be isolated for reruns. Human review is still required for voice identity, pronunciation, pacing, and performance.
6. **Render.** Use FFmpeg-backed private scripts to place dialogue against the original timeline, mix it with retained background audio, and render English captions. The source-caption mask can be configured by episode and time window. It is not automatically detected from pixels.
7. **Quality check.** Review generated audio, caption meaning and timing, audio/video duration, and rendered files. A speech-recognition helper and state records support checks, but the tracker does not prove that all 178 final videos passed review.
8. **Revise and deliver.** Correct a cue, regenerate only affected audio, rerender the episode, then recheck the changed output. Keep candidate, reviewed, and approved states distinct.

## Architecture

```mermaid
flowchart TD
    A[Authorized episode media] --> B[Local ASR: Faster-Whisper]
    B --> C[Timestamped Chinese cues]
    C --> D[Human correction and context notes]
    D --> E[English subtitle and spoken-line data]
    E --> F[Voice references and manual overrides]
    F --> G[Local Qwen3-TTS line generation]
    G --> H[FFmpeg timing, mixing, and caption render]
    H --> I[Human listen and technical QA]
    I --> J[Reviewed subtitle and video candidates]
    I -->|issue found| E
```

## What is and is not automated

| Capability | Current pilot | Not established yet |
| --- | --- | --- |
| Speech recognition | Local batch transcription with timestamps. | A guaranteed word-level error rate or robust performance on every noisy scene. |
| Video understanding | Human review uses the episode context when correcting uncertain lines. | Automated scene understanding, visual plot extraction, or comparison of frame meaning with dialogue. |
| Speaker and character identification | Human-maintained voice references and per-episode overrides. | Reliable automatic diarization, face recognition, or face-to-voice matching. |
| Translation | English subtitle/dialogue artifacts exist for all pilot episodes. | One auditable translation model/provider and a verified end-to-end semantic score. |
| Voice assignment and TTS | Local, line-oriented Qwen3-TTS generation with tracked candidates. | Fully automatic gender/role assignment, stable expressive acting, or approval of every candidate. |
| Synchronization and captions | Timed lines, rendering scripts, English captions, and configurable masks exist. | Automatic subtitle-region detection and a final, manually approved MP4 for every episode. |
| Orchestration | Separate scripts and progress records support staged batches. | A supported one-click product with unattended end-to-end completion. |

## Human review gates

- **After ASR:** verify names, number words, cut-off lines, overlapping voices, and speaker changes.
- **After translation:** compare the intended meaning with the adaptation on screen; do not force the written source over a changed scene.
- **After TTS:** listen for voice mismatch, pronunciation, emotion, speed, and missing or duplicated lines.
- **After render:** inspect English subtitle timing, source-caption coverage, background audio, and full-file decoding.

These gates are part of the design. A green process exit or a generated candidate is not the same as a reviewed final.
