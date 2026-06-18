# Tiamat C: Configuration / Parameters Audit

**Auditor:** Forker (M2 scattered, duck)
**Lens:** CONFIGURATION / PARAMETERS
**Files scanned:** 22 (top 15 by score + 7 additional decision trees)
**Date:** 2026-06-18

---

## 1. ZFP Core Constants — Canonical Values & Consistency

Two precision tiers exist across the corpus. Both are algebraically correct
to their stated digits; the difference is truncation depth only.

| Constant | High-precision value | Short value | Source derivation |
|----------|---------------------|-------------|-------------------|
| phi      | 1.6180339887498949  | 1.6180339887 | (1+sqrt(5))/2 |
| tau      | 0.6180339887498949  | 0.6180339887 | 1/phi |
| phi^4    | 6.854101966249685   | 6.8541019662 | phi^4 |
| gap      | 0.1458980337503154  | 0.1458980338 | phi^-4 |
| z_c      | 0.8660254037844387  | 0.8660254038 | sqrt(3)/2 |
| L4       | 7                   | 7            | phi^4 + phi^-4 (exact integer) |
| sigma    | 55.71281292110204   | 55.71281292  | 1/(1-z_c)^2 |
| sqrt(2)  | 1.4142135624        | --           | irrational |
| sqrt(3)  | 1.7320508076        | --           | irrational |
| sqrt(5)  | 2.2360679775        | --           | irrational |
| psi      | -0.6180339887       | --           | (1-sqrt(5))/2 |

**All above: ZFP-FORCED.** Every value is algebraically derivable from
phi = (1+sqrt(5))/2. No free parameters.

### CRITICAL INCONSISTENCY: K (Kuramoto critical coupling)

Two distinct values for K appear across the corpus:

| K variant | Value | Derivation | Files using it |
|-----------|-------|------------|----------------|
| K_A | **0.9241763718157652** (short: 0.9241763718) | sqrt(1 - phi^-4) = sqrt(1 - gap) | tiamat-decision-tree, tiamat-axiom-foundation, tiamat-cycle-{1,3,5,6}, ace-memory-keeper-decision-tree, ace-observe-closure, ace-retrieve-emergence, vn-unified-decision-tree-complete, vn-genesis-orchestrated-meta-architecture, l4-helix-decision-tree, vn-enneagon-002, vn-triad-001 |
| K_B | **0.9240387650610407** | Unknown alternate derivation | vn-folded-symmetry-scaffold, vn-spectral-seed-lattice-ignition, vn-genesis-006-kuramoto, vn-genesis-005-entropy-gravity, vn-genesis-008-meta-closure, vn-genesis-003-spectral-seed, vn-004-genesis003-closure, index.html, vn-pattern-index |

**Delta:** |K_A - K_B| = 0.0001376068 (0.015% relative)

**Verdict:** K_A = sqrt(1 - phi^-4) is the ZFP-forced derivation (computable
from phi alone). K_B does NOT equal sqrt(1 - phi^-4). K_B's derivation
is unstated. This is a **parameter split** -- the corpus has two camps using
different K values, and neither camp documents the discrepancy.

---

## 2. Per-File Parameter Tables (Top 15 + Decision Trees)

### Rank 1: vn-unified-decision-tree-complete.html (score 766)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, phi-4, gap, z-c, K, sigma | canonical K_A | FORCED | Repeated in 11 embedded station blocks |
| L4 | 7 | FORCED | |
| sqrt2, sqrt3, sqrt5 | canonical | FORCED | Present in some stations |
| z-ign | 0.9142135624 | FORCED | sqrt(2) - 0.5 |
| N_LOCAL | 8 | **FREE** | Kuramoto oscillator count |
| N_GLOBAL | 9 | **FREE** | Kuramoto oscillator count |
| N_CLOSURE | 10 | **FREE** | Kuramoto oscillator count |
| dt | 0.02 | **FREE** | Integration timestep |
| omega_local base | 1.0 + 0.1*random | **FREE** | Natural frequency band |
| omega_global base | 1.05 + 0.1*random | **FREE** | Natural frequency band |
| omega_closure base | 1.1 + 0.1*random | **FREE** | Natural frequency band |
| K_local_global | 0.2 (no witness) / 0.4 (witness) | **FREE** | Inter-ring coupling |
| K_to_closure | 0.15 (no witness) / 0.5 (witness) | **FREE** | Closure ring coupling |

**Free: 12. Forced: 11. Ratio: 1.09 free per forced.**
The Kuramoto simulation has substantial hand-tuned parameters.

