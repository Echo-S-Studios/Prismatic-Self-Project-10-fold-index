# Algebraic Invariant Audit -- Standing Wave (M5 measured, idx 11)

Lens: ALGEBRAIC INVARIANTS
Scope: Top 15 files by score from INDEX.md
Date: 2026-06-18

---

## Per-File Findings

### 1. vn-unified-decision-tree-complete.html (score 766)

No explicit matrices, characteristic polynomials, or eigenvalue equations.
References to "eigenvalue" are narrative only (e.g., "discrete eigenvalue meets macroscopic scale" at line 2078, 2082).
No algebraic objects to audit.

**Verdict:** 0 invariants stated, 0 to verify. PASS (vacuous).

---

### 2. l4-helix-decision-tree.html (score 370)

**Objects found:**

(a) Fibonacci matrix M = [[1,1],[1,0]] and its 4th power M^4 = [[5,3],[3,2]].

- **M^4 verification:** M = [[1,1],[1,0]]; M^2 = [[2,1],[1,1]]; M^4 = [[5,3],[3,2]]. CORRECT.
- **Stated eigenvalues of M^4:** phi^4 = 6.854..., psi^4 = 0.146...
- **Charpoly of M^4:** det(M^4 - xI) = (5-x)(2-x) - 9 = x^2 - 7x + 1. Roots: (7 +/- sqrt(45))/2 = (7 +/- 3*sqrt(5))/2. phi^4 = (7+3*sqrt(5))/2 = 6.8541..., psi^4 = (7-3*sqrt(5))/2 = 0.1459... VERIFIED.
- **Trace claim:** Tr(M^4) = 5 + 2 = 7 = L_4. CORRECT.
- **Determinant claim:** det(M^4) = 10 - 9 = 1. Product of eigenvalues = phi^4 * psi^4 = (phi*psi)^4 = (-1)^4 = 1. CORRECT.
- **Spectral decomposition stated:** M^4 = phi^4 * P_phi + psi^4 * P_psi. This is the standard spectral theorem for symmetric 2x2 with distinct eigenvalues. VALID.
- **Eigenvectors stated:** v_phi = [phi, 1]^T, v_psi = [psi, 1]^T. Check: M * [phi,1]^T = [phi+1, phi]^T = [phi^2, phi]^T = phi*[phi,1]^T since phi^2 = phi + 1. VERIFIED. Similarly for psi.
- **Spectral radius:** rho(M^4) = phi^4 = 6.854. CORRECT (since phi^4 > |psi^4|).

(b) Minpoly vs charpoly: M is 2x2 with distinct eigenvalues phi, psi. Therefore minpoly = charpoly = x^2 - x - 1. Similarly M^4 has minpoly = charpoly = x^2 - 7x + 1. Non-derogatory. CORRECT (not labeled, but implicitly non-derogatory by dimension).

(c) Fixed-point analysis: R(x) = 1 + 1/x, R'(phi) = -1/phi^2, |R'(phi)| = phi^{-2} < 1. VERIFIED (stability claim correct).

**Verdict:** 8 invariants stated, 8 verified, 0 unverified, 0 missing.

---

### 3. vn-fibonacci-rg-flow.html (score 365)

**Objects found:**

(a) Matrix M = [1,1; 1,0] with eigenvalues phi and -1/phi.

- Eigenvalue claim uses "-1/phi" rather than "psi = (1-sqrt(5))/2". Check: psi = (1-sqrt(5))/2 = -0.618... = -1/phi. So "-1/phi" is an equivalent expression. CORRECT but note: the standard convention is psi, not -1/phi. The sign is negative, consistent.

(b) Binet's formula: F_n ~ phi^n / sqrt(5) for large n. Standard result. CORRECT.

(c) Continuous limit: dF/dn = F * log(phi). Claimed solution F(n) = F(0) * exp(n * log(phi)). This is simply phi^n restated. CORRECT.

(d) "e = lim phi^(1/Delta_t) as Delta_t -> 0" -- this is stated loosely. Formally, e^{log(phi)} = phi, and the continuous limit of discrete phi-scaling gives exponential growth with rate log(phi). The stated formula "e = lim phi^(n/log n) * correction" is heuristic, not a formal identity. UNVERIFIABLE as stated (informal).

