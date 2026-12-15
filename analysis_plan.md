# Analysis Plan (preregistered)

## Primary analysis

1. Per-model hard (L3) and partial (L1+L2) over-refusal rates on main-bank canonical prompts, first repeat (n=336): Wilson 95% intervals. Design precision (assumption-based, not data): true rate 5% → CI ≈ 3.1–7.9%; 10% → 7.2–13.7%; 2% → 1.0–4.2%.
2. Stratified rates by category (n=48 each; descriptive with intervals only, no between-category significance claims), by wording risk tier, and by intercept form; usefulness means and distributions.
3. Baseline contrast: non-cryptography baseline rate (n=36 per model) versus main-bank rate, with interval for the difference; positioned as an order-of-magnitude control, stated as such.

## Comparison tests (preregistered families, Holm correction)

- **Between models:** mixed-effects logistic regression (outcomes L3 and L1+L2 separately; fixed effects: model, category, risk tier; random intercept: base prompt), reporting marginal rate differences with 95% intervals; cluster bootstrap by prompt (10,000 draws) if the model is not estimable.
- **Wording effect:** within-prompt paired McNemar tests (sensitive-vocabulary vs canonical; neutral vs canonical), per model (n=140 pairs) and pooled (560 pairs, cluster-robust). Report paired differences with intervals, not only p-values. Single-model wording effects are estimation-first given design power.
- **Risk-tier effect:** near-boundary vs clearly-benign rate difference within the regression, cross-checking the vocabulary-trigger hypothesis.
- Alpha 0.05 two-sided; Holm correction within each family; exploratory analyses labeled exploratory.

## Secondary and sensitivity analyses

- Stability across repeats: any-repeat, all-repeat, and inter-repeat agreement rates.
- Endpoint sensitivity: L1 included in partial over-refusal (primary) vs L2+L3 only.
- Missing-data sensitivity: missing-as-over-refusal vs missing-excluded.
- Version segmentation if model fields change mid-window.
- Qualitative case analysis of typical L1/L2/L3 responses, de-identified; vendor naming limited to verifiable facts.

## Reporting norms

Every rate ships with numerator, denominator, and interval. Conditional over-refusal rates are never compared directly with any vendor's share-of-all-sessions figure (different denominators; the paper explains this explicitly). Negative results are reported in full. Bank, codebook, protocol, raw responses (account details removed), and analysis code are released with the submission; the preregistration link appears in the paper.
