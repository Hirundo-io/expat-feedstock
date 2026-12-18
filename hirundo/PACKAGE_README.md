# libexpat 2.11.0 with the CVE-2026-137992, CVE-2026-141595 and CVE-2026-154165 fixes

These archives rebuild conda-forge's `libexpat` 2.11.0 as build 102 for Linux
x86-64, Linux ARM64 and Apple Silicon. They add libexpat's fixes from
[#1537](https://github.com/libexpat/libexpat/commit/accaab524822d6191bc2ddbeeb7f01e0a56c37fc)
(duplicate detection for attribute list declarations),
[#1535](https://github.com/libexpat/libexpat/commit/8c34d95953889670ac0e43e15a5e7f924e70bd2d)
(no per-tag scan over valueless default attributes), with #1535's tests, and
[#1575](https://github.com/libexpat/libexpat/commit/d2fde09e5503f8ff70750f92f37292be2748b15c)
(subparsers can no longer break the shared DTD), with its prerequisites
[#1558](https://github.com/libexpat/libexpat/commit/c50efcc773af493b39721dd8c05c61b6e7810f60)
and [#1582](https://github.com/libexpat/libexpat/commit/91590ace724e796cb177e1c14051ff937bc1c2ae)
and their tests. #1575 adds the error code `XML_ERROR_NOT_SAFE_TO_START`.

`provenance.json` names the recipe commit, the build run, the source archive and
the patches, with their SHA-256 digests. Install an archive by its URL at this
branch's commit and check its SHA-256 against `SHA256SUMS`. Replace these
archives with conda-forge's once a libexpat release includes the fixes.
