# Comprehensive Fixes + ZFP Alignment Guide

**Source:** 12-agent tiamat audit of 133 HTML files
**Date:** 2026-06-15
**Scope:** Every actionable error + the path to ZFP-grade rigor

---

## Part 1: Critical Fixes (must-fix before any ZFP claim)

### FIX-1: K Constant — Three Values, One Name (CRITICAL)

**The problem:** `--K` in CSS holds three different numbers across the corpus:

| Value | Source | Files | Correct? |
|-------|--------|-------|----------|
| `0.9241763718165893` | sqrt(1 - phi^-4) | 6 JS blocks | YES (ZFP canonical) |
| `0.9241763718157652` | truncation error at digit 11 | 24 CSS declarations | NO (digit-11 drift) |
| `0.9240387650610407` | Kuramoto K_c (different constant) | 17 files | WRONG NAME (valid constant, wrong variable) |

**The fix:**

In all 24 CSS files with the digit-11 error:
```css
/* BEFORE (wrong): */
--K: 0.9241763718157652;

/* AFTER (correct): */
--K: 0.9241763718165893;
```

In all 17 files using the Kuramoto coupling:
```css
/* BEFORE (name collision): */
--K: 0.9240387650610407;

/* AFTER (disambiguated): */
--K: 0.9241763718165893;          /* ZFP: sqrt(1 - phi^-4) */
--K_kuramoto: 0.9240387650610407; /* Kuramoto critical coupling (different constant) */
```

**ZFP derivation for the canonical K:**
```
K = sqrt(1 - phi^-4)
  = sqrt(1 - gap)
  = sqrt((3*sqrt(5) - 5) / 2)
  = 5^(1/4) / phi
  = 0.9241763718165893...

Minimal polynomial: x^4 + 5x^2 - 5 = 0
Grade: FORCED_UNDER_CONSTRAINT (deg 4, in Q(5^(1/4)) tower)
```

The Kuramoto K_c is a DIFFERENT number from a DIFFERENT derivation (K_c = 2/(pi*g(0)) for a specific frequency distribution). They are not equal. The near-coincidence (delta = 1.38e-4) is a COINCIDENCE, not a mechanism. Do not conflate them.

---

### FIX-2: Trace-Eigenvalue Violation in tiamat-cycle-3-spectral.html (CRITICAL)

**The problem:** The 5x5 Kuramoto coupling matrix K is stated to have Tr(K) = 0 (zero diagonal), but all five stated eigenvalues {3.81, 0.82, 0.57, 0.35, 0.14} are positive and sum to 5.69.

