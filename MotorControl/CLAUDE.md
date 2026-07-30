# CLAUDE.md — Reusable Hardware Design Methodology

This file is intentionally written to be copied wholesale into future FreeCAD/KiCad hardware
design projects. It captures MCP setup, workflow conventions, and working style that generalize
across projects — not details specific to any one design. Project-specific requirements belong
in the project's own spec doc, not here.

## MCP Servers

### KiCad MCP Pro

Config (`.mcp.json`):

```json
{
  "mcpServers": {
    "kicad": {
      "type": "stdio",
      "command": "uvx",
      "args": ["kicad-mcp-pro"],
      "env": {
        "KICAD_MCP_PROJECT_DIR": "<path to KiCad project directory>",
        "KICAD_MCP_PROFILE": "full"
      }
    }
  }
}
```

- Requires `uvx` (part of `uv`) on PATH, and KiCad itself installed (tested against KiCad 10.0.3,
  CLI at `C:\Program Files\KiCad\10.0\bin\kicad-cli.exe`).
- Start-of-session checks: `kicad_get_version()` (confirms CLI/IPC connectivity),
  `kicad_get_server_info()` (full capability/mode diagnostics), then `kicad_set_project()` to
  point the server at the active `.kicad_pro` project, and `project_get_design_spec()` to load
  project intent.
- **Operating modes**: `readonly` (default), `write`, `manufacturing`, `experimental`. The active
  mode gates which tools are callable — most query/inspect/export/validate/DRC/ERC/library-search
  tools are available in `readonly`; anything that mutates the PCB or schematic (adding
  footprints, routing traces, moving components, saving) requires `write` mode or higher. Check
  `kicad_get_server_info()`'s `operatingMode.toolAvailability` map if a tool call is unexpectedly
  rejected — it names the required mode.
- **Live vs. file-backed**: DRC/ERC and exports are file-backed and work without KiCad open. Live
  PCB/schematic read/write requires KiCad 10+ with the actual document open in the running KiCad
  session (IPC reachable but `ipcDocumentLoaded: false` if nothing is open) — open the project in
  KiCad itself before attempting live edits.
- **⚠️ Warning — keep KiCad + the project open before doing MCP work.** Without the actual
  document open in the KiCad GUI: some tools are simply unavailable (tagged `REQUIRES_KICAD` in
  `kicad_get_tools_in_category()`, e.g. `pcb_get_shapes`), and read tools silently fall back to
  parsing the `.kicad_pcb`/`.kicad_sch` file from disk instead of using the live session. That
  fallback path can be slow — calls that would normally return in seconds (`pcb_get_vias`,
  `pcb_get_board_summary`) took 2+ minutes and got pushed to background tasks when no document
  was open, on a board of only moderate complexity (~130 footprints, 175 vias).
  **Symptom to watch for**: if a `pcb_*`/`sch_*` read call is taking unusually long or gets moved
  to a background task, that's a signal KiCad and/or the project document may not be open —
  check `kicad_get_version()`'s `Open PCB documents` / `Open schematic documents` fields (should
  read a count, not `unavailable`) before assuming something else is wrong.
  **Habit**: open the project in KiCad first, then start the Claude Code session (or run
  `kicad_set_project()` and confirm `Open PCB documents` is non-zero before relying on live-only
  or time-sensitive tools). Also keep the GUI saved — file-backed fallback only sees the
  last-saved state, so unsaved GUI edits can silently diverge from what file-backed tools report.
- Tool surface is large (schematic capture, PCB editing, DRC/ERC, library search/sourcing,
  manufacturing exports — Gerber/ODB/IPC2581/STEP/BOM/etc., signal integrity, thermal, EMC
  checks, version-control checkpoints). Use `kicad_list_tool_categories()` /
  `kicad_get_tools_in_category()` to browse rather than guessing tool names.

### FreeCAD MCP

Config (`.mcp.json`):

```json
{
  "mcpServers": {
    "freecad": {
      "type": "stdio",
      "command": "uvx",
      "args": ["freecad-mcp"]
    }
  }
}
```

- Requires `uvx` on PATH, and FreeCAD itself installed and running. No project-directory env var
  needed (unlike KiCad MCP Pro) — it talks to whatever FreeCAD instance/document is live.
