---
name: freecad-boss-nut
description: Interactively design and generate screw bosses with embedded captive nuts for a FreeCAD case/enclosure — the standoffs that mount a PCB (or anything else) inside a 3D-printed box using screws threaded into hex nuts. Use this whenever the user wants to add mounting bosses, screw posts, or captive-nut fastening points to a FreeCAD model, or asks something like "add the bosses", "how do I mount the PCB with screws", or "design the screw posts for this case". Walks through the same standoff/screw-size/floor-thickness/boss-diameter decisions each time rather than re-deriving them from scratch, and generates the actual boss geometry (hex pocket in the floor, round bore through a narrower boss) using FreeCAD's `execute_code`.
---

# FreeCAD boss + embedded-nut design

Designs and builds screw bosses with captive hex nuts for mounting something (typically a PCB)
inside a FreeCAD case/enclosure. Two phases: (1) an interactive question sequence to pin down
the handful of parameters that are genuine design decisions, not derivable facts, and (2)
generating the boss geometry in FreeCAD once those are settled.

The reference data and rules this skill leans on (nut dimensions/tolerance, why bosses must
not touch walls, why the hex pocket belongs in the floor rather than the boss, etc.) live in
`CLAUDE.md`'s "Fastener Reference Data" section — read that first if it's not already fresh in
context. This skill is the *procedure*, that section is the *reference*.

## Phase 1 — ask the design questions, in this order

Don't silently default any of these — each is a real decision, not a fact to look up. Ask
concisely, propose the CLAUDE.md default where one exists, and let the user confirm or redirect.

1. **PCB-to-case standoff** (gap between the PCB edge and the case's inner wall), if not already
   confirmed elsewhere in the project. This sets how far the boss/pocket sits from the wall.
2. **Screw/nut size** (M2, M2.5, M3, ...). Often implied by an existing PCB clearance-hole
   diameter, but confirm rather than assume — and remember downsizing is always an option later
   if boss clearance turns out tight (see step 6).
3. **Nut pocket type**: open/through (nut visible from the exterior face, simpler) or
   blind/closed (hidden, needs a pause-print insert). This determines the floor-thickness
   formula.
4. **Floor thickness** — compute a suggested value from the answers above (nut height from the
   `CLAUDE.md` table, plus the open/blind margin rule), present it, and let the user confirm or
   override rather than silently locking it in.
5. **Boss diameter** — using the floor-pocket method (see Phase 2), this is governed by the
   round clearance bore, not the nut, so it's usually a much easier number than it first
   appears. Propose one (bore diameter + enough wall for a comfortable print, e.g. ~2mm each
   side) and confirm.
6. **Check wall clearance for every boss position** (Phase 2 covers the math). If any boss
   would end up touching or too close to a wall, work through the options *in this order*
   before falling back to increasing the standoff, since the standoff affects the whole case:
   a. Confirm the hex pocket is in the floor, not the boss (frees up the most room — see Phase 2).
   b. Orient the pocket's hex flat toward the nearest wall, not a corner (free extra clearance).
   c. Consider a smaller screw/nut size.
   d. Only then, propose increasing the standoff — and say clearly that's what's being traded
      off, since it grows the whole case footprint, not just the tight spot.
   Never let a boss quietly touch/merge into a wall to make the numbers work — that's the rule
   in `CLAUDE.md`, and if it's genuinely necessary it needs to be a conscious, stated exception,
   not a silent default.

## Phase 2 — compute boss positions and check clearance

1. **Get the fastening-hole positions.** For a PCB, these are its mounting holes — use the
   `kicad-mounting-holes` skill's output if this project has one, or whatever hole pattern the
   user provides.
2. **Translate into the Base's local coordinate system.** PCB/board-space coordinates (e.g.
   from KiCad) are not the same as the FreeCAD model's local coordinates. If the Base's outer
   box has its origin at one corner, and the PCB sits inset by `wall_thickness + standoff` from
   that origin on each side, then:
   ```
   local_x = kicad_x - board_min_x + wall_thickness + standoff
   local_y = kicad_y - board_min_y + wall_thickness + standoff
   ```
   Sanity-check the result against known reference dimensions (e.g. the hole pattern's overall
   span should match the source data) before using it.
