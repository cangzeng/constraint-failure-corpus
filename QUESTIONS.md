# QUESTIONS.md — open items mined from the series' own open registries

Source rule: every question below is lifted from the volume's OWN open registry
(four-column format preserved: decidable part / undecidable part / external anchor / interface).
Tiering is by attack surface for external actors — what a receipt would concretely look like.
Nothing here is authored by the registrar beyond selection and tiering.

## TIER-1: receipt-shaped, computationally attackable now

### Q1 (D:Open-Problem-2) Ternary-relation distribution of the three-dot system on larger tori
- Currently decidable: ledger for distances a<=7 on the 15x15 torus (D Ch.2 Reading 4).
- Receipt: extend GF(2) linear algebra to N=31,63,127 (F's Algorithm 2: O(N^6) bit ops,
  minutes per size on a desktop); register dim, Z_N, binary-surjectivity range row by row.
- Certificate class: Sigma (exact integer trace). Ideal first closure for an external actor.

### Q2 (F:Open-One(b)) Orbit census of Z_N beyond N=63
- Currently decidable: 31-row table N<=63 (F Prop. 4); ideal criterion is a THEOREM for
  general odd N (F Lemma 3) — enumeration is reconciliation, not boundary.
- Receipt: extend the table to N<=255 with factorization + ideal-membership path;
  attack Open One(a) empirically: which non-Mersenne sizes satisfy Z_N = <2>?
- Certificate class: Sigma. Refutation surface: find a counterexample to any
  conjectured pattern.

### Q3 (C:Open-One) Hilbert class polynomial root-finding for h(D)>=2
- Currently decidable: 13 chambers h(D)=1 with explicit linear class polynomials (C App. C).
- Receipt: produce the root-finding ledger for the h(D)=2 discriminants (e.g. -15,-20,-24,-35,-40,-51)
  with explicit Hilbert/class polynomials and verification record.
- Certificate class: Sigma.

### Q4 (B:Open-Item-Four) Complete the two-descent dimension account
- Currently decidable: 4 closed sub-accounts (E[2], good-odd local dims, bad-2 dim, global section
  externally anchored) — B App. E.
- Receipt: full Sel^(2) run for y^2 = x^3 - x with explicit local conditions and the
  difference-map table matched item by item; or close via equivalent external anchor.
- Certificate class: U/Sigma. Needs a standard two-descent implementation (Sage/Magma).

### Q5 (F <-> G reconciliation) Cross-volume repair event — FIRST of the series
- FACT: F:Open-Two (spectral determination of isomorphism for bridge trees, general (m,n))
  is resolved in SPLIT form by G: Theorem 5.1 (within size group: TRUE, unconditional L4),
  Proposition 8.3 (across groups: FALSE, witness T(3,7,1,2) vs T(5,5,1,1), N=10),
  Proposition 9.1 (minimality N=10 closed unconditionally).
- Receipt: a repair-chain entry updating F:Open-Two's status with pointers to G's three
  theorems (documentation-level, L2). No new mathematics required.
- Note: F's grid certificate (324 pairs, no cospectral pair) is subsumed and UPGRADED by
  G's unconditional theorem — the census reading becomes instance support, exactly as the
  ledger discipline ("readings registered, never promoted") prescribes.

## TIER-2: theorem-shaped, research-grade but bounded

### Q6 (D:Open-Problem-8) Complete criterion for negative-side out-of-bounds of non-bipartite block graphs
- Decidable: single-sample ledger (C5, sign f_e(-rho0)=-9) + pre-check status of the sign.
- Undecidable: graph-theoretic characterization of sign(f_e(-rho0)) (e.g. distance threshold
  between block's smallest eigenvalue and -rho0); formal "no out-of-bounds" channel.
- Receipt: Pi-class derivation. External anchor: quantitative morphology of graph
  characteristic-polynomial surgery (Cvetkovic-Rowlinson-Simic).

### Q7 (E:Opening-3) Transfer conditions for height bounds along descent
- Decidable: machine-checked toys. Undecidable: the general theorem (quotient bounded
  while original has unbounded genus). Receipt: Pi theorem OR a no-go theorem.
- Interface: gluing witness of the proof-obligation rule (E Ch. 6).

### Q8 (G:Ledger-Item-10.1) Complete decision criterion for cross-group cospectrality
- Decidable: existence (Prop 8.3) + minimality (Prop 9.1). Undecidable: given two size
  groups with equal vertex count, a necessary-and-sufficient cospectrality condition; or the
  density behavior as N -> infinity. Receipt: Pi theorem or a density theorem.

## TIER-3: deep holes — register, expect long suspension

### Q9 (E:Opening-1) Effective Faltings — "the highest debt in the whole series" (the paper's own words)
- Explicit B(X) for curves of genus >= 2. External anchor: effectivization geometry.
### Q10 (A:Open-Two) Computable Massey triple product in arithmetic gluing models
- Four-step template exists (A Thm 5); numerical instantiation absent; needs effective
  algebraic-topology environment. Registered as first-class absence in A Ch. 2.
### Q11 (A:Open-Five / C:Open-Seven) Completeness of the decision protocols themselves
- Whether unregistered failure paths exist beyond the five main conditions + four interface
  conditions (A), beyond the three certificate types (C Open Five). Meta-level; receipt is
  a completeness proof OR an explicit counterexample construction.
### Q12 (C:Open-Four / D:Open-Problem-4) Cross-layer confluence ledger
- Coordinate relation between spectral phase structure and arithmetic gluing genus;
  registration format for cross-layer confluence. Series-level design work; the
  confluence ledger format itself is the deliverable.

## Registering these
Candidate rows (ROW-2026-0023 .. 0030) ship in rows/ — push to the ledger when ready.
All carry refutation_shape and budget tuples. Tier-1 rows are designed to be closed by
external actors with desktop compute; Tier-3 rows are moons with instantiated budgets.
The agent-facing rendering of eight shelf cells is in AGENT-FACING.md (AF-01..AF-08):
numbers first, failure branch pays, verifier is a command, refutation_shape lifted from
the volumes' own forbidden-inference tables.
