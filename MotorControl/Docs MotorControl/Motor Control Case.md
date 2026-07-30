

# Motivation
Goal is to create a case for my motor controller via claude code. The case must have a 12V fan. It should be attached to the side. The PCB has six MOSFETS, and they can get hot. These are SMD MOSFET without heatsink. The heat is transmitted to the PCB. Therefore the fan must create a continuous airflow, which transports the heat away from the PCB to outside the case.
The case should fit the pcb. The pcb was created from a kicad format. See also Design Data. It should be attached with screws. The case must have bosses (I think this is how you call it). The holes should be 3mm diameter. The case must have fittings for the nuts on the lower sides. The case must have a lid. Bottoms case and lid should fit in very well, by having a step on the case walls (I am not sure how the steps are really called, so I want that the wording should be clear at the end of the project.) 
There are a couple of MCP, like freecad, github, kicad. Goal is, that each of them are running with claude code.

# Development Process
I like to work in an interactive way. Not to fast. I like to communicate before starting things.

# Goal

1. I want to have an claude code environment, which can attach freecad, github and kicad via MCP.
2. This will not be the last project, so I like to have the environment transmitted easily to new projects.
3. A case design for the motor controller, with a cooling fan.

### Design Data
#### Layout of PCB
C:\Users\rembo\Documents\KiCad\designs\demoboard\demoboard

### Available MCPs
#### freecad
* uvx should be installed
* freecad-mcp was attached on Claude Desktop

#### github
* github-mcp-server is running on this computer via docker

#### kicad
* uvx should be installed
* kicad-mcp-pro was already attaced on Claude Desktop

### Data sheets

#### Fan
C:\Users\rembo\Documents\Designs\MotorControl\Datasheets
### Dimensions
#### Fan
Confirmed against datasheet (Sunon MF25101V2-1000U-A99, `Datasheets\MF25101V21000UA99_D02025470G-01.pdf`, page 1 & page 6), 2026-07-22:

- **Frame: 25 × 25mm** (±0.5mm), **thickness: 10mm** (+0.5/−0mm)
- **Mounting holes: 3× Ø2.8mm**, on a 20mm (±0.3mm) hole-spacing pattern (see datasheet page 6
  drawing for exact hole layout — 3 holes, not 4)
- Recommended screw: M2.0 pan head machine screw, torque 1–2 kgf-cm
- Lead wires: 150mm (±10mm), 28AWG, exiting from one corner of the fan — needs clearance/routing
  space near the mounting wall
- Weight: 6.8g

##### Fan mounting location
Confirmed by user, 2026-07-22: the fan is screw-mounted to a case **side wall** (not resting
loose inside). That wall needs **4 perimeter holes total, not 3**:

- 3× Ø2.8mm through-holes for the M2.0 screws, matching the fan's 20mm-spacing hole pattern
- 1× cable hole at the 4th corner — the fan has no mounting hole there (that's where the lead
  wires exit), so a separate hole is needed there for the cable to pass into the case

(Plus the larger central air-passage opening — see "Fan airflow opening" below — so 5
openings total on that wall for the fan.)

Wall: the **Back** wall (opposite J2/Front) — chosen by user because it's the only wall with
no connector cutouts (Front=J2, Right=J4/J14, Left=J5, Back=fan). [Renamed 2026-07-23: was
"Bottom" — see `CLAUDE.md` "Wall naming convention"; old "Top"→Front, old "Bottom"→Back.]

Position along that wall: confirmed by user, 2026-07-22, **moved toward the right side**, not
centered — see "Airflow inlet grid" below for why (creates a direct top-to-bottom airflow path
over the MOSFETs, rather than a fan centered under nothing in particular).

##### Airflow inlet grid
Confirmed by user, 2026-07-22: an inlet grid is needed on the **Front wall** (the wall opposite
the fan), positioned **between the J2/USB cutout and the right edge of the case**.