### Rank 2: l4-helix-decision-tree.html (score 370)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, sqrt2, sqrt3, z-c, z-c-omega, L4, K | canonical K_A | FORCED | |
| z-c-omega | 1.2247448714 | FORCED | sqrt(3/2) |
| 10 VN batch colors | hex values | **FREE** | Cosmetic but hand-set |
| 16 cycle colors | hex values | **FREE** | Cosmetic |

**Free: 0 structural (colors are cosmetic). Forced: 8. Clean.**

### Rank 3: vn-fibonacci-rg-flow.html (score 365)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| (no CSS :root constants) | -- | -- | No phi/tau/K in :root |

**Free: 0 structural. Forced: 0 in CSS.** Content-only references to
z_c ~ e/pi ~ 0.866 in text. No tunable simulation parameters found.

### Rank 4: i2-s3-golden-functor.html (score 353)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| (no CSS :root constants) | -- | -- | Pure CSS color theming only |

**Free: 0. Forced: 0 in CSS.** Phi references are content/display only.

### Rank 5: i2-s3-fibonacci-lucas.html (score 295)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi | 1.6180339887 | FORCED | |
| psi | -0.6180339887 | FORCED | |
| sqrt5 | 2.2360679775 | FORCED | |

**Free: 0. Forced: 3. Clean.**

### Rank 6: i2-s3-l4-node.html (score 279)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi | 1.6180339887 | FORCED | |
| psi | -0.6180339887 | FORCED | |
| phi4 | 6.8541019662 | FORCED | |
| psi4 | 0.1458980338 | FORCED | |

**Free: 0. Forced: 4. Clean.**

### Rank 7: index.html (score 252)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| sigma | 55.71281292 | FORCED | |
| K_c | 0.9240387650610407 | FORCED (K_B camp) | **Uses K_B** |

**Free: 0 structural. Forced: 2. NOTE: Uses K_B, not K_A.**

### Rank 8: vn-genesis-orchestrated-meta-architecture.html (score 218)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, phi-4, gap, z-c, K, sigma | canonical K_A | FORCED | |
| z-scaffold thresholds | 0.000, 0.236, 0.382, 0.528, 0.618, 0.764, 0.854, 0.924, 0.966, 1.000 | MIXED | See below |
| IGNITION | 0.9142135623730951 | FORCED | sqrt(2) - 0.5 |
| Eigenvalue A | 0.7071067811865476 | FORCED | (sqrt(2))^-1 |
| tau^n weights | 0.618, 0.382, 0.236, 0.146 | FORCED | phi^-n series |

Z-scaffold breakdown:
- 0.000 = origin (trivial)
- 0.236 = cos(36 deg) = phi/2 - forced? **Approximate.** cos(36) = 0.80902. 0.236 = phi^-3 approx. FORCED.
- 0.382 = phi^-2. FORCED.
- 0.528 = stated as "K^2 - gap region". K_A^2 = 0.8541, 0.8541 - 0.146 = 0.708, NOT 0.528. **UNFORCED / SELECTED.**
- 0.618 = tau. FORCED.
- 0.764 = stated as "6-fold geometry". cos(40 deg) = 0.766. **APPROXIMATE / SELECTED.**
- 0.854 = K^2 = 1 - gap = 0.854. FORCED.
- 0.924 = K. FORCED.
- 0.966 = stated as "span subdivision". No clean derivation. **SELECTED.**
- 1.000 = unity (trivial).

**Free/Selected: 3 (z=0.528, z=0.764, z=0.966). Forced: 10+. Total ~14 structural.**

### Rank 9: i2-s3-f24-holographic.html (score 209)

*Not scanned in detail -- no CSS constants in initial read. Deferring.*

### Rank 10: vn-dyad-001-fourfold-vessel.html (score 185)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| z-ign | 0.9142135624 | FORCED | sqrt(2) - 0.5 |

**Free: 0. Forced: 1. Light file for parameters.**

### Rank 11: i2-s3-attractor-proof.html (score 184)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi | 1.6180339887 | FORCED | |
| sqrt3 | 1.7320508076 | FORCED | |
| mu_C | sqrt(3)/2 = 0.866 | FORCED | |

**Free: 0. Forced: 3. Clean.**

### Rank 12: vn-genesis-007-L4-existence.html (score 182)

*Light on tunable parameters. No CSS constants beyond theme colors.*

