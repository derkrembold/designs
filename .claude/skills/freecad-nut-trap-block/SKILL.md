---
name: freecad-nut-trap-block
description: Interactively design and generate a nut-trap block for a FreeCAD case — a cuboid fastening feature that mounts an external component (a fan, a bracket, anything bolted on from outside the case) using a screw that passes through the wall and threads into a nut captured in a top-opening slot. Use whenever adding a mounting point for something external, or when asked something like "add a nut-trap block", "mount the fan", "add a fastening point for an external part". Distinct from the PCB-mounting boss (`freecad-boss-nut`): cuboid not cylinder, attaches to the wall it serves instead of staying clear of it, and the nut sits "point-down" so slot depth needs the nut's circumradius, not half its width-across-flats.
---

# FreeCAD nut-trap block (external, wall-mounted fastening)

Builds a cuboid fastening feature for mounting something **external** to the case (e.g. a fan)
— as opposed to `freecad-boss-nut`, which mounts something **internal** (e.g. the PCB) via a
cylindrical boss. The reference geometry/tolerance rules this skill leans on (slot-opens-from-
the-top rule, the width tolerance from the hex nut table, and the slot-depth/circumradius
formula) live in `CLAUDE.md`'s "Nut-trap blocks (external, wall-mounted fasteners)" section —
read that first if it's not already fresh in context. This skill is the *procedure*, that
section is the *reference*.

## Phase 1 — ask the design questions, in this order

1. **Which component, and which wall does its screw pass through?** Never guess — same rule as
   `kicad-case-cutouts` for connector walls. Confirm both the component and the wall explicitly.
2. **Screw/nut size — check the mating part's actual hole, not just what's convenient.** This is
   the opposite risk from the PCB boss case: a PCB clearance hole is usually oversized, so a
   *smaller* screw always has slack. An external part's mounting hole is normally a **fixed**
   dimension from its own datasheet, so a *bigger* screw may simply not fit through it at all.
   Look up the component's actual hole diameter and check it against standard metric clearance-
   hole sizes before picking a screw — don't assume the next size up will work. Concrete case
   from this project: a fan datasheet specified Ø2.8mm mounting holes. M2 (needs ~2.2–2.6mm)
   fit loosely; M2.5 (needs ~2.7–2.9mm) was a close fit; M3 (needs ~3.2mm) did not fit at all.
3. **Position along the wall.** Ask for a landmark/reference if the exact position isn't already
   pinned down (e.g. "close to connector X"), and check it against every existing boss,
   connector gap, and other nut-trap block on that wall — keep a real air gap (this project used
   ~1.5mm) between this block and any neighboring feature, same reasoning as the boss/wall gap
   rule in `freecad-boss-nut`, just applied feature-to-feature here instead of feature-to-wall.
4. **Block footprint (width/depth).** ⚠️ Unlike the PCB boss, which is deliberately kept as
   narrow as the round bore allows, this block can be **deliberately oversized beyond the
   structural minimum for extra stability** — ask the user how generous the margins around the
   slot/bore should be rather than defaulting to the tightest fit. It's not wasted material.
5. **Block height.** Don't assume it can span the full wall height — check it against any
   neighboring taller feature (e.g. an adjacent boss) and confirm explicitly whether it needs to
   stay below/clear of something else.
6. **⚠️ Which face should the nut slot actually open through — always ask, never default.** The
   slot must open in a straight vertical line for FDM printability (no side-loading), but "which
   direction is vertical" and "which end is open" are still a real choice, not something to
   inherit automatically from whichever local +Z convention the rest of the part happens to use.
   Concrete case from this project: a Lid nut-trap block was mirrored from a Base block that
   opens upward into open air (nothing above it until final assembly). Blindly reusing the same
   "+Z, open at the top" direction on the Lid — where local +Z is capped by the ceiling — forced
   the slot to cut *through* the ceiling to stay open, leaving a visible access hole on the
   case's outer face. That may be fine, or the user may prefer the nut inserted from the
   **other side** instead (e.g. accessible from the open interior cavity before the two halves
   are mated, with no exterior hole at all) — which is usually possible by flipping which end of
   the block is "open" relative to its attachment point. Ask which surface should end up with the
   opening, and confirm the user is fine with the tradeoff, before cutting.

