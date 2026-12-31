# NOTICE

`crc_catalog` (`Blood-Libs/crc-catalog`) is an independent, clean-room pure Blood
implementation of the RevEng Catalogue of Parametrised CRC Algorithms and a
high-speed slicing-by-8 / slicing-by-16 / 4-way parallel streaming CRC checksum
and GF(2) combiner library.

## Upstream References Studied

- **Project:** `mrhooray/crc-rs` (crate `crc` `3.4.0`, 416.6M+ downloads on crates.io)
  - **Repository:** <https://github.com/mrhooray/crc-rs>
  - **Crates.io `crc 3.4.0` VCS SHA (`.cargo_vcs_info.json`):** `2c8fd9615d620b5a5f8c9556b79a4ca173d6d401`
  - **Original Authors / Copyright:** Rui Hu (`<code@mrhooray.com>`), Akhil Velagapudi (`<4@4khil.com>`), and `crc-rs` Developers
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`

- **Project:** `akhilles/crc-catalog` (crate `crc-catalog` `2.4.0`)
  - **Repository:** <https://github.com/akhilles/crc-catalog>
  - **Crates.io `crc-catalog 2.4.0` VCS SHA (`.cargo_vcs_info.json`):** `b500ea693c552f8d946e290722a7b3ee8b9a7ee2`
  - **Original Author / Copyright:** Akhil Velagapudi (`<akhilvelagapudi@gmail.com>`)
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`

- **Specification:** Greg Cook's *Catalogue of Parametrised CRC Algorithms* (CRC RevEng,
  <https://reveng.sourceforge.io/crc-catalogue/all.htm>), including `CRC-64/NVME`
  (NVM Express 2.0).

## Algorithms & Semantics Implemented

- **All 111** 3..=64-bit parameterized algorithms from `crc-catalog 2.4.0` plus
  `CRC_64_NVME` (**112** catalog algorithms total), common industry aliases, and
  polynomial constants (`POLY_CRC_16`, `POLY_CRC_32`, `POLY_IEEE_802_3`).
- **`crc 3.4.0` API & Semantics:**
  - `Algorithm8` / `Algorithm16` / `Algorithm32` / `Algorithm64` descriptors for
    arbitrary widths `1..=64` bits and all four `(refin, refout)` modes.
  - `Crc8` / `Crc16` / `Crc32` / `Crc64` (`new`, `try_new`, `checksum`, `digest`,
    `digest_with_initial`, `combine`, `table0`, `is_precomputed`).
  - `Digest8` / `Digest16` / `Digest32` / `Digest64` (`update`, `update_with`,
    `finalize`, `reset`, `reset_with_initial`, `algorithm`, `@derive(Copy)`).
  - Tableless `NoTable` execution (`checksum{8,16,32,64}_notable`) and independent
    bit-by-bit LFSR oracles (`checksum{8,16,32,64}_bitwise`).
- **Performance & Parallel Combining Extensions:**
  - Compile-time (`const`) slicing-by-16 tables and compact GF(2) 256-byte lane
    shift tables for 4-way parallel slicing-by-8 execution on the hottest CRC
    configurations, plus dynamic zero-allocation slicing-by-8 builders for any
    custom algorithm.
  - General `O(log len2)` GF(2) matrix-doubling `combine8` / `combine16` /
    `combine32` / `combine64` valid across all widths `1..=64`, all reflection
    modes, and arbitrary `init` / `xorout` values.

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
