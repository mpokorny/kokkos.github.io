---
title: "plektikos"
entryType: "library"
area: ["Radio Astronomy"]
summary: "Radio-interferometric degridding and gridding"
institution: ["Caltech"]
source: "https://gitlab.com/dsa-2000/dsa-2000-repos/dsa-2000-monorepo"
status: "Evaluating"
lastVerified: 2026-12-03
contactName: "Martin Pokorny"
contactEmail: "mpokorny@caltech.edu"
libraries: ["kokkos-fft"]
---

{{< application-details >}}

**plektikos** is a standalone C++20 library providing
performance-portable gridding/degridding for radio-interferometer
imaging, built on [Kokkos](https://github.com/kokkos/kokkos) +
[KokkosFFT](https://github.com/kokkos/kokkos-fft) so the same code
runs across CPU and GPU backends.

It contains **two separately-implemented gridding codes** that share a
common foundation (kernel evaluation, FFT plans, atomics, precision
policy) and coexist in distinct namespaces:

| | `plektikos::wgrid` | `plektikos::awgrid` |
|---|---|---|
| algorithm | convolutional *w*-stacking | image-plane facetting + NUFFT |
| handles *w* by | *w*-layers | per-facet tangent planes |
| direction dependence | none | Mueller a-term, polynomial envelope fit |
| reference | ducc `wgridder` | DSA fmcal `rime_linear_op.py` |
| umbrella header | `plektikos/wgrid.hpp` | `plektikos/awgrid.hpp` |

{{< application-links >}}