## Phase 2 — geometry (see CLAUDE.md for the full derivation)

- Two perpendicular openings intersect inside the block: a **horizontal round bore** (the screw,
  entering through the wall) and a **vertical rectangular slot** (the nut, opening from whichever
  face was confirmed in Phase 1.6 — always a straight vertical cut, never a side-loading slot,
  for FDM printability).
- Slot width = nut's **design/pocket** width-across-flats (CLAUDE.md hex nut table, not the raw
  nominal value).
- Slot length (the nut-thickness direction) = nut height + an insertion tolerance (this project
  used +0.4mm).
- **Slot depth** — the nut drops in vertically but the bore is horizontal, so the nut ends up
  "point-down": the vertical distance from the bore centerline to the nut's lowest point is the
  **circumradius** (half the corner-to-corner / "edge to edge" distance), not half the
  width-across-flats. So:
  ```
  slot_depth  >  (top-of-block to bore-centerline distance)  +  (nut's edge-to-edge distance / 2)
  ```
  with a bit of extra margin beyond that computed minimum — don't cut it exactly to the minimum.
- Bore diameter = screw nominal + 0.2mm (same clearance pattern used for the PCB boss bore).

## Phase 3 — build the geometry

**⚠️ Unlike the PCB boss (which must never touch a wall), this block SHOULD be attached to both
the wall it serves and the floor beneath it** — full two-sided support, no overhangs, far better
for FDM printing than a free-standing block. Build it as one box running from the floor up to
its confirmed height, flush against the wall's inner face, then cut the bore and slot out of it.

Reference pattern (adapt parameters/positions/axis orientation to the actual project — the bore
direction depends on which wall it's on):

```python
import FreeCAD as App
import Part
import math

doc = App.ActiveDocument
base_obj = doc.getObject("Base")
shape = base_obj.Shape

# --- Parameters (mm) — from Phase 1/2 answers, not invented here ---
floor_t = ...              # confirmed floor thickness
block_x, block_y = ...      # block's low corner, flush against the target wall's inner face
block_width, block_depth = ...   # generous, not minimal — chosen for stability (Phase 1.4)
block_top_z = ...                 # checked against neighboring feature heights (Phase 1.5)

bore_dia = ...          # screw nominal + 0.2mm
bore_z = ...              # bore centerline height
bore_x = block_x + block_width / 2.0     # or block_y + block_depth/2, depending on wall axis

nut_flats = ...           # design/pocket value from the CLAUDE.md nut table
nut_height = ...            # from the same table
slot_tol = 0.4               # nut-thickness-direction insertion tolerance

hex_apothem = nut_flats / 2.0
hex_circumradius = hex_apothem / math.cos(math.radians(30))
min_slot_floor_z = bore_z - hex_circumradius
slot_floor_z = ...   # a bit deeper than min_slot_floor_z, not exactly equal to it

block = Part.makeBox(block_width, block_depth, block_top_z - floor_t,
                      App.Vector(block_x, block_y, floor_t))
shape = shape.fuse(block)

# Bore direction (0,1,0) shown for a wall running along X (screw travels in Y) — swap to
# (1,0,0) for a wall running along Y instead.
bore = Part.makeCylinder(bore_dia / 2.0, 10.0, App.Vector(bore_x, block_y - 1.0, bore_z), App.Vector(0, 1, 0))
shape = shape.cut(bore)

slot = Part.makeBox(nut_flats, nut_height + slot_tol, (block_top_z + 0.5) - slot_floor_z,
                     App.Vector(bore_x - nut_flats / 2.0, <slot_y_lo>, slot_floor_z))
shape = shape.cut(slot)

shape = shape.removeSplitter()
base_obj.Shape = shape
doc.recompute()
```

Take a screenshot afterward and confirm: the block sits flush against the wall (no gap) and the
floor (no overhang), stays clear of every neighboring boss/connector-gap/other nut-trap block,
and the slot floor sits below the computed minimum with a visible margin — cheap to catch a sign
or axis error visually rather than downstream.

## Recording results

Persist the confirmed parameters (component, wall, screw/nut size, block position and
dimensions, bore/slot geometry) to the project's own spec doc, not this skill — same pattern as
`kicad-case-cutouts`, `kicad-mounting-holes`, `freecad-boss-nut`, and `freecad-rabbet`.
