# Development

## Layout

| Path | Contents |
|---|---|
| `crates/vrooom-vk` | Generated Vulkan C FFI bindings, format metadata, handles and shared color math |
| `crates/vrooom-spirv` | SPIR-V decoder, untyped-pointer lowering, spec constants and `validate_for_jit` |
| `crates/vrooom-sched` | Lock-free rings, slot pools, slabs, Morton tile math and `SuperTileScheduler` |
| `crates/vrooom-cmd` | Command token chunks, payloads and direct-threaded replay |
| `crates/vrooom-rast` | Clipping, triangle setup, portable SIMD edge evaluation and varying interpolation |
| `crates/vrooom-rop` | Color/depth/stencil ROP, tile caches, MSAA resolves and blits |
| `crates/vrooom-tex` | Descriptor ABI, portable SIMD sampling, texture caches and BC/ETC2/ASTC/YCbCr decoders |
| `crates/vrooom-jit` | Cranelift SPIR-V compiler, subgroups, sampler helpers, JIT arena, ray query and hardened registries |
| `crates/vrooom-icd` | Vulkan ICD v7 entrypoints, devices, pipeline/graphics engine, WSI (Wayland/X11/Headless/Android) |
| `tests/` | C E2E smoke tests and benchmark shaders |
| `scripts/` | Build, codegen, CTS/bench helpers, trace replay and fuzz corpus seeding |
| `android/` | Android HAL symbol map and standalone Android smoke test |
| `fuzz/` | Standalone `cargo-fuzz` crate (excluded from the workspace) |
| `examples/shadertoy/` | Shader compile-scaling and visual showcase suite |
| `tools/` | Compatibility layer C source and helper headers |
| `third_party/` | Khronos/Vulkan submodules used by codegen and optional tests |
| `docs/` | Design, contribution map, Android, development and interactive explainer |

## Building and testing

VROOOM requires Rust **1.96.0+** (MSRV in `Cargo.toml`). From the workspace
root:

```sh
cargo fmt --all -- --check
cargo fmt --manifest-path fuzz/Cargo.toml --all -- --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
RUSTFLAGS="-D warnings" cargo check --locked --workspace --all-targets
RUSTFLAGS="-D warnings" cargo check --locked -p vrooom-icd --all-targets --no-default-features
cargo build --workspace --release
VROOOM_VERIFY_IR=1 cargo test --workspace --release
./scripts/run_vk_tests.sh --driver vrooom --suite local
```

CI uses the `ci-test` release profile for workspace tests and also runs the
debug unit tests for the fast crates. The local smoke suite needs
`vulkan-tools`, `glslang-tools` and the build dependencies listed in the
[README](../README.md#prerequisites). The pre-generated bindings are checked
in; codegen (`./scripts/codegen.sh`) needs recursive submodules and `bindgen`.
Fuzz prerequisites and targets are in [fuzz/README.md](../fuzz/README.md);
Android integration is in [ANDROID.md](ANDROID.md).

## Continuous integration

Workflows pin Actions to full commit SHAs with version comments. Dependabot
updates the pins and Cargo lockfiles weekly (`.github/dependabot.yml`).

| Workflow | Triggers | What it checks |
|---|---|---|
| `ci.yml` | Push to `main`, PRs to `main` | `lint`: shell syntax in `scripts/*.sh`, `scripts/test_run_cts.py`, Apache 2.0 headers, unapproved agent-instruction files, Rust formatting for workspace and `fuzz/`. `build-and-test` matrix on Linux x86_64 and Linux aarch64: installs build/Vulkan deps, shallow-inits `Vulkan-Headers`, checks default/`--all-features`/headless with `-D warnings`, Clippy `-D warnings`, compiles fuzz targets, runs fast debug unit tests, compiles the compat layer with `-Werror`, runs workspace tests with `ci-test` and `VROOOM_VERIFY_IR=1`, verifies the release ICD's three `.dynsym` exports, checks `vulkaninfo` enumeration, runs the headless C smoke suite at wave widths 64/16/4 and super-tile 64, and builds/smoke-tests hardened+perfetto |
| `release.yml` | Tag push `v*`, manual `workflow_dispatch` | Builds Linux x86_64 and aarch64 release ICDs, verifies three-symbol exports, packages `vrooom-<tag>-linux-<arch>.tar.gz` with library, ICD manifest, LICENSE, README and CHANGELOG, and smoke-tests the extracted archive with `vulkaninfo`. On tag pushes it also gates the tag against `Cargo.toml`, `fuzz/Cargo.toml` and `Android.bp`, generates `SHA256SUMS`, attests SLSA build provenance and publishes a GitHub Release. Manual dispatch is a dry run only |
| `scorecard.yml` | Weekly schedule, push to `main`, branch protection rule, manual | Runs OpenSSF Scorecard and uploads SARIF to code scanning |

Tests run headless on software Vulkan on Linux runners. There is no Windows
or macOS CI job, no AOSP/Soong build in CI, no cross-architecture artifact
comparison, and no coverage aggregate job; the release workflow's smoke test
uses `vulkaninfo` rather than the full C suite.

## Release process

1. Update the workspace version in `Cargo.toml`, `fuzz/Cargo.toml` and
   `Android.bp` (`cargo_pkg_version`), and update [CHANGELOG.md](../CHANGELOG.md).
   The tag's base version (`vX.Y.Z` → `X.Y.Z`) must match all three.
2. Merge, wait for `ci.yml` on `main`, then optionally rehearse with
   `gh workflow run release.yml -f tag=vX.Y.Z-dryrun`. Manual dispatch builds
   and smoke-tests both archives but does not publish or regenerate checksums.
3. Push a `vX.Y.Z` tag. `release.yml` builds both Linux archives, creates
   `SHA256SUMS`, signs SLSA build provenance for the archives and publishes the
   GitHub Release. A tag containing `-` is marked pre-release.

## Limitations

- `release.yml` is tag-triggered and does not wait for `ci.yml` to pass for
  the tagged commit; wait for CI before tagging. Manual dispatch is a build
  smoke test only, not an artifact-promotion gate.
- Release archives cover Linux x86_64 and aarch64 only; Android is built in
  AOSP, not in GitHub Actions. Archives are smoke-tested with
  `vulkaninfo --summary`, not the full E2E suite.
- CI is Linux-only and runs on GitHub-hosted software Vulkan; it cannot cover
  every host driver, GPU or Wayland/X11 compositor.
- The compat layer is compile-checked in CI; CTS, game and benchmark runs in
  `scripts/` are manual.
- Khronos conformance is not certified yet, and `VkConformanceVersion` stays
  `0.0.0.0`; see [DESIGN.md](DESIGN.md) for current support and known limits.
