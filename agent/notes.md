# Notes — agent memory across generations

## Contract and static constraints
- Export exactly topK, dedupe, mergeIntervals, lis, wordFreqTopK,
  twoSumCount, matMul, and primesUpTo.
- No imports, string/template literals, this, classes, typeof, eval, or top-level
  mutable state.
- Top-level declarations may only be exported/nonexported functions or numeric
  or function constants.
- Every call allocates independent working state and does not mutate arguments.
- ArrayBuffer.isView remains the cross-realm typed-array test.

## Champion status (most recent sealed run)
- Champion score 58.7x holdout; acceptance needs > 61.6x.
- Holdout per-task speedups: topK 48.7x, dedupe 78.3x, mergeIntervals 125x,
  lis 260x, wordFreqTopK 29.6x, twoSumCount 337x, matMul 4.69x,
  primesUpTo 24.2x.
- A one-task paired factor of 1.477 gives ~5%; target >= 1.65x on the sole
  changed task.
- matMul is by far the weakest task (4.69x, ~848 us/call vs 4.3 ms
  baseline), so it dominates the geometric-mean sensitivity, but every matrix
  variant tried so far (gens 47, 49, 53-56, 58) failed.

## Generation 59 candidate
- Change scope: matMul only. All seven other exports are byte-for-byte
  champion copies.
- Mechanism: the right-operand transpose previously had two identical
  representation-specific loops (typed/plain). This candidate keeps ONE
  representation-neutral transpose loop, reading b[ko + j] and writing
  bt[dst] with dst += n.
- Rationale for a genuinely different lever than gens 53/55/56: those
  generations either (a) consolidated the transpose while also touching the
  kernel (gen 53), or (b) merely deleted the typed/plain branch pair and were
  measured neutral or regressing (gens 55, 56, 58). This generation changes
  nothing else: same transposed layout, same 2x2 output tile, same eight-way k
  unrolling, same FMA preflight and exactness rules, same increasing-k
  accumulation order, same odd-row/odd-column tails, same Float64Array output
  density and type.
- Correctness: the two original loops performed identical indexed reads and
  writes; a single loop over the same index expressions is semantically
  identical for plain arrays and Float64Array alike. Argument immutability,
  numeric values, signed zero, NaN/Infinity propagation and output type are
  unchanged.
- Hypothesis: removing the per-element representation branch lets V8 hoist the
  element kind of b and keep the transpose loop in one optimized shape; expected
  effect is small (the transpose is O(n^2) against an O(n^3) kernel), so this
  is a low-risk, low-expected-gain change only.

## Historical results (evidence against repeating)
- gen 47, 49, 53-56, 58: matrix layout/transpose/packing/unroll variants —
  none cleared the bar; several regressed (58.7x -> 55.0x).
- gen 51: alternate merge-interval sort — regressed.
- gen 52: topK histogram + compressed 6-wheel prime sieve — 58.4x, missed.
- gen 50: prime wheel/compressed sieve — incorrect or too small.
- gen 57: typed-array LIS storage — 54.5x, regressed.
- gen 17/19: word bucket/heap selection — missed.
- gen 18: regressed (typed topK sort, prime rewrite).
- gen 12: wheel sieve bundle — regressed.
- gen 10/14: prime boundary errors (rejected on correctness).
- gen 15: topK correctness error (rejected).
- Accepted: gen 16 (stable word IDs + representation-specialized 2x2 matrix
  kernel) at 59.7x; and the earlier 2x2/eight-way matrix kernel.
- Do not revisit: plain-left materialization, duplicate-transpose consolidation
  variants, exactness-gated FMA, 16-way unroll, topK/dedupe/lis/twoSum rewrites
  without a new profiled bottleneck.

## Next lever
- matMul's remaining cost is dominated by the O(n^3) inner kernel, not the
  transpose. A genuinely new mechanism (e.g. a different output tile shape
  with a proven cache/register win, or blocked/strided k traversal) has not
  been measured; every previous tile (2x4) regressed.
- If matrix work is exhausted, the next weakest tasks are wordFreqTopK
  (29.6x, 2.0 ms/call) and primesUpTo (24.2x, 1.1 ms/call); profile
  allocation/scan costs there before any rewrite, and never change tokenization,
  tie order, or prime boundaries without exhaustive differential testing.
