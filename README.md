# leptonica-plumbing

[![crates.io](https://img.shields.io/crates/v/leptonica-plumbing.svg)](https://crates.io/crates/leptonica-plumbing)
[![docs.rs](https://docs.rs/leptonica-plumbing/badge.svg)](https://docs.rs/leptonica-plumbing)
[![CI](https://github.com/ccouzens/leptonica-plumbing/actions/workflows/rust.yml/badge.svg)](https://github.com/ccouzens/leptonica-plumbing/actions/workflows/rust.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Safe, minimal Rust wrapper around [`leptonica-sys`](https://crates.io/crates/leptonica-sys).

Designed to expose the [Leptonica](http://www.leptonica.org/) C API safely with a small, auditable `unsafe` surface. Adding opinionated abstractions is an explicit non-goal—that is left to higher-level libraries built on top of `leptonica-plumbing` (such as [`leptess`](https://crates.io/crates/leptess) and [`tesseract-rs`](https://crates.io/crates/tesseract)).

## Ecosystem

```
leptonica-sys ──┬──► leptonica-plumbing
                │              │
                └──► tesseract-sys ──► tesseract-plumbing
```

- **Wrapped types:** `Pix`, `Pixa`, `Box`, `Boxa`, `Str`, and ownership helpers in `memory` (e.g. `RefCountedExclusive`, `BorrowedFrom`)
- **Version queries:** `get_version()`, `get_imagelib_versions()`
- **Re-exports:** `leptonica_sys`
- **Rust edition:** 2024 (MSRV `1.85`)
- **CI:** Tested on Ubuntu (`x86_64` and `arm64`), Arch Linux, macOS (`arm64`), Windows (`x64` `vcpkg` dynamic and static), and FreeBSD 14, with Valgrind leak checks on `ubuntu-x86_64`

## Usage

```toml
[dependencies]
leptonica-plumbing = "2.0"
```

```rust
use leptonica_plumbing::Pix;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pix = Pix::read(c"image.png")?;
    println!("{}x{} ({} bpp)", pix.get_width(), pix.get_height(), pix.get_depth());
    Ok(())
}
```

## Requirements

Links against your system Leptonica library via `leptonica-sys` (using `pkg-config` on Unix or `vcpkg` on Windows; no build-time downloads). See the [`leptonica-sys` README](https://github.com/ccouzens/leptonica-sys#building) for platform-specific install instructions.

## Motivation

I'm a maintainer of both [`leptess`](https://crates.io/crates/leptess) and [`tesseract-rs`](https://crates.io/crates/tesseract). There was a lot of duplication in how they interacted with `leptonica-sys` and `tesseract-sys`, and having multiple abstraction layers made it hard to reason about memory safety. Keeping a simple, thin safety layer improves correctness and maintainability for both crates.

## Testing

To test for memory leaks, run the test suite under `valgrind` using Cargo's runner environment variable (also run automatically on `ubuntu-x86_64` in CI):

```bash
CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER="valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=definite,indirect --error-exitcode=1" cargo test --release --lib
```

CI reports 0 bytes definitely or indirectly lost on Leptonica 1.86.0 (the small `possibly lost` and `still reachable` blocks in the output come from Rust's standard library and test harness).

To test with a manually compiled Leptonica, pass additional environment variables:

```bash
LD_LIBRARY_PATH="$(pwd)/../../DanBloomberg/leptonica/local/lib" PKG_CONFIG_PATH="$(pwd)/../../DanBloomberg/leptonica/local/lib/pkgconfig" cargo test
```

The two can be combined:

```bash
LD_LIBRARY_PATH="$(pwd)/../../DanBloomberg/leptonica/local/lib" PKG_CONFIG_PATH="$(pwd)/../../DanBloomberg/leptonica/local/lib/pkgconfig" CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER="valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=definite,indirect --error-exitcode=1" cargo test --release --lib
```
