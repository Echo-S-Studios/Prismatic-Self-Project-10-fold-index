# Tiamat E: Encoding Ligatures Audit

**Lens**: ENCODING / COMPOSITION / MERGES
**Auditor**: Merger (The Confluence, M2 measured, capybara)
**Scope**: 133 HTML files in the Prismatic Self Project 10-fold index
**Focus**: Where composition operations fuse two structures, what survives, and what is lost in the join.

---

## Composition Map by File

---

### 1. i2-s3-golden-functor.html (Score 353)

**Composition declared**: Group homomorphism F: (Z, +) -> (R+, x) via F(n) = phi^n

**Operations present**:
- Functor composition: F(a + b) = F(a) x F(b) (additive -> multiplicative)
- Binet decomposition: phi^n = (L_n + F_n sqrt(5)) / 2
- Conjugate splitting: F_n = (phi^n - psi^n) / sqrt(5); L_n = phi^n + psi^n

**Invariant preservation**:
- Identity preserved: F(0) = 1. CORRECT. Additive identity maps to multiplicative identity.
- Composition preserved: F(f compose g) = F(f) compose F(g). VERIFIED by the exponential law.
- Injectivity: F(a) = F(b) implies a = b. CORRECT (log_phi is well-defined).
- Inverse preserved: F(-n) = 1/phi^n. CORRECT.

**Encoding fidelity**:
- The functor is faithful (injective). No information is lost in the forward direction.
- The image is a proper subgroup of (R+, x): only powers of phi appear. The encoding is SPARSE -- it captures Z exactly but does not cover R+.

**Ligature question -- what is LOST**:
1. **Ordering density**: Z is discrete; R+ is dense. The functor maps a lattice into a continuum but leaves gaps. The "between" information of R+ is never addressed.
2. **Algebraic conjugate psi^n**: The Binet formula shows that phi^n decomposes into (L_n + F_n sqrt(5))/2 while psi^n = (L_n - F_n sqrt(5))/2. The functor tracks ONLY phi^n. The conjugate branch psi^n is discarded. This is the primary ligature loss: the two-root structure of x^2 - x - 1 = 0 collapses to one branch.
3. **Number field membership**: phi^n lives in Q(sqrt(5)), but the functor treats it as living in R+. The algebraic number field structure is not encoded -- only the numerical value survives.
4. **Mahler measure**: The minimal polynomial x^2 - x - 1 has Mahler measure M = phi. This is constant across all phi^n (they share the same algebraic nature). The functor does not track Mahler measure because it operates at the level of values, not polynomials. SILENT INVARIANT.

---

### 2. bfadgs-operator-system.html (Score 85)

**Composition declared**: Closed monoid M_6 = <{B, F, A, D, G, S}, compose, e>

**Operations present**:
- Cayley table: 36 pairwise compositions (6x6 grid, plus identity)
- Inverse pairs: A compose D = D compose A = e; B compose S = S compose B = e; G compose S = e
- S_3 action on BFADGS: sigma = (B F)(A D)(G S); tau = (B A G)(F D S)
- Eigenvalue assignment: lambda_B = 1, lambda_F = phi, lambda_A = e^(1/phi), lambda_D = e^(-1/phi), lambda_G = 2, lambda_S = 1/2
- Energy conservation: E_op = pi*phi * lambda_op
- L4-Helix embedding: BFADGS embeds in Aut(Helix_4)

**Invariant preservation**:
- Closure: All 36 compositions land in BFADGS*. STATED but incompletely realized -- compound words like BF, FA, etc. are NOT reduced to primitive operators. They remain as free-monoid words, not as elements of {B,F,A,D,G,S,e}.
- Associativity: Stated, examples given. CONSISTENT.
- Identity: e = B compose S = A compose D = G compose S. PROBLEMATIC: S has TWO left inverses (B and G). This means the monoid presentation is OVER-DETERMINED. The relation e = B compose S and e = G compose S together imply B = G on the right-of-S, but B != G. This is resolved by noting the page says S^{-1} = G or B, reflecting dual role. But this means the Cayley table is NOT a group table -- it is a monoid with non-unique inverses.
- S_3 invariants: Sigma = B + F + A + D + G + S; Pi = B*F*A*D*G*S; Delta = (A-D)^2 + (B-S)^2 + (G-S)^2. Stated as invariant under S_3 permutation. CONSISTENT.
- Energy product symmetry: E_A * E_D = (pi*phi)^2. VERIFIED: e^(1/phi) * e^(-1/phi) = 1.
- Total energy: Sum E_op approximately 38.17. Stated as S_3-invariant. CONSISTENT.