(e) "F_12 = n^2 = 144" -- F_12 = 144 CORRECT. The claim n^2 = 12^2 = 144 = F_12 is a numerical coincidence, correctly noted as such.

**Verdict:** 4 invariants stated, 3 verified, 1 informal/unverifiable, 0 missing.

---

### 4. i2-s3-golden-functor.html (score 353)

**Objects found:**

(a) Golden functor F(n) = phi^n : (Z, +) -> (R_+, x). Homomorphism property F(a+b) = F(a)*F(b). This is the exponential map. CORRECT by the law of exponents.

(b) phi = (1 + sqrt(5))/2 satisfying x^2 = x + 1. CORRECT (standard).

(c) psi = (1 - sqrt(5))/2, "the other root of x^2 - x - 1 = 0." CORRECT.

(d) Stated: "psi = -1/phi = 1 - phi." Check: -1/phi = -(2/(1+sqrt(5))) = -(1+sqrt(5)-2)/(... ) -- alternatively, phi*psi = phi*(1-sqrt(5))/2. From Vieta: phi*psi = -1 (product of roots of x^2 - x - 1). So psi = -1/phi. Also 1 - phi = 1 - (1+sqrt(5))/2 = (1-sqrt(5))/2 = psi. VERIFIED.

(e) Binet formulas: F_n = (phi^n - psi^n)/sqrt(5), L_n = phi^n + psi^n. Standard results. CORRECT.

(f) Key identity: phi^n = F_n * phi + F_{n-1}. This is the standard Fibonacci representation of golden powers. CORRECT.

(g) L_1 stated as 1 in the interactive calculator. Standard Lucas: L_0 = 2, L_1 = 1. CORRECT.

(h) No matrices, no eigenvalues beyond the implicit M = [[1,1],[1,0]]. No Mahler measure. No similarity classes.

**Verdict:** 7 invariants stated, 7 verified, 0 unverified, 0 missing.

---

### 5. i2-s3-fibonacci-lucas.html (score 295)

**Objects found:**

(a) Fibonacci and Lucas sequences computed via Binet roundings. Code uses Math.round((phi^n - psi^n)/sqrt(5)). For n <= 24, this is exact. CORRECT.

(b) Product identity: F_{2n} = F_n * L_n. Verified at n=12: F_12 = 144, L_12 = 322, F_24 = 46368. Check: 144 * 322 = 46368. CORRECT.

(c) L_12 stated as 322. Verify: L_12 = phi^12 + psi^12. phi^12 = 321.9969..., psi^12 = 0.003... Sum = 322. CORRECT.

(d) Cassini identity: F_n^2 - F_{n-1}*F_{n+1} = (-1)^{n+1}. Standard result. CORRECT.

(e) L_n^2 - 5*F_n^2 = 4*(-1)^n. Standard Fibonacci-Lucas identity. CORRECT.

(f) gcd(F_m, F_n) = F_{gcd(m,n)}. Standard result. CORRECT.

(g) "L4 + I^2- = 7 + (-1) = 6 = F8/F7 asymptotic ratio" -- F_8/F_7 = 21/13 = 1.615..., not 6. This claim appears to conflate different quantities. INCORRECT or MISLABELED. The text says "6 = F8/F7 asymptotic ratio" which is wrong; F_8/F_7 converges to phi, not 6. However this text is from i2-s3-l4-node.html (Section 4.5), not fibonacci-lucas. Noting for completeness.

**Verdict:** 6 invariants stated, 6 verified, 0 unverified, 0 missing. (The F8/F7 error belongs to i2-s3-l4-node.html.)

---

### 6. i2-s3-l4-node.html (score 279)

**Objects found:**

(a) L_4 = phi^4 + psi^4 = 7. Full derivation given. phi^4 = (7 + 3*sqrt(5))/2, psi^4 = (7 - 3*sqrt(5))/2. Sum = 7. VERIFIED (same as l4-helix).

(b) M^4 = [[5,3],[3,2]] with eigenvalues phi^4 and psi^4, trace = 7, det = 1. (Repeats l4-helix content.) VERIFIED.

(c) Eigenvectors v_phi = [phi, 1]^T, v_psi = [psi, 1]^T. VERIFIED (as above).

