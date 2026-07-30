---
name: kicad-mounting-holes
description: Find the PCB's own mounting holes (the screw holes near the board edges used to standoff-mount the PCB inside an enclosure/case) from KiCad MCP data. Distinct from kicad-case-cutouts, which handles holes in the case *wall* for external connectors — this skill is about holes drilled *through the board itself*. Use this whenever the user is designing a case/enclosure and needs to know where the PCB's mounting/standoff holes are, or asks something like "where are the mounting holes" or "find the screw holes on this board".
---

# KiCad PCB mounting holes

Finds the PCB's own mounting holes — the holes drilled through the board (usually near its
corners/edges) used with standoffs/bosses to screw the PCB into a case. This is a different
task from `kicad-case-cutouts`: that skill sizes holes in the case *wall* for connectors;
this one locates holes *in the board itself* for mounting it.

## Why this needs a different method than connector cutouts

Mounting holes are very often **not footprints at all** — they don't show up via
`sch_get_symbols()` or `pcb_get_footprints()`. Most commonly they're drawn as plain graphic
circles directly on the `Edge.Cuts` layer, with no schematic symbol, no reference designator,
and no footprint library entry behind them. Don't assume the absence of a `MountingHole`
footprint means there are no mounting holes — check the graphics, not just the parts list.

## Step 1 — check for an explicit MountingHole footprint first

Some boards do use KiCad's standard `MountingHole` library footprint, which is the easy case:
run `pcb_get_footprints()` and look for anything with reference/footprint containing
"MountingHole". If found, treat it like Phase 2 of `kicad-case-cutouts` — resolve it with
`lib_get_footprint_info()`, read the `.kicad_mod`, and take the drill/pad diameter directly.
This is the most reliable source when it exists.

If nothing like that turns up (common — most of the boards seen so far draw holes as plain
graphics instead), move to Step 2.

## Step 2 — try `pcb_get_shapes()`, but don't count on it

In principle this is the direct tool for reading graphic shapes (circles, lines, rects) on a
layer. In practice, it's been observed listed in `kicad_get_tools_in_category()` output but
**not actually callable** ("No such tool available") on at least one live connection —
possibly gated behind a live KiCad document or server config not always present. Try it; if it
errors or isn't found via `ToolSearch`, don't waste time retrying — go straight to Step 3.

## Step 3 — fallback: export Edge.Cuts to SVG and parse it directly

This is the method that actually worked in practice:

1. `export_svg(layer="Edge.Cuts")` — writes an SVG file to the project's output directory.
2. `Read` the SVG. It can be large (thousands of lines) — if it gets truncated, use `Grep` with
   pattern `<circle` (content mode) to jump straight to circle elements instead of reading
   sequentially, or shell out to a small Python/grep script against the raw file to extract all
   `cx=".." cy=".." r=".."` triples at once.
3. **Don't trust `pcb_get_board_as_string()` for this** — it returns a *bounded* S-expression
   dump that can truncate before ever reaching the board's graphic items (observed cutting off
   mid-footprint-list on a moderately sized board, never reaching `gr_circle`/mounting-hole
   data at all).
4. **Filter out the drawing-sheet frame, not just the board content.** The SVG includes the
   fixed A4 sheet border/title-block template (text like "Size: A4", "KiCad E.D.A.", "Date:",
   "Rev:", "Id: 1/1") alongside the actual board geometry — these are two different `<g>`
   groups, often in different stroke colors. Don't mistake sheet-frame rectangles/circles for
   board features; the real board geometry is the group NOT associated with that template text.

## Step 4 — distinguish real mounting holes from noise

An Edge.Cuts SVG typically contains many circles that are *not* mounting holes — through-hole
component pad drill circles, small silkscreen reference marks, via-adjacent graphics, etc.
Real mounting holes tend to stand out by:

- **Radius**: mounting holes are usually clearance-hole sized for a common screw
  (M2≈1.1-1.3mm radius, M2.5≈1.35-1.5mm, M3≈1.6-1.7mm, M4≈2.15-2.25mm), noticeably larger than
  the small pad/silkscreen circles (which are often 0.1–0.7mm radius).
- **Not tied to any footprint** — cross-check candidate circle positions against
  `pcb_get_footprints()`/pad positions; a real mounting hole won't coincide with a component.
- **Symmetric, small count** — usually 3 or 4 holes, positioned near the board's corners,
  often forming a clean rectangular or near-rectangular pattern.
- **Board outline itself** is also worth extracting from the same SVG (look for the board's
  rectangular/polygon outline path) — useful context for confirming hole positions are near
  the edges, and useful for the enclosure design regardless.

## Step 5 — report and reconcile with the user

Report each candidate hole's position and diameter, and your confidence (explicit
`MountingHole` footprint = high; circle-pattern inference = note it as inferred, not
authoritative). If the project's spec doc already states a target screw/hole size (e.g. "holes
should be 3mm diameter"), check the found diameter against that expectation and flag any
mismatch rather than silently overriding either number — this, like the case-wall clearance
question in `kicad-case-cutouts`, is ultimately a decision for the user to confirm, not
something to assume matches just because it's close.

## Recording results

Same pattern as `kicad-case-cutouts`: persist findings to the project's own spec doc as a
small table (hole #, X, Y, diameter), not into this skill — keep this file about the
*procedure*, project-specific numbers belong in the project's own docs.
