# Root spans in Church's table and a negative answer to the quartic question of Chatterjee, Sharma and Tiwari

**Authors:** Haobo Ma, Wenlin Zhang

Church’s exponent table (1935, p. 204) answers the first open problem of Chatterjee, Sharma and Tiwari (arXiv:2501.04999v3, §5, p. 17) negatively by ruling out the last terms 0X + 3 for monic irreducible quartics of exponent 208 over F₅. The norm restriction in Shimizu’s README (with Claude Sonnet 5.5, 9 October 2026, Results 2) excludes norms 1 and 4, whereas 3 is attainable. We refine Hou’s sufficient condition for quartic normality to a formula for the span dimension of the roots of every monic irreducible quartic over a finite field of odd order. Applying it to six scaling orbits separates Church’s 24 quartics of exponent 208 into eight 1-normal and sixteen normal quartics and gives their counts for every prescribed pair.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25636070](https://doi.org/10.5281/zenodo.25636070)
- Concept DOI: [https://doi.org/10.5281/zenodo.25636069](https://doi.org/10.5281/zenodo.25636069)
- License: CC-BY-4.0
- Version: 4
- Mathesis record: [chatterjee-sharma-tiwari-2025-quartic](https://mathesis-omega-research.apps.chrono-ai.fun/papers/chatterjee-sharma-tiwari-2025-quartic?version=4)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Root spans in Church's table and a negative answer to the quartic question of Chatterjee, Sharma and Tiwari. Mathesis, version 4. https://doi.org/10.5281/zenodo.25636070

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/feadde8997c5bcae9a56bf0d09e71c92247c3d08/D5/S3/Arith/FiniteFields/ChatterjeeSharmaTiwariQuarticRefutation.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/feadde8997c5bcae9a56bf0d09e71c92247c3d08/D5/S3/Arith/FiniteFields/ChatterjeeSharmaTiwariQuarticRefutation.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/feadde8997c5bcae9a56bf0d09e71c92247c3d08/D5/S3/Arith/FiniteFields/ChatterjeeSharmaTiwariQuarticRefutation.lean) | No public receipt |
| Proposition (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/feadde8997c5bcae9a56bf0d09e71c92247c3d08/D5/S3/Arith/FiniteFields/ChatterjeeSharmaTiwariQuarticRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