This lines up well with the actual heat source: the six MOSFETs (Q1–Q6, the ones called out in
the Motivation section as getting hot) are all at **board X=154.91mm** (per KiCad footprint
data, 2026-07-22) — squarely between J2 (X=134.60) and the board's right edge (X=171.0). With
the fan also moved to the right side of the Back wall, this creates a direct front-to-back
airflow path running right over the MOSFETs, rather than a path that misses them.

Still open: exact inlet grid size/shape (grid vs. slots vs. a single opening), and the precise
X/Y position on the Front wall — can be pinned down once the case's overall wall layout and the
PCB-to-wall standoff (1mm, see below) are laid out in FreeCAD.

##### Fan airflow opening
Confirmed by user, 2026-07-22: the Back wall needs an air-passage opening at the fan's
outlet/inlet, aligned with the fan, in addition to the 3 screw holes above — a fan bolted to a
sealed wall would have nowhere to move air.

Open question — exact opening diameter: the datasheet gives the frame (25×25mm) and the
mounting-hole spacing (20mm ±0.3mm), but does not print a separate blade/vent diameter
figure. The opening should clear the blade sweep without choking airflow — as a starting
bound, somewhere close to but not exceeding the 20mm hole-spacing footprint, kept clear of
the 3 screw-hole positions. Needs either the exact figure from the fan's physical vent opening
(measure the part) or confirmation this rough bound is good enough to design against.

Also open, but **not blocking** — **airflow direction (push vs. pull)**: which face of the
fan points outward determines whether it exhausts hot air out of the case or draws fresh air
in. The Motivation section above says the goal is to "transport the heat away from the PCB to
outside the case," which points toward exhaust as the likely choice.

