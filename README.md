# Yanasse Part 8: Number Theory &rarr; Condensed Mathematics

A **negative-result paper** documenting the paradigm boundary between algebraic and categorical proof domains. Zero successful transfers out of 10 attempts &mdash; the first complete shutout in the Yanasse series.

> **Method.** GPU-accelerated NP-hard relational analogy (Deep Vision, running on a MacBook Air via Apple MPS) identifies structurally similar proof states across 217,133 Mathlib-extracted entries; an AI reasoning agent semantically adapts the source tactic pattern to the target theorem. The matching engine is entirely domain-independent.

## Repository contents

| File | Description |
|------|-------------|
| `yanasse_part8.tex` | Paper (LaTeX source) |
| `yanasse_part8.pdf` | Compiled paper (16 pages) |

No `proofs/` directory &mdash; all 10 transfer attempts failed.

## Results

**0 new proofs from 0 successful schema transfers out of 10 attempts (0% success rate).** All 10 schemas fail for the same fundamental reason: they require type-class instances (`CommSemiring`, `Decidable`, `LinearOrderedCommSemiring`, `CommGroupWithZero`, etc.) that categorical morphism and sheaf types in Condensed Mathematics do not carry.

| Item | Source schema | Target theorem | Failure mode |
|------|--------------|----------------|--------------|
| 70 | `ring` | `topCatAdjunction` | No `CommSemiring` on morphism types |
| 71 | `decide` | `topCatAdjunction` | No `Decidable` on categorical goals |
| 72 | `ring_nf` | `topCatAdjunction` | Same as `ring` |
| 73 | `enter` | `isDiscrete_tfae` | Expression-depth vs. type-depth mismatch |
| 74 | `norm_num` | `counit` | No numerals in categorical goals |
| 75 | `linarith` | `counit` | No `LinearOrderedCommSemiring` on `Hom` |
| 76 | `field` | `counit` | No `CommGroupWithZero` on morphism types |
| 77 | `fun_prop` | `isDiscrete_tfae` | Analysis encapsulated inside categorical abstractions |
| 78 | `exact_mod_cast` | `counit` | No `@[norm_cast]` lemmas for categorical types |
| 79 | `rw_mod_cast` | `counit` | Same as `exact_mod_cast` |

## Key findings

### Paradigm boundary

Number Theory's characteristic tactics operate on elements of algebraic structures (rings, fields, ordered semirings); Condensed Mathematics operates on morphisms in categories and sections of sheaves. These are incommensurable type universes &mdash; no amount of semantic adaptation can bridge the gap. The barrier operates at Lean 4's type-class synthesis level, before any mathematical reasoning begins.

### Target attractors

Despite 10 different schemas, the QAP matcher routes to only 3 target theorems: `topCatAdjunction` (items 70-72), `counit` (items 74-76, 78-79), and `isDiscrete_tfae` (items 73, 77). The small target pool (189 entries) forces convergence driven by scarcity rather than structural affinity.

### Comparison with Part 3

Condensed Mathematics has now received 20 transfer attempts from two source areas: Probability (Part 3, 20%) and Number Theory (Part 8, 0%). Part 3's two successes came from domain-agnostic structural combinators (`congr with`, `ext1`); Part 8's algebraic decision procedures are entirely blocked by the type-class barrier.

### Theorem solver improvements

The complete failure motivates six improvements to the Deep Vision proving pipeline:
1. **Entity count filter** on library matching (eliminate QAP false positives from small proof states)
2. **`simpa only [L] using h`** as standard rewrite rule in tactic adaptation
3. **Head/modifier decomposition** in schema prediction (group `ring`/`ring_nf` under common head)
4. **Area-aware match weighting** using z-score infrastructure
5. **Branching vs. serial architecture detection** for tactic family selection
6. **Type-class prerequisite check** before attempting transfer (would have saved all Part 8 computation)

## Cumulative series results (Parts 1-8)

| Pair | Successes / Attempts | Rate |
|------|---------------------|------|
| Prob &rarr; RepresentationTheory (Part 1) | 4/10 | 40% |
| Prob &rarr; SetTheory (Part 2) | 4/10 | 40% |
| Prob &rarr; Condensed (Part 3) | 2/10 | 20% |
| Prob &rarr; FieldTheory (Part 4) | 4/10 | 40% |
| Prob &rarr; Dynamics (Part 5) | 4/10 | 40% |
| Prob &rarr; ModelTheory (Part 6) | 5/10 | 50% |
| Prob &rarr; InformationTheory (Part 7) | 9/10 | 90% |
| **NumTh &rarr; Condensed (Part 8)** | **0/10** | **0%** |
| **Total** | **32/80** | **40%** |

34 Lean-verified new proofs across at least 15 distinct theorems in 7 areas of mathematics.

## Citation

```
Linhares, A. "Yanasse: Finding New Proofs from Deep Vision's Analogies --- Part 8:
Number Theory → Condensed Mathematics," Argolab.org Report for Dissemination, 2026.
```

## License

MIT
