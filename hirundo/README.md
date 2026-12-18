# libexpat 2.11.0 build 102 with the CVE-2026-137992, CVE-2026-141595 and CVE-2026-154165 fixes

This branch rebuilds conda-forge's expat 2.11.0 with patches backported from
libexpat's master branch:

- #1537's duplicate detection fix and #1535's fix and tests, which apply cleanly.
- #1575's fix for CVE-2026-154165, with its prerequisites #1558 and #1582.
  #1558's commit cdd27bad is left out, because it renames a test that 2.11.0
  does not have. #1575 adds the error code `XML_ERROR_NOT_SAFE_TO_START` and
  the test `test_misc_error_string_known_codes`, which the backport registers.

The build's `make check` runs libexpat's test suite, including the new tests.

`.github/workflows/hirundo-expat.yml` builds the three platforms with
conda-forge's own build scripts on native GitHub runners. When every platform
passes, the same run publishes the `libexpat` archives, `repodata.json`,
`SHA256SUMS` and `provenance.json` to a new `packages/libexpat-2.11.0-102`
branch, and refuses if that branch already exists.
