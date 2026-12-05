# Conjecture on Tilting Modules for an Auslander Algebra

Lean 4 and Mathlib formalization resolving MathOverflow question 303955
(*Conjecture on tilting modules for an Auslander algebra*, posed by Tom Copeland
on June 29, 2018; <https://mathoverflow.net/questions/303955>), on Jan
Geuenich's conjecture (*Comm. Algebra* 50 (2022), no. 1, 82-95;
`arXiv:1803.10707`, Theorem 8.10 and Remark 8.12).

## Summary

For integers `1 <= i <= n`, let `Component n i` be the set of connected
components obtained from the positive Garside full-twist interval
`[1, Delta_n^2]` in the `n`-strand positive Artin braid monoid `B_n^+` by
identifying equivalent positive braid words and retaining left-multiplication
edges by all standard generators `sigma_j` with `j != i`. By Geuenich's Theorem
8.10 (cited as representation-theoretic background and not re-formalized here),
`|Component n i|` counts isomorphism classes of `i`-th indecomposable summands
of tilting modules over the Auslander algebra of `K[x]/(x^n)` when `K` is
algebraically closed. `Mathoverflow303955.lean` proves:

- **Garside normal form and parabolic component minima on `[1, Delta_n^r]`**:
  `B_n^+` is left- and right-cancellative (`braid_cancellative`), the divisor
  interval `[1, Delta_n^r]` corresponds bijectively to length-`r` left-greedy
  chains in `S_n` (`twistBraid_equiv_greedyChain`), and for every finite color
  set `I` the `I`-avoiding components correspond bijectively to `I`-filtered
  left-greedy chains (`twistComponent_equiv_filtered`,
  `component_equiv_normalPair`), with Dynkin symmetry `Component n i equiv
  Component n (n - i)` for `1 <= i < n` (`component_symm_equiv`).
- **Binomial-Eulerian component count**: for all `1 <= i <= n`,
  `Nat.card (Component n i) = sum_{m=1}^n C(n, m) * A(m, i - 1)` (OEIS
  `A046802`), where `A(m, d)` counts permutations of `Fin m` with `d` descents,
  yielding `Nonempty (Component n i equiv Fin (binomialEulerian n i))`
  (`component_card_eq_binomialEulerian`, `mathoverflow_303955`).
- **Gamma-positivity, closed forms, and last-block recurrence**: the full
  coefficients `p_{n, i}` (`p_{n, 0} = 1`) satisfy the nonnegative
  derangement-based `gamma`-expansion, symmetry, and unimodality
  (`binomEulerianCoeff_gamma_expansion`,
  `binomEulerianCoeff_symm_and_unimodal`, `component_card_unimodal`), row sum
  `sum_{i=1}^n |Component n i| = sum_{k=0}^{n-1} n! / k!` (OEIS
  `A000522(n) - 1`; `sum_component_card_eq_arrangements`), a single-sum
  `i`-term alternating formula and boundary evaluations `p_{n, 1} = 2^n - 1`,
  `p_{n, 2} = 3^n - (n + 2) * 2^{n - 1}`, `p_{n, n} = 1`
  (`eulerian_and_component_alternating`, `component_card_boundary_and_second`),
  and the positive last-block recurrence
  (`binomEulerianCoeff_last_block_recurrence`).
- **Higher-twist shift law and Dehornoy tail bridge**: for `p^{(r)}_{n, i} =
  |TwistComponent(n, r, {i})|`, `p^{(1)}_{n, i} = C(n, i)`,
  `p^{(r+1)}_{n, 1} = sum_{i=1}^n p^{(r)}_{n, i}` (so `p^{(3)}_{n, 1} =
  sum_{k=0}^{n-1} n! / k!` and `p^{(r)}_{n, 1} >= 2^r` for `n >= 3`), and
  `p^{(r)}_{n, i} = b_{n, r+1}(x)` for every `x` in `S_n` whose left descent
  set omits only `i - 1`, evaluating all degree-`3` two-part left-greedy tail
  counts `b_{n, 3}(x)` in Dehornoy's sense (`twistComponentCount_small_and_symm`,
  `twistComponentCount_shift_one`,
  `twistComponentCount_eq_dehornoyTailCount`).

## Layout

- `Mathoverflow303955.lean`: self-contained definitions and proofs (no `sorry`,
  standard axioms `propext`, `Classical.choice`, `Quot.sound`).
- `Challenge.lean`, `Solution.lean`, `comparator.json`: standalone theorem
  interface and kernel verification configuration for the 17 exported theorems.
- `paper/mathoverflow_303955.tex`, `paper/mathoverflow_303955.pdf`: companion
  mathematical exposition.
- `formalization.yaml`: Palomar `v0.4` formalization metadata
  (<https://submit.palomar-registry.org/>).

## Building

Requires Lean `v4.35.0-rc2` (`lean-toolchain`):

```sh
lake exe cache get
lake build
```

## License

Apache-2.0 (`LICENSE`).
