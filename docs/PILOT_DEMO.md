# Privacy-scrubbed pilot demonstration

This is a real progress snapshot from a private, 178-episode Chinese comic-drama workflow, checked on 2026-12-06. It demonstrates stage coverage and the current handoff state without publishing the series title, dialogue, subtitles, audio, video, or project files.

| Workflow stage | Observed evidence |
| --- | --- |
| Speech recognition | 178 of 178 episode IDs are marked complete in the transcription progress record. |
| Chinese transcript review | Reviewed Chinese SRT files exist for 178 distinct episode IDs. |
| English localization | English SRT and structured dialogue outputs exist for 178 distinct episode IDs. |
| Voice generation and candidate tracking | 177 episodes have tracker entries: 139 candidate-ready-for-review, 35 candidate-reused, 2 timing revisions needed, and 1 generation failure. |
| Final approval | The tracker does not establish full-series final approval. One episode is absent from the voice tracker. |

## What this demonstration proves

- A long-form pilot has been processed through separate transcription, correction, localization, and voice-generation stages.
- The workflow records incomplete states and failures instead of treating every run as successful.
- Human review remains necessary at speaker, translation, voice, subtitle, and final-render checkpoints.

## What it does not prove

- It does not measure translation accuracy, ASR word error rate, speaker diarization accuracy, or voice similarity.
- It does not show that 178 final videos have passed QA or are ready for public distribution.
- It is not a sample video or a reproducible install bundle; private scripts and licensed inputs are excluded.

No UI screenshot is included: the available capture exposes local connection settings. A media demo will only be added after all included source media, dialogue, voices, and outputs are cleared for redistribution.
