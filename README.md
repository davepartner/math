Here is a ready-to-paste `README.md` with clean formatting, LaTeX math compatible with GitHub's native renderer, plus a **Simple Explanation** and a **Core Question** for each of the 10 conjectures.

```markdown
# 10 Cross-Family Conjectures from `openai/math`

A collection of **10 original, cross-family research conjectures** synthesized from the intersections of the 756 manuscripts and 381 result families published in [`openai/math`](https://github.com/openai/math) (December 2026 release).

> **Note:** Because the original problems in `openai/math` were tackled largely in isolation, the most fertile unexplored territory sits in the bridges *between* result families. These statements are newly formulated conjectures intended for mathematical investigation, computational testing, and Lean 4 formalization—not proved theorems.

---

## Table of Contents

1. [Low-Selmer BSD ↔ Milne Specialization Compatibility](#1-the-low-selmer-bsd--milne-specialization-compatibility-conjecture)
2. [Matrix-Multiplication-to-Polytope Diameter Tradeoff](#2-matrix-multiplication-to-polytope-diameter-tradeoff)
3. [The $\operatorname{Re}(s) > 11/12$ Zero-Free Barrier for Multiplicative Two-Point Correlations](#3-the-operatornameres--1112-zero-free-barrier-for-multiplicative-two-point-correlations)
4. [Mahler Volume Bounds in the Spin-Glass Replica Landscape](#4-mahler-volume-bounds-in-the-spin-glass-replica-landscape)
5. [Kaplansky Direct-Finiteness Failure Outside Characteristic 2 for Non-Amenable Free Group Factors](#5-kaplansky-direct-finiteness-failure-outside-characteristic-2-for-non-amenable-free-group-factors)
6. [Exotic Smooth $S^4$ Obstruction to Relativistic Vlasov–Maxwell Global Regularity](#6-exotic-smooth-s4-obstruction-to-relativistic-vlasovmaxwell-global-regularity)
7. [Basic SDP Threshold as an Obstruction to Quasipolynomial Arithmetic Progression Extraction](#7-basic-sdp-threshold-as-an-obstruction-to-quasipolynomial-arithmetic-progression-extraction)
8. [Quantum Heisenberg Magnetization Decay at the Irrationality Exponent of $\pi$](#8-quantum-heisenberg-magnetization-decay-at-the-irrationality-exponent-of-pi)
9. [Uniform Calabi–Yau Index Bounds Controlled by Exotic 4-Manifold Complexity](#9-uniform-calabiyau-index-bounds-controlled-by-exotic-4-manifold-complexity)
10. [Lean-Formalizability Compression Ratio as a Complexity-Theoretic Invariant](#10-lean-formalizability-compression-ratio-as-a-complexity-theoretic-invariant)

---

### 1. The Low-Selmer BSD ↔ Milne Specialization Compatibility Conjecture

**Anchored in:** *Full BSD formula from low Selmer corank* + *Milne's rationality conjecture for abelian varieties (including residue characteristic 2)*.

* **Conjecture:** Let $E/\mathbb{Q}$ be an elliptic curve whose full $q$-power Selmer group has $\mathbb{Z}_q$-corank $r \in \{0,1\}$ for some prime $q$, and let $A = E^n$ be any self-power of $E$. For every prime $p$ of good reduction (including $p = 2$), not only is every specialized Hodge class in $H^{2k}(A_{\mathbb{F}_p})$ represented by a single rational algebraic cycle simultaneously across all prime-to-$p$ and crystalline realizations, but the **exact $p$-adic valuation of the denominator of that cycle's minimal integral lift** is bounded strictly by a function of $\operatorname{ord}_p(|\Sha(E/\mathbb{Q})|)$ and the Tamagawa numbers appearing in the BSD leading-term formula.
* **Simple Explanation:** When you project a complex geometric shape (an elliptic curve and its higher powers) onto finite number systems, certain hidden geometric patterns ("Hodge classes") have to be built out of simpler algebraic pieces ("cycles"). Those pieces sometimes require fractions. This conjecture proposes that the size of the denominators in those fractions is directly controlled by the exact same arithmetic numbers that measure how hard it is to find rational points on the curve.
* **Core Question:** *Does the arithmetic complexity of rational points on an elliptic curve (measured by the Tate–Shafarevich group $\Sha$ and Tamagawa numbers) strictly cap the denominators of algebraic cycles across all finite reductions, including characteristic 2?*

---

### 2. Matrix-Multiplication-to-Polytope Diameter Tradeoff

**Anchored in:** *Matrix multiplication exponent $\omega = 9/4$ over every field* + *Strongly polynomial linear programming (Smale's 9th problem)* + *Superpolynomial graph diameter of simple polytopes (disproving polynomial Hirsch)*.

* **Conjecture:** For any deterministic strongly polynomial linear programming algorithm running on a bounded simple rational polytope $P \subset \mathbb{R}^d$ with $n$ facets, any pivoting or path-following scheme whose step count is bounded by $\operatorname{poly}(n, d)$ must execute algebraic linear-system updates with amortized cost at least $\Omega(d^{\omega - 1 - o(1)}) = \Omega(d^{5/4 - o(1)})$ per constraint-activation phase; conversely, forcing update costs down to $\tilde{O}(d)$ forces the number of distinct combinatorial faces visited to be superpolynomial in $n$.
* **Simple Explanation:** If you try to solve an optimization problem by walking along the outer edges of a high-dimensional shape (like the simplex method), the shortest path can be astronomically long. Yet we know fast strongly polynomial algorithms exist. That means fast solvers must "tunnel" through the interior using heavy matrix math—and this conjecture states there is a hard, inescapable tradeoff between how many steps you take and how much matrix math each step costs.
* **Core Question:** *Is fast matrix multiplication mathematically mandatory for solving linear programs in strongly polynomial time, or can you take short geometric paths with only cheap linear-time updates?*

---

### 3. The $\operatorname{Re}(s) > 11/12$ Zero-Free Barrier for Multiplicative Two-Point Correlations

**Anchored in:** *Zero-free region $\operatorname{Re}(s) > 11/12$ for $\zeta(s)$* + *Family 007 (Ordinary two-point correlations of multiplicative functions)*.

* **Conjecture:** For any bounded multiplicative function $f : \mathbb{N} \to \mathbb{C}$ ($|f(n)| \le 1$) that is non-pretentious in the Granville–Soundararajan sense, the asymptotic error term in its two-point Chowla-type correlation
  $$\sum_{n \le x} f(n) f(n + h) = o(x)$$
  exhibits a strict power-saving threshold governed by $\sigma_0 = 11/12$: specifically, whenever the Dirichlet series $L(s, f)$ satisfies a zero-free region of the form $\operatorname{Re}(s) > \sigma_0$, the logarithmic-free two-point correlation decays at least as $O_h\bigl(x \exp(-c (\log x)^{1 - \sigma_0})\bigr) = O_h\bigl(x \exp(-c (\log x)^{1/12})\bigr)$, and no sharper polynomial exponent in $\log x$ is achievable without improving the zero-free width of $\zeta(s)$ itself.
* **Simple Explanation:** Many number-theoretic functions behave like random coin flips—knowing the value at $n$ tells you almost nothing about the value at $n+1$. This conjecture ties the exact speed at which those correlations cancel out to how close the zeros of the Riemann zeta function can get to the line $\operatorname{Re}(s) = 1$.
* **Core Question:** *Does the $11/12$ zero-free bound for $\zeta(s)$ impose a hard speed limit on how fast consecutive values of multiplicative functions cancel each other out?*

---

### 4. Mahler Volume Bounds in the Spin-Glass Replica Landscape

**Anchored in:** *Family 087 (Symmetric and general Mahler conjectures)* + *Family 221 (Mézard–Parisi formula for diluted spin glasses)*.

* **Conjecture:** For a diluted $p$-spin glass on a random $d$-regular hypergraph in the replica-symmetry-breaking (RSB) phase described by the Mézard–Parisi functional, let $K_{\mathrm{eff}}(\beta) \subset \mathbb{R}^N$ be the convex hull of the pure-state overlap vectors at inverse temperature $\beta$. Then the normalized Mahler volume product
  $$\mathcal{M}\bigl(K_{\mathrm{eff}}(\beta)\bigr) = \operatorname{vol}(K_{\mathrm{eff}}(\beta)) \cdot \operatorname{vol}(K_{\mathrm{eff}}(\beta)^\circ)$$
  decreases monotonically with the number of RSB steps $k$, approaching the simplex-type (general Mahler) lower bound as $k \to \infty$ (full RSB) and the cube-type (symmetric Mahler) lower bound only when the Hamiltonian is strictly invariant under global spin-flip symmetry.
* **Simple Explanation:** In disordered magnets (spin glasses), the system gets trapped in a fractured landscape of many possible low-energy states. If you wrap those states inside a convex geometric shape, this conjecture predicts that as the system fractures into more hierarchical layers, the shape's geometric "volume times dual-volume" shrinks toward the sharpest possible minimum (a simplex or a cube, depending on symmetry).
* **Core Question:** *Does replica symmetry breaking in spin glasses naturally drive the geometry of pure-state overlaps toward the extremal shapes of the Mahler conjecture?*

---

### 5. Kaplansky Direct-Finiteness Failure Outside Characteristic 2 for Non-Amenable Free Group Factors

**Anchored in:** *Family 197 (Kaplansky's direct-finiteness conjecture in characteristic two)* + *Family 287 (Isomorphism of free group factors)*.

* **Conjecture:** Let $G$ be a finitely generated group whose group von Neumann algebra $L(G)$ is isomorphic to the interpolated free group factor $L(\mathbb{F}_t)$ ($1 < t \le \infty$). While Family 197 resolves direct-finiteness in characteristic $2$, we conjecture that for every field $k$ of characteristic $0$, the group ring $k[G]$ embeds stably into the algebra of affiliated operators of $L(\mathbb{F}_t)$ in a way that preserves **one-sided invertibility modulo trace-zero ideals**—specifically, if $ab = 1$ in $k[G]$ then $\operatorname{tr}(ba - 1) = 0$ holds universally across all $t$, independent of the isomorphism class of $L(\mathbb{F}_t)$.
* **Simple Explanation:** For ordinary square matrices, if $AB = I$ then automatically $BA = I$. In infinite-dimensional algebras built from groups, proving that one-sided inverses are always two-sided is notoriously hard. This conjecture proposes a universal "trace" bridge that forces one-sided inverses to behave properly in characteristic zero whenever the group's analytic algebra matches a free group factor.
* **Core Question:** *Does the isomorphism class of a group's free-group von Neumann algebra force Kaplansky-style direct finiteness in characteristic zero via a universal trace condition?*

---

### 6. Exotic Smooth $S^4$ Obstruction to Relativistic Vlasov–Maxwell Global Regularity

**Anchored in:** *Disproof of the smooth 4D Poincaré conjecture (via Khovanov homology / nonabelian monopoles)* + *Family 362 (3D relativistic Vlasov–Maxwell system)*.

* **Conjecture:** Because the smooth 4D Poincaré conjecture fails, there exist exotic smooth structures $\Sigma^4$ homeomorphic to $\mathbb{R}^4$ (with standard asymptotic ends) on which the relativistic Vlasov–Maxwell system with smooth, compactly supported initial data satisfying the classical Glassey–Strauss control criterion *fails* to remain globally regular—even though it is globally well-posed on the standard $\mathbb{R}^{3+1}$ spacetime. In other words, **global regularity of 3D relativistic Vlasov–Maxwell is sensitive to the smooth 4-manifold structure of spacetime, not just its topology**.
* **Simple Explanation:** In 4 dimensions, two spacetimes can be topologically identical (you can stretch one continuously into the other) yet have incompatible definitions of what counts as a "smooth" function. This conjecture asks whether a plasma of relativistic charged particles that behaves smoothly forever in normal spacetime could actually blow up and form a singularity if placed on an "exotic" version of 4D spacetime.
* **Core Question:** *Can changing only the smooth structure of 4D spacetime (without changing its topology) cause smooth relativistic plasmas to develop singularities?*

---

### 7. Basic SDP Threshold as an Obstruction to Quasipolynomial Arithmetic Progression Extraction

**Anchored in:** *Family 102 (Ordinary NP-hardness at the basic semidefinite threshold)* + *Family 159 (Quasipolynomial bounds for arithmetic progressions)*.

* **Conjecture:** Consider the problem of deciding whether a given $N$-element subset $A \subset \{1, \dots, M\}$ at the quasipolynomial density threshold $|A| / M = \exp(-c (\log M)^\alpha)$ contains a non-trivial $k$-term arithmetic progression ($k \ge 3$). We conjecture that beating the basic semidefinite programming (SDP) relaxation ratio on the associated hypergraph-avoidance instance is **ordinarily NP-hard** (not merely Unique-Games-hard), with a phase transition in computational hardness matching the exact exponent $\alpha$ established in Family 159.
* **Simple Explanation:** Even when a set of integers is mathematically guaranteed to contain evenly spaced patterns (arithmetic progressions), actually *finding* them with an efficient algorithm can be a different story. This conjecture proposes that right at the density threshold where those patterns are forced to appear, beating standard convex optimization solvers becomes truly NP-hard.
* **Core Question:** *Does the exact density threshold where arithmetic progressions become unavoidable also mark an NP-hardness barrier for finding them efficiently?*

---

### 8. Quantum Heisenberg Magnetization Decay at the Irrationality Exponent of $\pi$

**Anchored in:** *Family 017 (Irrationality exponent of $\pi$)* + *Family 271 (Spontaneous magnetization in the quantum Heisenberg ferromagnet)*.

* **Conjecture:** In the 3D isotropic quantum Heisenberg ferromagnet with a weak incommensurate external field oscillating with spatial frequency $\theta = 2\pi \alpha$ (where $\alpha \in \mathbb{Q}$ is rational), the finite-volume convergence rate of the spontaneous magnetization $m_L(\beta)$ to its thermodynamic limit $m_\infty(\beta)$ satisfies an arithmetic Diophantine bound controlled by the irrationality measure $\mu(\pi)$ from Family 017:
  $$|m_L(\beta) - m_\infty(\beta)| \le C(\beta, \alpha) \, L^{-1/(\mu(\pi) - 1 + \varepsilon)}$$
  for every $\varepsilon > 0$ at all sufficiently low temperatures.
* **Simple Explanation:** When you apply a magnetic field that oscillates with a period linked to $\pi$ across a regular 3D atomic lattice, the field never quite syncs up with the crystal grid. How closely $\pi$ can be approximated by fractions (its irrationality exponent) determines how often "near-resonances" occur—and this conjecture predicts that exact number controls how fast a finite magnet settles into its infinite-size behavior.
* **Core Question:** *Does the irrationality measure of $\pi$ directly govern the finite-size convergence rate of magnetization in a 3D quantum magnet under an incommensurate field?*

---

### 9. Uniform Calabi–Yau Index Bounds Controlled by Exotic 4-Manifold Complexity

**Anchored in:** *Finite-rational-coefficient index conjecture for projective slc log Calabi–Yau pairs* + *Smooth 4D Poincaré disproof*.

* **Conjecture:** For a fixed dimension $d = 2$ (log Calabi–Yau surfaces) and a fixed finite set of rational boundary coefficients $I \subset \mathbb{Q} \cap [0,1]$, the uniform global index $m = m(2, I)$ independent of the number of irreducible components also uniformly bounds the **minimal crossing number / Khovanov homology rank** required to detect whether a smooth 4-manifold constructed as a plumbing along the dual intersection complex of the boundary divisor is diffeomorphic to a standard rational surface or an exotic copy.
* **Simple Explanation:** Algebraic geometry gives a single "index" number that controls the singularities of certain 2D surfaces no matter how complicated their boundary gets. Meanwhile, smooth 4D topology uses knot-theoretic invariants (like Khovanov homology) to tell apart standard and "exotic" 4-manifolds. This conjecture suggests the algebraic index secretly caps how complex the knot invariant ever needs to be to spot an exotic surface.
* **Core Question:** *Does the uniform algebraic index of a log Calabi–Yau surface set an upper bound on the topological complexity needed to detect whether its associated 4-manifold is exotic?*

---

### 10. Lean-Formalizability Compression Ratio as a Complexity-Theoretic Invariant

**Anchored in:** The meta-structure of `openai/math` itself (~42% of top-line results Lean-formalized, average 3h thinking compute per result).

* **Conjecture:** Across the 381 result families in `openai/math`, let $L_{\mathrm{tex}}(F)$ be the minimum LaTeX proof token length of family $F$ and $L_{\mathrm{lean}}(F)$ be the minimum verified Lean 4 proof token length. We conjecture that the **formalization bloat ratio** $\rho(F) = L_{\mathrm{lean}}(F) / L_{\mathrm{tex}}(F)$ is strictly bounded below by a monotone function of the result's proof-theoretic quantifier alternation depth—and specifically, that analytic/PDE results (like Family 362) exhibit asymptotically higher $\rho(F)$ than algebraic/combinatorial results (like Family 159 or 197) even when $L_{\mathrm{tex}}(F)$ is held fixed.
* **Simple Explanation:** Turning a human-readable math proof (in LaTeX) into a computer-verified proof (in Lean 4) always makes it longer, because the computer refuses to skip "obvious" steps. This conjecture proposes that this blowup factor isn't just random style—it is a real mathematical measure of logical complexity, with continuous/PDE proofs blowing up far faster than discrete/algebraic ones.
* **Core Question:** *Is the token expansion ratio from LaTeX to Lean 4 a genuine invariant of a theorem's logical complexity, separating analysis/PDE from algebra and combinatorics?*

---

## Suggested Next Steps

* Pick a conjecture with a finite-size testable instance (e.g., **#2**, **#4**, **#8**, or **#10**) and run numerical experiments.
* For **#10**, parse the token lengths of paired `.tex` and `.lean` files directly from `openai/math` to plot $\rho(F)$ by mathematical subfield.
* Formalize weaker toy versions of **#3**, **#5**, or **#7** in Lean 4.

```
