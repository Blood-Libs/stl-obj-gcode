# `stl_obj_gcode`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/stl-obj-gcode/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/stl-obj-gcode/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/stl-obj-gcode@v0.1.0 --name stl_obj_gcode`
> **Docs & Benchmarks:** [blood-libs.github.io/stl-obj-gcode/](https://blood-libs.github.io/stl-obj-gcode/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.078 ms | 0.085 ms | **Blood 1.09× faster** |
| WASM32 `Oz` gz | 28.2 KiB | 46.2 KiB | -39% |
| Native ELF / RSS | 189.1 KiB / 1900 KiB | 372.0 KiB / 2388 KiB | -49% ELF |
| LLVM Tests | 23/23 passed (0.97s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` 3D printing & CAD codecs, watertight manifold mesh analyzer, and modal G-code print simulator/estimator.

- **Zero capabilities (`caps: []`)**, **zero `unsafe`**, **zero `extern service`**, **zero OS/disk I/O** (operates 100% over in-memory `[u8]` / `str`)
- **Zero external dependencies** (only Blood `std`, including `std.SecureMap` and `std.json.Writer`)
- **Targets:** native LLVM, Blood BIR VM, and freestanding `wasm32-unknown-unknown`
- **Formally verified zero-allocation hot paths** (`@budget(max_heap_allocs: 0)`) for Binary STL header peeking (`peek_stl_binary_header` / `peek_stl_binary_header_bytes`) and RepRap XOR checksum verification (`verify_gcode_checksum` / `verify_gcode_checksum_bytes`)

## Features

### 1. 3D Math, AABB & Zero-Alloc Binary STL Header Peek (`math3d.blood`, `error.blood`)
- `Vec2`, `Vec3` (`add`, `sub`, `scale`, `neg`, `dot`, `cross`, `len`, `len_sq`, `normalize`, `distance`, `approx_eq`, `is_finite`)
- `BoundingBox3` (`new`, `from_point`, `expand`, `merge`, `size`, `center`, `volume`, `contains`)
- `peek_stl_binary_header(bytes: [u8]) -> (str, u32)` & `peek_stl_binary_header_bytes(bytes: [u8]) -> ([u8], u32)`: validates the 80-byte header + 4-byte `u32` LE triangle count + exact `84 + 50 * n` length with `0` heap allocations (verified under `@budget(max_heap_allocs: 0)`).

### 2. Binary & ASCII STL Codec + Watertight Manifold Analyzer (`stl.blood`)
- Smart auto-detection (`detect_stl_format`, `parse_stl`) that avoids the classic STL trap where a Binary STL's 80-byte header begins with `"solid "` (validating exact `84 + 50 * n` byte length, non-ASCII/NUL byte presence, and ASCII keyword structure).
- `parse_stl_binary`, `parse_stl_binary_with_limit`, `parse_stl_ascii`, `encode_stl_binary`, `encode_stl_ascii`.
- `analyze_mesh` / `analyze_mesh_with_tolerance` -> `MeshStats`:
  - `triangle_count`, `bounding_box`, `surface_area`, exact `signed_volume` (`sum(dot(v0, cross(v1, v2)) / 6.0)`), `degenerate_triangle_count`
  - HashDoS-resistant directed half-edge manifold verification backed by deterministic `std.SecureMap` (`caps: []`), reporting `unique_directed_edges`, `boundary_edges`, `non_manifold_edges`, `inverted_winding_edges`, and `is_watertight_manifold()`.
- `recompute_normals`, `flip_winding`, and RFC 8259 JSON export via `stats_to_json`.

### 3. Wavefront `.obj` & `.mtl` Codec + OBJ-to-STL Bridge (`obj.blood`)
- `parse_obj` / `format_obj`: `v x y z [w]` (plus 6-float vertex colors), `vt u [v] [w]`, `vn x y z`, `f` in all 4 formats (`v`, `v/vt`, `v//vn`, `v/vt/vn`) with positive 1-based and negative relative indices (`-1`, `-2`, ...), `o`, `g`, `mtllib`, `usemtl`, `s`, `#` comments, and `\` line continuations.
- `obj_to_stl` / `ObjScene.to_stl_mesh`: automatic fan triangulation of quads and arbitrary n-gons (`n >= 3`) directly into `StlMesh` for immediate manifold/volume inspection or Binary STL export.
- `parse_mtl` / `format_mtl` / `MtlLibrary.find`: `newmtl`, `Ka`, `Kd`, `Ks`, `Ke`, `Ns`, `Ni`, `d` (including `-halo`), `Tr`, `opacity()`, `illum`, `map_Kd`, `map_Bump`/`bump`, `map_Ks`, `map_Ka`, `map_d`.

### 4. RS-274 / Marlin / Klipper / RepRap `.gcode` Codec & 3D Print Estimator (`gcode.blood`)
- `parse_gcode`, `parse_gcode_line`, `format_gcode`, `format_gcode_line`.
- Zero-allocation RepRap XOR checksum verification (`compute_gcode_checksum`, `verify_gcode_checksum`, `verify_gcode_checksum_bytes`).
- Supports `N<line>`, `G`/`M`/`T` commands, spaced and compact RS-274 parameter words (`G1X10Y20E1.5` without misparsing `E` as scientific notation), flag-only axis commands (`G28 X Y`, `M84 X Y`), `M117`/`M118` messages, `; ...` and `(...)` inline comments, and `%` delimiters.
- `analyze_gcode(prog, filament_diameter_mm) -> PrintEstimate`:
  - Full modal state: `G90`/`G91`, `M82`/`M83`, `G92`, `G20`/`G21`, `G28`, `G0`/`G1`, exact `G2`/`G3` circular & helical arcs (I/J and positive/negative R modes with exact cardinal bounding-box extrema), `G4` dwell, feedrate `F`, `M104`/`M109`/`M140`/`M190` target temperatures.
  - Reports `bounding_box_print` (extruding moves only), `travel_distance_mm`, `extrusion_distance_mm`, `filament_used_mm`, `filament_volume_cm3`, `filament_weight_g(density_g_cm3)` (with `DENSITY_PLA`, `DENSITY_PETG`, `DENSITY_ABS`, `DENSITY_TPU`), `estimated_duration_secs`, `layer_count`, `max_hotend_c`, `max_bed_c`, `retraction_count`, and RFC 8259 JSON export via `estimate_to_json`.

## Usage Examples

### Inspecting & Analyzing an STL or OBJ Mesh

```blood
let mesh: stl_obj_gcode.StlMesh = stl_obj_gcode.parse_stl(raw_bytes)?
let stats: stl_obj_gcode.MeshStats = stl_obj_gcode.analyze_mesh(mesh)
if stats.is_watertight_manifold() {
    let report: str = stl_obj_gcode.stats_to_json(stats)
    let _ = report
}
```

### Converting a Quad Wavefront `.obj` Directly to Watertight Binary STL

```blood
let scene: stl_obj_gcode.ObjScene = stl_obj_gcode.parse_obj(obj_text)?
let stl: stl_obj_gcode.StlMesh = scene.to_stl_mesh()?
let binary_stl: Vec<u8> = stl_obj_gcode.encode_stl_binary(stl)?
let (header_name, tri_count) = stl_obj_gcode.peek_stl_binary_header(binary_stl.view_of())?
```

### Estimating Print Time, Filament Weight & Layers from `.gcode`

```blood
let prog: stl_obj_gcode.GcodeProgram = stl_obj_gcode.parse_gcode(gcode_text)?
let est: stl_obj_gcode.PrintEstimate = stl_obj_gcode.analyze_gcode(prog, 1.75)
let weight_g: f64 = est.filament_weight_g(stl_obj_gcode.DENSITY_PLA)
let json_report: str = stl_obj_gcode.estimate_to_json(est, stl_obj_gcode.DENSITY_PLA)
```

## Coverage Matrix

| Domain | Scope Implemented | Notes / Known Limitations |
|---|---|---|
| **Binary STL** | 80B header, `u32` LE count, `f32` LE facets, `u16` attr, auto-detect `"solid "` trap, zero-alloc peek | Anti-DoS default ceiling `16,777,216` triangles (configurable via `parse_stl_binary_with_limit`). |
| **ASCII STL** | Full single-solid grammar, case-insensitive keywords, CRLF/LF, sci-notation floats | Multi-solid concatenated ASCII STL streams are not split into multiple meshes. |
| **Mesh Analyzer** | Area, signed volume, AABB, degenerates, vertex-welded 2-manifold check (`SecureMap`), normal/winding ops | Non-convex self-intersections are not tested (topology check verifies watertight 2-manifoldness). |
| **Wavefront `.obj`** | `v` (3/4/6 floats), `vt` (1/2/3), `vn`, `f` (all 4 formats, +/- indices, n-gons), `o`/`g`/`mtllib`/`usemtl`/`s`, `\` continuations | Fan triangulation assumes planar/convex faces (concave n-gons may need ear-clipping); NURBS/curves (`cstype`/`curv`/`surf`) are skipped. |
| **Wavefront `.mtl`** | `newmtl`, `Ka`/`Kd`/`Ks`/`Ke`, `Ns`/`Ni`, `d`/`-halo`/`Tr`, `illum`, `map_Kd`/`map_Bump`/`bump`/`map_Ks`/`map_Ka`/`map_d` | Unknown PBR extensions (`Pr`, `Pm`, etc.) are skipped gracefully; texture option flags stay attached to the map string. |
| **G-code** | RS-274 / Marlin / RepRap / PrusaSlicer / OrcaSlicer, `*cs` XOR checksum, `;`/`(...)` comments, `G0`–`G4`, `G20`/`G21`, `G28`, `G90`/`G91`/`G92`, `M82`/`M83`, `M104`/`M109`/`M140`/`M190`, `M117`/`M118`, `T<n>` | Print duration models commanded feedrates without firmware jerk/acceleration trapezoid integration; Klipper named macro lines (`PRINT_START K=V`) are not parsed as classic `G`/`M`/`T` codes. |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `stl_io` 0.11.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`14379482440435633182`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 88-stl-obj-gcode Benchmark Workload (Binary STL Mesh Stream Decode & Geometry AABB Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.078 ms/call | 0.085 ms/call | **Blood 1.09× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2388 KiB | -20% |
| **Native ELF binary** (stripped release) | 189.1 KiB | 372.0 KiB | -49% |
| **Release build time** (cold) | 1.4s | 3.2s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.078 ms/call | 0.112 ms/call | **Blood 1.43× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 62.8 KiB / **30.2 KiB** | 101.9 KiB / 48.8 KiB | -38% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 46.1 KiB / **28.2 KiB** | 90.5 KiB / 46.2 KiB | -39% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (0.97s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.09× faster natively** (`0.078 ms` vs `0.085 ms`) and **Blood is 1.43× faster in WASM32** (-39% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -20% Peak RSS.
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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
