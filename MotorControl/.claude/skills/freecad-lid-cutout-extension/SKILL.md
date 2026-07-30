---
name: freecad-lid-cutout-extension
description: Extend an existing Base connector cutout upward into the Lid's wall, for connectors whose body/cable extends above the Base/Lid parting line. Use whenever a connector cutout needs to continue into the Lid — e.g. "cut the same opening in the Lid for J4", "the connector sticks up past the parting line, we need a hole in the Lid too". Distinct from `kicad-case-cutouts` (which sizes the Base-side cutout from KiCad footprint geometry in the first place) — this skill is specifically about mirroring/continuing that opening into the other half of the case, and gets the cut direction (mating-face side vs. ceiling side) wrong if you don't stop to think about it.
---

# FreeCAD Lid cutout extension (continuing a Base connector cutout into the Lid)

Most connector cutouts live entirely in the Base wall and never need to touch the Lid at all.
This skill is for the exception: a connector body, cable, or mating part extends *above* the
Base/Lid parting line, so the case needs an opening that continues from the Base's existing
cutout up into the Lid's wall too.

## Phase 1 — ask, don't guess

1. **Which connector, and does it actually need a Lid-side extension?** Never assume from the
   Base cutout's existence alone — most connectors fit entirely below the parting line. Confirm
   explicitly which connector needs the extension.
2. **Which wall and Y/X-span (the along-wall footprint)?** Start from the connector's confirmed
   span (its Base-wall cutout / rabbet-groove notch span, see `freecad-rabbet`) as a first guess
   — but **⚠️ don't cut to that raw span directly; verify the wall's actual existing rabbet-gap
   boundary first (Phase 1.2a below)** before deciding the real cut span. Confirm the final span
   with the user rather than assuming it silently, since the Lid opening doesn't strictly have to
   match the Base one.
2a. **⚠️ Inspect the wall's actual current geometry to find the true rabbet-gap boundary —
   never assume it equals the raw connector span.** `freecad-rabbet` Phase 2.7 pads each
   connector's gap notch with ~1mm margin on each side before cutting it into the tongue/groove
   frame, so the wall's *real* rabbet-free opening is almost always **wider** than the connector's
   confirmed span alone (e.g. a confirmed span of 33.0–46.0 had an actual gap boundary of
   32.0–47.0 — 1mm wider on each side). Find this real boundary by iterating `shape.Faces` and
   filtering by `BoundBox` near the connector's wall (reset `Placement` to identity first, per the
   note below) — look for the small end-cap faces at the groove's height (e.g. `Z=[0, tongue_height]`)
   that mark where the continuous groove stops and the connector's gap begins. Use *that* boundary,
   not the raw connector span, as the cutout's span in Phase 2.

   **Why this matters — this is the single most common way to accidentally create a "perpendicular
   rabbet" (a stray step/ledge that looks like a second rabbet joint at right angles to the real
   one).** If the cutout's span exactly matches the raw connector span (33–46) while the wall's
   real rabbet-gap boundary is wider (32–47), the 1mm sliver in between (32–33, 46–47) is left in a
   contradictory state: its inner portion (near the cavity face) is already void from the groove
   notch, but its outer portion (near the exterior face) is still solid — an L-shaped ledge sitting
   immediately next to the deep cutout, at the rabbet's height. This project's J4 connector hit
   exactly this bug and took **four separate correction attempts** to resolve because each fix
   guessed at a different partial remedy instead of first measuring the real boundary:
   attempt 1 cut only the sliver's full thickness (this breached the *exterior* wall face 1mm
   wider than the connector actually needs — rejected as "removed too much, into the wall");
   attempt 2 tried filling the sliver back solid, but the fill box's Y/X-span was wider than the
   *main* cutout's span and accidentally re-filled the bottom of the main opening itself, creating
   a solid "beam" across the cutout; attempt 3 removed the beam by re-cutting the main opening's
   exact footprint, which restored the main opening but left the filled sliver looking like two
   stray solid cuboids at the rabbet height, still wrong; only attempt 4 (cutting the sliver back
   out again) got back to a fully-open state — and even that only matched attempt 1's earlier
   "went into the wall" state, never actually satisfying the "no perpendicular rabbet, and don't
   breach the wall" requirement at the same time.
   **The lesson: measure the real boundary via face inspection *before* the first cut, and size
   the cutout to that boundary from the start** — this is exactly what fixed the very next
   connector (J2) correctly on the first attempt, with zero follow-up corrections needed. Don't
   repeat the four-attempt trial-and-error path.
