---
name: kicad-case-cutouts
description: Determine enclosure/case cutout dimensions for connectors on a KiCad PCB (e.g. USB sockets, terminal blocks, pin headers) so a 3D-printed or machined case wall can be designed around them. Use this whenever the user is designing a case/enclosure for a KiCad board and needs to know which connectors need holes, where those holes go, or how big they should be — even if they just ask something like "what size hole do we need for J2" or "figure out the case cutouts for this board".
---

# KiCad case cutout dimensions

Determines real-world cutout sizes for connectors on a KiCad PCB, for enclosure design. Two
distinct phases: (1) find out which connectors actually need a hole, which only the user can
answer, and (2) derive the hole's dimensions from the connector's real footprint geometry,
which you can do yourself from the KiCad MCP data.

## Phase 1 — ask, don't guess, which connectors need holes

PCB data alone (footprint type, reference designator, silkscreen value) is not a reliable
signal for "this needs a hole in the case." A connector's geometry can hint at plausible
candidates (anything with an external-facing mating connector), but only the user knows which
ones are actually meant to be externally accessible in *this* design, and which wall each one
exits through.

List the connector footprints found on the board (reference, type, position — e.g. via
`sch_get_symbols()` or `pcb_get_footprints()`), and ask the user to confirm which ones need
case access and which wall/side each exits through, before computing any cutout dimensions.
Don't infer the wall from board position alone (e.g. "nearest edge") without confirmation.

## Phase 2 — derive the cutout size from real footprint geometry

Once a connector is confirmed, get its dimensions from the board data — don't ask the user for
numbers that can be read directly.

1. **Get the exact library:footprint ID.** `sch_get_symbols()` — the `footprint=` field — is
   more reliable than the footprint list shown by PCB-side tools, since it gives the precise
   `library:name` pair.
2. **Standard library footprint** — resolve the file with `lib_get_footprint_info()`, then
   `Read` the `.kicad_mod` file directly. Take the body outline from the **`F.Fab`** layer
   (`fp_line`/`fp_rect`) — that's the physical package/housing outline. Prefer it over
   `F.CrtYd` (courtyard), which already bakes in an assembly-clearance margin and will
   overstate the real part size.
3. **Custom / project-local footprint** (e.g. under a project-specific library prefix) —
   `lib_get_footprint_info()` will fail for these. Instead `Grep` the project's `.kicad_pcb`
   for the footprint's reference to find the inline footprint block, then read it directly and
   compute the bounding box from its `fp_line`/`fp_rect`/`fp_poly` coordinates (and pad
   positions, for mechanical/mounting pads). Mark this result **lower confidence** than a
   standard-library lookup — there's no guarantee the drawn outline matches the real part,
   especially if it lacks a courtyard entirely. Say so explicitly to the user.
4. **Cutout size = body size + clearance per side.** Loose slip-fit for a 3D-printed case is
   roughly ~0.3mm/side for a snug part like a screw terminal, ~0.5–1mm/side for a part with
   more play — but these are starting points, not rules. Keep body size, clearance, and the
   computed cutout as separate, independently-editable values (e.g. table columns) rather than
   baking them into one number, so the user can tweak any one input without redoing the math.
5. **Mind connector orientation** — it changes what the footprint's 2D geometry even means:
   - **"Horizontal"** connectors (mating face in the PCB plane, pointing outward) — the
     footprint body size directly gives the cutout size.
   - **"Vertical"** connectors (mating face perpendicular to the board, pointing straight up)
     — the footprint doesn't represent what pokes through the wall at all. There's likely an
     external cable/connector plugged in above it that then routes to a wall. Ask the user
     what actually mates with it from outside before estimating a cutout from the header's own
     body — a bare header's dimensions are a poor stand-in for the real external part.
6. **Known gap — no Z-axis data.** A 2D footprint gives cutout *width and depth*, but not
   *where up the wall* the hole should sit, nor the PCB-to-case standoff needed to place it.
   Those need a datasheet, the 3D STEP model, or a case-geometry decision — the latter is
   itself a question for the user (see below), not something to assume.
7. **⚠️ Check spacing to neighboring cutouts on the same wall — not just each cutout's own
   size.** A cutout can look reasonable in isolation (right width, right depth) and still end up
   placed too close to an adjacent connector's cutout on the same wall. This risk is highest for
   a low-confidence/"vertical" connector (item 5) sized from the bare header's own body rather
   than the real external mating part — the true part that eventually plugs in can be wider than
   the header, eating into margin that looked fine on paper. Concrete case from this project: J14
   (a bare 6-pin header on the Right wall, sized to header body + 1mm/side because the real
   external connector hadn't been picked yet) shares the Right wall with J4 — the two cutouts
   ended up with less clearance between them than intended. It still worked, but had noticeably
   less margin than it should have — all other connectors on this project (J2, J4, J5) were
   fine; this spacing issue was specific to J14. When a low-confidence or vertical-type cutout
   shares a wall
   with another connector, explicitly report the resulting *gap between the two cutouts* (not
   just each one's own dimensions) so the user can catch a too-tight spacing before printing —
   and flag that the gap may need re-checking once the real external connector for the
   vertical-type one is finally chosen.

## Related open question: PCB-to-case standoff

The gap between the board edge and the case's inner wall is a case-geometry design decision
(driven by mounting-boss height, wall thickness, connector clearance) — not a property of the
PCB. Don't default to a "reasonable" value; ask the user, and record whatever they give you as
project-specific data in the project's own spec doc.

## Recording results

Numbers derived here are worth persisting to the project's spec doc (not this skill) as an
editable table: one row per connector, columns for position, body size, clearance, and
computed cutout kept separate — so any single input can be revised later without re-deriving
everything by hand.
