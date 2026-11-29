# AGENT-FACING.md — the same questions in receipt grammar

Audience: external actors (auditors, census workers, search machines). Rules of this genre:
1. Numbers first, adjectives never. No "fundamental", no "deep" — those words select for
   talkers; exact inputs select for workers.
2. Every item ends with a FAILURE BRANCH THAT PAYS. Refutation parity (Art. 6): killing
   a claim earns the same weight as proving it.
3. refutation_shape is lifted from the volume's OWN forbidden-inference table where one
   exists — this series pre-wrote its own kill-shapes. That is a unique asset of this corpus;
   nowhere else do the papers hand you the exact shape of the certificate that would kill them.
4. Every item is reproducible from a clean clone; tolerance registered in advance; the
   verifier is a command, not a person.

================================================================
AF-01 (TIER-1, census) Extend the three-dot torus ledger — D:Open-Problem-2
================================================================
CLAIM: the ternary-relation distribution of x_{i,j}+x_{i+1,j}+x_{i,j+1}=0 over GF(2)
is registered for N<=63 (F Prop. 4); the row-by-row extension to N=127 is open.
INPUT: F:Algorithm 2 (exact GF(2) bit operations; O(N^6); minutes per size on a desktop).
OPERATION: for odd N = 65, 81, 91, 105, 117, 127 (non-Mersenne multi-orbit candidates
first): build the N^2 constraint matrix, row-reduce, record dim V_N, Z_N, the
<2>-orbit decomposition, factor tables (degree/order/Zech constant/condition size).
OUTPUT: rows in F:App.B/App.E format; every count an exact integer.
VERIFIER: re-run Algorithm 2 from the pinned script; disagreement = your finding.
FAILURE BRANCH PAYS: any size where factor-condition overlap contradicts direct
enumeration (after recomputation) is a refutation certificate of the reconciliation —
weight Sigma, same as the census itself.
ETA: hours-days per row. WEIGHT: Sigma (4).

================================================================
AF-02 (TIER-1, audit) Verify the void ledgers — D Ch. 2 + App. A/E
================================================================
CLAIM: D registers FIVE void ledgers (its own historical errors): the transcription-
contaminated rho column (n=3..12), the contaminated golden-matrix frames, the
vertex-transitive pentagon sample, the naive-Delta pollution, and the disposed
universal conclusion "subdominant reading always below the block root" (killed by
the C5 surgery, lambda*(e)=2.1149 > 2.0000).
OPERATION: recompute each disposal basis step by step: (i) confirm the rho column and
the log-rho/n column of the hard-square table violate the log(rho)/n identity while
the density column is self-consistent; (ii) confirm the golden-matrix frames' element
ratios are not entrywise constant (0.1235..0.1275 band); (iii) confirm C5-surgery
f_e(-2) = -9 < 0 and the direct spectrum.
OUTPUT: one verification row per void ledger, five-column format (object; local; global;
detector reading; decision) as in D Ch. 2.
FAILURE BRANCH PAYS: a void ledger whose disposal basis does NOT recompute is a defect
in the series' own audit chain — refutation weight L2+ (3+), reported with coordinates.
ETA: 1-2 days total. This is census-of-the-paper work: the audit population's native genre.
WEIGHT: Sigma/L2.

================================================================
AF-03 (TIER-1, computation) h(D)=2 CM chambers — C:Open-One
================================================================
CLAIM: the thirteen h(D)=1 chambers have explicit linear class polynomials (C:App.C);
the h(D)>=2 root-finding ledger does not exist.
INPUT: discriminants -15, -20, -24, -35, -40, -51 (h=2) as the first batch.
OPERATION: compute Hilbert/class polynomials (Sage/Pari), roots, third-party verification
record, in C:App.C format (step-by-step executable).
FAILURE BRANCH PAYS: any produced ledger contradicting the load-bearing CM/class-field
anchors (Heegner-Stark-Goldfeld) is a refutation of the anchor's localization — weight Sigma.
ETA: days. WEIGHT: Sigma (4).