2b. **⚠️ This rule isn't limited to connector notches — it applies to any Lid opening that
   continues a Base opening, including non-connector features like vents.** And the boundary must
   be measured **on the Lid itself, not inferred from the Base's opening.** Never assume "the
   Base's opening spans X–Y, so the Lid's matching wall must be open across that same X–Y span
   too" — the Lid has its own independently-built rib/groove structure at that wall, and its real
   edge can sit at a different X than the Base's. Concrete mistake made and fixed in this project:
   a vent cutout on the Lid's Back wall was sized to X=14.5–38.5, copied directly from where the
   Base's vent opening was measured to be void/solid. The cut succeeded with zero errors reported
   — but the Lid's own groove/rib feature at that wall had its real edge at X=14.0/39.0, a full
   0.5mm outside the copied span on each side, leaving two solid slivers (spanning the groove's
   full height and depth) sitting inside the new opening — a "perpendicular rabbet" indistinguishable
   from the connector-notch version of the bug, just triggered by trusting the *mating half's*
   measurement instead of inspecting *this half's own wall*. The fix was identical to Phase 1.2a:
   run the same `shape.Faces`/`BoundBox` inspection *on the Lid*, find where its rib/groove face
   actually ends, and use that boundary (X=14.0–39.0) instead. **Rule: even when a span looks
   already confirmed because it was measured on the Base, re-verify it against the Lid's own
   geometry before cutting the Lid** — the two halves are independently-built solids and are not
   guaranteed to agree at the same X/Y coordinate just because they're meant to line up.
3. **How deep (how far up from the parting line)?** This is exactly the "known gap" flagged in
   `kicad-case-cutouts` Phase 2.6 — a 2D footprint gives width/depth but no Z-axis data for how
   far the real part extends above the board. Get this from the connector's datasheet/3D model
   if available, or ask the user for a number directly (this project used a user-specified 9mm,
   not a derived one) — don't guess a depth.

## Phase 2 — ⚠️ the direction that's easy to get backwards

**Cut from the Lid's mating-face edge (local Z=0, the parting line) extending *upward* by the
confirmed depth — never from the ceiling/outer-top edge extending downward.** The opening must
be continuous with the Base's cutout, which ends exactly at the parting line; starting the cut
from the Lid's *other* end leaves a gap between the parting line and the opening (or an isolated
slot near the ceiling with solid wall in between it and the Base's cutout) — geometrically
"correct" in isolation (right depth, right span) but wrong in place.

Concrete mistake made and fixed in this project: the first attempt cut a 9mm-deep notch from the
Lid's outer top edge (`Z = lid_h` down to `Z = lid_h - 9`) — the resulting opening sat entirely
near the ceiling, disconnected from the Base's actual cutout at the parting line. The fix was to
cut from `Z = 0` up to `Z = 9` instead, so the opening starts exactly where the Base's cutout
ends.

Reference pattern (adapt wall axis/position to the actual project — this assumes a wall running
along Y, cut along the full X wall thickness, matching the pattern used for the rabbet-groove
notches in `freecad-rabbet`). **`y_lo`/`y_hi` here must be the real rabbet-gap boundary found in
Phase 1.2a, not the raw connector span** — that's what keeps this a single clean cut with no
follow-up correction needed:

```python
import FreeCAD as App
import Part

doc = App.ActiveDocument
lid_obj = doc.getObject("Lid")
shape = lid_obj.Shape   # only safe if lid_obj.Placement is currently identity -- see below

wall_t = ...              # wall thickness
y_lo, y_hi = ..., ...     # the ACTUAL rabbet-gap boundary from Phase 1.2a (e.g. 32.0, 47.0) --
                           # NOT the raw connector span (e.g. 33.0, 46.0) -- using the raw span
                           # here is exactly what produces the perpendicular-rabbet ledge
cutout_depth = ...        # confirmed in Phase 1.3, measured UP from the parting line
x_margin = 0.5            # clean-cut margin through the wall's outer face
z_margin = 0.5            # clean-cut margin past the mating face

notch = Part.makeBox(wall_t + 2 * x_margin, y_hi - y_lo, cutout_depth + z_margin,
                      App.Vector(0 - x_margin, y_lo, 0 - z_margin))  # starts at/below Z=0
shape = shape.cut(notch)
shape = shape.removeSplitter()
lid_obj.Shape = shape
doc.recompute()
```

