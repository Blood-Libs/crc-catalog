# `crc_catalog` — Pure Blood Complete RevEng CRC-8/16/32/64 Catalog & Slicing-by-16 Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/crc-catalog/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/crc-catalog/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/crc-catalog@v0.1.0 --name crc_catalog`
> **Docs & Benchmarks:** [blood-libs.github.io/crc-catalog/](https://blood-libs.github.io/crc-catalog/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.416 ms | 3.223 ms | **Blood 7.76× faster** |
| WASM32 `Oz` gz | 173.6 KiB | 16.1 KiB | +977% |
| Native ELF / RSS | 397.1 KiB / 2132 KiB | 311.0 KiB / 2216 KiB | +28% ELF |
| LLVM Tests | 22/22 passed (1.17s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **CRC-8 / CRC-16 / CRC-32 / CRC-64** catalog and
high-speed streaming checksum engine in pure **Blood `v0.0.26`** with full
semantic parity against [`mrhooray/crc-rs`](https://github.com/mrhooray/crc-rs)
(`crc 3.4.0`, 416.6M+ downloads, `MIT OR Apache-2.0`) and
[`akhilles/crc-catalog`](https://github.com/akhilles/crc-catalog) (`crc-catalog 2.4.0`),
plus `CRC_64_NVME` and general GF(2) matrix-doubling `combine`.

## Capabilities & Scope

- **Complete RevEng Catalog (`catalog.blood`):**
  - All **111** 3..=64-bit parameterized CRC algorithms from `crc-catalog 2.4.0`
    (35 `Algorithm8`, 45 `Algorithm16`, 24 `Algorithm32`, 7 `Algorithm64`) plus
    `CRC_64_NVME` (**112** catalog algorithms total).
  - Standard aliases (`CRC_16_CCITT_FALSE`, `CRC_16_X25`, `CRC_32_IEEE`,
    `CRC_32_CASTAGNOLI`, `CRC_32_C`, `CRC_32_KOOPMAN`) and polynomial constants
    (`POLY_CRC_16`, `POLY_CRC_16_IBM`, `POLY_CRC_16_ANSI`, `POLY_CRC_32`,
    `POLY_IEEE_802_3`).
  - Arbitrary custom widths (`1..=64` bits) and all four `(refin, refout)`
    reflection combinations (`Algorithm8`, `Algorithm16`, `Algorithm32`, `Algorithm64`).
- **Precomputed Slicing-by-16 + 4-Way Parallel & Dynamic Slicing-by-8 (`tables.blood`, `crc{8,16,32,64}.blood`):**
  - Compile-time (`const`) slicing-by-16 tables (`[[T; 256]; 16]`) and compact
    GF(2) 256-byte lane-shift tables for the 10 hottest CRC configurations:
    `CRC_32_ISO_HDLC` (IEEE), `CRC_32_ISCSI` (Castagnoli), `CRC_64_XZ`,
    `CRC_64_ECMA_182`, `CRC_64_NVME`, `CRC_16_IBM_SDLC`, `CRC_16_MODBUS`,
    `CRC_16_XMODEM`, `CRC_8_SMBUS`, and `CRC_8_AUTOSAR` — automatically
    accelerating 24+ catalog algorithms via `(width, poly, refin)` matching.
  - Processes 1,024-byte blocks via 4-way parallel slicing-by-8 (breaking the
    serial XOR dependency chain on both native CPUs and WebAssembly), 16-byte
    blocks via slicing-by-16, and 8-byte blocks via slicing-by-8 using unaligned
    64-bit word loads (`std.bytes.load_u64_le`).
  - Dynamic zero-allocation slicing-by-8 table builders (`make_table*_8`) for any
    custom `Algorithm`, plus `NoTable` (`checksum*_notable`) and independent
    bit-by-bit LFSR oracles (`checksum*_bitwise`).
- **Streaming `Digest` & Parallel GF(2) `combine` (`combine.blood`):**
  - `Crc8` / `Crc16` / `Crc32` / `Crc64`: `new` (CTFE `const`-compatible),
    `try_new`, `checksum`, `digest`, `digest_with_initial`, `combine`, `table0`,
    and `is_precomputed`.
  - `@derive(Copy)` `Digest8` / `Digest16` / `Digest32` / `Digest64`: `update`,
    `update_with`, non-destructive `finalize`, `reset`, `reset_with_initial`, and
    `algorithm`.
  - General `O(log len2)` GF(2) polynomial matrix-doubling `combine8`,
    `combine16`, `combine32`, and `combine64` — valid for every width `1..=64`,
    every `(refin, refout)` mode, and arbitrary `init` / `xorout` values.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation (`@budget(max_heap_allocs: 0)`):** every one-shot
  `checksum`, streaming `Digest.update` / `update_with` / `finalize`,
  `digest_with_initial`, custom slicing-by-8 constructor, `NoTable` path, and
  GF(2) `combine` passes `@budget(max_heap_allocs: 0)` verification in the Blood
  BIR VM.
- **Verified & fuzz-hardened:** 22 VM test targets covering all 112 official
  RevEng `check` and `residue` values, codeword verification, irregular
  chunk-split streaming (`1B, 3B, 7B, 15B, 16B, 33B`), `combine` associativity
  across all 112 algorithms, 3 `@budget(max_heap_allocs: 0)` proofs, 5
  `std.Tape` property tests against the bit-by-bit oracle, and 1 zero-trap fuzz
  suite.

## Installation

Add `crc_catalog` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "crc_catalog"
            git: "https://github.com/Blood-Libs/crc-catalog"
            tag: "v0.1.0"
            caps: []
        }
    ]
}
```

Or via the CLI:

```sh
blood pkg add github:Blood-Libs/crc-catalog@v0.1.0 --name crc_catalog
```

## Usage Examples

### One-Shot & Compile-Time `const` Calculators

```blood
namespace example

priv const CRC_IEEE: crc_catalog.Crc32 = crc_catalog.Crc32.new(crc_catalog.CRC_32_ISO_HDLC)
priv const CRC_NVME: crc_catalog.Crc64 = crc_catalog.Crc64.new(crc_catalog.CRC_64_NVME)
priv const CRC_MODBUS: crc_catalog.Crc16 = crc_catalog.Crc16.new(crc_catalog.CRC_16_MODBUS)

pub fn verify_standard_vectors() {
    assert CRC_IEEE.checksum("123456789") == 0xcbf4_3926u32
    assert CRC_NVME.checksum("123456789") == 0xae8b_1486_0a79_9888u64
    assert CRC_MODBUS.checksum("123456789") == 0x4b37u16

    // Direct convenience helpers (zero setup)
    assert crc_catalog.crc32_iscsi("123456789") == 0xe306_9283u32
    assert crc_catalog.crc64_xz("123456789") == 0x995d_c9bb_df19_39fau64
}
```

### Streaming Digest & Parallel GF(2) Combine

```blood
namespace example

pub fn streaming_and_combine() {
    let crc: crc_catalog.Crc32 = crc_catalog.Crc32.new(crc_catalog.CRC_32_ISCSI)

    // Streaming updates (`Digest32` is `@derive(Copy)` so assignment forks state)
    let d: crc_catalog.Digest32 = crc.digest()
    d.update("1234")
    let snapshot: crc_catalog.Digest32 = d
    d.update("56789")
    assert d.finalize() == 0xe306_9283u32
    assert snapshot.finalize() == crc.checksum("1234")

    // Combine independent chunk CRCs in O(log len2)
    let c1: u32 = crc.checksum("1234")
    let c2: u32 = crc.checksum("56789")
    assert crc.combine(c1, c2, 5u64) == 0xe306_9283u32
}
```

### Custom Arbitrary-Width CRC

```blood
namespace example

pub fn custom_19bit_crc() -> u32 {
    let alg: crc_catalog.Algorithm32 = crc_catalog.Algorithm32 {
        width: 19u8,
        poly: 0x0005_3211u32,
        init: 0x0007_FFFFu32,
        refin: false,
        refout: true,
        xorout: 0x0002_A5A5u32,
        check: 0u32,
        residue: 0u32,
    }
    let crc: crc_catalog.Crc32 = crc_catalog.Crc32.new(alg)
    crc.checksum("123456789")
}
```

## Parity & Coverage vs `crc 3.4.0` + `crc-catalog 2.4.0`

| Feature / Catalog Group | Upstream (`crc 3.4.0` + `crc-catalog 2.4.0`) | `crc_catalog` (Blood) | Notes |
|---|---|---|---|
| CRC-3..8 (`Algorithm8`) | 35 algorithms | **35 / 35 (100%)** | Exact `check` + `residue` verified |
| CRC-10..16 (`Algorithm16`) | 45 algorithms | **45 / 45 (100%)** | Plus `CRC_16_CCITT_FALSE`, `CRC_16_X25` aliases |
| CRC-17..32 (`Algorithm32`) | 24 algorithms | **24 / 24 (100%)** | Plus `CRC_32_IEEE`, `CRC_32_CASTAGNOLI`, `CRC_32_C`, `CRC_32_KOOPMAN` |
| CRC-40..64 (`Algorithm64`) | 7 algorithms | **8 / 7 (100% + `CRC_64_NVME`)** | Adds RevEng / NVMe 2.0 `CRC_64_NVME` |
| CRC-82 (`Algorithm<u128>`) | 1 algorithm (`CRC_82_DARC`) | Not included | Out of scope (`3..=64` bits; Blood has no primitive `u128`) |
| Custom arbitrary widths (`1..=64`) | Supported | **100%** | Including all 4 `(refin, refout)` combinations |
| `Crc` (`new`, `checksum`, `digest`, `digest_with_initial`, `table0`) | Supported | **100%** | CTFE `const`-compatible + fallible `try_new` |
| `Digest` (`update`, `finalize`, copy/clone, `reset`) | Supported | **100%** | `@derive(Copy)` + `update_with` for custom slicing-by-8 |
| Slicing-by-16 & 4-way parallel | `Table<1>` default, `Table<16>` opt-in | **Automatic for hot configs** | Dynamic slicing-by-8 for custom; `NoTable` also exposed |
| GF(2) `combine(crc1, crc2, len2)` | Not in `crc 3.4.0` | **Included (`O(log len2)`)** | General across all widths `1..=64`, all reflection modes, arbitrary `init`/`xorout` |

## Known Limitations

- **128-bit CRCs (`CRC_82_DARC`):** Blood `v0.0.26` provides primitive `u8`/`u16`/`u32`/`u64`
  integers; widths above 64 bits are not included in `v0.1.0`.
- **Software-only execution:** All paths are 100% pure Blood software (`0 unsafe`,
  no hardware `pclmulqdq`/`crc32` intrinsics), ensuring identical behavior across
  native targets, the BIR VM, and freestanding `wasm32-unknown-unknown`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `crc` 3.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10650458534151568315`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Benchmark Workload — `303-crc-catalog` (`crc_catalog` vs `crc 3.4.0`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.416 ms/call | 3.223 ms/call | **Blood 7.76× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2132 KiB | 2216 KiB | -4% |
| **Native ELF binary** (stripped release) | 397.1 KiB | 311.0 KiB | +28% |
| **Release build time** (cold) | 2.0s | 2.8s | 1.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.717 ms/call | 3.475 ms/call | **Blood 4.85× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 255.7 KiB / **176.3 KiB** | 32.3 KiB / 17.6 KiB | +904% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 184.2 KiB / **173.6 KiB** | 26.1 KiB / 16.1 KiB | +977% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (1.17s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 7.76× faster natively** (`0.416 ms` vs `3.223 ms`) and **Blood is 4.85× faster in WASM32** (+977% `Oz` gz), with `0 unsafe`, `caps: []`, +28% native ELF, and -4% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Inspired by and verified against `crc 3.4.0` (`mrhooray/crc-rs`) and
`crc-catalog 2.4.0` (`akhilles/crc-catalog`), both dual-licensed under `MIT OR Apache-2.0`,
and Greg Cook's *Catalogue of Parametrised CRC Algorithms*.
