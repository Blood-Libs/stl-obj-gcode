# Third-Party Notices and Specification References

`stl_obj_gcode` (`github:Blood-Libs/stl-obj-gcode`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero `extern service`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. Binary & ASCII STL (Stereolithography Interface Specification)
- **Reference:** 3D Systems, Inc., *StereoLithography Interface Specification*, October 1989 (Binary and ASCII STL formats)
- **Scope:**
  - Binary STL: 80-byte header, 4-byte little-endian unsigned triangle count (`u32`), exact `84 + 50 * n` byte-length validation, 12 x IEEE-754 `f32` LE facet coordinates/normals + 2-byte `u16` LE attribute byte count per triangle, zero-allocation header inspection (`peek_stl_binary_header` / `peek_stl_binary_header_bytes`), and safe handling of the classic `"solid "` binary header trap.
  - ASCII STL: `solid [name]`, `facet normal`, `outer loop`, `vertex`, `endloop`, `endfacet`, `endsolid [name]` with case-insensitive keyword matching, scientific notation floats, and strict structural validation.
  - Computational Geometry: surface area, divergence-theorem signed volume (`sum(dot(v0, cross(v1, v2)) / 6)`), degenerate facet detection, deterministic vertex-welded directed half-edge 2-manifold / watertightness checking (`std.SecureMap`), normal recomputation, and winding reversal.

### 2. Wavefront `.obj` & `.mtl` (Object & Material Template Library)
- **Reference:** Wavefront Technologies, *Advanced Visualizer File Formats — Object Files (`.obj`) and Material Template Library (`.mtl`)*, Release 3.0 / 4.2
- **Scope:**
  - `.obj`: geometric vertices (`v x y z [w]` + optional 6-float vertex colors), texture coordinates (`vt u [v] [w]`), vertex normals (`vn x y z`), polygonal faces (`f v`, `f v/vt`, `f v//vn`, `f v/vt/vn`) with positive 1-based and negative relative indexing (`-1`, `-2`, ...), automatic fan triangulation of quads and arbitrary n-gons (`obj_to_stl`), grouping/material directives (`o`, `g`, `mtllib`, `usemtl`, `s`), `#` comments, and `\` line continuations.
  - `.mtl`: `newmtl`, ambient/diffuse/specular/emissive colors (`Ka`, `Kd`, `Ks`, `Ke` in 1-float grayscale or 3-float RGB), specular exponent (`Ns`), optical density (`Ni`), dissolve/transparency (`d`, `d -halo`, `Tr`), illumination model (`illum 0..=10`), and texture maps (`map_Kd`, `map_Bump`/`bump`, `map_Ks`, `map_Ka`, `map_d`).

### 3. RS-274 / Marlin / Klipper / RepRap `.gcode`
- **Reference:** NIST *RS274NGC Interpreter — Version 3* (Kramer, Proctor, Messina, 2000), ISO 6983-1, RepRap *G-code Protocol & Checksum Specification*, Marlin Firmware & Klipper G-code references
- **Scope:**
  - Parsing & formatting of line numbers (`N...`), primary commands (`G`, `M`, `T`), spaced and compact RS-274 parameter words (`X`, `Y`, `Z`, `E`, `F`, `I`, `J`, `R`, `S`, `P`, ...), flag-only homing/stepper axes (`G28 X Y`, `M84 X Y`), `M117`/`M118` message commands, `; ...` and `(...)` inline comments, `%` program delimiters, and zero-allocation RepRap `*cs` XOR checksum computation and verification.
  - Modal 3D print simulation: `G90`/`G91`, `M82`/`M83`, `G92`, `G20`/`G21`, `G28`, `G0`/`G1`, exact `G2`/`G3` circular & helical arcs (I/J and positive/negative R modes with exact cardinal bounding-box extrema), `G4` dwell, feedrate tracking, target hotend/bed temperatures (`M104`/`M109`/`M140`/`M190`), distinct Z-layer counting, retraction counting, filament length/volume/mass calculation, and print duration estimation.

## Trademarks

All product and firmware names mentioned (Stereolithography/STL, Wavefront, Marlin, Klipper, RepRap, PrusaSlicer, OrcaSlicer) belong to their respective owners. This project is an independent implementation and is not affiliated with or endorsed by any of those organizations.
