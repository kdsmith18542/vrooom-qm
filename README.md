# VROOOM — **V**ulkan **R**ust **O**ut-**o**f-**O**rder **M**achine

[![CI](https://img.shields.io/github/actions/workflow/status/kdsmith18542/vrooom-qm/ci.yml?branch=main&label=CI)](https://github.com/kdsmith18542/vrooom-qm/actions/workflows/ci.yml?query=branch%3Amain)
[![CodeQL](https://github.com/kdsmith18542/vrooom-qm/actions/workflows/github-code-scanning/codeql/badge.svg?branch=main)](https://github.com/kdsmith18542/vrooom-qm/actions/workflows/github-code-scanning/codeql)
[![License](https://img.shields.io/github/license/kdsmith18542/vrooom-qm)](LICENSE)
[![Rust 1.96](https://img.shields.io/badge/Rust-1.96-orange)](https://www.rust-lang.org/)

> *"No OOM in VROOOM."*

**VROOOM** is a 64-bit software Vulkan 1.4 Installable Client Driver (ICD) written in Rust (+ minimal C Wayland/XCB/Xlib WSI), powered by **Cranelift** for wide-wave SIMD shader & sampler JIT compilation, portable **`fearless_simd`** runtime kernels, and direct-threaded command buffer replay.

## Key Architectural Pillars

- **Spec-Driven Boilerplate**: Uses official Khronos submodules (`Vulkan-Headers`, `SPIRV-Headers`, `vulkan-object`, `Vulkan-Loader`, `Vulkan-Tools`) with `bindgen` + Khronos `BaseGenerator` (`VulkanObject`) to generate C-ABI bindings, ICD v7 dispatch tables, panic-safe trampolines, `vkCmd*` token opcodes, format tables, and SPIR-V grammar tables.
- **Bounded Allocation & Shared Multi-Buffered JIT Arena**: Pre-allocated generational object pools, lazy `StateRing` & demand-zero `TriangleSetupPool` slabs, 64B-aligned chained command token slabs, 512B bin blocks, 128B cache-line-padded lock-free rings, 64 GiB heap / 16 GiB allocation cap, and a shared per-device W^X `JitArenaPool` with SHA-256 content-addressed shader/sampler caching and epoch reclamation (routing OOM cleanly to `VK_ERROR_OUT_OF_HOST_MEMORY`).
- **Out-of-Order Multicore Scheduler**: Per-device Command Processor (CP) thread + fixed-size worker pool (`SuperTileScheduler` supporting up to 8K render targets, `ParallelGeomBatch`, dedicated `ComputeUnit`s with 64 KiB LDS) with adaptive backpressure ("join the party").
- **Configurable Wide-Wave SIMD & Variable Subgroups via Cranelift**: Logical wave widths (`W ∈ {4, 16, 64}` — 1 quad, 4×4 half-tile, or full 8×8 tile) lowered to 128-bit Cranelift `F32X4`/`I32X4` vectors, variable compute subgroup sizes (`4/8/16/32/64` via `VK_EXT_subgroup_size_control`), SIMD integer dot-product (`OpSDot`/`*AccSat`) & ML compute ops, `depthBounds`, 4× MSAA, `multiViewport` (16 viewports), Geometry Shaders, Transform Feedback, BC1–BC7/ASTC/ETC2/YCbCr, `VK_EXT_memory_budget`, and `VK_KHR_ray_query` / `VK_KHR_acceleration_structure`.
- **Desktop, Headless & Android WSI**: Wayland (`VK_KHR_wayland_surface`, `zwp_linux_dmabuf_v1` + `wl_shm` fallback), X11 (`VK_KHR_xcb_surface` & `VK_KHR_xlib_surface`, `MIT-SHM` + `xcb_put_image`), `VK_EXT_headless_surface` for CI/CTS (plus `--no-default-features` pure-offscreen Linux builds with zero Wayland/XCB dependencies), and Android 18 SP-HAL (`vulkan.vrooom.so`).
- **Optional Cargo Features**: `--features hardened` (best-effort runtime BDA/AS/texture/loop-fuel bounds and validation checks), `--features perfetto` (standalone `.pftrace`, `traced` ProducerPort IPC, `VK_EXT_debug_utils` label/marker forwarding, and Android ATrace), and `--features workload-hist` (texture/ROP profiling histograms).

See [docs/DESIGN.md](docs/DESIGN.md) for the full architecture, [AGENTS.md](AGENTS.md) for the 9-crate module map and invariants, or explore the interactive 3D [**VROOOM Explainer for Humans**](docs/explainer/index.html) (`docs/explainer/index.html` — built with Three.js, light/dark themes, and live GPU pipeline animations).

## Installing a Release (Linux)

Prebuilt Linux `x86_64` and `aarch64` archives are published on the [GitHub Releases](https://github.com/kdsmith18542/vrooom-qm/releases) page with `SHA256SUMS` and SLSA build-provenance attestations.

Each archive (`vrooom-<version>-linux-<arch>.tar.gz`) contains `libvulkan_vrooom.so`, `vrooom_icd.<arch>.json` (preconfigured with `"library_path": "./libvulkan_vrooom.so"`), `LICENSE`, `README.md`, and `CHANGELOG.md`.

### Per-Command Use (No Root Required)
```bash
mkdir -p "$HOME/.local/lib/vrooom"
tar -xzf vrooom-v0.1.0-linux-x86_64.tar.gz -C "$HOME/.local/lib/vrooom"

VK_DRIVER_FILES="$HOME/.local/lib/vrooom/vrooom_icd.x86_64.json" vulkaninfo --summary
```

### System-Wide Installation
```bash
sudo install -Dm755 libvulkan_vrooom.so /usr/local/lib/libvulkan_vrooom.so
sudo mkdir -p /usr/share/vulkan/icd.d
sed "s|\./libvulkan_vrooom\.so|/usr/local/lib/libvulkan_vrooom.so|g" \
    vrooom_icd.x86_64.json | sudo tee /usr/share/vulkan/icd.d/vrooom_icd.x86_64.json >/dev/null
```

## Quick Start (Building from Source on Linux)

Pre-generated Vulkan 1.4 / SPIR-V bindings are checked into the repo, so you do **not** need git submodules just to build and test VROOOM.

### Prerequisites
- Rust toolchain (`cargo`, `rustc` **1.96.0+**, MSRV required by Cranelift 0.136)
- For default desktop WSI build: `clang`, `wayland-scanner`, `wayland-protocols`, `libwayland-dev`, `libxcb1-dev`, `libxcb-shm0-dev`
- For pure offscreen/headless Linux builds (`cargo build --release -p vrooom-icd --no-default-features`): Rust toolchain only (no Wayland/XCB headers or libraries required; `VK_EXT_headless_surface` remains enabled)
- For E2E tests / inspection: `libvulkan-dev`, `vulkan-tools` (`vulkaninfo`), `glslang-tools` (`glslangValidator`)

### 1. Build the Release ICD & Run Unit Tests
```bash
cargo build --workspace --release
cargo test --workspace --release
```

### 2. Generate the ICD Manifest & Verify with `vulkaninfo`
```bash
sed -e "s|@LIBRARY_PATH@|$PWD/target/release/libvulkan_vrooom.so|g" \
    -e "s|@API_VERSION@|1.4.369|g" \
    vrooom_icd.json.in > vrooom_icd_release.json

VK_DRIVER_FILES=$PWD/vrooom_icd_release.json vulkaninfo --summary
```

### 3. Run Local C E2E Test Suite
```bash
./scripts/run_vk_tests.sh --driver vrooom --suite local
# Optional: test all three wave widths (4, 16, 64) or compare with Lavapipe:
./scripts/run_vk_tests.sh --driver both --suite local --wave-width 64
```

### 4. Android Build & Standalone Smoke Test
See [docs/ANDROID.md](docs/ANDROID.md) for AOSP `Android.bp` integration, Vulkan HAL (`vulkan.vrooom.so`) setup, and running `vrooom_android_smoke` on an Android device.

### Optional: Regenerate Spec-Driven Bindings
Requires `--recursive` submodules (`Vulkan-Headers`, `SPIRV-Headers`, `vulkan-object`) and `bindgen`:
```bash
./scripts/codegen.sh
```

## Documentation

| Page | Contents |
| --- | --- |
| [Design](docs/DESIGN.md) | architecture, pipeline, scheduler, JIT, WSI and milestones |
| [Contributing map](docs/CONTRIBUTING_MAP.md) | where to change each subsystem and the feature-wiring checklist |
| [Android](docs/ANDROID.md) | AOSP SP-HAL integration and standalone smoke testing |
| [Development](docs/development.md) | layout, building, tests, CI and releases |
| [Contributing](CONTRIBUTING.md) | contribution process and pre-PR checks |
| [Security policy](SECURITY.md) | reporting and scope |
| [Changelog](CHANGELOG.md) | release history |
| [Fuzz harnesses](fuzz/README.md) | cargo-fuzz targets, Miri and corpus seeding |
| [Explainer](docs/explainer/index.html) | interactive architecture explainer |
| [Shadertoy examples](examples/shadertoy/README.md) | compile-scaling benchmarks and showcase shaders |

## Development

Rust **1.96.0+** is required (MSRV pinned in `Cargo.toml`). The pre-generated
Vulkan/SPIR-V bindings are checked in, so the workspace builds without git
submodules. Common checks:

```bash
cargo fmt --all -- --check
cargo fmt --manifest-path fuzz/Cargo.toml --all -- --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
cargo build --workspace --release
VROOOM_VERIFY_IR=1 cargo test --workspace --release
./scripts/run_vk_tests.sh --driver vrooom --suite local
```

CI lints on Ubuntu 24.04 and runs checks, tests and the headless C smoke suite
on Linux x86_64 and aarch64. See [Development](docs/development.md) for the
full CI and release process and [CONTRIBUTING.md](CONTRIBUTING.md) for the
PR checklist.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines. Changes to
`AGENTS.md`, `.github/workflows/`, `crates/vrooom-icd/build.rs` or `scripts/`
require maintainer review.

## Security

Please report vulnerabilities as described in the [security policy](SECURITY.md).

Eligibility for the [Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) is determined by the [Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules).

## License

VROOOM is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

This is an experimental project and not an officially supported Google product.
