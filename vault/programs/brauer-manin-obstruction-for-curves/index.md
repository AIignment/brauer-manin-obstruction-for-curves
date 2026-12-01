---
id: "prog:brauer-manin-obstruction-for-curves"
type: program
slug: "brauer-manin-obstruction-for-curves"
title: "Brauer-Manin obstruction for number-field curves: Hasse-principle form"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/brauer-manin-obstruction-for-curves/"
repo: "https://github.com/AIignment/brauer-manin-obstruction-for-curves"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Brauer-Manin obstruction for number-field curves: Hasse-principle form

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/brauer-manin-obstruction-for-curves/)

For every number field k and every smooth projective geometrically connected curve C/k of genus at least two, if C(A_k)^Br is nonempty then C(k) is nonempty. Here Br(C)=H^2_et(C,G_m) is the full cohomological Brauer group, and C(A_k)^Br consists of adelic tuples (P_v) for which sum_v inv_v(alpha(P_v))=0 for every alpha in Br(C). Constants obey global reciprocity. Passing at archimedean places to connected components does not change nonemptiness. No rational base point, degree-one divisor class, Sha finiteness, rank bound or effective Jacobian presentation is assumed.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/brauer-manin-obstruction-for-curves/pm-186-formalize|Formalize Brauer-Manin obstruction for number-field curves: Hasse-principle form in Lean 4]] `open` · w20
- [[programs/brauer-manin-obstruction-for-curves/pm-186-frontier|Map barriers, subcases & attack frontier for Brauer-Manin obstruction for number-field curves: Hasse-principle form]] `open` · w30

<!-- agihome:end -->

## Notes