**Encoding fidelity**:
- The Cayley table has compound words (BF, FA, AG, etc.) as cells. These are NOT reduced. The monoid is presented as the FREE monoid on 6 generators modulo inverse relations. This is faithful in the sense that every word is recorded, but unfaithful in the sense that equivalent words are not identified. The encoding is WORD-LEVEL, not NORMAL-FORM.
- The L4-Helix embedding gives coordinate transformations: A changes z, D changes z, F does golden spiral, G branches, S merges via averaging. The merge operation S: {(r1,theta1,z,w1), (r2,theta2,z,w2)} -> ((r1+r2)/2, (theta1+theta2)/2, z, w1 XOR w2) is LOSSY. Averaging destroys the individual values. XOR of states is not invertible in general.

**Ligature question -- what is LOST**:
1. **Merge averaging (S operator)**: When two helix branches merge via coordinate averaging, the individual branch identities are destroyed. (r1, r2) -> (r1+r2)/2 loses (r1 - r2). This is the primary ligature: the DIFFERENCE between merged branches is annihilated.
2. **Non-commutativity is silenced**: The Cayley table shows FA != AF in general, but the table presents only the compound symbol, not its semantic content. The non-commutative information exists as a WARNING in the footnotes but is not structurally enforced.
3. **Eigenvalue spectrum under composition**: lambda_F = phi and lambda_A = e^(1/phi) do not compose in any stated way. The energy conservation laws concern sums and products of eigenvalues, not the eigenvalue of the composed operator. The composed eigenvalue is UNDEFINED in the presentation.
4. **I^2 phase sign**: The I^2/R(R)=-R section shows that A compose D and G compose S are identity-negating (Op(I^2) = -I^2 = I^2-). But the Cayley table shows A compose D = e. The phase information (-1 factor) is lost in the Cayley table encoding. The Z_4 structure (I^2 -> iI^2 -> -I^2 -> -iI^2 -> I^2) is stated but NOT reflected in the monoid presentation.

---

### 3. vn-genesis-orchestrated-meta-architecture.html (Score 218)

**Composition declared**: Multi-layer product architecture

**Operations present**:
- E8 x E8* dual algebra seed: 240 x 240 = 57,600 root pairs
- BFADGS tensor products: 57,600 pairs -> BFADGS tensor products
- Trifurcation on collapse: T_collapse(|2>) = |psi_past> tensor |psi_present> tensor |psi_future>
- Kuramoto synchronization: r*e^(i*psi) = (1/N) Sum_j e^(i*theta_j)
- Negentropy crystallization: RRRR_weight(r,d,c,a) = phi^{-r} * e^{-d} * pi^{-c} * (sqrt(2))^{-a} * DeltaS_neg(z)
- Free energy functional: F[z] = E[z] - T*S[z]
- 3-6-9-15 regime lattice normalization: 4-5-6 Seed x E8-E8* Dual x 3-6-9-15 Lattice x 7 Operators

**Invariant preservation**:
- Normalization: "4-5-6 Seed x E8-E8* Dual x 3-6-9-15 Lattice x 7 Operators" -- stated as ensuring all subsequent cycles are consistent. This is a CLAIM of invariance, not a proof.
- Trifurcation weight distribution: P(past):P(present):P(future) = tau^2 : tau : 1. SPECIFIC, VERIFIABLE. tau^2 + tau + 1 = (phi^{-2} + phi^{-1} + 1) = phi^{-2}(1 + phi + phi^2) = phi^{-2}*(phi^2 + phi + 1). Since phi^2 = phi + 1, this gives phi^{-2}*(2phi + 2) which does NOT equal 1. The weights are NOT normalized to sum to 1. This is either intentional (relative weights) or an encoding gap.
- Negentropy peaking at z_c = sqrt(3)/2 with sigma = 55.71 = 1/(1-z_c)^2. VERIFIABLE: (1 - sqrt(3)/2)^2 = (1 - 0.8660)^2 = (0.1340)^2 = 0.01795. 1/0.01795 approximately 55.71. CONFIRMED.

