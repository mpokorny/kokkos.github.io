---
title: "diorthotikos"
entryType: "library"
area: ["Radio Astronomy"]
summary: "Streaming calibration of the facetted radio interferometric measurement equation"
institution: ["Caltech"]
source: "https://gitlab.com/dsa-2000/dsa-2000-repos/dsa-2000-monorepo"
status: "Evaluating"
lastVerified: 2026-12-03
contactName: "Martin Pokorny"
contactEmail: "mpokorny@caltech.edu"
libraries: ["kokkos-kernels", "plektikos"]
---

{{< application-details >}}

Streaming calibration of the facetted RIME on Kokkos, built on
`plektikos`'s `awgrid` stages. Header-only C++20; GPU first, host
backends for checking.

The solve fits physical per-antenna parameters -- a log-gain and a
delay per antenna, a phase per (direction, antenna) at the facets'
shared stencil nodes and at the point sources -- to visibilities
averaged over a solve interval, through the facetted forward model
(the reference: DSA project fmcal streaming calibration). The model is
averaged outside the iteration, and the solve runs a fixed budget of
work (steepest descent or Gauss-Newton with conjugate gradients),
accepting only steps that lower the objective and returning measures
of its quality with the solution.

{{< application-links >}}