3. **For each boss position, find the distance to the nearest wall** in both X and Y (distance
   to whichever inner-wall face — at `wall_thickness` from the outer edge, or
   `outer_dimension − wall_thickness` on the far side — is closest). The tightest of the four
   bosses (usually wherever the mounting-hole pattern is least symmetric) sets the real
   constraint.
4. **Hex pocket clearance, oriented flat-toward-wall**: the flat face nearest the wall sits at
   `width_across_flats / 2` from the pocket center (use the *design/pocket* value from the
   `CLAUDE.md` nut table, not the raw nominal one). Required real gap to the wall = (distance to
   wall) − (width_across_flats / 2). This must be clearly positive — if it's zero or negative,
   work through the Phase 1 step 6 options before proceeding.
5. **Boss diameter check** is separate and much less constrained: boss radius needs only
   `bore_diameter/2 + wall_margin` (not the wider hex dimension), so this rarely needs revisiting
   once the hex-in-floor split is in place.

## Phase 3 — generate the geometry in FreeCAD

Each boss is two regions stacked vertically, both centered on the same (x, y):

- **Hex pocket**: from Z=0 up to `nut_height` (from the `CLAUDE.md` table), cut into the floor.
  Orient with a flat facing the nearest wall (compute the angle from step 3 above).
- **Round clearance bore**: continues from the top of the hex pocket all the way up through the
  rest of the floor and the full boss height, sized to the screw's clearance diameter (e.g.
  ~3.2mm for M3 — check against the PCB's own hole size if there is one).
- **Boss cylinder**: from the top of the floor (Z=`floor_thickness`) up to wherever it needs to
  reach (e.g. the underside of the PCB), at the confirmed boss diameter. Fused onto the base
  shape, then the bore and hex pockets are cut from the result.

Reference pattern (adapt parameters/positions to the actual project — this is the shape of the
FreeCAD Python to run via `execute_code`, not a script to copy verbatim):

```python
import FreeCAD as App
import Part
import math

doc = App.ActiveDocument

# --- Parameters (mm) — from Phase 1/2 answers, not invented here ---
floor_t = ...            # confirmed floor thickness
boss_top_z = ...          # e.g. base_height - part_thickness (where the boss needs to reach)
hex_across_flats = ...    # design/pocket value from the CLAUDE.md nut table
nut_height = ...          # from the same table
bore_dia = ...             # screw clearance diameter
boss_dia = ...             # confirmed boss diameter

hex_apothem = hex_across_flats / 2.0
hex_circumradius = hex_apothem / math.cos(math.radians(30))

# (x, y, flat_facing_angle_degrees) per boss — angle 0=+X, 90=+Y, measured toward nearest wall
bosses = [ ... ]

def make_hex_face(cx, cy, z, R, theta_deg):
    pts = []
    for k in range(6):
        ang = math.radians(theta_deg + 30 + 60 * k)
        pts.append(App.Vector(cx + R * math.cos(ang), cy + R * math.sin(ang), z))
    pts.append(pts[0])
    return Part.Face(Part.makePolygon(pts))

base_obj = doc.getObject("Base")   # or whatever the target object is named
shape = base_obj.Shape

for (cx, cy, theta) in bosses:
    boss_cyl = Part.makeCylinder(boss_dia / 2.0, boss_top_z - floor_t, App.Vector(cx, cy, floor_t))
    shape = shape.fuse(boss_cyl)

for (cx, cy, theta) in bosses:
    bore = Part.makeCylinder(bore_dia / 2.0, boss_top_z + 1.0, App.Vector(cx, cy, -0.5))
    shape = shape.cut(bore)

for (cx, cy, theta) in bosses:
    hex_face = make_hex_face(cx, cy, -0.5, hex_circumradius, theta)
    hex_solid = hex_face.extrude(App.Vector(0, 0, nut_height + 0.5))
    shape = shape.cut(hex_solid)

shape = shape.removeSplitter()
base_obj.Shape = shape
doc.recompute()
```

Take a screenshot (`get_view` or the image `execute_code` returns) after running this and
confirm the result looks right before moving on — cheap to catch a sign error or wrong boss
count visually rather than downstream.

## Recording results

Persist the confirmed parameters (standoff, screw/nut size, pocket type, floor thickness, boss
diameter, boss positions) to the project's own spec doc, not this skill — same pattern as
`kicad-case-cutouts` and `kicad-mounting-holes`. Keep each value in its own place so any one of
them can be revisited later without re-deriving the whole set.