Take a screenshot afterward and confirm: the opening starts right at the mating-face edge (no
gap between it and where the Base's cutout would be), not floating near the ceiling. `isInside`
sampling is cheap insurance — check void just above `Z=0` inside the span, solid outside the
span at the same height, and solid at a height *above* the cutout's confirmed depth.

**⚠️ MANDATORY final check — sample at BOTH along-wall boundaries (`y_lo`/`y_hi`), at THREE
different Z heights each (not just one), before calling the cutout done.** This is the single
check that would have caught every variant of the "perpendicular rabbet" defect seen in this
project (that's the informal name for it — the actual defect is: **solid material left sitting
inside the connector opening, right at one or both narrow ends, blocking part of the depth that
should be open**). It can show up as a shallow ledge near the mating face *or* as a full-height
solid chunk running the entire depth of the cutout — sampling only one Z height can miss
whichever variant doesn't happen to be at that height. The checklist, for each of the two
boundary slivers (just inside `y_lo`, just inside `y_hi`):

```python
# For EACH sliver (e.g. y_lo + 0.5 and y_hi - 0.5), sample at low, mid, and near-full-depth Z:
checks = [
    (x_wall, y_lo + 0.5, cutout_depth * 0.1),   # near mating face
    (x_wall, y_lo + 0.5, cutout_depth * 0.5),   # mid-depth
    (x_wall, y_lo + 0.5, cutout_depth - 0.5),   # near full depth
    (x_wall, y_hi - 0.5, cutout_depth * 0.1),
    (x_wall, y_hi - 0.5, cutout_depth * 0.5),
    (x_wall, y_hi - 0.5, cutout_depth - 0.5),
]
# All six MUST be void (isInside == False). Any True means leftover material at that sliver/depth.
```

Also confirm the boundary itself is flush (solid just *outside* `y_lo`/`y_hi`, void just *inside*
them — the four-point check from before) and that material stays solid *above* `cutout_depth`
(the ceiling/ongoing wall shouldn't be touched). If any check fails, the span used doesn't match
the wall's real rabbet-gap boundary, or the depth cut is incomplete — go back to Phase 1.2a and
redo the **entire** cut as a single operation (full real-boundary span, full confirmed depth, one
box, one `.cut()` call). Never try to patch just the failing sliver with a second, narrower cut or
a fill: this project's J4 connector went through four separate patch-on-patch attempts (breaching
the exterior wall, then accidentally re-filling the main opening into a solid "beam", then leaving
stray solid cuboids behind) before landing back on the simple one-shot fix. Redoing the whole cut
from scratch is always simpler and safer than patching a partial one.

**This checklist applies even when you did NOT just build the cutout yourself** — if asked to
inspect, verify, or fix a connector opening that was built earlier (by an older version of this
skill, or by hand), run the full six-point + boundary check before trusting it. In this project,
J14 and J5 were both built with an earlier version of this skill that only used the raw connector
span (not the real rabbet-gap boundary from Phase 1.2a) — they looked fine in screenshots at the
time, but had the exact same leftover-material defect as J4, just not yet discovered. Don't assume
an existing cutout is correct just because nothing has been reported wrong with it yet.

**Before editing:** this is the Lid, which typically already has a non-identity `Placement`
(e.g. from the side-by-side viewing trick in `CLAUDE.md`) — reset `Placement` to identity first,
do the whole edit in the object's clean local frame, then re-apply the viewing `Placement` as
the very last step. See the "Once an object has a non-identity `Placement`..." warning in
`CLAUDE.md` for why skipping this silently corrupts the geometry.

## Recording results

Persist the confirmed connector, wall, span, and cutout depth to the project's own spec doc, not
this skill — same pattern as `kicad-case-cutouts`, `kicad-mounting-holes`, `freecad-boss-nut`,
`freecad-rabbet`, and `freecad-nut-trap-block`.