Cable routing does **not** force this decision (corrected 2026-07-22, superseding an earlier
note here that claimed it did): the wire exits from a fixed point on the fan's own frame, but
since the case's 3 screw holes are being designed from scratch (not adapting to a pre-existing
pattern), the whole fan+hole-pattern can be rotated in-plane so the "missing" 4th corner (no
mounting hole — that's where the wire runs) lines up wherever convenient, e.g. a small
dedicated cable hole into the case interior. That in-plane rotation is independent of the
front/back flip that actually sets push vs. pull, so a dedicated cable hole at the 4th corner
works regardless of which way the fan faces. Push/pull can therefore be decided independently
of cable routing — likely still worth confirming against the physical part once ordered
(e.g. to read the airflow arrow molded on the housing, and to get the exact vent-opening
diameter noted above), but no longer a blocking dependency.

#### PCB
see: C:\Users\rembo\Documents\KiCad\designs\demoboard\demoboard

##### Board outline (Edge.Cuts)
Read from Edge.Cuts via KiCad MCP (`export_svg` layer=Edge.Cuts, 2026-07-22). Rectangular
board, corners at (71.0, 50.5) and (171.0, 130.5) mm:

- **Size: 100mm (X) × 80mm (Y)**

##### Mounting holes
Same source. Four holes, drawn as plain graphic circles (not `MountingHole` footprints),
radius 1.6mm → 3.2mm diameter (matches the ~3mm screw hole requirement above). Rectangular
pattern, inset ~3-4mm from the board edges:

| Hole | X (mm) | Y (mm) |
|------|--------|--------|
| 1    | 75.0   | 54.0   |
| 2    | 75.0   | 127.0  |
| 3    | 168.0  | 54.0   |
| 4    | 168.0  | 127.0  |

Pattern size: 93mm (X) × 73mm (Y).

##### External connectors (case cutouts/access needed)
Read from KiCad MCP (`pcb_get_footprints` + footprint/board source files, 2026-07-22). All
four confirmed (2026-07-22) to need a case cutout so an external cable/connector can reach
them. Numbers below are split into separate columns (position / body size / clearance) so
any one value can be changed without redoing the others — cutout = body + 2×clearance.

| Ref | Case wall | Connector type                                                                                               | Board pos X (mm) | Board pos Y (mm) | Body W (mm) | Body D (mm) | Clearance/side (mm) | Cutout W (mm) | Cutout D (mm) | Confidence                                                                                                                                                                                                                                                    |
| --- | --------- | ------------------------------------------------------------------------------------------------------------ | ---------------- | ---------------- | ----------- | ----------- | ------------------- | ------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| J2  | Front     | USB Micro-B panel-mount socket (Reichelt "micro-USB-Einbaubuchse")                                           | 134.60           | 52.05            | 11.2        | 4.3         | 0.5                 | 12.2          | 5.3           | Low — no courtyard on this custom footprint; estimated from silkscreen/pad outline. Check Reichelt datasheet for the official panel-cutout spec before cutting.                                                                                               |
| J4  | Right     | Phoenix MKDS 1,5 terminal block, 5-pos, 5.08mm pitch (screw terminals, wires enter from outside)             | 166.00           | 90.16            | 25.4        | 9.8         | 0.3                 | 26.0          | 10.4          | High — from official KiCad library footprint (manufacturer-sourced).                                                                                                                                                                                          |
| J5  | Left      | Phoenix MKDS 1,5 terminal block, 3-pos, 5.08mm pitch (screw terminals, wires enter from outside)             | 77.50            | 97.00            | 15.2        | 9.8         | 0.3                 | 15.8          | 10.4          | High — from official KiCad library footprint (manufacturer-sourced).                                                                                                                                                                                          |
| J14 | Right     | 0.1" (2.54mm) 6-pin header — mates with an external cable/connector entering from the same side as J4        | 166.00           | 120.15           | 2.54        | 15.24       | 1.0                 | 4.54          | 17.24         | Low — sized to the bare header's own body (F.Fab outline: pin1-to-pin6 span 12.7mm + housing overhang), not to whatever external connector/cable actually plugs in. Body edge + 1mm/side per your instruction; revisit once the external connector is chosen. |

Notes:
- "Body W/D" = connector body footprint in the PCB plane (KiCad X/Y), for J2/J4/J5 this is the
  physical connector housing since those mate directly through the wall.
- Clearance/side is a starting suggestion (loose slip-fit for a 3D-printed case) — adjust freely.
- **Case wall column matches KiCad's own top view directly (Bird View) — no mirror.**
  [Corrected 2026-07-29: confirmed by user directly from the KiCad PCB view — J4/J14 sit near
  the board's right edge (board X-max=171.0) and land on the case's **Right** wall; J5 sits
  near the board's left edge (board X-min=71.0) and lands on the case's **Left** wall. The
  earlier note here had this backwards.] Separately, and unrelated to this Left/Right wall
  assignment: the **local FreeCAD X-coordinate** used internally for boss/feature positioning
  math *is* mirrored relative to raw KiCad PCB X (`local_X = 174 − pcb_X`, confirmed against
  Base boss positions — see `CLAUDE.md`) — that mirror is a FreeCAD-model-vs-KiCad-coordinate
  detail, not a flip of which physical wall a connector exits through.
- J4 and J14 both sit at board X=166.00 (near the right board edge) — consistent with both
  exiting the same case wall (Right).
- Board-position coordinates are in the PCB's own coordinate system (see board outline above).

##### Connector layout (top view)
PCB as viewed from the top (component side up, matching KiCad's normal view — Left/Right as you'd
naturally look at the bare board). This **is** the case's own Left/Right (Bird View) directly, no
mirror — J4/J14 land on the case's Right wall and J5 on the Left wall once the board is installed,
matching this diagram. [Corrected 2026-07-29 — see the note under External connectors above: the
X-mirror only applies to the local FreeCAD model coordinate *values*, not to this Left/Right wall
assignment.]

```
                          BACK
             ┌─────────────────────────J2────────┐
             │                                   │
             │                                   │
             │                                   ▓
             │                                   ▓  J4
             │                                   ▓
             │                                   ▓
         J5  ▓                                   │
             ▓                                   │
             ▓                                   ▓
             ▓                                   ▓  J14
             │                                   ▓
             │                                   │
             │                                   │
             └───────────────────────1─────2─────┘
                          FRONT

LEFT                                                   RIGHT

  1, 2 = fan mounting screws (Back wall, on the case)
```

##### PCB-to-case standoff
Confirmed by user, 2026-07-22: **1mm** — the gap between the PCB edge and the case's inner
wall.

### Base (FreeCAD model)

Confirmed by user, 2026-07-23. First modeled piece — outer shell only (walls + floor), no
connector cutouts or bosses yet:

- **Wall thickness: 2.0mm**
- **Floor thickness: 3.0mm** — sized for an M3 nut embedded via an **open/through pocket** in
  the floor (nut height 2.4mm + ~0.6mm margin; see `CLAUDE.md` Fastener Reference Data for the
  open-vs-blind pocket tradeoff). Nut is visible/accessible from the Base's bottom exterior
  face.
- **Base height: 15mm** total (confirmed earlier) → boss height = 15 − 1.6 (PCB thickness) =
  **13.4mm**, putting the PCB's top surface flush with the Base/Lid parting line (see
  `CLAUDE.md` Base/Lid diagram).
