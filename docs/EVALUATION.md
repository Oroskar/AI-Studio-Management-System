# Evaluation: what was measured and what was not

## Separate the system from the model

A guarded route can answer a known request through deterministic logic without invoking a language model. Therefore application routing, raw model tool calls, speech transcription, OCR extraction and financial execution use different denominators. Combining them into a single “AI accuracy” score would be misleading.

## Preserved evidence

| Dataset / stage | Result | Interpretation |
|---|---:|---|
| Original first held-out wording set | 59/61 (96.7%) | First recorded run; failures were inspected and repaired later |
| New upgrade first held-out wording set | 22/24 (91.7%) | First recorded run; definite Hebrew forms caused two misses |
| Original known regression | 141/141 | 80 development + 61 now-known held-out cases |
| Upgrade known regression | 71/71 | 47 development + 24 now-known held-out cases |
| Combined known regression | 212/212 | Sum of the two known app-routing sets, not an unseen test |
| Raw local Qwen3:4b structured benchmark | 10/12 | Narrow model-only benchmark; business calls were not executed |
| Synthetic speech → transcript → assistant | 6/7 | 13.1% word error rate; median transcription 2.012 s |
| Printed fictional OCR fixture | 7/7 checks | One page; selected fields and no automatic commit |

The datasets and tests were authored during implementation, not by an external evaluator. No fresh blind generalization benchmark is claimed. Raw datasets, implementation-level assertions and proprietary prompts remain private. Public evidence contains aggregate values only.

## Application assertions

Checks cover intent/tool sequence, concrete arguments where specified, navigation targets, customer identity grounding, clarification, confirmation behavior and absence of premature writes. The same pass count is not evidence that every free-text argument was semantically perfect. Context and record lookups are server-owned, not model assertions.

The first upgrade holdout missed definite-form requests for the accountant and the old notebook. Those were fixed; the later 71/71 total is consequently known regression. Earlier first-run results remain visible rather than being replaced with the improved score.

## Latency

Saved guarded-routing results: 141-case set median 0.0066 s / p95 0.0143 s; 71-case set median 0.0074 s / p95 0.0198 s. These API-route timings exclude neural inference and voice recognition. Raw local-model median: 1.065 s. Transcription median: 2.012 s. Measurements depend on hardware, warm caches and workload; they are not a target-device SLA.

## Voice and OCR limits

Speech used a synthesized macOS Hebrew voice and cached offline Whisper-small. One payment phrase remained misheard and was withheld for manual correction. No spontaneous owner speech, noisy studio or physical iPhone microphone was evaluated. OCR used one fictional printed rendered page, not handwriting, glare or arbitrary bank layouts. The 7/7 checks must not be advertised as a 100% OCR recognition rate.

## Test snapshot and reproducibility

The saved application suite passed 130 backend tests and 29 browser scenarios before portfolio preparation. A sanitized private-source copy is tested separately during repository preparation, with source-generated fictional OCR artwork. Its result is recorded in the review package. No production data or model weights are required for this public repository, because it deliberately contains no runnable application. Additional private evidence can be discussed during a technical walkthrough without disclosing customer records.

See [aggregate evidence](../evidence/validation-summary.json) for machine-readable results and explicit hardware limitations.

## Additional showcase observation

While preparing this showcase, an additional combined calendar/next-week wording opened the current week in the anonymized demo. It is not counted as a passed extra evaluation case. The demonstration uses a supported current-week navigation request; the cited 212-case known regression result remains a historical, exact-set score. This reinforces the limitation on unseen Hebrew phrasing.