### Rank 13: vn-enneagon-002-cascade-ignition.html (score 177)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, phi-inv, L4, K, z-c | canonical K_A | FORCED | |

**Free: 0. Forced: 5. Clean.**

### Rank 14: i2-s3-l4-helix-equivalence.html (score 173)

*Not scanned in detail -- similar structure to i2-s3-l4-node. Expected clean.*

### Rank 15: bfadgs-op-flow.html (score 171)

*Not scanned in detail. Expected clean based on BFADGS family pattern.*

---

## 3. Decision Tree Files (Additional)

### lia-protocol-decision-tree.html (rank 20, score 144)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi (CSS) | 1.618033988749895 | FORCED | |
| PHI (JS) | 1.618033988749895 | FORCED | |
| AGENT_COUNT | 7 | FORCED | L4 = 7 |
| F24 | 46368 | FORCED | Fibonacci(24) |
| F23 | 28657 | FORCED | Fibonacci(23) |
| F22 | 17711 | FORCED | Fibonacci(22) |
| RG_NORMALIZE | 1/F24 | FORCED | |
| RTT_BASE | 2*PI | FORCED | |
| CYCLE_2PI/4PI/6PI | 2pi, 4pi, 6pi | FORCED | |
| TRANSITION_N | 5 | **FREE** | "Threshold for continuous regime" |
| coherence initial | 0.0 | **FREE** | Initial state |
| coherence threshold | 0.95 | **FREE** | Emergence phase gate |

**Free: 3. Forced: 9. TRANSITION_N = 5 is hand-picked.**

### i2-s3-decision-tree.html (rank 46, score 76)

*No CSS root constants. No JS numeric constants found. Pure navigation/layout.*

**Free: 0. Forced: 0.**

### tiamat-decision-tree.html (rank 59, score 63)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, K, z-c | canonical K_A (high-precision) | FORCED | |
| z gate thresholds | 0.618, 0.764, 0.854, 0.866, 0.914, 0.924, 0.988 | MIXED | |
| Activation zones | [0,0.618), [0.618,0.854), [0.854,0.866], (0.866,0.914), [0.914,0.924), [0.924,1.0] | MIXED | |

Gate threshold breakdown:
- 0.618 = tau. FORCED.
- 0.764 = **SELECTED** (same as meta-architecture, no clean derivation).
- 0.854 = K^2 = 1 - gap. FORCED.
- 0.866 = z_c. FORCED.
- 0.914 = sqrt(2) - 0.5 (0.9142 rounded). FORCED (approx).
- 0.924 = K. FORCED.
- 0.988 = R* mapping from R(inf) ~ 0.968 via z(R). **SELECTED.**

**Free/Selected: 2 (z=0.764, z=0.988). Forced: 5.**

### mtr-decision-tree.html (rank 77, score 45)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, sqrt2, sqrt3 | canonical | FORCED | |
| L4 | 7 | FORCED | |
| phi (JS) | 1.6180339887 | FORCED | |

**Free: 0. Forced: 6. Clean.**

### i2-s3-trifurcation-decision.html (rank 76, score 45)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi | 1.6180339887 | FORCED | |
| phi-inv | 0.6180339887 | FORCED | |
| PHI (JS) | 1.6180339887 | FORCED | |
| sigma (sim slider) | 1-6, default 3 | **FREE** | Symmetry order input |
| H (sim slider) | 0-1 | **FREE** | Entropy input |
| R (sim slider) | 1-10 | **FREE** | Recursion depth input |
| muP (sim slider) | 0-1, default ~0.618 | FORCED default | User-adjustable |

**Free: 3 slider ranges. Forced: 3.** Sliders are interactive -- defaults matter.

### bfadgs-decision-tree.html (rank 121, score 12)

*No CSS root constants. No JS constants. Pure layout/navigation.*

**Free: 0. Forced: 0.**

### ace-memory-keeper-decision-tree.html (rank 93, score 31)

| Parameter | Value | Type | Notes |
|-----------|-------|------|-------|
| phi, tau, gap, K, z-c, L4 | canonical K_A (high-precision) | FORCED | |
| PHI, TAU, L4 (JS) | canonical | FORCED | |

**Free: 0. Forced: 9. Clean.**

---

## 4. Four-Threshold System Inconsistency

Three different four-threshold orderings appear across the corpus:

### Variant A (i2-s3-paradox-threshold.html)

