# PC-9122 · Searches, intermediate arguments and numerical checks

These [16 additional tool records](research-steps.json) were produced on 26 December 2026 UTC. They complement the [existing drafting calls](session.json). The stream labels distinguish concurrent work. Each record contains the original call and return times, an input excerpt and a corresponding output excerpt. For searches the outputs are limited to selected source links. For file reads they are the indicated parts of intermediate drafts. Some commands use helpers from the original environment.

| Stage | Records | What can be checked |
|---|---|---|
| Inputs | primary.2142, primary.2170 and clocks.1504 | Searches on multiple interfaces and the two-curve Green function, and a lookup in the multiple-interface paper. |
| Four ends | waves.1617, waves.1620, spins.1623 | The symbolic attempt for the determinant identity, the initial short-step argument and the two harmonic bounds. The output of waves.1620 was truncated by the interface. The gap remains marked. |
| Geometric comparison | primary.2188, primary.2198 and primary.2207 | Search for arm coupling, the double-flower construction and full-plane limits. |
| Matrix signs | waves.1641 | The numerical probe of the inverse used in the many-end argument. |
| Iteration | waves.1642 and waves.1668 | The early iteration before the survival correction in primary.2222, and the intermediate-domain construction before the change of annulus in primary.2298. |
| Power error | waves.1684, spins.1742, spins.1755 and waves.1720 | Search for quantitative input, checks of exposed boundary data, target comparisons and a coupling block. |

**Failed symbolic attempt.** The call at 20:02:32 failed at import because SymPy was unavailable. It produced no algebraic verification. The identity used in the proof is [(P11)](../primitive.md).

**Numerical probe.** The call at 20:13:23 used seed 3478, with 100 interlaced samples in each size from 1 through 19. For the inverse of the identity plus the Cauchy matrix it tested the diagonal against one half, the signs and upper bound above the diagonal, and skew symmetry off the diagonal, using the tolerances in the call. Its recorded output was `all ok`. The [analytic argument](../many.md) gives the signs and identities. The experiment alone gives no uniform estimate.

These are selected original records of tool activity, including returns during development. Some excerpts use superseded notation or preliminary claims. The [submitted files](https://github.com/JD-AI-Research-Labs/physics-commons-pc9122/tree/3587494e37c1687dfe1cba0019c66a35c309a3a5) take precedence. No missing output has been reconstructed. Private messages, unrelated work and administrative activity are excluded.
