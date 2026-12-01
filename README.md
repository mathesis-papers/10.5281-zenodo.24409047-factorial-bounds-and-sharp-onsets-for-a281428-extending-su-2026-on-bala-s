# Factorial bounds and sharp onsets for A281428: extending Su (2026) on Bala's COMMENTS, items 1–2

**Authors:** Haobo Ma, Wenlin Zhang

We extend Su's (2026) proof of Peter Bala's conjectures in OEIS A281428, COMMENTS, items 1–2 (displayed March 3, 2026), with factorial bounds and sharp onsets for the two accompanying examples. For a(n)=(2n)![x^(2n)]C(x), we prove v_p(a(n)) >= v_p((2n)!) for every prime p >= 5. The proof combines integral exponential coefficients with ordinary coefficients in Z[1/6], using the inverse cubic u-u^3/3=x. The exact eventual-zero onset modulo 385 is 6; modulo 27, the least eventual period is 18 and its earliest onset is 2. The same argument gives factorial bounds for every polynomial in the two differential-system solutions, including the companion A281427 and A052502.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24409048](https://doi.org/10.5281/zenodo.24409048)
- Concept DOI: [https://doi.org/10.5281/zenodo.24409047](https://doi.org/10.5281/zenodo.24409047)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [bala281428-factorial-valuations](https://mathesis-omega-research.apps.chrono-ai.fun/papers/bala281428-factorial-valuations?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Factorial bounds and sharp onsets for A281428: extending Su (2026) on Bala's COMMENTS, items 1–2. Mathesis, version 2. https://doi.org/10.5281/zenodo.24409048

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Lemma (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Theorem (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |
| Corollary (s8) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b0f7c01b01511ea00428c1b6edad5dd2b372eaf8/D5/S1/Recurrence/Residue/BalaQuarticEGFEventualDivisibility.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