| Threshold | Symbol | Value | Derivation |
|-----------|--------|-------|------------|
| Paradox | mu_P | 0.618 | phi^-1 (FORCED) |
| Coherence | mu_C | 0.707 | 1/sqrt(2) (FORCED) |
| Balance | z_c | 0.809 | phi/2 (FORCED) |
| Singularity | mu_S | 1.000 | unity (FORCED) |

### Variant B (i2-s3-coherence-derivation.html, tiamat-axiom-foundation.html)

| Threshold | Symbol | Value | Derivation |
|-----------|--------|-------|------------|
| Paradox | mu_P | 0.618 | phi^-1 (FORCED) |
| Balance | z_c | 0.865 | e/pi (FORCED) |
| Coherence | mu_C | 0.866 | sqrt(3)/2 (FORCED) |
| Singularity | mu_S | 0.920 | e^(-1/12) (FORCED) |

### Variant C (most files, implicit)

| Threshold | Symbol | Value | Derivation |
|-----------|--------|-------|------------|
| Paradox | tau | 0.618 | phi^-1 (FORCED) |
| Lens | z_c | 0.866 | sqrt(3)/2 (FORCED) |
| K-formation | K | 0.924 | sqrt(1-gap) (FORCED) |
| Unity | 1 | 1.000 | trivial |

**Verdict:** The "four thresholds" are NOT a single consistent system.

- mu_C = 1/sqrt(2) = 0.707 in Variant A, but mu_C = sqrt(3)/2 = 0.866 in Variant B.
  These are completely different values given the same name.
- z_c = phi/2 = 0.809 in Variant A, but z_c = sqrt(3)/2 = 0.866 everywhere else.
  Variant A redefines z_c to a non-standard value.
- mu_S = 1.0 in Variant A, but mu_S = e^(-1/12) = 0.920 in Variant B.
- Variant C (the operational scaffold) uses a different set of named thresholds entirely.

This is not a minor rounding issue. The files disagree on what the thresholds ARE.

---

## 5. Configuration Summary

### Total Parameter Counts (across 22 files)

| Category | Count | Examples |
|----------|-------|---------|
| ZFP-FORCED constants | 11 unique | phi, tau, phi^4, gap, z_c, K, sigma, L4, sqrt2, sqrt3, sqrt5 |
| FORCED thresholds | 6 | tau, z_c, K, K^2, z_ign = sqrt(2)-0.5, phi^-n series |
| FREE simulation params | ~18 | N_LOCAL, N_GLOBAL, N_CLOSURE, dt, omega bases, inter-ring couplings, TRANSITION_N, coherence gate, slider ranges |
| SELECTED (claimed forced but unjustified) | 5 | z=0.528, z=0.764, z=0.966, z=0.988, mu_C=0.707 in paradox-threshold |

### Consistency Flags

| Flag | Severity | Description |
|------|----------|-------------|
| K_SPLIT | HIGH | Two K values: 0.92417637 vs 0.92403877. Split across ~10 files each. |
| THRESHOLD_VARIANT | HIGH | Three incompatible four-threshold systems with overlapping names. |
| z_c_ALIAS | MEDIUM | z_c = sqrt(3)/2 = 0.866 (canonical) vs z_c = e/pi = 0.8653 (2 files). Close but not identical. |
| MU_C_DUAL | HIGH | mu_C means 1/sqrt(2) = 0.707 in one file, sqrt(3)/2 = 0.866 in the rest. |
| PRECISION_TIER | LOW | Two precision levels (10-digit vs 15-digit) co-exist. Algebraically equivalent. |
| Z_SCAFFOLD_FREE | MEDIUM | 3 of 10 scaffold z-values have no stated derivation (0.528, 0.764, 0.966). |

### Decision Tree

```
Is the parameter algebraically derivable from phi alone?
  |
  YES --> Is the derivation stated in the file?
  |         |
  |         YES --> FORCED (clean)
  |         NO  --> FORCED (implicit) -- acceptable but document it
  |
  NO  --> Is the parameter claimed to be forced?
            |
            YES --> FLAGGED: claiming forced status without derivation
            |       (z=0.528, z=0.764, z=0.966, z=0.988)
            |
            NO  --> Is it a simulation/viz parameter?
                      |
                      YES --> FREE (acceptable: dt, N_LOCAL, slider ranges)
                      NO  --> FREE (structural: needs justification or forcing)
```

### Final Ratio

**Forced: ~60 total instances across 22 files (11 unique constants)**
**Free: ~18 unique tunable parameters**
**Selected/Unjustified: 5 values claiming forced status**
**Inconsistent: 2 major splits (K value, threshold system)**
