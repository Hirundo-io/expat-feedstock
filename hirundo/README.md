# libexpat 2.11.0 build 103 for Linux

This recipe keeps build 102's patches and adds the upstream fixes in
[#1534](https://github.com/libexpat/libexpat/pull/1534),
[#1542](https://github.com/libexpat/libexpat/pull/1542) and
[#1545](https://github.com/libexpat/libexpat/pull/1545).
The patch for #1534 omits the unrelated Windows CI change. The #1545 test
registration uses the surrounding lines from build 102. The source changes
and upstream test additions are otherwise unchanged.

See [release.json](release.json) for the source checksum, exact upstream
commits and advisory IDs. The [build workflow](../.github/workflows/hirundo-expat.yml)
runs the recipe and upstream test suite on native x86-64 and ARM64 Linux
runners. It publishes the two libexpat archives to a fresh package branch
only after both builds pass. Each native job prints its archive checksum.
Compare those checksums with the published SHA256SUMS and provenance.json.
