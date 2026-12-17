# libexpat 2.11.0 with the CVE-2026-137992 and CVE-2026-141595 fixes

These archives rebuild conda-forge's `libexpat` 2.11.0 as build 101 for Linux
x86-64, Linux ARM64 and Apple Silicon. They add libexpat's fixes from
[#1537](https://github.com/libexpat/libexpat/commit/accaab524822d6191bc2ddbeeb7f01e0a56c37fc)
(duplicate detection for attribute list declarations) and
[#1535](https://github.com/libexpat/libexpat/commit/8c34d95953889670ac0e43e15a5e7f924e70bd2d)
(no per-tag scan over valueless default attributes), with #1535's tests.

`provenance.json` names the recipe commit, the build run, the source archive and
the patches, with their SHA-256 digests. Install an archive by its URL at this
branch's commit and check its SHA-256 against `SHA256SUMS`. Replace these
archives with conda-forge's once a libexpat release includes the fixes.
