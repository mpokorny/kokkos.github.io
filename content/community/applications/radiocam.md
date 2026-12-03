---
title: "radiocam"
entryType: "application"
area: ["Radio Astronomy"]
summary: "Streaming imaging pipeline for radio interferometers (DSA)"
institution: ["Caltech"]
source: "https://gitlab.com/dsa-2000/dsa-2000-repos/dsa-2000-monorepo"
status: "Evaluating"
lastVerified: 2026-12-03
contactName: "Martin Pokorny"
contactEmail: "mpokorny@caltech.edu"
libraries: ["kokkos-kernels", "plektikos", "diorthotikos"]
---

{{< application-details >}}

RADio CAMera application: an implementation of the
[DSA](https://deepsynoptic.org/overview) "radio camera processor"
imaging pipeline application. A [Legion](https://legion.stanford.edu)
application with Kokkos implementations of many leaf task kernels.

{{< application-links >}}
