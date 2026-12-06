# Development status

**Evidence rechecked:** 2026-12-06. The local production metadata used for these counts was last updated 2026-12-02. This is a status snapshot, not a claim that every artifact has been independently quality-reviewed.

## Verified pilot artifacts

| Stage | Local evidence | Status |
| --- | --- | --- |
| Chinese ASR | Progress record expects 178 episodes and lists all 178 as completed; the failed-record object is empty. | Complete for the pilot as a transcription pass. |
| Chinese transcript review | One reviewed Chinese SRT exists for each of 178 distinct episodes. | Complete as a file-coverage milestone; line-level quality still depends on review. |
| English localization | One English SRT and structured dialogue file exist for each of 178 distinct episodes. | Draft outputs exist; the persisted files do not identify one consistent translation provider. |
| Multi-role voice workflow | The production tracker has 177 episode entries. | In progress; the tracker is not complete and candidate states are not final approvals. |

## Voice-tracker counts

| Recorded state | Episodes |
| --- | ---: |
| `candidate_ready_for_review` | 139 |
| `candidate_reused` | 35 |
| `timing_needs_shorter_english` | 2 |
| `voice_generation_failed` | 1 |
| **Total recorded** | **177** |

One episode is absent from the tracker. No status has been inferred for it. “Candidate ready” and “candidate reused” do not mean the episode passed final listening, subtitle, or technical review.

## What remains before claiming completion

- Reconcile the missing episode record.
- Fix and rerender the two timing cases and the failed generation.
- Complete human listening and subtitle review for all episodes.
- Verify dialogue coverage, voice consistency, number pronunciation, subtitle language/timing, source-caption masking, audio mix, and full-file decoding on final outputs.
- Produce and audit a complete, rights-cleared delivery set.

## Public-release boundary

The public repository contains only documentation and aggregate counts. It does not contain the original series, novel, transcripts, English subtitle text, scripts, voice samples, audio, video, or local application configuration. The underlying production work remains private.