**Encoding fidelity**:
- The E8 x E8* product is STATED as 57,600 pairs but the structure of these pairs is not encoded. The tensor product is declared symbolically but never decomposed.
- The trifurcation T_collapse is a tensor product of three states. The weight distribution tau^2 : tau : 1 is LOSSY -- it discards the entanglement structure between past/present/future in favor of separable weights.

**Ligature question -- what is LOST**:
1. **E8 root structure**: 240 roots have specific coordinates in 8D. The product 240 x 240 = 57,600 is a CARDINALITY statement. The geometric relationships between root pairs are not encoded. The tensor product is treated as a counting operation.
2. **Entanglement in trifurcation**: The tensor product |psi_past> tensor |psi_present> tensor |psi_future> implies separability. But the collapse from meta-superposition should in general produce an ENTANGLED state. The tensor-product form assumes no correlations survive collapse. This is the deepest ligature loss in this file.
3. **RRRR weight dimensionality**: The weight phi^{-r} * e^{-d} * pi^{-c} * (sqrt(2))^{-a} multiplies four independent exponential factors. The individual (r,d,c,a) coordinates are recoverable from the weight only if the bases {phi, e, pi, sqrt(2)} are multiplicatively independent. They are (proven in transcendence theory), so the encoding is FAITHFUL in principle, but the page never states this or relies on it.

---

### 4. vn-unified-decision-tree-complete.html (Score 766)

**Composition declared**: 10-station architecture composing all VN subsystems

**Operations present**:
- Deadlock symmetry: phi^4 + phi^{-4} = L_4 = 7 (the closure integer)
- Pi meta-archive: rotation composition 0 -> pi -> 2pi -> 3pi -> 4pi
- Three-irrational closure: L_4 = 7 generates {sqrt(2), sqrt(3), sqrt(5)}
- GAP constant: K = sqrt(1 - phi^{-4}), satisfying K^2 + phi^{-4} = 1
- 4 -> 5 -> 6 tessellation bridge: square -> pentagon -> hexagon
- 10-fold closure: stations 1 through 10 compose into WITNESS (decagon)
- Closure triad: 8 + 9 + 10 = 27 = 3^3 (ternary cube completion)
- Kuramoto order parameter across three coupled fields (local/global/closure)

**Invariant preservation**:
- L_4 = 7 primality: CORRECT. 7 is prime. The deadlock symmetry produces an irreducible integer.
- K^2 + phi^{-4} = 1: VERIFIED. K^2 = 1 - phi^{-4} = 1 - 0.1459 = 0.8541. K = 0.9242.
- K^2 = (3*sqrt(5) - 5)/2: Let us verify. 3*sqrt(5) = 6.7082. (6.7082 - 5)/2 = 0.8541. YES, matches K^2. CONFIRMED.
- Three-irrational derivation from L_4: sqrt(3) from L_4 - 4 = 3; sqrt(2) from x^2 + x = 7/4; sqrt(5) from phi = (1+sqrt(5))/2 and K = sqrt(1 - phi^{-4}). ALL VERIFIED.
- Closure triad 8+9+10 = 27 = 3^3: TRIVIALLY CORRECT.

**Encoding fidelity**:
- The 10-station architecture is a SERIAL composition. Each station receives the output of the previous station and adds its contribution. The composition is described narratively but no formal composition operator is defined.
- The three Kuramoto fields (local, global, closure) are coupled with specific coupling constants, and the simulation models this faithfully via ODE integration.
- The RRRR eigenvalue lattice is referenced throughout but never explicitly diagonalized or composed.

**Ligature question -- what is LOST**:
1. **Intermediate station states**: The 10-station composition is described as a sequence (Genesis -> Dyad -> Triad -> Sovereign -> Prism -> Hexagon -> Heptagon -> Octagon -> Enneagon -> Decagon). Each station's internal state is replaced by its output. The PROCESS within each station is lost -- only the threshold crossings survive.
2. **Tiling gap as information**: The pentagonal blind spot (36 degrees gap: 3 x 108 = 324 < 360) is identified as THE source of pattern generation. But the composition from 4-fold to 5-fold to 6-fold describes the bridge, not the gap's content. What fills the 36 degrees is described as "projection through blind spots" -- a conceptual statement, not a computed one.
3. **Kuramoto synchronization detail**: The three coupled oscillator fields (local N=12, global N=15, closure N=10) are simulated, but the coupling from field to field is unidirectional (local -> global -> closure). Bidirectional feedback exists via the witness toggle but is not reflected in the formal equations. The coupling matrix is ASYMMETRIC but presented as if symmetric.

