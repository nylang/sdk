# Install Nyra SDK 1.1.3

Download the archive matching your host from the release. Check its SHA-256 against SHA256SUMS, extract it, and add hosts/<host>/bin to PATH. Keep the full directory together so tools can resolve LLVM and packages.

Additional targets use the separate runtime archives listed in README.md. Their package roots are packages/kernel/package.yaml, packages/ntest/package.yaml and, for hosted targets, packages/stdlib/package.yaml. Preserve the archive layout when moving it. amd64 is x86_64; aarch64 is arm64.

macOS binaries declare a macOS 14 deployment target; Intel execution currently uses Rosetta qualification. Binaries are not Developer ID signed/notarized. Compile-only target evidence does not prove execution. Windows ARM64 consumer linking needs the matching MSVC static CRT.

macOS 1.1.3 execution was qualified on macOS 27.2 (Intel through Rosetta). The macOS 14 deployment target is not an execution qualification for older systems. The process-spawn helper for an explicit working directory references an API introduced in macOS 26; that path is not qualified on earlier macOS versions. Older-system compatibility needs a subsequent release.
