# Nyra SDK 1.1.3

Nyra SDK 1.1.3 delivers the compiler fixes exercised during NyraOS integration, including worker-independent object caching and freestanding compilation fixes.

Native qualification verified G1/G2 identity, complete G2 suites, and bootstrap-built tool unit suites. Publication preserves accepted bytes. Runtime execution/compile-only levels are recorded per target. macOS x86_64 currently uses Rosetta. Compile-only does not establish runtime execution or a linked host SDK.

macOS 1.1.3 execution was qualified on macOS 27.2 (Intel through Rosetta). The macOS 14 deployment target is not an execution qualification for older systems. The process-spawn helper for an explicit working directory references an API introduced in macOS 26; that path is not qualified on earlier macOS versions. Older-system compatibility needs a subsequent release.

[Installation](INSTALL.md), [release notes](RELEASE-1.1.3.md), [acceptance](ACCEPTANCE-1.1.3.json), [license](LICENSE.txt).
