# Heatwright (working title): full feature list

**No open source app found today does the whole job (board, box, fans, vents, solved air flow, time, report). Two are close and very active on the board side: FYTA and KiTherm. Heatwright only makes sense if it solves the air in the box, live, in one small program. That is what this design is built around.**

State: design draft of 25 December 2026. Nothing is compiled. Claims about other programs come from their own pages and were not tried out.

## 1. Who it is for

- Students who learn heat transfer and want to see a residual, a boundary layer and a fan curve on their own design.
- Makers and small companies with one board, one box and one hot chip, who will not pay for a CFD licence.
- Anyone who has to show on two pages that no part is above its limit, and how sure that is.

Not for: certification, liquid cooling plates with boiling, compressible flow, data centre rooms.

## 2. The paid apps

| App | Price | What it is known for | Source |
|---|---|---|---|
| Ansys Icepak | not public, quote only. Free student edition with a mesh limit, one listing says 512K elements (not confirmed at Ansys) | board and package import, compact package models, solver with conjugate heat, radiation, power maps | [product page](https://www.ansys.com/products/electronics/ansys-icepak), [listing](https://us.fitgap.com/products/004979/ansys-icepak), [student limit](https://sourceforge.net/software/product/Ansys-Icepak/) |
| Siemens Simcenter Flotherm | not public, depends on seats and licence type | SmartParts (fan, heatsink, enclosure as ready objects), Command Center for studies, two-resistor and DELPHI models, ECXML | [cost page of a reseller](https://volupe.com/products-simcenter/simcenter-flotherm/how-much-flotherm/), [2504 news](https://blogs.sw.siemens.com/simcenter/whats-new-simcenter-flotherm-2504/), [2612 news](https://blogs.sw.siemens.com/simcenter/whats-new-simcenter-flotherm-2612/) |

What both have in common, and what we take as the measure: ready objects instead of raw geometry, a grid that snaps to those objects, compact models for chips, parameter studies, a report. What we can do better on an ordinary PC: start in a second, show the solution while it forms, explain where every watt goes, state the grid error next to every result.

## 3. Open source rivals, 25 December 2026

Stars and dates read from the GitHub API on this day.

| Project | Stars | Last push | Licence | What it does | What is missing for our job |
|---|---|---|---|---|---|
| [FYTA](https://github.com/anarthrous-eda/FYTA) | 49 | 2026-12-24 | AGPL-3.0 | Finite elements on every copper layer. Altium, KiCad, Allegro, Gerber. Two-resistor margins, over 200 rated heatsinks, heatsink generator, fan curve against resistance, board in a box, also from a STEP file, scenarios, report, command line | Air in the box comes from its own balance, not from a solved flow (README). No time runs mentioned. About 2 GB installed |
| [KiTherm](https://github.com/samerps/KiTherm) | 150 | 2026-12-21 | GPL-3.0 | KiCad board in 3D, all copper, fan or still air, air around the board can be simulated, sweeps, coupling matrix, PDF report, compared with published measurements | Box with vents not mentioned. Browser window over Gmsh, SPARTA or Elmer. Its own table for one example on an Apple M4: 198 s to 746 s by mesh, 16 s to 80 s by voxels, which so far run on Apple chips only |
| [SPIKE](https://github.com/wayri/SPIKE) | 23 | 2026-12-21 | not read | Workbench for power, signal and heat of KiCad and ODB++ boards | Board only |
| [KiCad Thermal Sim](https://github.com/PoeAlex/KiCad_Thermal_Sim) | 10 | 2026-12-13 | MIT | Quick estimate of heat spreading inside KiCad | Board only, no air |
| [HCT toolbox](https://github.com/upb-lea/HCT_heat_sink_computation_toolbox) | 8 | 2026-11-23 | not read | Best fan-cooled heatsink for power converters | Heatsink only, Python library |
| [Antmicro flow](https://antmicro.com/blog/2026/04/simulating-active-cooling-using-a-cfd-based-flow) | – | April 2026 | open scripts | Active cooling with OpenFOAM, pictures in ParaView and Blender | Scripts, not an app |

OpenFOAM, Elmer and FreeCAD with a CFD add-on can solve all of this in expert hands, but need a day of setup per case (own judgement, not measured).

A GitHub repository that offers "Ansys Icepak 2024 R2" with 354 stars is not a rival. It looks like a fake download and should not be opened.

**What follows for us.** Do not compete on copper detail in the first version. FYTA is ahead there. Compete on the box: real air, fans, vents, time, grid error, speed. Read the same KiCad files so that people can use both.

## 4. Features

Columns: paid = Icepak or Flotherm has it, from their public pages where a source is given above, otherwise general knowledge (marked k). When = 1 first version, 2 later, + better than the paid one.

### Geometry and import

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Box, board, chip, heatsink, fan, vent, capacitor, socket, pad, wall as ready objects | yes | 1 | Volume and surface of every object against the hand formula |
| Library of packages with pins drawn from numbers | yes k | 1 | Picture test of each package |
| KiCad board: outline, stack-up, copper layers, vias, footprints, height from 3D model | through other formats | 1 | Three open boards: outline area, part count and copper share against KiCad's own statistics |
| IDF 2.0, 3.0, 4.0 board and parts | yes | 1 | Example files of the standard, round trip |
| STEP of a box or a part, turned into blocks | yes | 2 | Volume before and after, error shown |
| IPC-2581, and ODB++ after that | yes | 2 | Same board from KiCad by both ways, copper share within 1 % |
| ECXML package models (JEDEC JEP181) | yes | 2 | Files of the makers, round trip |
| Power list as CSV or pasted cells | yes k | 1 | Sum of watts shown before it is taken over |
| Small parts below a chosen size are drawn but left out of the grid, and counted | partly k | 1 | Count in the parts view |

Which open formats are realistic: `.kicad_pcb` is plain text and open, the best first choice. KiCad 10 also writes STEP, IPC-2581, ODB++, GLB and others from its [command line](https://docs.kicad.org/10.0/en/cli/cli.pdf), so one KiCad board can test most readers. IDF is not in that manual; the window of KiCad can write IDF 3 (from memory, not confirmed). IDF gives outline and heights only: no copper, no materials. STEP gives shapes only: no layers, no watts. ECXML is the neutral format for thermal package models: JEDEC [JEP181A](https://standards.globalspec.com/std/14644850/jep181a), background at [Siemens](https://blogs.sw.siemens.com/simcenter/ecxml-jedec-jep181-thermal/). The two-resistor and DELPHI models are JEDEC JESD15-3 and JESD15-4.

### Materials and paths

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Material table with source per value, own materials | yes | 1 | Every value carries its source |
| Board: conductivity along and through from copper share per layer | yes | 1 | Hand calculation, two limits (all copper, no copper) |
| Copper share as a map per grid cell, not one number per layer | yes k | 2 | Sum over cells equals the area of the copper polygons |
| Thermal vias: pitch, hole, plating, filled or not | yes | 1 | Single via and field against the annulus formula |
| Contact resistance and pads: K cm²/W, thickness, pressure curve | yes | 1 | One-dimensional stack, exact |
| Gap pad from the board to the wall | yes | 1 | One-dimensional stack, exact |
| Radiation part to wall, wall to room | yes | 1 | Two plates, exact |
| Radiation between parts with view factors | yes | 2 | Published view factors of facing and corner plates |
| Sun on the box | yes k | 2 | Balance of one plate in the sun |
| Heat pipe and vapour chamber as very good conductor with a limit | yes k | 2 | Maker's data sheet curve |

### Air

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Forced flow in 3D, solved with the heat | yes | 1 | Channel flow, flat plate, step |
| Natural convection, any position of the box | yes | 1 | Square cavity, vertical plate |
| Fan with curve, hub, swirl, speed, several side by side or in line | yes | 1 | Fan laws, crossing with a prescribed resistance |
| Box curve from five flow solutions, crossing marked | yes k | 1 | The coupled solution must land on the crossing |
| Fan curve digitised from a picture of the data sheet | no k | 2 + | Known curve drawn, read back within 2 % |
| Vent, grille, filter with loss factor | yes | 1 | Idelchik formula for a perforated plate |
| Heatsink as compact fins (correlation inside the solver) | yes | 1 | Fin correlation, then one fully resolved case |
| Heatsink with every fin in the grid | yes | 2 | Compact and resolved within 10 % |
| Pin fins, crosscut fins | yes | 2 | Published correlations |
| Turbulence: laminar, one algebraic equation, k-omega SST | yes | 1, 1, 2 | Channel at Re 10 000 |
| Where the air goes: share between fins, above, beside, under the board | partly k | 1 + | Shares add up to the fan flow |
| Height above sea level | yes k | 1 | Density formula |

### Chips

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Two-resistor model, junction to case and to board | yes | 1 | JEDEC still-air board, one part |
| DELPHI network | yes | 2 | Published examples |
| Warning when a junction-to-ambient value is typed as junction-to-case | no k | 1 + | Rule: value above 15 K/W on a part with a metal top asks back |
| Package map or detailed die | yes | later | – |
| Power that depends on temperature | yes k | 2 | Fixed point by hand |
| Limit, derating, margin, state in words | partly k | 1 | – |

### Time

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Warm-up from switch-on | yes | 1 | One lump, exact exponential |
| Duty cycle and power list over time | yes | 1 | Square wave on one lump, exact |
| Flow kept while heat runs, or both together | yes k | 1, 2 | Both ways on one case |
| Fan control by temperature with delay | yes k | 2 | Switch times by hand |
| Drag the time and see the field of that moment everywhere | partly k | 1 + | – |

### Finding a better design

| Feature | Paid | When | How we check it |
|---|---|---|---|
| "What would help": a list of single changes, each solved on the coarse grid | no k | 1 + | Order must hold on the fine grid in the three examples |
| Parameter study over one or two sizes | yes | 1 | Ends of the range by single runs |
| Who heats whom: K per W between all parts, then new powers without a new solution | partly k | 1 + | Sum against a full solution, within 1 % with fixed flow |
| Best fin count at a fixed speed and with the fan | yes k | 1 | Correlation against the solved scene |
| Vent position by dragging, answer in seconds on the coarse grid | no k | 1 + | – |
| Fan curve control against noise | no k | 2 + | Fan law for noise, marked as an estimate |
| Search over several sizes with limits | yes | 2 | Known optimum of a test function |

### Trust

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Residuals live | yes | 1 | – |
| Heat balance in W next to every result | yes k | 1 | Must fall with the residual |
| Three grids and an error estimate for every part | by hand k | 1 + | Known order on the cavity |
| Published cases that the user can run in the app | no k | 1 + | They are the check |
| Report says what was not checked | no k | 1 + | – |

## 5. Views (all in `design.html`)

One thing is the same in every view: the **heat rail** on the left edge. It is the only colour scale, every part hangs on it at its temperature, the limit of the selected part is a notch, and its ends can be dragged.

| View | Address | What is in it |
|---|---|---|
| Start | `#start` | Three examples that are solved while you look, import list, five steps, table of solutions |
| Scene | `#scene` | 3D box with moving air paths, three linked slices, curve along the cross, inspector with the two ways out of the chip, probes over time, residuals, "What would help" |
| Slices | `#slices` | The three slices large, arrows, equal lines, grid, probes, three curves, values at the cross |
| Heatsink | `#sink` | Sizes, 3D, front with dimensions, resistance over speed, best fin count, pressure, map of junction temperature over fins and height, what one step more of each size would change |
| Fan | `#fan` | Fan curve with points to drag, box curve from flow solutions, working point, speed needed to stay below the limit, where the air goes with a cut through the heatsink, temperature over fan speed, what the pressure is spent on, and pressure, speed and heat of the air along the box |
| Parts | `#parts` | Table with power, resistances, temperatures, limit, margin, state. Who heats whom. Share of heat through the top and the board. Board from above. Layers and vias |
| Checks | `#checks` | Closed square box at four Rayleigh numbers beside published values, three grids, error estimate, heat balance |
| Report | `#report` | Two sheets with picture, table of parts, curve after switching on, slices, air and box, what went in, grid error, changes tried. Beside them: what is ready, what is left to the user. In a low or narrow window the sheets stand one below the other |

Later: Library, Study (two sizes as a map), Compare (two runs side by side).

## 6. Commands

Each works in the command line with suggestions, in the menu, and as `heatwright <file> <command>` without a window.

| Command | Usage | What it does |
|---|---|---|
| help | `help` | list all commands |
| solve | `solve [coarse/medium/fine]` | solve the open box |
| stop | `stop` | stop all calculations |
| view | `view scene` | go to a view |
| open | `open edge` or a file | open an example or a project |
| select | `select U4` | select a part |
| power | `power U1 18` | set the power of a part, W |
| ambient | `ambient 40` | room temperature, °C |
| fan | `fan 80` | fan speed, % |
| fins, finheight | `fins 20`, `finheight 25` | shape of the heatsink |
| heatsink | `heatsink add` | put one on the selected part, or remove it |
| vent | `vent 60` | how open the vents are, % |
| cut | `cut z 20` | move a slice, mm |
| show | `show speed` | what the slices show |
| range | `range 35 110`, `range auto` | ends of the scale |
| air | `air temperature` | what the air paths show |
| probe | `probe name` | put a probe at the cross |
| camera | `camera top` | turn the view |
| pause | `pause` | stop the moving air |
| app only: import, export | `import board.kicad_pcb`, `export report.pdf` | files in and out |
| app only: time | `time 900 6` | run 900 s in steps of 6 s |
| app only: study | `study fins 8..30 fan 60..120` | parameter study |
| app only: check | `check grids`, `check cases` | three grids, all published cases |

## 7. Files

| | First version | Later |
|---|---|---|
| In | `.heat` (own, plain text), `.kicad_pcb`, IDF (`.emn/.emp`, `.brd/.pro`), power list `.csv`, fan curve `.csv` | STEP, IPC-2581, ODB++, ECXML, Gerber |
| Out | `.heat`, report `.pdf` and `.html`, table `.csv`, everything `.json`, fields `.vtu` for ParaView, pictures `.png` | ECXML, STEP of the heatsink, video |

## 8. Three example projects

1. **Edge computer, 40 mm fan.** 50.6 W in 190 x 130 x 46 mm ABS, 11 parts, heatsink with 14 fins. The processor is just over its limit and the power stage sits in dead air. Teaches fins, pad, vent position.
2. **Motor drive, sealed box.** 8.6 W in cast aluminium, no openings. Teaches gap pad, radiation, natural convection.
3. **Amplifier, natural draught.** 20.8 W in a steel box with slots low and high. Teaches draught, fin spacing without a fan.

All numbers in them are example data, close to common packages, not taken from one maker.

## 9. The calculation

**Air.** Steady incompressible Navier-Stokes with the Boussinesq term. Finite volumes on a staggered grid whose lines snap to the parts. SIMPLEC for pressure and speed, conjugate gradients with incomplete Cholesky for pressure.

**Turbulence.** First version: laminar, or the algebraic model of Chen and Xu 1998, μt = 0.03874 ρ V l, with l the distance to the nearest wall. Later k-omega SST.

**Heat.** One equation for air and solids together. Face conductance from half cells in series plus contact resistance. BiCGStab with a diagonal incomplete factorisation, and a slow safe method when BiCGStab breaks down (this happened once in the draft and made the temperature run away). Junctions, fins and the box wall are extra nodes linked to cells. The resistor to the case must end on the case surface: tied to the middle of the plastic body it counts the same path twice (a mistake made and corrected in this draft, worth 25 K on the processor).

**Fins.** Heat: composite model of Teertstra, Yovanovich and Culham 2000 ([overview with range 0.26 < Re < 175](https://www.electronics-cooling.com/?p=256)), Nu = [(Re Pr/2)^-3 + (0.664 √Re Pr^⅓ √(1 + 3.65/√Re))^-3]^-⅓. Pressure: Culham and Muzychka 2001 with entry length and inlet and outlet loss. Base: spreading resistance of Lee, Song, Au and Moran 1995. Fin efficiency tanh(mH)/mH. The equations are written from memory; compare them with the papers before release.

**Fan.** Curve from points, fan laws Q ~ n, p ~ n². Box curve a Q + b Q² fitted to five flow solutions. Noise 50 log10(n/n0), an estimate.

**Vent.** Perforated plate after Idelchik, K = ((0.707 (1 - f)^0.375 + 1 - f)/f)² plus one for the lost speed.

**Time.** Backward Euler, flow kept as solved.

**Grid error.** Three grids, observed order, Richardson value, grid convergence index with factor 1.25 (Celik and others 2008).

### Known solutions to test against

| Case | What must come out | Source |
|---|---|---|
| Closed square box, Ra 1e3, 1e4, 1e5, 1e6, Pr 0.71 | mean Nusselt 1.118, 2.243, 4.519, 8.800 | de Vahl Davis 1983. The last three read in table 1 of [this paper](https://arxiv.org/pdf/physics/0305049), 1.118 from memory. Same paper also gives 2.245, 4.522, 8.825 of Hortmann 1990 |
| Flow between plates | f Re = 96, Nu 7.541 (equal temperature), 8.235 (equal heat) | textbook, exact |
| Square channel | f Re = 56.9, Nu 2.98 | textbook, Shah and London 1978 |
| Flat plate, laminar | Nu = 0.664 Re^½ Pr^⅓ | Blasius, Pohlhausen |
| Vertical plate, still air | Churchill and Chu 1975 | correlation, about ± 10 % (from memory) |
| Upright fin channels, still air | Bar-Cohen and Rohsenow 1984, best spacing | correlation |
| Plate fins, forced | Teertstra 2000 | correlation |
| Wall of three layers with contact | exact | hand |
| One lump warming up, square wave | exact | hand |
| Backward step, Re 100 to 400 | length of the return flow | Armaly 1983 (numbers to look up) |
| Lid-driven box, Re 100, 400, 1000 | speed profiles | Ghia 1982 (tables to look up) |

What the page itself calculated on 40 x 40 cells: 1.117, 2.245, 4.525, 8.844. That is a calculation beside a published number, not a proof for real boxes.

A comparison with a **measured** box is still missing and is the most valuable next step: one box, one heater, one fan, six thermocouples, power from a bench supply. FYTA and KiTherm both already show measured boards.

## 10. Hard parts, in order of building

1. **Flow solver in Rust, tested first without a window.** Cavity, channel, plate. Port of the page's solver, then a multigrid pressure solver. Estimate: the page needs a few seconds for 20 000 cells, Rust with several cores should do 1 to 2 million cells in minutes. Not measured.
2. **Grid that snaps to parts without tiny cells.** One thin chip must not refine the whole box. First version: lines merged below a smallest size, warning when a part has fewer than two cells. Later: finer blocks around parts.
3. **Compact fins inside the flow.** Speed between fins comes from the flow, the resistance goes back into it. Has to stay stable when the fins get dense. Test: total flow through a duct against the correlation.
4. **Fan and box together.** The fan reads the pressure in front of it and must not swing. Test: the solution lands on the crossing of the two curves.
5. **Natural convection that converges.** Small speeds, strong coupling, long run. Careful start from the coarse grid, relaxation by the size of the residual.
6. **KiCad reader.** Copper polygons to a share per cell. Arcs, zones, thermal reliefs, blind vias. Test against KiCad's own numbers.
7. **Time runs with thousands of steps** while the window stays quick. Solver on its own thread, fields handed over as snapshots, memory limit shown.
8. **Two shader viewports in egui.** Scene (heat as a 3D texture on the solver's grid, shadow map, ambient occlusion) and air paths as thin ribbons. Everything else is flat fills, lines, text and vertex colours.
9. **Report as PDF** without a heavy library.
10. **Honest error.** Grid error is easy. Model error is not: publish the difference to every known case in the app and never add them up to one number.

## 11. What the design draft does not do

- Import, export, saving, PDF are shown but not built.
- First-order upwind for convection in the box: thin layers are blurred on a coarse grid. The cavity uses second order.
- The wall is one temperature, no hot spot on the box.
- Radiation goes from each part to the wall only.
- Time runs keep the flow of the steady state, wrong for natural convection during warm-up. Radiation is renewed every tenth step; on the coarse grid this and the looser stop changed a part by at most 0.3 K.
- The three grids can be far apart in the sealed motor drive: U1 is 78.2, 77.1 and 73.9 °C, so its fine-grid value is not settled yet.
- The fin channel model was made for air that enters the fins straight. Air that comes from above is outside of it.
- All parts, powers and the fan curve are invented example data.
