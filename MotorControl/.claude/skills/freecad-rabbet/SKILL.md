---
name: freecad-rabbet
description: Interactively design and generate the rabbet joint (the interlocking step where Base meets Lid) for a FreeCAD case, including cutting gaps where connectors pass through a wall. Use whenever adding or rebuilding the rabbet tongue/groove, or when asked something like "add the rabbet", "rebuild the rabbet", "cut the connector gaps in the rabbet". Carries forward two hard-won lessons: the tongue/groove must sit on top of the wall aligned to its inner face (not built as a separate strip next to the wall), and connector gap positions must use a rotation-aware footprint transform — a sign error here silently misplaces gaps for every footprint rotation except 180°.
---

# FreeCAD rabbet (Base/Lid interlocking step)

Builds the rabbet joint: an added tongue on top of the Base wall (and, symmetrically, a matching
groove cut into the bottom of the Lid wall), with gaps left wherever a connector needs to pass
through that wall. The reference definitions/diagrams/tolerance rule live in `CLAUDE.md`'s
"Rabbet (the interlocking step where Base meets Lid)" section — read that first if it's not
already fresh in context. This skill is the *procedure*, that section is the *reference*.

## Phase 1 — ask which connectors need a gap

Same rule as `kicad-case-cutouts`: **never guess which connectors exit through a wall, or which
wall each one exits through.** Footprint type/position is not a reliable signal on its own — ask
the user to confirm the list and, for each one, which wall (Front/Back/Left/Right) it's on.

## Phase 2 — compute each connector's gap span (rotation-aware — read this carefully)

This is the step that actually went wrong last time, so don't shortcut it.

1. **Get the footprint's placement** from the raw `.kicad_pcb` file: `(at anchor_x anchor_y
   rotation)`. Don't rely on a symbol/footprint query that only returns the anchor — grep the
   file directly if needed to confirm the rotation value.
2. **Get the footprint's local body/pad extents** from its `.kicad_mod` definition (`F.Fab`
   outline, or pad positions if no clean F.Fab rectangle exists) — in the footprint's own local
   coordinate frame, *not* global board coordinates.
3. **⚠️ The anchor is not necessarily the geometric center of the body.** For many connector
   footprints the anchor sits at one end (e.g. pad 1's local origin), not the middle of the pin
   row. Always transform the actual local extents through the rotation — don't assume symmetry
   and shortcut to "anchor ± half-width".
4. **⚠️ Use the correct rotation sign.** Given local coordinates `(local_x, local_y)` and the
   file's stored `rotation` in degrees, the transform to global board coordinates is:
   ```
   global_x = anchor_x + local_x*cos(rotation) + local_y*sin(rotation)
   global_y = anchor_y - local_x*sin(rotation) + local_y*cos(rotation)
   ```
   Note this is rotation by **`-rotation`**, not `+rotation`, in the standard counter-clockwise
   matrix convention — i.e. `[cos θ, sin θ; -sin θ, cos θ]` rather than the more "obvious"
   `[cos θ, -sin θ; sin θ, cos θ]`. Using the wrong sign was the actual root cause of a real bug
   in this project: gap positions came out wrong for every rotated footprint *except* 180°
   rotations, where `+θ` and `-θ` coincide (`cos` and `sin` are unaffected by the sign flip at
   180°), which is exactly why a 180°-rotated connector "looked right" while a 90°-rotated one
   didn't — don't let one correct-looking case convince you the formula is right.
5. **Verify before trusting the numbers.** Export the `F.Fab` layer as SVG
   (`export_svg(layer="F.Fab")`) and look for known-position text elements (e.g. a reference
   designator's `rotate(...)` transform) to cross-check a computed coordinate against KiCad's own
   rendering.
   **⚠️ But this check is not universally valid** — a reference/fab-layer text element has its
   *own* local offset within the footprint (from its own `(at ...)` property), which only
   coincides with the body/pad-row center for some footprints (e.g. a symmetric pin header) and
   not others (e.g. an asymmetric terminal block, where the label sits off to one side for
   readability). A match is a good confirmation; a mismatch does *not* automatically mean the
   rotation formula is wrong — check whether the text element's own local offset explains the
   difference before concluding anything. Prefer verifying against pad or F.Fab *outline*
   coordinates (not text) when possible, since those don't have this ambiguity.
6. **Translate to the Base's local coordinate system** (same mapping used for boss positions —
   see `freecad-boss-nut`), and double check which case wall (Front/Back/Left/Right) the
   translated position actually lands on, especially if the project has a board-to-case mirror
   applied — a connector's KiCad-space wall assignment does not automatically match its
   case-space wall.
7. **Add margin** (this project used ~1mm each side) to the computed body span before cutting the
   gap, so the notch is comfortably wider than the connector body itself.

## Phase 3 — build the geometry

**⚠️ The tongue (Base) / groove (Lid) must sit on top of the wall, aligned to its inner face —
not as a separate strip built next to the wall.** Getting this wrong (building the step flush
with the inner face but extending *inward* into the cavity, rather than *into* the wall's own
cross-section) was a real mistake caught and fixed in this project. The correct picture, in
cross-section through the wall (Base side shown; Lid's groove is the same footprint, cut instead
of added):

```
   outer face                    inner face (cavity side)
        │                              │
        │◄──────── wall_t ────────────►│
        │                    ┌─────────┤  ← tongue: occupies the INNER
        │                    │ tongue  │     portion of the wall's own
        │                    │         │     cross-section, flush with
        └────────────────────┴─────────┘     the inner face