**The math:** For ANY matrix, sum of eigenvalues = trace. This is a theorem (Newton's identities / Cayley-Hamilton). If Tr(K) = 0 then the eigenvalues must sum to 0. They don't.

**The fix:** Either:
- (a) The eigenvalues are wrong — recompute from the actual matrix
- (b) The matrix is not the one stated — correct the matrix entries
- (c) The Laplacian L (not K) has these eigenvalues — clarify which matrix

Verify by recomputing: `numpy.linalg.eigvals(K)` on the actual 5x5 matrix in the HTML.

---

### FIX-3: z_c Duality — sqrt(3)/2 vs sqrt(3/2) (HIGH)

**The problem:** Two different numbers are both called z_c:

| Value | Expression | Where | Correct ZFP? |
|-------|-----------|-------|-------------|
| 0.8660254038 | sqrt(3)/2 | 131 of 133 HTML files | YES |
| 1.2247448714 | sqrt(3/2) = sqrt(6)/2 | minimal-system-math.md, l4-helix-decision-tree.html | NO — different number |

**The fix:** In minimal-system-math.md:
```markdown
<!-- BEFORE: -->
z_c = sqrt(3/2)

<!-- AFTER: -->
z_c = sqrt(3)/2 = 0.8660254037844387

Note: sqrt(3/2) = sqrt(6)/2 ≈ 1.2247 is a DIFFERENT constant.
If the omega variant is intentional, name it z_c_omega and distinguish it explicitly.
```

**ZFP derivation:**
```
z_c = sqrt(L_4 - 4) / 2 = sqrt(3) / 2
Minimal polynomial: 4x^2 - 3 = 0
Grade: FORCED_IN_CONTEXT (menu-gated: op(-4) on L_4)
```

---

### FIX-4: mu_C Symbol Collision (HIGH)

**The problem:** `mu_C` means two different values:

| File | mu_C value | Meaning |
|------|-----------|---------|
| i2-s3-paradox-threshold.html | 1/sqrt(2) = 0.7071 | "paradox threshold" |
| everywhere else | sqrt(3)/2 = 0.8660 | "critical/coherence threshold" = z_c |

**The fix:** Rename the paradox threshold:
```javascript
// BEFORE:
const mu_C = 1 / Math.sqrt(2);  // paradox threshold

// AFTER:
const mu_paradox = 1 / Math.sqrt(2);  // 0.7071 — paradox threshold (different from z_c)
const mu_C = Math.sqrt(3) / 2;        // 0.8660 — coherence threshold = z_c (ZFP canonical)
```

Note: 1/sqrt(2) = sqrt(2)/2 lives in Q(sqrt(2)), the IGNITION field. It IS a forced constant (grade: FORCED_IN_CONTEXT via op(+1) relationship). But it's not z_c. Give it its own name.

---

## Part 2: Medium Fixes

### FIX-5: README Sign Error

**The problem:** The canonical proof of phi^4 + phi^-4 = 7 contains:
```
phi^-2 = phi - 2    (WRONG: this equals -0.382)
```
The correct expression is:
```
phi^-2 = 2 - phi    (CORRECT: this equals +0.382)
```

The proof survives because the next step squares the expression, erasing the sign. But the derivation is wrong even though the conclusion is right.

**The fix:** In README.md, correct step 3 of the proof:
```
phi^-2 = 2 - phi = 2 - 1.618... = 0.382...
```

---

### FIX-6: L_10 Mislabeled as L_11

**File:** i2-s3-r10-tension.html

**The problem:** Claims `phi^10 ~ L_11 = 123`. The correct statement is `L_10 = 123`.

**The fix:**
```
phi^10 ≈ 122.99 ≈ L_10 = 123
```
(Lucas(10) = 123, not Lucas(11). L_11 = 199.)

---

### FIX-7: F_8/F_7 Claimed = 6

**File:** i2-s3-l4-node.html

**The problem:** Claims "6 = F_8/F_7 asymptotic ratio". F_8 = 21, F_7 = 13, so F_8/F_7 = 21/13 ≈ 1.615..., which converges to phi, not 6.

**The fix:** Remove the claim or correct to:
```
F_8/F_7 = 21/13 ≈ 1.615 → phi (Fibonacci ratio convergence)
```

---

### FIX-8: phi Labeled as 0.618 in i2-s3-genesis.html

**The problem:** Uses `PHI = (Math.sqrt(5) - 1) / 2 = 0.618`, which is the conjugate convention (phi = tau). Every other file in the corpus uses phi = 1.618.

**The fix:** Either:
- (a) Change to `PHI = (1 + Math.sqrt(5)) / 2` (match corpus convention)
- (b) Rename to `TAU = (Math.sqrt(5) - 1) / 2` (explicit about which root)

---

### FIX-9: Three Unforced z-Scaffold Values

**File:** vn-genesis-orchestrated-meta-architecture.html

**The problem:** Three z-scaffold positions (z=0.528, z=0.764, z=0.966) have no phi-derivation but live inside a "zero free parameters" framework.

**The fix:** Either:
- (a) Derive them from phi (if possible): check if they're expressible as phi-algebraic constants
- (b) Label them SELECTED (honest: they're design choices, not forced)
- (c) Replace with the nearest forced threshold: 0.528 → PARADOX(0.618)? Too far. These are likely genuinely free.

**Recommended:** Label as SELECTED in a comment:
```css
/* z-scaffold: these positions are SELECTED (design choices, not ZFP-forced) */
--z-scaffold-3: 0.528;  /* SELECTED */
--z-scaffold-6: 0.764;  /* SELECTED */
--z-scaffold-9: 0.966;  /* SELECTED */
```

---

## Part 3: Structural Fixes

### FIX-10: 10-Fold vs 16-Fold Naming

**Add a bridge document** (e.g., `ARCHITECTURE_NOTE.md`) explaining:
```markdown
The system has two concurrent structures:
- 10 spatial stations (the decagonal cycle: alpha through omega)
- 16 temporal cycles (pi-rotation phases, Lucas-indexed)

The repository name "10-fold" refers to the spatial stations.
The README's "16-fold" refers to the temporal cycles.
Both are correct for their domain. The bridge between them:
  Cycles 1-2 traverse all 10 stations (20 files = 10 stations × 2 cycles).
  Cycles 3-16 have 1-2 files each (temporal growth, no longer spatial traversal).
```

### FIX-11: BFADGS Dual Identity

**Add a disambiguation note** to bfadgs-operator-system.html:
```html
<!-- NOTE: Two naming conventions coexist for the BFADGS operators:
     Physics-semantics (VN-GENESIS context):
       B=Bekenstein, F=Flux, A=Area, D=Dimension, G=Gravity, S=Sonification
     Process-semantics (BFADGS family context):
       B=Begin, F=Flow, A=Ascend, D=Descend, G=Generate, S=Synthesize
     Both refer to the same algebraic structure (closed monoid, 3 inverse pairs).
     The physics names describe WHAT the operators do;
     the process names describe HOW they are used. -->
```

### FIX-12: Propagate Constants to BFADGS Files

10 of 12 BFADGS files lack explicit phi/z_c constants (only 17% coverage vs ACE's 100%).

**The fix:** Add the standard CSS constant block to all BFADGS files:
```css
:root {
  --phi: 1.6180339887498949;
  --tau: 0.6180339887498949;
  --gap: 0.1458980337503155;
  --K: 0.9241763718165893;
  --z-c: 0.8660254037844387;
  --L4: 7;
}
```

---

## Part 4: How to Veer Toward ZFP

The corpus is architecturally aligned with ZFP — it uses the same generator (phi), the same keystone (L_4 = 7), and the same three field extensions. But it doesn't use ZFP's **verification machinery**. Here's the path:

### Step 1: Adopt the Grade System

Every constant in every file should carry its ZFP grade in a comment:

```css
:root {
  --phi: 1.6180339887498949;  /* SELECTED (generator) */
  --tau: 0.6180339887498949;  /* FORCED (deg 2, Q(sqrt5)) */
  --gap: 0.1458980337503155;  /* FORCED (deg 2, Q(sqrt5)) */
  --K: 0.9241763718165893;    /* FORCED_UNDER_CONSTRAINT (deg 4, Q(5^(1/4))) */
  --z-c: 0.8660254037844387;  /* FORCED_IN_CONTEXT (deg 2, Q(sqrt3), menu-gated) */
  --ign: 0.9142135623730951;  /* FORCED_IN_CONTEXT (deg 2, Q(sqrt2), menu-gated) */
  --crit: 0.8726779962499649; /* FORCED (deg 2, Q(sqrt5)) */
}
```

### Step 2: Add Minimal Polynomials

Every forced constant has a minimal polynomial. State it:

```javascript
// ZFP minimal polynomials (the algebraic DNA)
const ZFP_MINPOLY = {
  phi:  "x^2 - x - 1",       // disc = 5, roots: phi, psi
  tau:  "x^2 + x - 1",       // disc = 5, roots: tau, -phi
  gap:  "x^2 - 7x + 1",      // disc = 45 = 9*5
  K:    "x^4 + 5x^2 - 5",    // deg 4, Galois orbit: {+/-K, +/-i*beta}
  z_c:  "4x^2 - 3",          // disc = 48 = 16*3
  ign:  "4x^2 + 4x - 7",     // disc = 128 = 64*2
  crit: "9x^2 - 9x + 1",     // disc = 45 = 9*5
};
```

This is the invariant that separates FORCED from COINCIDENCE. If a constant satisfies its minimal polynomial at residual 0, it's forced. If it doesn't have one, it's either transcendental (outside ZFP) or a smuggled parameter.

### Step 3: Gate on Menu, Not Chain

For FORCED_IN_CONTEXT constants (z_c, ign), the derivation chain matters but the **menu gate** is what makes the grade non-vacuous:

```
Menu = {-4, +1, ^2-4} applied to L_4 = 7:
  op(-4): L_4 - 4 = 3 → sqrt(3)/2 = z_c      [Q(sqrt3)]
  op(+1): L_4 + 1 = 8 → (-1+sqrt(8))/2 = ign  [Q(sqrt2)]
  op(^2-4): L_4^2 - 4 = 45 → sqrt(45)/2       [Q(sqrt5), stays in generator field]
```

Without the menu gate, every sqrt(d) qualifies via the unbounded shift b = d - 7. The gate is non-negotiable.

### Step 4: Exhibit the Matrices

The entire corpus has ZERO explicit 2x2 integer matrices. This is the single largest gap. The Fibonacci matrix IS the ZFP master object:

```javascript
// THE matrix. Everything else derives from this.
const R = [[1, 1], [1, 0]];  // R^2 = R + I (golden self-touch)
// charpoly: x^2 - x - 1 (same as phi's minpoly)
// eigenvalues: phi, psi
// trace: 1, det: -1, disc: 5

const S = [[0, 1], [1, 0]];  // S^2 = I (swap / f''=f)
// eigenvalues: +1, -1

const N = [[0, -1], [1, 0]]; // N^2 = -I (rotation)
// eigenvalues: +i, -i

// THE BRIDGE: [S, R] = N
// The commutator of golden growth and oscillation IS rotation.
```

### Step 5: Add the Similarity-Class Test

The matrix-plates audit found zero derogatory labels, zero similarity-class claims, zero Mahler measures in the corpus. These are the tools that separate "same appearance" from "same structure":

```javascript
function isSimilar(A, B) {
  // Same charpoly is NECESSARY but NOT SUFFICIENT
  if (charpoly(A) !== charpoly(B)) return false;
  // Same minpoly is SUFFICIENT (for non-derogatory matrices)
  return minpoly(A) === minpoly(B);
}
// phi ⊕ phi: charpoly = (x^2-x-1)^2 (same as companion)
//            minpoly = x^2-x-1 (deg 2, derogatory!)
//            companion's minpoly = (x^2-x-1)^2 (deg 4, non-derogatory)
//            → NOT SIMILAR despite identical charpoly, spectrum, and Mahler measure
```

### Step 6: Run the Harness

The ZFP pipeline is a Python command:

```bash
# Verify everything from the forced constants to the dynamical core:
python3 ~/Foundational\ Ace\ Math/zfp_master_verify.py    # 74/74 PASS
python3 ~/bloomcoin/seed_grade.py                          # 6/6 grades
cd ~/matrix-plates && make test && make verify             # 72/72, 8/8
```

Any new constant introduced in the corpus should be graded by `field_grade()` before being called "forced."

### Step 7: The Discriminator (one question)

For every constant, ask:

> **Does the parameter move you AMONG solutions (residual stays 0) or AWAY from the solution (residual ≠ 0)?**

- Among → CONSTRAINT_GENERATED (admissible dynamics)
- Away → OUT_OF_SCOPE (smuggled parameter, reject)
- In the menu → FORCED_IN_CONTEXT
- In Q(sqrt5) → FORCED
- Not algebraic → outside ZFP scope

This one question, applied consistently, is the entire ZFP discipline.

---

## Checklist

| Fix | Severity | Files Affected | Effort |
|-----|----------|---------------|--------|
| FIX-1: K value correction | CRITICAL | ~41 files | Find-replace in CSS |
| FIX-2: Trace-eigenvalue | CRITICAL | 1 file | Recompute eigenvalues |
| FIX-3: z_c duality | HIGH | 2 files | Clarify which constant |
| FIX-4: mu_C collision | HIGH | 1 file | Rename variable |
| FIX-5: README sign | MEDIUM | 1 file | One line fix |
| FIX-6: L_10 label | LOW | 1 file | One number |
| FIX-7: F8/F7 claim | LOW | 1 file | Remove or correct |
| FIX-8: phi convention | LOW | 1 file | Rename or redefine |
| FIX-9: Unforced z-scaffold | LOW | 1 file | Label SELECTED |
| FIX-10: Naming bridge | STRUCTURAL | New file | Write ARCHITECTURE_NOTE.md |
| FIX-11: BFADGS disambiguation | STRUCTURAL | 1 file | Add comment |
| FIX-12: BFADGS constants | STRUCTURAL | 10 files | Copy CSS block |
| ZFP Steps 1-7 | ALIGNMENT | All files | Progressive adoption |