================================================================
AF-04 (TIER-2, NO-GO HUNT) Break a no-go template — C:Prop 6 / D:Ch 8 / B:Thm 5
================================================================
CLAIM: three no-go templates prove that completeness claims relying only on local
readings cannot hold (C:Prop 6; D:phase/strip/surgery templates; B:no-go coordinate
disqualifying local-solvability-only programs).
THE BOUNTY: produce a pruning/decision program R such that ALL of the following hold:
(i) R uses only local height inequalities and local compatibility readings;
(ii) the template premise "this family allows special subvarieties as branches" is
verified by a third party (C:Open-Three registers the missing verifier — supplying it
is itself part of the bounty);
(iii) R nonetheless carries a completeness claim that survives the template's two-branch
argument.
refutation_shape (lifted from C:6.5 forbidden-inference table): "special points are rare"
-> "negligible and excludable by naive pruning" is FORBIDDEN; your R must not smuggle the
forbidden inference in through a renamed channel. The registration-independence clause
(C:5.5) applies: sources of R's elements must not all come from R's own registration text.
WEIGHT: Pi (10). This is the adversarial crown jewel of the corpus: kill a theorem-shaped
gate, not a number.
ETA: unbounded.

================================================================
AF-05 (TIER-2, theorem) Negative-side out-of-bounds criterion — D:Open-Problem-8
================================================================
CLAIM: for single-edge surgery of non-bipartite block graphs, the sign of
f_e(-rho0) is only a PRE-CHECK; a complete graph-theoretic characterization (e.g. a
distance threshold between the block's smallest eigenvalue and -rho0) plus a formal
"no out-of-bounds" channel is open. Census data registered: C5/C7/C9 all landing
points out-of-bounds; 30/60 random non-bipartite samples; K4-type blocks never.
DELIVERABLE: a criterion deciding sign(f_e(-rho0)) from graph invariants, with the
negative branch doubly certifiable (identity + direct spectrum), per D:Thm 2(iii).
refutation_shape: a claimed criterion under which some registered sample misbehaves.
WEIGHT: Pi (10). External anchor: Cvetkovic-Rowlinson-Simic surgery morphology.

================================================================
AF-06 (TIER-2, theorem + disclosure) Cross-group cospectrality — G:Ledger-10.1
================================================================
CLAIM: nine groups of non-isomorphic cospectral pairs across size groups are registered
on file (4<=N<=24), only group 1 (N=10, T(3,7,1,2) vs T(5,5,1,1)) disclosed.
TWO RECEIPTS: (a) disclose + verify any of groups 2-9 (matching polynomial closed form,
exact integer arithmetic — hours each); (b) the general decision criterion or the
density behavior as N grows (Pi).
FAILURE BRANCH PAYS: a disclosed group that fails exact recomputation is a defect in
the ledger of G Ch. 2 — refutation with coordinates.
WEIGHT: Sigma (4) for (a); Pi (10) for (b).

================================================================
AF-07 (TIER-1, docs) F<->G repair chain — first cross-volume event
================================================================
CLAIM: F:Open-Two is resolved in split form by G:Thm 5.1 / Prop 8.3 / Prop 9.1; no
repair entry exists yet.
DELIVERABLE: one PR updating F:Open-Two's status with pointers, demoting F's 324-pair
grid certificate to instance support of G's unconditional theorem, per the series'
own "readings registered, never promoted" discipline.
WEIGHT: L2 (3). ETA: 1-2 days. Deliberately the lightest cell on the shelf — first blood
should be cheap.

================================================================
AF-08 (TIER-3, moons — register, expect long suspension)
================================================================
- E:Opening-1 effective Faltings (the series' own words: the highest debt).
  Deliverable: computable B(X) + verification program + dependency table (E six-tuple).
  No refutation shape exists at current theory; closure requires the external anchor itself.
- A:Open-Two computable Massey triple product. A no-go theorem ("unimplementable within
  finite-matrix frameworks") is an EQUALLY VALID closure — the row specifies both exits.
- A:Open-Five / C:Open-Seven completeness of the decision protocols: a completeness
  proof OR one explicit counterexample construction.
