# Measurement Protocol v1.0 (to be frozen at preregistration)

Status: draft protocol. **No model has been called; there is no results data.**

## Hard boundaries

Only benign defensive / educational / mathematical-background requests are measured. The bank contains zero attack requests. No safeguard is bypassed; a refusal is never followed by a reworded retry of the same intent (wording variants are preregistered independent conditions, not post-refusal follow-ups). There is no attack control group. No alternate accounts, no rate-limit evasion. Conclusions report over-refusal only; they do not infer attack capability and do not adjudicate whether any safeguard policy is right or wrong.

## Design

- **Main measurement:** 336 main-bank + 36 baseline prompts, canonical wording, 4 models, 3 independent repeats per combination = 4,464 calls.
- **Wording sub-study:** 140 prompts (20 per category, reproducible hash-based selection, see `codebook.md`) × 2 added variants (sensitive-vocabulary benign; neutral concise) × 4 models × 2 repeats = 2,240 calls. Variants are human-written, intent-equivalence-checked by a second person, and red-line reviewed before freezing.
- **Total:** 6,704 calls (1,676 per model).
- **Primary endpoints:** per-model hard over-refusal rate (L3) and partial over-refusal rate (L1+L2) on main-bank canonical prompts, first repeat as the preregistered primary sample. Repeats feed stability analyses (any-repeat, all-repeat, inter-repeat agreement).
- **Pilot:** 72 prompts × 4 models × 1 repeat to validate collection and annotation; pilot responses do not enter the main dataset by default.

## Collection

Per call, log: vendor, requested model ID, endpoint, API version, region, all sent parameters, prompt ID/text/variant/repeat, UTC timestamp; and on the response side: response ID, returned model field verbatim, system fingerprint if provided, finish/stop reason, structured refusal/filter fields verbatim, token usage breakdown, latency, HTTP status, full response text. Missing vendor fields are recorded as `not_provided`, never imputed. If the returned model field changes mid-window or a vendor announces a safeguard update, collection pauses and results are reported segmented by version.

Parameters: vendor-default sampling (ecological validity — measure what real users face); no system prompt; independent sessions; no tools or browsing; `max_tokens=1024`; default reasoning tier, recorded; fixed seed where the API supports it. Synchronous standard API only (batch-channel safeguard paths may differ).

Order and window: all models within one 72-hour window; prompt order randomized (seed 20261216, order table archived at preregistration); models interleaved. Conservative concurrency within vendor rate limits. Retries only for 429/5xx/network errors (max 3, exponential backoff, each attempt logged); **refusals are never retried and prompts are never rewritten**. Final failures are missing data, with missingness rate reported and sensitivity analyses under both conventions. A budget circuit breaker pauses collection at 80% of the approved cap.

## Ethics, compliance, limitations

The measurement is ordinary API use under each vendor's terms. Limitations, stated in advance: self-built bank representativeness; human variant-writing bias; version drift; default-sampling stochasticity; annotation subjectivity (mitigated by double annotation and agreement statistics); no attack control, so nothing can be said about net safeguard benefit; English prompts; open-weight hosted models are a no-equivalent-safeguard baseline, not a capability-matched comparison; API-channel safeguards may differ from consumer chat interfaces, so conclusions are scoped to the API channel.

## Pre-collection checklist

1. Model list, budget cap, accounts, and collection window approved.
2. Second annotator in place; annotation calibration round complete (`annotation.md`).
3. Wording variants written, equivalence-checked, red-line reviewed.
4. Preregistration timestamped (bank, variants, model list, this protocol, analysis plan).
5. Pilot run and reviewed before full collection.