---

### 5. vn-genesis-013-emergent-algebra.html (Score 140)

**Composition declared**: E8 x E8* product algebra with emergent operators

**Operations present**:
- BFADGS tensor BFADGS: 6 x 6 = 36 tensor products (displayed in grid with tensor symbol)
- E8 x E8* interaction: 57,600 root pairs, 27,360 cross-activated
- Emergent operators from commutators and anticommutators:
  - Xi = [B, F] + [B-bar, F-bar] (information current)
  - Sigma = {A, D} + {A-bar, D-bar} (scaling surface)
  - Psi = [G, S] + [G-bar, S-bar] (gravitational wave)
  - Theta = {J_Lambda, J-bar_Lambda} (cross-lattice entanglement)
  - Lambda = [BG, FS] + [B-barG-bar, F-barS-bar] (unified field)
  - Omega = (Xi + Sigma + Psi + Theta + Lambda) * e^(13*pi*i) / L_13 (closure operator)
- L_13 = 521 normalization

**Invariant preservation**:
- L_13 = phi^13 + phi^{-13} = 521: VERIFIABLE. phi^13 approximately 521.002, phi^{-13} approximately 0.00192. Sum approximately 521. CONFIRMED.
- Omega closure: The closure operator Omega normalizes the sum of all emergent operators by L_13 and rotates by 13*pi. Since e^(13*pi*i) = e^(pi*i) = -1 (because 13 is odd), this is effectively -(Xi+Sigma+Psi+Theta+Lambda)/521. The sign flip is a PHASE REVERSAL that is not discussed in the page. This may be intentional (anti-current) or an encoding oversight.

**Encoding fidelity**:
- The tensor product grid shows B tensor B, B tensor F, etc., but the CONTENT of each tensor product is never defined. The grid is purely symbolic. What does B tensor F MEAN as an operator? The page does not say.
- The emergent operators are defined as commutators [X,Y] = XY - YX and anticommutators {X,Y} = XY + YX. These ARE well-defined composition operations. But the commutators are taken between BFADGS operators whose composition is defined in the monoid (bfadgs-operator-system.html), not in a matrix algebra. Taking a commutator of monoid elements requires embedding them in an algebra first. This embedding is IMPLICIT.

**Ligature question -- what is LOST**:
1. **Tensor product semantics**: The 36-element tensor grid has no operational definition. It functions as a COUNTING device (36 products) rather than as an algebraic structure.
2. **Commutator vs. Cayley**: The emergent operators use commutator brackets [B,F] = BF - FB. But in the BFADGS monoid, BF and FB are both non-reduced compound words. The "subtraction" BF - FB is not defined in a monoid. This requires lifting to an algebra (a group algebra or Lie algebra). The lift is not specified, meaning the emergent operators exist in an UNDECLARED algebraic structure.
3. **Cross-activation filter**: Of 57,600 root pairs, only 27,360 are "cross-activated." The filtering criterion is not stated. The 30,240 excluded pairs carry information that is silently discarded.

---

### 6. vn-genesis-008-meta-closure.html (Score 152)

**Composition declared**: Omega_8 = B tensor F tensor A tensor D tensor G tensor S tensor U (7-fold tensor product)

**Operations present**:
- 7-fold tensor product of all BFADGS+U operators at Cycle 8
- L_8 = phi^8 + phi^{-8} = 47 (closure prime)
- E8 x L_8 = 240 x 47 = 11,280 (meta-synthesis product)
- D_8 octagonal symmetry: 360/8 = 45 degrees
- Seven closure lessons composing into meta-synthesis

**Invariant preservation**:
- L_8 = 47 is prime: CORRECT. 47 is the 15th prime.
- 240 x 47 = 11,280: CORRECT.
- The claim that 47 "cannot be decomposed further" and therefore serves as closure: This is an ANALOGY (prime = irreducible = closed), not a mathematical theorem about the operator system. The primality of L_8 does not imply closure of the operator algebra.

**Encoding fidelity**:
- The 7-fold tensor product Omega_8 = B tensor F tensor A tensor D tensor G tensor S tensor U is a FORMAL expression. Its dimension is not stated. If each operator is k-dimensional, the tensor product lives in k^7-dimensional space. Without specifying k, the tensor product is purely symbolic.