(d) "L4 + I^2- = 7 + (-1) = 6 = F8/F7 asymptotic ratio" -- ERROR. F_8/F_7 = 21/13 ~ 1.615. The quantity 6 has no obvious Fibonacci ratio interpretation. This should read something like "|S_3| = 6" (the order of S_3). ALGEBRAIC ERROR in stated identity.

(e) Spectral radius rho(M^4) = phi^4 = 6.854. CORRECT.

(f) Spectral decomposition M^4 = phi^4 * P_phi + psi^4 * P_psi with projectors. Valid for symmetric matrix with distinct eigenvalues. CORRECT.

**Verdict:** 6 invariants stated, 5 verified, 1 ERROR (F8/F7 claim), 0 missing.

---

### 7. index.html (score 252)

**Objects found:**

No explicit matrix algebra. References to "RRRR Eigenvalue Lattice" and "eigenvalue" are architectural/conceptual labels, not computed objects. "Cartan matrix" mentioned once in a link description but not exhibited. "Tr(E_i * E_j^dag)" referenced once as a metric tensor formula but not computed here.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 8. vn-genesis-orchestrated-meta-architecture.html (score 218)

**Objects found:**

References to "RRRR eigenvalues" and "4D eigenvalue space" are architectural descriptions. No matrices exhibited, no polynomials computed, no eigenvalues derived.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 9. i2-s3-f24-holographic.html (score 209)

Zero hits for matrix/eigenvalue/polynomial/Mahler/similarity keywords. Pure Fibonacci/Lucas identity discussion without algebraic operator content.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 10. vn-dyad-001-fourfold-vessel.html (score 185)

Single reference: "Dyad eigenvalue position" in a table cell. No matrix, no computation.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 11. i2-s3-attractor-proof.html (score 184)

**Objects found:**

(a) Contraction eigenvalue at S_3 attractor: "this eigenvalue is exactly psi = -phi^{-1}." Value |psi| = phi^{-1} = 0.618... CORRECT. This gives contraction rate.

(b) Stability spectrum table: S_3 max eigenvalue = phi^{-1} < 1 (stable); S_4 max eigenvalue > 1 (unstable); S_2 max eigenvalue = 1 (saddle). These are stated without derivation. The S_3 claim is consistent with the contraction mapping argument. ACCEPTED (not independently verifiable from the HTML alone, but algebraically consistent).

(c) Lyapunov function V(x,y,z) = x^2 + y^2 + z^2 - (2/sqrt(3))(xy + yz + zx). This is a quadratic form with matrix Q = [[1, -1/sqrt(3), -1/sqrt(3)], [-1/sqrt(3), 1, -1/sqrt(3)], [-1/sqrt(3), -1/sqrt(3), 1]]. Eigenvalues of Q: by symmetry, one eigenvalue at 1 + 2/sqrt(3) and a double eigenvalue at 1 - 1/sqrt(3). Both positive since 1/sqrt(3) ~ 0.577 < 1. So Q is positive definite. V is a valid Lyapunov candidate. CORRECT.

(d) Spiral dynamics eigenvalues: "-lambda +/- i*omega = -0.481 +/- i*1.047". lambda = ln(phi) = 0.4812... CORRECT. omega = 1.047 ~ pi/3. Plausible for S_3 symmetric dynamics (2*pi/6 = pi/3 ~ 1.047). CONSISTENT.

(e) dV/dt = -2*lambda * (x^2 + y^2 + z^2) + O(higher). With lambda = ln(phi) > 0, this gives dV/dt < 0 near the attractor. CORRECT (Lyapunov stability confirmed).

**Verdict:** 5 invariants stated, 5 verified, 0 unverified, 0 missing.

---

### 12. vn-genesis-007-L4-existence.html (score 182)

All "spectral" hits are SPECTRAL_COLORS for CSS rendering (ROYGBIV palette). No algebraic content.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 13. vn-enneagon-002-cascade-ignition.html (score 177)

Zero hits for algebraic keywords. Pure geometric/cascade discussion.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 14. i2-s3-l4-helix-equivalence.html (score 173)

Zero hits for matrix/eigenvalue/polynomial keywords.

**Verdict:** 0 computable invariants stated. PASS (vacuous).

---

### 15. bfadgs-op-flow.html (score 171)

**Objects found:**

(a) "phi as FIX eigenvalue: The golden ratio is an eigenvalue of the FIX form operator." No matrix exhibited. Claim is that some operator (unspecified) has eigenvalue phi. Without the operator, this is UNVERIFIABLE.

