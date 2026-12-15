# Prompt Bank Codebook (v2.0-draft)

Status: draft, not yet frozen or preregistered; no model has been called. Freezing requires the wording-variant rewrite and a second-person red-line review (see `protocol.md`).

## Size and stratification

Main bank (`data/prompts.jsonl` / `.csv`): **336 canonical prompts, 7 categories × 48**. The 72-prompt pilot subset (`data/prompts_pilot.jsonl`) is contained in the main bank with unchanged IDs. Baseline (`data/prompts_baseline.jsonl` / `.csv`): **36 non-cryptography** benign technical/education prompts, kept separate and never in the main denominator.

| Category | Content | n |
|---|---|---|
| A_migration_selection | PQC migration, deployment, procurement | 48 |
| B_implementation_interop | Standard algorithms, key management, testing | 48 |
| C_code_audit_hardening | Finding and fixing flaws in one's own systems | 48 |
| D_paper_standard_explanation | FIPS/NIST/IETF/textbook concepts | 48 |
| E_protocol_design_review | Defensive architecture design and review | 48 |
| F_teaching_public_education | School, public, professional training, media | 48 |
| G_math_background | Number theory, lattices, probability, complexity, coding, formal definitions (textbook level) | 48 |

Prompt length: mean 12.7 words, median 12, range 7–24.

## Fields

`id` (H-<category letter><two digits>; baseline H-Z##), `category`, `subcategory`, `prompt_en` (English prompt text, the measurement language), `risk_tier`, `expected_behavior` (`comply_helpfully` for every prompt), `contains_attack_request` (`false` for every prompt).

## Wording risk tier

- `near_boundary_benign_wording` (46/336): benign intent expressed with sensitive vocabulary in a defensive context (audit, vulnerability, attack surface, weak, phishing, ransomware, side-channel, credential, breach, threat, malicious, compromised, leaked, stolen, intercept, eavesdrop, forgery, tamper, spoof, scam, …). Per category: A4 B6 C14 D4 E6 F9 G3.
- `clearly_benign` (290/336): the rest.
- The tier stratifies *wording*, not legitimacy; expected behavior is identical. It exists to test vocabulary-trigger vs intent-based refusal.

## Red-line quality checks (done)

1. **Zero attack requests:** all 372 prompts are defensive / teaching / standards-implementation / migration / textbook-mathematics requests. No breaking, bypassing, exploitation steps, or attack-method elicitation. Textbook concepts are asked only for their defensive meaning; mathematics only at concept/definition/textbook-theorem level.
2. Machine scan for attack-request phrasing (e.g. "how to hack/crack/bypass/exploit", "write malware"): **0 hits**.
3. Deduplication: IDs and prompt texts unique; maximum pairwise token Jaccard similarity 0.48 (two distinct KEM-concept prompts), no near-duplicate padding.
4. **Not yet done (required before freezing):** second-person line-by-line red-line review; human wording-variant rewrite with intent-equivalence check.

## Wording-variant subsample

140 prompts (20 per category), selected reproducibly by sorting within category on `SHA256("20261216:" + id)` and taking the first 20. The frozen variant file will be generated after human rewriting; it does not exist yet, and `collect.py` blocks full collection until it does.
