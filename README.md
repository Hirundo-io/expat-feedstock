# libexpat 2.11.0 build 103 for Linux

These Linux x86-64 and ARM64 packages rebuild conda-forge's libexpat 2.11.0
with six upstream fixes.

| Advisory | Upstream change |
| --- | --- |
| CVE-2026-137951 | [#1534](https://github.com/libexpat/libexpat/pull/1534) |
| CVE-2026-137992 | [#1537](https://github.com/libexpat/libexpat/pull/1537) |
| CVE-2026-139881 | [#1542](https://github.com/libexpat/libexpat/pull/1542) |
| CVE-2026-141595 | [#1535](https://github.com/libexpat/libexpat/pull/1535) |
| CVE-2026-141596 | [#1545](https://github.com/libexpat/libexpat/pull/1545) |
| CVE-2026-154165 | [#1575](https://github.com/libexpat/libexpat/pull/1575) with [#1558](https://github.com/libexpat/libexpat/pull/1558) and [#1582](https://github.com/libexpat/libexpat/pull/1582) |

[Provenance](provenance.json) identifies the source release, patches,
recipe commit, native build run and archive SHA-256 digests. Pin an archive
by the full package commit and verify it against [SHA256SUMS](SHA256SUMS)
and the corresponding native build log. Move back to the conda-forge
package when it includes these fixes.