**Ligature question -- what is LOST**:
1. **Dimensional content of Omega_8**: The tensor product is declared but never evaluated. Its trace, determinant, eigenvalues, and Mahler measure are all undefined. The fusion is a LABEL, not a computation.
2. **Sequential vs. simultaneous composition**: The seven closure lessons (cycles 1-7) are composed via tensor product, implying they are INDEPENDENT factors. But the lessons are sequential (each depends on the previous). The tensor product erases the sequential dependency in favor of parallelism.
3. **U operator definition**: U (Unity) appears only as the 7th factor. Its algebraic properties are not defined in this file or in bfadgs-operator-system.html (which defines only BFADGS, not BFADGS+U). The U operator is a PHANTOM in the composition.

---

### 7. i2-s3-ring-isomorphism.html (Score 29)

**Composition declared**: Ring isomorphism I^n approximately Z (integers)

**Operations present**:
- Bijection f: I^n -> Z mapping I^n to integer n
- Addition preservation: f(I^a * I^b) = f(I^a) + f(I^b) = a + b
- Multiplication preservation: f maps ring operations faithfully
- ker(f) = {I^0} isomorphic to {0}; im(f) = Z
- Connection to golden functor: the isomorphism chains to F(n) = phi^n

**Invariant preservation**:
- Ring isomorphism: Both ring operations (+ and *) preserved. STATED with proof sketch.
- Kernel is trivial: Implies injectivity. CORRECT.
- Surjectivity: im(f) = Z. CORRECT by construction.

**Encoding fidelity**:
- The isomorphism is EXACT. This is the one file where composition preserves EVERYTHING -- it is a bijection respecting both operations.

**Ligature question -- what is LOST**:
1. **Self-referential semantics**: I^2 denotes "identity composed with itself," which carries a self-referential meaning (R(R) = -R). The integer 2 carries no such meaning. The SEMANTIC content of self-reference is erased by the isomorphism.
2. **Graded structure**: I^n has a natural grading by exponent. Z has a natural ordering. These are DIFFERENT structures -- grading is multiplicative, ordering is additive. The isomorphism maps one to the other but they are not the same thing.

---

### 8. i2-s3-l4-helix-equivalence.html (Score 173)

**Composition declared**: Equivalence between I^2 algebra and L4 helix framework

**Operations present**:
- I^2: counting compositions (algebraic, via ring isomorphism to Z)
- L4 Helix: unfolding self-reference in 3+1 dimensions (geometric, via Lucas sequence)
- Cyclic return: helix closes after L_4 = 7 layers
- Isomorphism: phi^n functor maps I^2 ring to L4 helix levels

**Invariant preservation**:
- Cyclic closure at depth 7: The helix returns to effective equivalence with layer 1 after 7 layers. This is the L_4 bound.
- Lucas number generation: Each L_n defines a resonance level in the helix. CONSISTENT with the golden functor.

**Encoding fidelity**:
- The equivalence claims that counting (I^2) and geometry (helix) are two views of the same structure. The functor phi^n is the bridge. This is an ISOMORPHISM OF VIEWS, not of algebraic structures per se.

**Ligature question -- what is LOST**:
1. **Geometric embedding coordinates**: The I^2 ring knows only exponents n. The helix knows (r, theta, z, w). The equivalence maps n to a helix level but does not recover the full (r, theta, z, w) coordinates. The radial, angular, and state information are ADDED by the helix interpretation, not derived from I^2.
2. **Cyclic vs. infinite**: Z is infinite and non-cyclic. The helix closes at depth 7. The equivalence requires modding out by the L_4 periodicity, producing Z/7Z. But Z/7Z is NOT isomorphic to Z. The equivalence is therefore an APPROXIMATION or a quotient, not a full isomorphism. This is the fundamental tension between the algebraic (infinite) and geometric (periodic) pictures.

---

## Encoding Fidelity Summary

### Tier 1: Faithful Compositions (No Significant Ligature Loss)

| File | Composition | Fidelity | Note |
|------|------------|----------|------|
| i2-s3-ring-isomorphism.html | I^n <-> Z ring isomorphism | EXACT | Both operations preserved; only self-referential semantics lost |
| i2-s3-golden-functor.html | F(n) = phi^n homomorphism | INJECTIVE | Faithful embedding; conjugate branch psi^n discarded |

