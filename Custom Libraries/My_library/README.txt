My_library -- exported from wiki.adom.inc Cloud Libraries

Install by hand:
1. Copy this folder somewhere stable (KiCad reads it in place).
2. In KiCad: Preferences > Manage Symbol Libraries > add My_library.kicad_sym.
3. Preferences > Manage Footprint Libraries > add the My_library.pretty folder.
   (Or paste the lines from the two *.fragment files into your library tables.)
4. 3D models live in 3dmodels/; footprints reference them relative to this
   folder, so keep the folder together.

REPORT.json lists every part included, skipped (with the reason), and any
naming adjustments made during the merge ("renames"). Nothing is ever skipped
silently. Every part keeps its own footprint and 3D model: parts share a
footprint file only when the footprint and its model file (name and bytes)
are identical, so two parts on the same package (SOIC-8, 0805) with their own
models get <footprint>_<MPN> for the later one, and each model file keeps the
name its page gave it.
