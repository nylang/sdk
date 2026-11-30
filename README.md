# Nyra SDK

Official binary distributions of the Nyra programming language.

Download [Nyra SDK 1.1.3](https://github.com/nylang/sdk/releases/tag/v1.1.3).
Each native SDK includes nyrac, nyra-analyzer, nyra, pinned LLVM and its native runtime.

## Native SDKs

- [darwin-arm64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-sdk-1.1.3-darwin-arm64.tar.gz)
- [darwin-x86_64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-sdk-1.1.3-darwin-x86_64.tar.gz)
- [linux-x86_64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-sdk-1.1.3-linux-x86_64.tar.gz)
- [windows-x86_64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-sdk-1.1.3-windows-x86_64.zip)

## Runtime packages

- [kernel-ntest-rv64imac-lp64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-kernel-ntest-rv64imac-lp64.tar.gz): rv64imac-lp64
- [kernel-ntest-rv64gc-lp64d](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-kernel-ntest-rv64gc-lp64d.tar.gz): rv64gc-lp64d
- [kernel-ntest-arm64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-kernel-ntest-arm64.tar.gz): none-arm64
- [kernel-ntest-x86_64](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-kernel-ntest-x86_64.tar.gz): none-x86_64
- [stdlib-macos](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-macos.tar.gz): darwin-arm64, darwin-x86_64
- [stdlib-windows](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-windows.tar.gz): windows-x86_64, windows-arm64
- [stdlib-linux-glibc](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-linux-glibc.tar.gz): linux-x86_64, linux-arm64, linux-riscv64
- [stdlib-linux-musl](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-linux-musl.tar.gz): linux-musl-x86_64, linux-musl-arm64
- [stdlib-android](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-android.tar.gz): android-arm64, android-x86_64
- [stdlib-ios](https://github.com/nylang/sdk/releases/download/v1.1.3/nyra-runtime-1.1.3-stdlib-ios.tar.gz): ios-arm64, ios-simulator-arm64, ios-simulator-x86_64

Declare runtime dependencies through packages/<name>/package.yaml; manifests select target leaves. CPU/ISA, ABI and object format must match. Freestanding kernel/ntest require consumer-owned providers.

Native qualification verified G1/G2 identity, complete G2 suites, and bootstrap-built tool unit suites. Publication preserves accepted bytes. Runtime execution/compile-only levels are recorded per target. macOS x86_64 currently uses Rosetta. Compile-only does not establish runtime execution or a linked host SDK.

macOS 1.1.3 execution was qualified on macOS 27.2 (Intel through Rosetta). The macOS 14 deployment target is not an execution qualification for older systems. The process-spawn helper for an explicit working directory references an API introduced in macOS 26; that path is not qualified on earlier macOS versions. Older-system compatibility needs a subsequent release.

[Installation](INSTALL.md), [release notes](RELEASE-1.1.3.md), [acceptance](ACCEPTANCE-1.1.3.json), [license](LICENSE.txt).
