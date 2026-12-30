# Changelog

All notable changes to `stl_obj_gcode` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **3D Geometry & Zero-Allocation Binary STL Header Peek (`math3d.blood`, `error.blood`):**
  - `Vec2`, `Vec3` (`add`, `sub`, `scale`, `neg`, `dot`, `cross`, `len`, `len_sq`, `normalize`, `distance`, `approx_eq`, `is_finite`), and `BoundingBox3` (`new`, `from_point`, `expand`, `merge`, `size`, `center`, `volume`, `contains`).
  - Zero-allocation `peek_stl_binary_header(bytes) -> (str, u32)` and `peek_stl_binary_header_bytes(bytes) -> ([u8], u32)` validating the 80-byte header, `u32` LE triangle count, and exact `84 + 50 * n` length, proven under `@budget(max_heap_allocs: 0)`.
  - Comprehensive `CadError` enum with human-readable `.format()` diagnostics.
- **Binary & ASCII STL Codec + Watertight Manifold Analyzer (`stl.blood`):**
  - Smart Binary-vs-ASCII auto-detection (`detect_stl_format`, `parse_stl`) defending against the classic Binary STL header starting with `"solid "` (including space-padded 80-byte headers).
  - Full `parse_stl_binary`, `parse_stl_binary_with_limit`, `parse_stl_ascii`, `encode_stl_binary`, and `encode_stl_ascii` preserving 80-byte headers and 16-bit attribute byte counts.
  - Printability & manifold analysis (`analyze_mesh`, `analyze_mesh_with_tolerance` -> `MeshStats`): surface area, exact signed volume (`dot(v0, cross(v1, v2)) / 6.0`), degenerate triangle detection, and deterministic `std.SecureMap`-backed directed half-edge manifold verification (`boundary_edges`, `non_manifold_edges`, `inverted_winding_edges`, `is_watertight_manifold()`).
  - `recompute_normals`, `flip_winding`, and RFC 8259 JSON serialization (`stats_to_json`).
- **Wavefront `.obj` & `.mtl` Codec + OBJ-to-STL Bridge (`obj.blood`):**
  - Full `.obj` parser and canonical formatter (`parse_obj`, `format_obj`) supporting `v` (3/4/6 floats), `vt` (1/2/3 floats), `vn`, `f` (`v`, `v/vt`, `v//vn`, `v/vt/vn`) with positive 1-based and negative relative indexing (`-1`, `-2`, ...), `o`, `g`, `mtllib`, `usemtl`, `s`, `#` comments, and `\` line continuations.
  - Direct `obj_to_stl` / `ObjScene.to_stl_mesh` bridge with automatic fan triangulation for quads and arbitrary n-gons.
  - Full `.mtl` Material Template Library parser, lookup, opacity calculation, and formatter (`parse_mtl`, `format_mtl`, `MtlLibrary.find`).
- **RS-274 / Marlin / Klipper / RepRap `.gcode` Codec & 3D Print Estimator (`gcode.blood`):**
  - Full parser and formatter (`parse_gcode`, `parse_gcode_line`, `format_gcode`, `format_gcode_line`) supporting `N<line>`, `G`/`M`/`T` commands, spaced and compact RS-274 parameters, flag-only axis words (`G28 X Y`, `M84 X Y`), `M117`/`M118` messages, `; ...` and `(...)` inline comments, and `%` delimiters.
  - Zero-allocation RepRap `*cs` XOR checksum computation and verification (`compute_gcode_checksum`, `verify_gcode_checksum`, `verify_gcode_checksum_bytes`), proven under `@budget(max_heap_allocs: 0)`.
  - Modal 3D print simulator (`analyze_gcode` -> `PrintEstimate`) tracking `G90`/`G91`, `M82`/`M83`, `G92`, `G20`/`G21`, `G28`, `G0`/`G1`, exact `G2`/`G3` circular & helical arcs (I/J and positive/negative R modes with cardinal bounding-box extrema), `G4` dwell, feedrates, hotend/bed temperatures (`M104`/`M109`/`M140`/`M190`), distinct extruding Z layers, retractions, filament length/volume/weight (`DENSITY_PLA`/`PETG`/`ABS`/`TPU`), duration, and RFC 8259 JSON export (`estimate_to_json`).
- **Verification Suite:** 23 Blood tests including `@budget(max_heap_allocs: 0)` proofs, watertight/non-manifold cube & tetrahedron checks, `"solid "` binary STL trap tests, quad/n-gon OBJ-to-STL pipeline, Marlin/OrcaSlicer + G2/G3 arc print simulation, and 4 `std.Tape` property & arbitrary-byte fuzz suites.