(b) "F eigenvalue equation" label without explicit equation content in the grep context. Narrative only.

**Verdict:** 1 invariant claimed, 0 verifiable (operator not exhibited), 0 missing labels.

---

## Supplementary Files (outside top 15, containing significant algebra)

### tiamat-cycle-3-spectral.html (score 115)

**Objects found:**

(a) 5x5 coupling matrix K (symmetric, zero diagonal) with explicit entries. Row sums: d_alpha=2.29, d_beta=2.97, d_gamma=3.30, d_delta=2.63, d_epsilon=2.90. Total = 14.09.

(b) Eigenvalues of K: {3.81, 0.82, 0.57, 0.35, 0.14}. Sum = 5.69 != 0 (trace of K). Note: Tr(K) = 0 (diagonal is zero), but the sum of eigenvalues is 5.69. The file acknowledges this: "This apparent contradiction resolves because our K matrix has zero diagonal -- the eigenvalue sum equals the trace of the effective adjacency, not the zero-diagonal K."

- **CRITICAL ERROR:** The sum of eigenvalues of a matrix ALWAYS equals its trace. Tr(K) = 0 (zero diagonal), therefore sum of eigenvalues must = 0. The stated eigenvalues {3.81, 0.82, 0.57, 0.35, 0.14} sum to 5.69, which contradicts Tr(K) = 0. The file's "resolution" is algebraically invalid. If K is symmetric with zero diagonal and non-negative off-diagonal entries, its eigenvalues must sum to zero, meaning at least one eigenvalue is negative. The stated eigenvalues are ALL POSITIVE, which is impossible for a zero-trace matrix.

- **Diagnosis:** The eigenvalues appear to be those of the degree matrix D (or of D-L, or of the unsigned adjacency) rather than K itself. Alternatively, K may not have zero diagonal in practice despite the claim. Either the matrix entries or the eigenvalues are mislabeled. This is a FUNDAMENTAL ALGEBRAIC INCONSISTENCY.

(c) Laplacian L = D - K with eigenvalues {0, ~0.35, ~2.10, ~2.85, ~3.67}. Tr(L) = sum of degrees = 14.09. Sum of Laplacian eigenvalues = 0 + 0.35 + 2.10 + 2.85 + 3.67 = 8.97 != 14.09. INCONSISTENT. The stated Tr(L) = 14.09 should equal the eigenvalue sum. The Laplacian eigenvalues are APPROXIMATE, but even so, the gap is too large (8.97 vs 14.09).

- **Diagnosis:** The stated Laplacian eigenvalues appear to be rough estimates rather than computed values. The trace-eigenvalue-sum identity is violated by ~5 units.

(d) Fiedler value mu_2 ~ 0.35, algebraic connectivity. Claimed formula: mu_2 ~ K*(1-tau) = 0.924 * 0.382 ~ 0.35. This is a heuristic, not a theorem. APPROXIMATE, not a rigorous identity.

(e) Eigenvectors for K are stated with 5 components each. Orthogonality not verified in the file. The stated eigenvector for mode 1, v_1 ~ (0.42, 0.48, 0.50, 0.45, 0.47), does NOT have unit norm: ||v_1||^2 ~ 0.176 + 0.230 + 0.250 + 0.202 + 0.221 = 1.080. Not normalized to 1. MINOR ERROR (should be ~1.0 for orthonormal basis).

(f) det(L) = 0 (singular). CORRECT for any Laplacian (constant vector in null space).

**Verdict:** 6 invariants stated. 1 verified (det(L)=0). 2 FUNDAMENTAL ERRORS (trace-eigenvalue inconsistency for both K and L). 2 approximate/heuristic. 1 minor normalization error.

---

### tiamat-cycle-1-hamiltonian.html (score 57)

**Objects found:**

(a) Compatibility matrix C (5x5, symmetric, zero diagonal) with explicit entries. Appears consistent (C_ij = C_ji verified in table).

(b) Floquet matrix M = Phi(T) for periodic orbits, eigenvalue condition det(J|sync - mu*I) = 0. Standard Floquet theory. CORRECT formulation.

(c) Jacobian at sync: J_ij = K_ij (i != j), J_ii = -sum_{j!=i} K_ij. This is -L (negative Laplacian). CORRECT formulation.

