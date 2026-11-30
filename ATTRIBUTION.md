# Attribution

Everything DotCraft ships or depends on, with its licence. Only permissive
licences (MIT, Apache-2.0, BSD, Zlib, Unicode, CC0) are allowed; see
`AGENTS.md` section 1. Licences were checked by hand in each package's
manifest on 2026-11-05.

## Data in this repository

| File | Source | Licence |
|---|---|---|
| `fixtures/grid/*` | Made up, written by `crates/testdata` (`cargo xtask fixtures`) | CC0 1.0 |
| `fixtures/crs/*` | `.prj` files written by GDAL and reference coordinates computed by PROJ (through R `sf`) for made-up points; `plan/checks/crs_reference.R` | CC0 1.0 (the points are made up; the `.prj` texts are the public EPSG definitions as GDAL writes them) |
| `crates/io/fixtures/unpack/*` | Made-up two small texts packed with XZ Utils, the Zstandard CLI and bzip2; copied from RCraft's `crates/rdata/fixtures/unpack/` (which took them from Husky Explorer's tests); made-up text | MIT OR Apache-2.0 (same project family) |

## Rust libraries

| Crate | Used for | Licence |
|---|---|---|
| `wasm-bindgen` (with `wasm-bindgen-macro`, `wasm-bindgen-macro-support`, `wasm-bindgen-shared`, `bumpalo`, `cfg-if`, `rustversion`, `proc-macro2`, `quote`, `syn`) | The WebAssembly bindings (`crates/wasm`) | MIT OR Apache-2.0 |
| `unicode-ident` | Through `syn` | (MIT OR Apache-2.0) AND Unicode-3.0 |
| `flate2` (with `zlib-rs`, `cfg-if`) | gzip and deflate unpacking and output, CRC-32 (`crates/io`); the `zlib-rs` backend packs about 2.3 times as fast as `miniz_oxide` did (P1.8a) | MIT OR Apache-2.0 (`zlib-rs`: Zlib) |
| `ruzstd` (with `twox-hash`) | Zstandard unpacking, for points that arrive as `.zst` (`crates/io`) | MIT |
| `bzip2` | bzip2 output (`crates/io`) | MIT OR Apache-2.0 |
| `serde_json` (with `serde_core`, `itoa`, `memchr`, `zmij`) | Reading and writing presets and the JSON summary (`crates/cli`, `crates/io`'s summary, and `crates/wasm`) | MIT OR Apache-2.0 (`memchr`: Unlicense OR MIT, used under MIT; `zmij`: MIT) |
| `sha2` (with `digest`, `block-buffer`, `crypto-common`, `hybrid-array`, `typenum`, `const-oid`, `cpufeatures`, `libc`) | SHA-256 of watched points files and layers, for the ledger of files already processed (`crates/cli` only, P1.11) | MIT OR Apache-2.0 |
| `crossterm` (with `crossterm_winapi`, `parking_lot`, `parking_lot_core`, `lock_api`, `scopeguard`, `smallvec`, `bitflags`, `mio`, `signal-hook`, `signal-hook-mio`, `signal-hook-registry`, `rustix`, `errno`, `linux-raw-sys`, `libc`, `winapi`, `windows-sys`, `windows-targets`, `windows-link` and the `windows_*` target crates, `redox_syscall`) | Arrow keys in the command-line menus (`crates/cli` only, P1.13) | MIT (`crossterm`, `crossterm_winapi`, `mio`, `redox_syscall`); the rest MIT OR Apache-2.0 (`rustix`, `linux-raw-sys`: Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT, used under MIT) |
| `keyring` (on Windows with `windows-sys`, `windows-targets` and the `windows_*` target crates, `byteorder`, `zeroize`, `log`; on macOS with `security-framework`, `security-framework-sys`, `core-foundation`, `core-foundation-sys`, `bitflags`, `libc`) | The mail server's password in Windows Credential Manager or the macOS Keychain (`crates/cli` only, P5.3); not built on Linux | MIT OR Apache-2.0 (`byteorder`: Unlicense OR MIT, used under MIT) |
| `tauri` 2.11 and the crates it brings (`app/src-tauri/Cargo.lock`: `tao`, `wry`, `webview2-com`, `windows`, `serde`, `serde_json`, `url`, `http`, `tokio`, `dirs`, `kuchikiki`, `html5ever` and others) | The desktop app's window (`app/src-tauri` only, P3.1) | MIT OR Apache-2.0, MIT or Apache-2.0 for all but the four below (checked from each package's manifest on 2026-11-07) |
| `cssparser`, `selectors`, `dtoa-short` (through Tauri's HTML handling), `option-ext` (through `dirs`) | Linked into the desktop app by Tauri, unmodified | MPL-2.0: allowed for the desktop app only by the owner's exception of 2026-11-07 (AGENTS.md section 1); their source is on crates.io |
| NSIS (Nullsoft Scriptable Install System), with Tauri's `nsis_tauri_utils` plugin | Makes the Windows installer (`app/src-tauri/tauri.windows.conf.json`, P4.2); its installer code is inside the setup file. Compressed with zlib, not LZMA, whose NSIS code is under the CPL | zlib/libpng (NSIS, zlib); MIT OR Apache-2.0 (`nsis_tauri_utils`) |
| `tauri-plugin-dialog` (with `rfd`, `tauri-plugin-fs`, `tauri-plugin`) | The system's own file and folder pickers in the desktop app (`app/src-tauri` only, P3.7) | MIT OR Apache-2.0 (`rfd`: MIT) |
| `libbz2-rs-sys` | The bzip2 encoder behind `bzip2`: a pure-Rust port of libbzip2 | bzip2-1.0.6, the original libbzip2 licence: a BSD-style permissive licence (keep the notice, mark altered versions, no endorsement). Not one of the names in AGENTS.md section 1, so noted here for review |

## Web app (`app/`)

| Package | Used for | Licence |
|---|---|---|
| `react`, `react-dom` 19.3.0 | The interface | MIT |
| `vite` 6.4.3 (with `esbuild`, `rollup`) | Building the site (not shipped) | MIT |
| `typescript` 5.9.3 | Type checking (not shipped) | Apache-2.0 |
| `playwright` 1.49.1 (with `playwright-core`) and the Chromium it installs in CI | The network check, `app/scripts/check-network.mjs` (not shipped) | Apache-2.0 (Chromium: BSD-3-Clause) |

## Planned (Phase 1), recorded when added

`csv`/`csv-core`, `rstar`, `geo`, `proj4rs`,
`flatgeobuf`, `rusqlite` (bundled SQLite, public domain), `rayon`. Each gets a
row here, with its licence checked, in the commit that adds it.