```

Build it as **one continuous picture-frame shape**, not four independent per-wall strips — the
latter caused visible crossing artifacts at the corners in an earlier attempt. Same method as the
wall shell itself (outer rectangle minus an inset inner rectangle), then cut the connector-gap
notches out of that single frame.

For a Base tongue of `tongue_width` and `tongue_height`, sitting on top of a wall of thickness
`wall_t`, with the case's outer footprint `outer_x` × `outer_y`:

```python
import FreeCAD as App
import Part

near_lo = wall_t - tongue_width   # ring's outer boundary (stays inside the wall, doesn't reach the case's outer face)
# ring_outer: full wall footprint minus the outer sliver (wall_t - tongue_width) on every side
ring_outer = Part.makeBox(outer_x - 2*near_lo, outer_y - 2*near_lo, tongue_height,
                           App.Vector(near_lo, near_lo, z0))
# ring_inner_cut: the cavity footprint — i.e. flush with each wall's inner face
ring_inner_cut = Part.makeBox(outer_x - 2*wall_t, outer_y - 2*wall_t, tongue_height + 2.0,
                               App.Vector(wall_t, wall_t, z0 - 1.0))
frame = ring_outer.cut(ring_inner_cut)

# Cut one notch per connector gap (from Phase 2), each sized to the connector's local span + margin,
# and deep enough to fully clear the ring's radial width (near_lo to wall_t) with margin on both sides.
for (x0, y0, dx, dy) in connector_gap_boxes:
    frame = frame.cut(Part.makeBox(dx, dy, tongue_height + some_z_margin,
                                    App.Vector(x0, y0, z0 - small_z_margin)))

shape = shape.fuse(frame)          # Base: tongue is ADDED material
# shape = shape.cut(frame)         # Lid (mirrored Z-position): groove is CUT material — same
                                    # frame geometry, subtracted instead of fused, at the Lid's
                                    # own mating face
shape = shape.removeSplitter()
```

For the **Lid's groove**, reuse the exact same `frame` construction (same `tongue_width`, same
inner-face alignment logic) but `cut` it from the Lid's wall instead of `fuse`-ing it, positioned
at the Lid's mating face. The two must be complementary — same width, same inner-face alignment —
or they won't nest. Keep the tolerance rule from `CLAUDE.md` (pocket/step slightly undersized vs.
nominal, ~0.1–0.3mm per side) in mind for whichever half is cut second.

Take a screenshot after rebuilding and visually confirm: no crossing artifacts at corners, tongue
sits within the wall's footprint (not overhanging into the cavity or past the outer face), and
each connector gap lines up with where that connector actually exits.

## Recording results

Persist the confirmed connector-to-wall assignments and any project-specific gap positions to the
project's own spec doc, not this skill — same pattern as `kicad-case-cutouts`,
`kicad-mounting-holes`, and `freecad-boss-nut`.
