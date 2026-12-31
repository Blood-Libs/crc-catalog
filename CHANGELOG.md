# Changelog

All notable changes to `crc_catalog` (`Blood-Libs/crc-catalog`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Parameterized Algorithm Descriptors & Bitwise Oracles (`algorithm.blood`):**
  `Algorithm8`, `Algorithm16`, `Algorithm32`, and `Algorithm64` (`@derive(Copy, Eq, std.Hash, Show)`)
  covering arbitrary widths `1..=64` bits and all four `(refin, refout)` reflection modes,
  `CrcError` (`InvalidWidth`), register alignment/inversion helpers, and independent
  bit-by-bit Rocksoft LFSR reference oracles (`checksum{8,16,32,64}_bitwise`).
- **Complete RevEng Catalog (`catalog.blood`):** all **111** 3..=64-bit official RevEng
  algorithms from `crc-catalog 2.4.0` (35 `Algorithm8`, 45 `Algorithm16`, 24 `Algorithm32`,
  7 `Algorithm64`) plus `CRC_64_NVME` (**112** algorithms total), static catalog arrays
  (`CATALOG_8`, `CATALOG_16`, `CATALOG_32`, `CATALOG_64`), industry aliases
  (`CRC_16_CCITT_FALSE`, `CRC_16_X25`, `CRC_32_IEEE`, `CRC_32_CASTAGNOLI`, `CRC_32_C`,
  `CRC_32_KOOPMAN`), and polynomial constants (`POLY_CRC_16`, `POLY_CRC_32`, `POLY_IEEE_802_3`).
- **Compile-Time Slicing-by-16 & 4-Way Shift Tables (`tables.blood`):** CTFE table builders
  (`make_table{8,16,32,64}_{1,8,16}`) and compact GF(2) 256-byte lane-shift tables
  precomputed for the 10 hottest CRC configurations (`CRC_32_ISO_HDLC`, `CRC_32_ISCSI`,
  `CRC_64_XZ`, `CRC_64_ECMA_182`, `CRC_64_NVME`, `CRC_16_IBM_SDLC`, `CRC_16_MODBUS`,
  `CRC_16_XMODEM`, `CRC_8_SMBUS`, `CRC_8_AUTOSAR`), accelerating 24+ catalog algorithms via
  `(width, poly, refin)` dispatch.
- **High-Speed Streaming & One-Shot Engines (`crc8.blood`, `crc16.blood`, `crc32.blood`,
  `crc64.blood`):** `Crc{8,16,32,64}` and `@derive(Copy)` `Digest{8,16,32,64}` with 4-way
  parallel slicing-by-8 (`>= 1024 B`), slicing-by-16 (`>= 16 B`), slicing-by-8 (`>= 8 B`),
  unaligned `std.bytes.load_u64_le` word reads, dynamic slicing-by-8 custom tables, `NoTable`
  mode (`checksum*_notable`), and direct convenience helpers (`crc32_ieee`, `crc32_iscsi`,
  `crc64_xz`, `crc64_ecma_182`, `crc64_nvme`, `crc16_ibm_sdlc`, `crc16_modbus`,
  `crc16_xmodem`, `crc8_smbus`, `crc8_autosar`).
- **General GF(2) Parallel Combiners (`combine.blood`):** zero-allocation `O(log len2)`
  `combine8`, `combine16`, `combine32`, and `combine64` valid across all widths `1..=64`,
  all four `(refin, refout)` combinations, and arbitrary `init` / `xorout` values.
- **Verification Suite (`crc_tests.blood`, `budget_property_tests.blood`):** 22 VM test
  targets covering all 112 catalog `check` and `residue` values, codeword residue checks,
  multi-kilobyte 4-way boundaries, incremental chunk-split invariance, `combine`
  associativity across all 112 algorithms, 3 `@budget(max_heap_allocs: 0)` proofs, 5
  `std.Tape` property tests, and 1 zero-trap fuzz suite.
