# libexpat 2.11.0 build 101 with the CVE-2026-137992 and CVE-2026-141595 fixes

This branch rebuilds conda-forge's expat 2.11.0 with three patches cherry-picked
from libexpat's master branch: #1537's duplicate detection fix and #1535's fix
and tests. They apply cleanly to 2.11.0, and the build's `make check` runs
libexpat's test suite, including #1535's new tests.

`.github/workflows/hirundo-expat.yml` builds the three platforms with
conda-forge's own build scripts on native GitHub runners. When every platform
passes, the same run publishes the `libexpat` archives, `repodata.json`,
`SHA256SUMS` and `provenance.json` to a new `packages/libexpat-2.11.0-101`
branch, and refuses if that branch already exists.