- Resulting dimensions: outer **106 × 86 × 15mm**, inner cavity **102 × 82 × 12mm** (starting
  at Z=3.0mm, the floor thickness).

Not yet modeled: mounting hole alignment (see Bosses below), connector cutouts, airflow
inlet/fan opening.

##### Bosses
Confirmed by user, 2026-07-23. Uses the "hex pocket in floor, boss for round bore only" method
(see `CLAUDE.md` Fastener Reference Data) — this is what let the tight-clearance bosses (near
the right-side mounting holes) work at the original 1mm standoff instead of needing it
increased.

- **PCB-to-case standoff stays at 1mm** (not increased — the floor-pocket method resolved the
  clearance problem without needing more room).
- **Fastener: M3** (matches the PCB's Ø3.2mm mounting holes).
- **Hex nut pocket**: cut into the floor slab (Z=0 to 2.4mm, i.e. nut height), width across
  flats = 6.0mm (M3 design/pocket value, see Fastener Reference Data table), **oriented with a
  flat facing the nearest wall** (not a corner) at each of the 4 boss positions, for maximum
  clearance.
- **Round clearance bore**: Ø3.2mm, continuous from the top of the hex pocket (Z=2.4mm) up
  through the remaining 0.6mm of floor and the full boss height to the PCB.
- **Boss diameter: 7mm** — sized for the round bore only (giving 1.9mm wall around the 3.2mm
  bore), not the wider hex pocket, since the pocket lives in the floor rather than inside the
  boss.
- **Boss height: 13.4mm** total from the true bottom (Z=0) to the PCB support surface — i.e.
  the boss itself (as a distinct raised feature above the floor's top surface) rises 13.4 − 3.0
  = **10.4mm** above the floor.
- **Boss positions** (local Base coordinates, i.e. relative to the Base's own origin — PCB
  occupies local X=3.0–103.0, Y=3.0–83.0 given the 1mm standoff + 2mm wall):

| Boss | Local X (mm) | Local Y (mm) |
|------|---------------|---------------|
| 1    | 99.0          | 6.5           |
| 2    | 99.0          | 79.5          |
| 3    | 6.0           | 6.5           |
| 4    | 6.0           | 79.5          |

**Updated 2026-07-24 for the confirmed X-mirror** (see `CLAUDE.md` and the Connector layout
diagram above) — values below are mirrored from the original (7.0/100.0) local-X positions to
match the corrected, as-built FreeCAD model.

Bosses 3 & 4 are the tighter-clearance ones (they align with the PCB's right-side mounting
holes, inset only 3mm from the board edge vs. 4mm on the left — a fixed property of the PCB's
own hole pattern, unaffected by the mirror) — confirmed workable via the floor-pocket method
with a real (non-zero) gap to the inner wall, per the "bosses must not touch walls" rule in
`CLAUDE.md`.














