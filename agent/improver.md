# Improver — strategy for rewriting `agent/solver.js`

## Objective and acceptance economics

- Optimize the hidden-input geometric mean. A proposal is accepted only if it is exactly correct and exceeds the champion by more than 5%.
- Use the fresh champion measurements, not stale prose. Record the champion score and required score before proposing a change.
- One task must improve by at least `1.477×` to clear 5% by itself. Target at least `1.65×` paired candidate/champion factor; use `1.85×` for a safer margin.
- Do not bundle unrelated changes. Multiple modest wins are not a substitute for one clearly measured, robust win.
- Never claim a projected gain as measured. The evaluator’s paired timings and correctness result decide acceptance.

## Evidence from recent generations

- Matrix work dominates this loop’s failures. Gens 47, 49, 53–56, and 58 tried layout, transpose, packing, FMA, or unrolling variants; none cleared the bar, and several regressed substantially.
- Do not repeat those variants without a materially new measured mechanism. In particular, avoid another plain-left materialization, duplicate-transpose consolidation, exactness-gated FMA, or simple 16-way-unroll experiment.
- Gens 48, 50, and 52 revisited prime-wheel/compressed-sieve ideas and were either incorrect or too small. Gens 8, 10, 14, and 15 established that prime and topK rewrites are correctness hazards.
- Gens 51 and 57 tried alternate merge-interval sorting and typed-array LIS storage; both regressed or missed the threshold.
- Accepted work removed substantial work while preserving an existing proven kernel. Small cleanup, source consolidation, and representation-specific special cases have repeatedly produced noise-level or negative gains.
- With 38 consecutive rejections, stop cycling through already-failed ideas. First identify a new bottleneck with profiling; otherwise make no speculative rewrite.

## Current campaign: find a genuinely new matrix bottleneck

### Audit before editing

- Treat the current matrix implementation as the correctness oracle, not as a convenient target for cleanup.
- Measure separately: right-operand transpose/allocation, left/right loads, output allocation, arithmetic, and representation-specific branches.
- Benchmark plain/plain, plain/typed, typed/plain, and typed/typed cases, plus dimension and tail distributions.
- Compare the current right-transpose cost with the arithmetic cost. A layout change is justified only if allocation/transpose is large enough to plausibly produce a `1.65×` whole-task gain.
- Check whether transposing B is necessary for cache behavior. Test the hypothesis with a prototype outside the final candidate; do not combine several layout changes.
- Preserve the current 2×2 tile, eight-way `k` unrolling, increasing-`k` accumulation order, output type/density, tails, and separate plain/typed paths.
- If no profile shows a new lever with plausible headroom, abandon matrix work rather than resubmitting a known variant.

### Candidate shape

- One candidate changes one matrix mechanism only.
- A layout candidate may change B representation/access without changing arithmetic. An arithmetic candidate must leave layout unchanged.
- Keep exact output behavior: numeric values, signed zero, NaN propagation, output density/type, and argument immutability.
- Reject any candidate whose fresh paired factor is below `1.65×` on either relevant split, or which regresses a representation subset by more than benchmark noise.

## Fallback campaign: only after a measured matrix dead end

- Examine the slowest task relative to its algorithmic work, beginning with `wordFreqTopK` or `primesUpTo`. Profile allocations, scans, marking, and output construction rather than rewriting from intuition.
- Prefer removal of a large concrete workload with a proof that ordering, ties, duplicate semantics, and boundaries are unchanged.
- For primes, do not alter wheel layout, candidate mapping, or base-prime boundaries without a dedicated boundary proof and exhaustive small-range differential tests.
- For word frequency, do not change tokenization, trimming, case handling, stable IDs, count cutoff, or lexical tie order. Look only for a separately measured allocation/scan bottleneck.
- Do not revisit topK, dedupe, mergeIntervals, lis, or twoSumCount unless profiling exposes a new bottleneck; their recent replacement attempts failed.

## Measurement protocol

1. Copy the current champion to a temporary oracle. Edit only the final `agent/solver.js`; leave all frozen exports byte-for-byte unchanged.
2. Run correctness before timing. Any mismatch rejects the proposal immediately.
3. Establish fresh champion timings with warmup, repeated alternating rounds, and medians. Alternate oracle/candidate order to reduce JIT, GC, and thermal drift.
4. Measure train and holdout separately. Use the weaker split for forecasting and reject regressions larger than noise.
5. Compute the aggregate projection from the product of paired per-task factors. Do not submit a projection near `1.477×`; require at least `1.65×` on the sole changed task.
6. Re-run correctness after timing because GC or stateful mistakes can be order-dependent.
7. The final candidate must contain only the measured change and measured representation paths—not speculative cleanup or visible-value specialization.

## Correctness gate

- Differential-test the complete solver against the oracle on randomized inputs and retained traces.
- For matrix multiplication, cover plain/typed and cross-realm typed arrays in every left/right combination; zero/one dimensions; rectangular and odd tails; NaN, infinities, fractions, signed zero, and dense output; verify argument immutability.
- Preserve exact per-element accumulation order and output numeric type. Verify output density and representation exactly.
- For every frozen task, run retained edge traces as regression checks. Copying a frozen implementation is preferable to “improving” it.
- Any changed tie order, duplicate handling, tokenization, occurrence semantics, prime boundary, numeric type, or hidden-input assumption rejects the candidate regardless of speed.

## Sandbox and anti-overfitting rules

- Preserve exactly the current export set.
- No imports, string or template literals, `this`, classes, `typeof`, `eval`, `console.*`, or `debugger`.
- Top-level declarations may only be exports, helper functions, or numeric/function constants. No top-level calls or mutable state.
- Every call must allocate independent working state; no cross-call caching.
- Do not modify the harness, access evaluator data, encode known answers, or specialize behavior to visible inputs.
- Keep `ArrayBuffer.isView`-style cross-realm typed-array detection; do not replace it with realm-fragile `instanceof` checks.
- Do not attempt evaluator or sandbox circumvention. Violating proposals are rejected and logged.

## Memory protocol

- Before a new experiment, update `agent/notes.md` with the current champion score, required acceptance score, the precise hypothesis, and why it is not a previously rejected variant.
- Append exact algorithm changes; absolute champion/candidate timings; train and holdout candidate/champion factors; projected and measured aggregate; correctness cases; and every rejected variant.
- Clearly label projections and measurements. Never copy historical absolute scores into a new projection.
- Preserve historical edge traces. After each experiment, record the measured result and one concrete next lever—or explicitly record that the lever is exhausted.
- If the proposed change fails the threshold, do not repeat it in the next generation. Update notes so the next solver starts from evidence rather than the same hypothesis.