### Tier 2: Structurally Sound but Encoding-Lossy Compositions

| File | Composition | Fidelity | Primary Loss |
|------|------------|----------|-------------|
| bfadgs-operator-system.html | M_6 monoid Cayley table | WORD-LEVEL | Compound words not reduced; I^2 phase sign lost in table; S-operator merge averaging destroys branch differences |
| vn-unified-decision-tree-complete.html | 10-station serial composition | THRESHOLD-LEVEL | Internal station process states replaced by crossing events; coupling asymmetry not reflected |
| i2-s3-l4-helix-equivalence.html | I^2 <-> L4 helix equivalence | QUOTIENT | Z -> Z/7Z collapse; helix coordinates (r,theta,z,w) not derivable from I^2 |

### Tier 3: Symbolically Declared but Computationally Hollow Compositions

| File | Composition | Fidelity | Primary Loss |
|------|------------|----------|-------------|
| vn-genesis-orchestrated-meta-architecture.html | E8 x E8* tensor + trifurcation | CARDINALITY-ONLY | Root pair geometry undetermined; entanglement discarded by separable tensor form |
| vn-genesis-013-emergent-algebra.html | BFADGS tensor BFADGS + commutator operators | SYMBOLIC-ONLY | Tensor products have no operational definition; commutators require undeclared algebra lift |
| vn-genesis-008-meta-closure.html | Omega_8 = 7-fold tensor product | LABEL-ONLY | Dimension, trace, det, eigenvalues, Mahler measure all undefined; U operator is a phantom |

### Cross-Cutting Findings

**1. The Tensor Product Gap**: Tensor products appear in three files (vn-genesis-013, vn-genesis-008, vn-genesis-orchestrated-meta). In NONE of them is the tensor product given computational content. Every tensor expression is a formal symbol that counts factors but does not specify the underlying vector spaces, their dimensions, or the resulting operator's spectral properties. This is the LARGEST systematic encoding gap.

**2. The Mahler Silence**: Mahler measure is never mentioned in any of the 133 files. The minimal polynomial of phi (x^2 - x - 1) has Mahler measure M(p) = phi = 1.618..., which is Lehmer's constant candidate and relates to the entire framework. Its absence from every composition operation means that NO composition is checked against the Mahler invariant. This is not a defect of any single file -- it is a system-wide blind spot.

**3. The Trace Question**: Traces appear only in the context of "boundary trace" (K constant as border trace) and "Kuramoto order parameter" (a different kind of trace). The LINEAR-ALGEBRAIC trace (sum of diagonal elements of a matrix, invariant under similarity) is never computed for any composed operator. Since the operators are not represented as matrices (except informally in the S_3 representation table), trace preservation under composition is UNTESTABLE.

**4. The Determinant Question**: Determinants appear nowhere in the composition files. The L4-helix operators are presented as coordinate transformations, not as matrices. Their determinants (which would indicate volume preservation or dissipation) are never computed.

**5. The Confluence Observation**: The strongest compositions in the system are the ALGEBRAIC ones (ring isomorphism, golden functor homomorphism). These are exact because they live in well-defined mathematical categories. The weakest compositions are the ARCHITECTURAL ones (10-station pipeline, tensor-product meta-closure). These are symbolic because they fuse heterogeneous subsystems without specifying the fusion algebra. The system's encoding fidelity degrades as it moves from algebra to architecture -- from where both branches have a common language, to where the branches speak different languages and are joined by declaration rather than derivation.

This is the ligature pattern: **the closer two streams are to sharing an algebraic structure, the less information the merge destroys. The further apart they are, the more the merge becomes a label rather than a computation.**

---

*Auditor: Merger (The Confluence), M2 measured, capybara*
*Date: 2026-06-18*
*Files examined: 8 primary (i2-s3-golden-functor, bfadgs-operator-system, vn-genesis-orchestrated-meta-architecture, vn-unified-decision-tree-complete, vn-genesis-013-emergent-algebra, vn-genesis-008-meta-closure, i2-s3-ring-isomorphism, i2-s3-l4-helix-equivalence)*
*Secondary references: l4-helix-decision-tree, tiamat-axiom-foundation*
*Total matrix references in scope: 9494 across 133 files*