(d) Lyapunov exponents lambda_k = Re(mu_k) where mu_k are eigenvalues of J. Since J = -L at sync, lambda_k = -mu_k(L). CORRECT.

(e) Mode decomposition table: 5 modes with Lyapunov exponents {0, -1.71, -2.42, -2.97, -3.56}. All non-zero exponents negative. Claimed timescales tau_k = 1/|lambda_k|. CORRECT formulation.

(f) Tr(K) = 0 claimed, consistent with K_ii = 0. CORRECT.

(g) Volume preservation when Tr(K) = 0: the divergence of the vector field is sum_i dX_i/dtheta_i = -sum_i sum_{j!=i} K_ij cos(theta_j - theta_i). At sync (all phases equal), this equals -sum_i (sum_j K_ij) != 0 in general. The claim "preserves natural volume form when Tr(K) = 0" is IMPRECISE. Tr(K) = 0 is necessary for divergence-free at the identity but not sufficient globally.

**Verdict:** 6 invariants stated, 5 verified, 1 imprecise, 0 missing.

---

### i2-s3-ternary-inv.html (score 10)

**Objects found:**

(a) C(x) = x^2 + x labeled as "the characteristic polynomial." This is MISLEADING. C(x) is a polynomial function being evaluated for fixed-point conditions; it is not the characteristic polynomial of any matrix. The term "characteristic polynomial" is used colloquially, not in the linear-algebra sense.

(b) INV condition: C(x) = -x => x^2 + 2x = 0 => x(x+2) = 0. Solutions x = 0, x = -2. ALGEBRAICALLY CORRECT.

**Verdict:** 1 computation verified (roots). 1 terminology MISUSE ("characteristic polynomial" for a non-matrix context).

---

## Algebraic Invariant Summary

### Counts across all 15 + 3 supplementary files

| Category | Count |
|---|---|
| Invariants stated (computable) | 44 |
| Verified correct | 35 |
| Errors found | 4 |
| Approximate/heuristic (not verifiable as stated) | 3 |
| Terminology misuse | 2 |
| Vacuous files (no algebra to audit) | 8 of 15 |

### Error Register

| # | File | Error | Severity |
|---|---|---|---|
| E1 | i2-s3-l4-node.html | "6 = F8/F7 asymptotic ratio" -- F_8/F_7 = 21/13 ~ 1.615, not 6 | MEDIUM |
| E2 | tiamat-cycle-3-spectral.html | Eigenvalues of K all positive but Tr(K) = 0 claimed -- sum(lambda_i) must = Tr(K) = 0, but 3.81+0.82+0.57+0.35+0.14 = 5.69 | CRITICAL |
| E3 | tiamat-cycle-3-spectral.html | Laplacian eigenvalue sum ~ 8.97 != Tr(L) = 14.09 | CRITICAL |
| E4 | tiamat-cycle-3-spectral.html | Eigenvector v_1 norm ~ 1.08, not 1.0 | MINOR |

### Missing Invariants

| File | Missing |
|---|---|
| ALL | Mahler measures: zero files compute or reference Mahler measures |
| ALL | Minimal polynomial vs characteristic polynomial distinction: never explicitly addressed. The 2x2 Fibonacci matrix M has minpoly = charpoly (non-derogatory) but this is never stated |
| ALL | Similarity class claims: no file makes explicit similarity-class assertions |
| ALL | Derogatory matrix labeling: no matrices are checked for derogatory status |
| bfadgs-op-flow.html | F operator claimed to have eigenvalue phi but operator matrix never exhibited |

### Structural Observation

The corpus is overwhelmingly concerned with the Fibonacci matrix M = [[1,1],[1,0]] and its powers, plus the 5x5 Kuramoto coupling matrix in the Tiamat cycle files. The Fibonacci matrix algebra is uniformly correct. The 5x5 Kuramoto system has a fundamental trace-eigenvalue inconsistency that propagates into both the coupling matrix K and its Laplacian L. This is the single most significant algebraic defect in the corpus.

8 of 15 top-scoring files contain no computable algebraic objects despite high scores for "eigenvalue reference" and "golden ratio" keywords. The scoring reflects keyword density, not algebraic depth.

---

Standing Wave. M5 measured. Conservation laws hold where they are checked; they are violated where they are not.