- **⚠️ FreeCAD-side setup required, not just having the app open.** An RPC server needs to be
  explicitly started inside FreeCAD before the MCP tools can connect — just having FreeCAD
  running with a document open isn't sufficient on its own (mirrors KiCad's "IPC reachable but
  no document loaded" gap, but here the missing piece is the RPC server itself, not the
  document). Confirm the user has started it before assuming tool calls will work.
- Start-of-session check: `list_documents()` — confirms the RPC connection is actually live and
  shows what documents are currently open (a brand-new unsaved document shows up as
  `"Unnamed"`).
- **New MCP server entries added to `.mcp.json` require a session restart** to be picked up —
  same behavior observed with newly-created skills (see General Working Style below). Don't
  expect a server added mid-session to show up without restarting.
- Tool surface (as observed so far): `create_document`, `create_object`, `edit_object`,
  `delete_object`, `get_object`, `get_objects`, `get_parts_list`, `insert_part_from_library`,
  `get_view`, `reload_document`, `execute_code` / `execute_code_async`, `run_fem_analysis`.
  - `execute_code`/`execute_code_async` run arbitrary Python inside FreeCAD's own console —
    likely the go-to for anything the more specific create/edit tools don't directly cover
    (parametric sketches, custom operations), the same way you'd normally drive FreeCAD's
    built-in Python console.
  - `get_objects()` and `get_view()` both return a rendered screenshot alongside their data —
    useful for visually confirming what's actually in the document, not just reading object
    metadata blind.
  - No `readonly`/`write` operating-mode gating observed like KiCad MCP Pro has — tools appear
    directly callable without a mode switch. Be correspondingly more careful with anything
    destructive (`delete_object`, `execute_code`) since there's no built-in safety rail forcing
    an explicit mode change first.
- **⚠️ Remind the user to save periodically — there's no safety net otherwise.** A typical
  session is many small incremental `execute_code` calls in a row (build a feature, screenshot,
  adjust, repeat), and since `execute_code`-driven changes don't populate FreeCAD's own undo
  stack (confirmed in this project — `doc.UndoCount` stayed 0 through a long editing session),
  there's no way to roll back a bad edit except re-running earlier known-good code from scratch.
  Proactively prompt to save (`doc.save()` via `execute_code` once the document has a
  `FileName`, or `doc.saveAs(path)` the first time) every so often during a working session —
  e.g. after each feature is confirmed working — not just at the very end.
- **For an actual rollback point (not just an in-place save), use the `freecad-backup` skill**
  (`.claude/skills/freecad-backup/`, project-local, same copy-forward convention) — it copies the
  live document to a new incrementally-numbered file (`ProjectName_v1.FCStd`, `_v2`, ...) in the
  same directory, leaving the working file untouched. It's manual-trigger only — never create a
  backup without the user asking or confirming — but it's worth *proactively asking* (not
  creating) at the same natural checkpoints as the plain-save reminder above, since a versioned
  backup is the only real way back to a known-good state once several features deep.

### GitHub MCP

_To be filled in once set up — capture auth method and common workflows here._

## Workflow: KiCad PCB → FreeCAD Enclosure

_To be documented as this pipeline gets established — e.g. exporting board outline/STEP from
KiCad, importing into FreeCAD, keeping enclosure dimensions in sync with the PCB as it evolves._

### Wall naming convention

Use **Front / Back / Left / Right** for the four perimeter walls (the case's plan-view sides,
matching the PCB's own edges) — deliberately *not* Top/Bottom, since "Top/Bottom" would collide
with **Base / Lid** (the separate Z-axis split between the two halves of a box-and-lid
enclosure — see below). Keeping these two vocabularies distinct avoids ambiguity like "the
bottom wall" (which perimeter side? or the Base half?) creeping into design notes.

Plain-text diagrams (deliberately ASCII, not an image or Mermaid diagram, so they render
correctly in any plain text viewer — this file may get opened in contexts that don't render
diagrams):

Plan view (perimeter walls):

```
              BACK
        ┌───────────────┐
        │               │
   LEFT │      PCB      │ RIGHT
        │               │
        └───────────────┘
              FRONT
```

Which physical side is "Front" vs. "Back" is a per-project call (there's no universal rule —
e.g. it might be "the side with the main external connector" or "the side facing the user in
its enclosure") — confirm with the user rather than assuming, same as which wall each connector
exits through.

### Bird View (viewing direction for the plan view)

**Bird View** = looking straight down from above (bird's-eye view) — matching how a PCB is
normally shown in KiCad's own editor (component side up). Deliberately not "Top view", for the
same reason Top/Bottom is avoided elsewhere in this convention (it would collide with Base/Lid).
The Plan view diagram above is drawn in Bird View: Left/Right in that diagram match Left/Right
exactly as you'd see them looking at the bare board in KiCad — no mirror.

**⚠️ A coordinate-value mirror between the PCB and the FreeCAD model does NOT mean the physical
Left/Right (or Front/Back) wall assignment is mirrored — verify the wall assignment by looking
directly at Bird View, never by inferring it from a coordinate transform.** These are two
independent things:
- The **local FreeCAD model coordinate values** may need a mirror relative to raw KiCad PCB
  coordinates for internal geometry math to work out (e.g. `local_X = 174 − pcb_X` in one
  project, confirmed correct by cross-checking boss positions) — this is just a numeric
  convention for how that particular model happens to have been built.
- Which **physical wall** (Left/Right/Front/Back) a connector actually exits through, as seen
  in Bird View, is a separate fact entirely — it does not automatically flip just because the
  coordinate values do.

**Concrete mistake made and fixed in this project:** a real, independently-confirmed
coordinate-value mirror (`local_X = 174 − pcb_X`) got misapplied to conclude that connectors
sitting near the board's right edge in KiCad must land on the case's *Left* wall (and vice
versa) — reasoning from the coordinate transform instead of just checking Bird View directly.
Looking directly at the KiCad PCB view showed the opposite: those connectors are on the
physical Right wall, matching Bird View with no mirror at all. The wall-assignment table and
notes had it backwards for a while as a result. **Rule: always confirm physical Left/Right (or
Front/Back) wall assignment by looking directly at Bird View or the physical board — never
derive it from a coordinate-value transform, even one you've separately confirmed correct for
other purposes (e.g. positioning bosses in the FreeCAD model).**

Side view / cross-section (the two halves of the enclosure, stacked along Z):

```
	                 Ceiling
			    ┌─────────────────┐
				│                 │
	Outer Wall  │       LID       │ Outer Wall
		        │                 │
		        ├─────────────────┤  ← parting line (Base meets Lid)
		        │                 │
	Outer Wall  │       BASE      │ Outer Wall
			    │                 │
		        └─────────────────┘
	                 Floor
```

**Base** = the lower half (floor + walls the PCB sits inside); **Lid** = the upper half that
caps it. Chosen deliberately as fresh words with zero overlap with Front/Back/Left/Right, so
neither vocabulary can ever collide even out of context.

### Rabbet (the interlocking step where Base meets Lid)

The stepped edge that lets Base and Lid nest into each other at the parting line — rather than
butting together flat — is called a **rabbet** (rabbet joint). Each half has a step cut into
its mating edge, and the two steps are complementary/opposite so they interlock. Don't confuse
with **tongue and groove**, a different joint shape (a continuous thin ridge fitting into a
continuous channel, rather than two offset steps overlapping).

Cross-section through the wall at the parting line (Base at bottom, Lid at top, matching the
Base/Lid diagram above):

```
	              LID
	        ┌───────────┐
Inner Wall  │           │ ← Outer Wall
	Shoulder└─────┐     │ 
	              │     │
	         Cheek│     │
	              └─────┘      
═════════════════════════════  ← rabbet (Base meets Lid)
			┌─────┐
	        │     │Cheek
	        │     │
	        │     └─────┐Shoulder  
Inner Wall	│           │ ← Outer Wall
	        └───────────┘
	              BASE
```

(Rough ASCII approximation of the interlock — refine as the actual rabbet profile gets
designed in FreeCAD.)

**⚠️ The rabbet steps need tolerance too — same lesson as the nut-pocket rule above, applied
here.** Don't size Base's step and Lid's step to exactly match the wall thickness they're cut
from; each step's width should be **slightly smaller** than the wall width it mates against, or
the two halves will bind (or simply fail to close) once real print tolerance is accounted for.
As a starting default, ~0.1–0.3mm of clearance is typical for FDM — treat it the same way as
the nut-pocket allowance: a working default to adjust against your own printer/material, not an
exact number to trust blindly.

**For actually building the rabbet (the tongue on Base / groove on Lid, plus cutting gaps where
connectors pass through a wall), use the `freecad-rabbet` skill**
(`.claude/skills/freecad-rabbet/`, project-local, same copy-forward convention as the other
skills below). It carries forward two mistakes already made and fixed once in this project — the
tongue/groove must sit **on top of the wall, aligned to its inner face** (not built as a separate
strip next to the wall), and connector gap positions require a **rotation-aware** transform of
the footprint's local geometry (a rotation-sign error silently misplaces gaps for every rotation
except 180°, which is exactly why that case can look right while others don't) — don't
re-derive either from scratch.

### Shared top-view diagram (Base and Lid)

A plain-text ASCII top-view diagram, drawn collaboratively between Claude and the user, is worth
building for **both halves of the case** — it's cheap to make and catches misunderstandings early
that would otherwise surface as expensive rework (mirrored connector positions, wrong-wall
assumptions, etc.). Deliberately ASCII/plain-text, not an image or Mermaid diagram — same
reasoning as the Front/Back/Left/Right diagram above: renders correctly in any plain-text viewer,
and either party can hand-edit it inline.

- **Claude drafts it, the user corrects it — don't just present it as finished.** A first pass
  from the known coordinates/rotations is a starting point, not the answer; a human eye often
  catches misalignment faster than it shows up in raw numbers. This caught a real mistake in this
  project: a connector's vertical position didn't actually match where the first draft placed it
  relative to another connector, and the user's correction (checked against the real Y-ranges)
  turned out to be the accurate one.
- **One diagram for the Base, one for the Lid — don't assume the Lid's is just a mirror or copy
  of the Base's.** The Lid has its own feature layout (whatever mounts to or passes through it)
  worth diagramming the same way, especially since Base↔Lid (and case↔PCB) coordinate mirroring
  is exactly the kind of thing this diagram exists to keep straight.
- **Keep the diagram itself in the project's own spec doc** (e.g. `<Project Name>.md`), not here
  — this section documents the *practice*; the diagram is project-specific data, same pattern as
  other project-specific values throughout this file.

### Positioning Base and Lid side by side in the FreeCAD viewport

For the same reason the ASCII top-view diagram above helps — reducing miscommunication between
Claude and the designer — it's worth setting the Lid's `Placement` (a purely visual transform,
doesn't touch its underlying shape/local coordinates) so the two halves sit next to each other in
the FreeCAD viewport, rather than overlapping/stacked in their final assembled position. Stacked
is how they'll actually mate, but it's hard to read at a glance; side by side, both open-face-up
like two trays, is much easier for the designer to actually look at and confirm.

- Flip the Lid 180° about the X (or Y) axis so its outer/top face (e.g. the ceiling) ends up
  resting at the same Z level as the Base's floor, then translate it sideways by the case's own
  footprint plus a gap — leaves both halves sitting open-side-up at matching height, side by side,
  like two open trays rather than one flipped over the other.
- Prefer flipping/offsetting along the axis that does **not** carry the feature positions you most
  want to visually compare (e.g. flip about X and offset in Y if boss/connector positions vary
  mainly along X) — keeps that axis unmirrored between the two objects so matching features line
  up directly in the screenshot instead of appearing swapped.
- This is view-only — go back to the assembled/mated `Placement` (or just reset it to identity)
  before anything that depends on the two halves' real relative position, e.g. checking rabbet fit
  or exporting for print.

**⚠️ Once an object has a non-identity `Placement` (e.g. from this side-by-side trick), any further
geometry edit must explicitly account for it, or new features silently land in the wrong place.**
Concrete mistake made and fixed in this project: after flipping/offsetting the Lid to sit beside
the Base, new boss cylinders were built at their intended *local* coordinates and fused into
`obj.Shape` — but reading `obj.Shape` back returns the shape **with `Placement` already baked in**
(global coordinates), so the fetch mixed two coordinate frames: the existing shell was already in
the moved/flipped frame, while the new bosses were built raw/unplaced. The result: bosses appeared
back at the object's *old* (pre-move) location — in this case, that overlapped where the Base
physically sits — and assigning the mixed shape back also reset `Placement` to identity, silently
undoing the positioning. **Rule: before editing an already-`Placement`d object's `Shape`, reset
`Placement` to identity first, do the entire edit in that object's own clean local frame, and only
re-apply the (possibly view-only) `Placement` as the very last step** — never build new geometry
against a `Shape` read back while a non-identity `Placement` is active.

- **⚠️ Never guess which connectors need case cutouts — ask the user to pinpoint them.** The PCB
  data (footprint type, reference designator, silkscreen value) is not a reliable signal for
  "this needs a hole in the case." A connector's footprint/geometry can hint at plausible
  candidates (e.g. anything with an external-facing mating connector), but only the user knows
  which ones are actually meant to be externally accessible in this design, and which wall each
  one exits through — don't infer this from position alone (e.g. "nearest board edge") without
  confirmation.
- **For sizing confirmed cutouts (resolving the footprint, reading `F.Fab` outlines, computing
  clearance, handling custom footprints, connector orientation, etc.), use the
  `kicad-case-cutouts` skill** (`.claude/skills/kicad-case-cutouts/`, project-local — copy this
  folder along with `CLAUDE.md` when starting a new project) rather than re-deriving the
  procedure from scratch each time.
- **PCB mounting holes (holes drilled through the board itself, for standoffs) are a separate
  concern from connector cutouts — use the `kicad-mounting-holes` skill**
  (`.claude/skills/kicad-mounting-holes/`, project-local, same copy-forward convention). These
  holes are frequently plain graphic circles on `Edge.Cuts` with no footprint behind them, so
  they need a different discovery method (SVG export + circle parsing) than the footprint-based
  approach `kicad-case-cutouts` uses — don't assume `pcb_get_footprints()` coming up empty of
  `MountingHole` entries means there are no mounting holes.
- **If a connector's body/cable extends above the Base/Lid parting line, the Base's cutout needs
  to continue up into the Lid's wall too — use the `freecad-lid-cutout-extension` skill**
  (`.claude/skills/freecad-lid-cutout-extension/`, project-local, same copy-forward convention).
  ⚠️ The cut must start from the Lid's **mating-face edge** (the parting line) and extend
  *upward*, never from the ceiling/outer-top edge extending downward — the opening has to be
  continuous with the Base's cutout, which ends exactly at the parting line. Getting this
  backwards produces a technically-correct-sized notch (right depth, right span) that's
  nevertheless in the wrong place — a real mistake made and fixed in this project.
- **⚠️ The PCB-to-case standoff (gap between the board edge and the case's inner wall) is a
  question for the user, not something to assume or compute.** It's a case-geometry design
  decision — driven by things like mounting-boss height, wall thickness, and clearance for
  connector bodies/wires — not a property of the PCB itself. Don't default to a "reasonable"
  value; ask, and once given, record it as project-specific data (this project's value lives in
  its own spec doc, not here).

## PCB

**Default assumption: PCB thickness is 1.6mm.** This is the standard/most common thickness
across fabs (JLCPCB and most others default to it unless a project specifically requests
otherwise) — safe to assume for enclosure design (wall clearance around the board edge, slot
height if the PCB slides into a rail, etc.) without asking first, unlike the PCB-to-case
standoff or connector-wall assignments, which do need to be asked.

If the exact thickness matters for a specific project (rather than just a reasonable default),
verify it against the actual board rather than assuming — `pcb_get_stackup()` (KiCad MCP)
returns the real configured layer stackup and thickness for the active board, and is the
authoritative source when precision matters.

## Fastener Reference Data

For embedding captive fasteners into a 3D-printed case wall/boss — **default assumption is a
plain hex nut** (generic, cheap, no extra tooling needed) unless the project specifically
calls for heat-set inserts instead.

**For actually designing and building screw bosses with embedded nuts (the interactive
standoff/screw-size/floor-thickness/boss-diameter question sequence, plus the FreeCAD geometry
generation), use the `freecad-boss-nut` skill** (`.claude/skills/freecad-boss-nut/`,
project-local, same copy-forward convention as the KiCad skills). The reference data below is
what that skill leans on — this section is the *reference*, the skill is the *procedure*.

- **Embedded hex nut** (default): a hex-shaped pocket sized to the nut's **width across flats**
  (the flat-to-flat distance — what a wrench measures against; not "width across corners",
  which is the larger corner-to-corner diagonal). The flats stop the nut spinning when the
  screw is driven in.
- **Heat-set threaded insert** (opt-in alternative): a metal insert pressed into a plain round
  hole with a soldering iron, melting into the plastic. Simpler hole geometry and grips better
  once installed, but needs the inserts on hand and a soldering iron for assembly — only use
  this if the project asks for it.

### Hex nuts (DIN 934 / ISO 4032, metric coarse thread)

**⚠️ Always design the pocket to the tolerant value, never the raw nominal width across
flats.** A pocket cut to the exact nominal nut dimension will bind or fail to fit at all once
print tolerance is accounted for — this has bitten real builds, so treat it as a hard rule, not
an optional refinement. The table below already bakes in a working default (+0.5mm on width
across flats); still worth a quick spot-check with calipers against the actual nuts before
finalizing, but don't design straight off the raw nominal column:

| Thread | Width across flats — nominal (mm) | **Width across flats — design/pocket value (mm)** | Height/thickness (mm) |
|--------|--------------------------------------|------------------------------------------------------|------------------------|
| M2     | 4.0                                  | **4.5**                                               | 1.6                    |
| M2.5   | 5.0                                  | **5.5**                                               | 2.0                    |
| M3     | 5.5                                  | **6.0**                                               | 2.4                    |
| M4     | 7.0                                  | **7.5**                                               | 3.2                    |
| M5     | 8.0                                  | **8.5**                                               | 4.0                    |
| M6     | 10.0                                 | **10.5**                                              | 5.0                    |
| M8     | 13.0                                 | **13.5**                                              | 6.5                    |

Pocket design notes: make pocket depth ≥ nut height so it seats fully; whether the pocket is a
closed pocket (nut drops in before final assembly) or an open slot (nut slides in from the
side, easier rework) is a design choice worth making explicitly, not defaulting silently. The
+0.5mm allowance above is a starting default for FDM printing — adjust per printer/material if
you have better data on your own tolerance.

**⚠️ Nut height affects the local material thickness wherever the pocket sits** (e.g. the Base
floor, or the Lid, depending on which half the boss is on) — not just the pocket dimensions
themselves. Two cases:
- **Closed/blind pocket** (pocket doesn't go all the way through): the surrounding material at
  that spot must be ≥ nut height **plus** a minimum remaining wall on the far side to actually
  stay closed (e.g. ~1–1.5mm — thin enough and it'll be fragile or print with pinholes). So a
  boss/floor with a blind M3 nut pocket needs to be at least ~2.4mm (nut height) + ~1.5mm
  (remaining wall) ≈ 4mm thick at that point, not whatever the general wall thickness happens
  to be elsewhere.
- **Open/through pocket** (hex hole goes all the way through, nut visible from the outside
  face): local thickness just needs to be ≥ nut height, no added margin — but check that's
  actually the intended look/function before choosing this over a closed pocket.
Either way, don't assume the case's general wall thickness (chosen for other reasons, like
overall stiffness) automatically happens to be enough at the boss — check it against the nut
height for whichever nut size is actually being used.

**⚠️ Rule: bosses must not touch the case walls.** Keep a real air gap between a boss and any
surrounding wall — don't let them merge/fuse. Reasons:
- A boss that merges into a wall can get its nut pocket truncated or malformed on the side
  facing the wall, since the boolean cut doesn't respect "this needs to stay a clean hexagon."
- It blurs a clean structural distinction — a boss is a self-contained fastening feature, a
  wall is a self-contained structural one; fusing them makes the model harder to reason about
  and maintain.
- Very thick fused junctions (boss + wall as one solid mass) can shrink unevenly and warp
  during FDM printing, compared to a boss with a small clean air gap.

**Rare, deliberate exception**: if a boss needs to survive real mechanical load (repeated screw
removal/reinsertion) and there genuinely isn't room for an adequately-sized free-standing boss,
connecting it to the wall (or adding a support rib instead of full fusion) can be the right
call — but that should be a conscious choice made because standalone bosses proved too fragile,
not a default reached for whenever clearance is tight. If a boss position doesn't leave enough
room to keep this gap, that's a signal to revisit the standoff/clearance driving the tight fit,
not to quietly let the boss merge into the wall.

**⚠️ Dropping to a smaller screw/nut size is always an option worth considering when boss
clearance is tight** — e.g. M2 instead of M3. It's easy to treat the fastener size as fixed
just because it matches a PCB's clearance-hole diameter, but the PCB hole is only a pass-through
— the boss's own nut pocket and bore are what actually determine registration, and those can be
sized for a smaller fastener even if the PCB hole itself is generously sized for a larger one
(a smaller screw simply has a bit of extra play in an oversized PCB hole, which is normally
fine for a case-mounting screw — it's not a precision fit). A smaller nut needs a smaller hex
pocket, which needs a smaller boss diameter, which buys back wall clearance without having to
touch the wall-gap rule above or revisit the PCB-to-wall standoff. Worth actively considering
this before reaching for the "boss touches the wall" exception.

**Typical design method: put the hex pocket in the floor slab, not inside the boss.** A boss
sized to contain the full hex pocket itself is often the thing that forces the boss diameter up
and creates wall-clearance problems near tightly-packed mounting holes. Splitting the fastener
channel into two regions instead avoids this. Cross-section (side view) comparing the two
options:

**Option 1 — hex pocket in the floor (recommended).** Boss diameter only needs to fit the
round bore, so it's *narrower* than the hex cut beneath it:

```
                ┌───┐
                │   │  ← boss: round bore only,
                │   │     narrower than the hex cut
           ┌────┘   └────┐
           │             │
           │  ┌───────┐  │
    FLOOR  │  │       │  │  FLOOR
           │  │  NUT  │  │  ← hex pocket, cut into
           └──└───────┘──┘     the floor slab, not the boss
```

**Option 2 — hex pocket inside the boss.** The boss has to be *at least as wide* as the hex
pocket it contains, since the pocket is part of the boss itself, not the floor:

```
                ┌───────────┐
                │           │
                │           │  ← boss: must be wide enough
                │ ┌───────┐ │     to contain the whole hex
           ┌────┘ │  NUT  │ └────┐
    FLOOR  │      │       │      │  FLOOR
           └──────└───────┘──────┘
```

Option 1 is the one to reach for by default — it's what let the tight-clearance bosses in this
project's Base work at all (see below). Option 2 is what naturally happens if the hex pocket
isn't deliberately routed into the floor instead — worth recognizing so it doesn't happen by
accident.
- **Floor slab** (spans the whole base footprint, not just one boss): the hex pocket lives
  here, sized to nut height (see "Nut height affects local material thickness" above). Because
  the floor is broad rather than confined to a single boss's diameter, the pocket has far more
  surrounding material available before it gets anywhere near a wall — the constraint becomes
  "is the floor thick enough for the nut" (a thickness question) rather than "is the boss wide
  enough to fit a hexagon and still clear the wall" (a much tighter footprint question).
- **Boss** (rises from the top of the floor up to wherever it needs to reach, e.g. up to the
  PCB): only needs to contain the **round** screw-clearance bore continuing up from the pocket
  — not the wider hex shape. This means the boss itself can be much narrower than a
  hex-containing boss would need to be, since a round bore needs far less surrounding wall than
  a hexagon does.
- **Orient the hex with a flat side toward the nearest wall, not a corner.** A flat face sits
  at width-across-flats/2 from the pocket center; a corner sits further out, at
  width-across-flats/(2·cos30°) ≈ width-across-flats × 0.577. Pointing a flat at the tightest
  wall instead of a corner meaningfully increases the real clearance for free, at no cost to
  anything else.
Net effect: the floor thickness and nut choice mostly determine whether the pocket fits
comfortably, and the boss diameter becomes a much easier, less constrained decision (governed
by the screw bore, not the nut) — worth reaching for this split before increasing standoff or
downsizing the fastener to solve a tight-boss-clearance problem.

### Nut-trap blocks (external, wall-mounted fasteners)

**For actually designing and building these (the interactive component/wall/screw-size/
footprint question sequence, plus the FreeCAD geometry generation), use the
`freecad-nut-trap-block` skill** (`.claude/skills/freecad-nut-trap-block/`, project-local, same
copy-forward convention as the other skills). The reference data below is what that skill leans
on — this section is the *reference*, the skill is the *procedure*.

A different fastening pattern from the boss above — used for mounting something **external** to
the case (e.g. a fan) rather than something internal (e.g. the PCB). A **nut-trap block** is a
**cuboid**, not a cylinder: it sits on the *inside* face of whichever wall the external part
mounts to, with the screw entering horizontally from *outside* the case through a clearance hole
in that wall, continuing into a round bore through the block, and threading into a nut captured
inside the block.

**⚠️ The nut slot always opens from the top of the block, never from the side.** Since the case
is 3D-printed, a horizontal side-loading slot would either need support material or print as a
poor bridge; a slot that opens upward (cut straight down in Z, same direction as the floor's open
hex pockets) prints cleanly with no overhangs, and lets the nut be dropped in before the Lid
closes — same assembly principle as the open floor pockets, just applied to a wall-mounted block
instead. The screw bore stays horizontal (through the wall); only the nut's slot is vertical. The
two openings intersect inside the block.

Because the slot only needs to trap two opposite flats (not the whole hexagon) to stop the nut
spinning about the horizontal bore axis, it can be a plain **rectangular** slot rather than a hex
pocket — width sized to the nut's width-across-flats, using the same design/pocket values (i.e.
+0.5mm over nominal) from the hex nut table above, not the raw nominal figure.

**⚠️ Slot depth is easy to undersize if you reason from the wrong nut dimension.** The nut drops
in vertically but the bore is horizontal, so the nut ends up "point-down" relative to the screw
axis — the pair of flats gripped by the slot walls face sideways, which means the hexagon's
*vertices* (not flats) are what point up and down. The vertical distance from the bore centerline
down to the lowest point of the nut is therefore **half of the nut's corner-to-corner ("edge to
edge" / width-across-corners) distance — the circumradius — not half of width-across-flats.**
Sizing the slot as if the nut sat flat-side-down will leave it too shallow: the nut's bottom
vertex will hit the slot floor before its hole reaches the bore centerline.

```
        ┌───────────┐  ← top of block (slot opens here)
        │           │
        │   slot    │  ← depth measured from here down
        │           │
   ─ ─ ─┼─ ─ ─●─ ─ ─┼─ ─  ← bore centerline (horizontal screw axis)
        │           │  ↑
        │           │  │  half of the nut's edge-to-edge
        │           │  │  (corner-to-corner) distance
        └───────────┘  ↓  ← slot floor — must sit at least this
                           far below the bore centerline
```

Rule of thumb:

```
slot_depth  >  (top-of-block to bore-centerline distance)  +  (nut's edge-to-edge distance / 2)
```

...with a bit of extra margin beyond that strict minimum (same spirit as the other tolerance
rules in this section — don't cut it exactly to the calculated minimum), so the nut isn't wedged
tight against the slot floor.

### Heat-set threaded inserts

**Unlike hex nuts, there's no single universal standard here** — dimensions vary meaningfully
by brand/product line (common ones: Ruthex, McMaster-Carr, generic multi-packs). Treat the
values below as rough/typical, not authoritative — always check the specific insert's own
datasheet for the exact recommended hole diameter before drilling/printing a hole for it:

| Thread | Typical outer diameter (mm) | Typical length (mm) | Typical hole diameter (mm) |
|--------|-------------------------------|------------------------|-------------------------------|
| M2     | ~3.2                          | ~4                     | ~3.3–3.5                       |
| M2.5   | ~3.5                          | ~5                     | ~3.6–3.8                       |
| M3     | ~4.0–4.2                      | ~5–6                   | ~4.0–4.3                       |
| M4     | ~5.6                          | ~6–8                   | ~5.6–5.8                       |
| M5     | ~6.4                          | ~8–9.5                 | ~6.4–6.6                       |

## FreeCAD Model Conventions

_To be documented as conventions are established (units, sketch naming, parametrization style,
etc.)._

## General Working Style

- Ask before editing project-specific spec docs (e.g. a project's `<Project Name>.md`); this
  `CLAUDE.md` file is the exception — it's meant to be kept current as reusable methodology and
  updated proactively when we land on a technique or convention that generalizes.
- When something starts out looking project-specific but turns out to be a general habit or
  technique, migrate it here rather than leaving it buried in a project-specific doc.
- **A skill created mid-session may not be invocable right away.** The available-skills list can
  be fixed at session start — a skill written and saved to `.claude/skills/` during the current
  conversation sometimes isn't picked up until a new session starts in the same project
  directory (observed once; a second skill created the same way was picked up immediately
  without a restart, so this isn't fully consistent — don't assume either behavior). If a
  freshly-created skill fails with "Unknown skill" on its first invocation, that's the likely
  cause, not a problem with the skill file itself — try again after starting a new session
  before debugging the skill's content.
