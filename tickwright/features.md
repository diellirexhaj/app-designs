# Tickwright, feature list

No open program found on 2026-12-24 does the whole job. The closest is the Python library 3DPrintedClocks, for printed clocks; it has no window, no Swiss lever and no timing.

Tickwright is a working title. It designs mechanical watch and clock movements that really run: tooth numbers, tooth shapes, escapement, balance, spring. It shows the movement ticking and exports the parts. Everything marked (estimate) is our own guess and not from a source.

## 1. Who it is for

| Person | What they do with it |
|---|---|
| Independent watchmaker | works out a train and an escapement before cutting brass, compares amplitude in six positions |
| Watchmaking student | sees lock, draw, drop and lift move, changes one angle and sees what the timing machine shows |
| Maker with a printer or laser cutter | gets a large model that runs, with play that suits the machine |
| Restorer | finds a lost wheel from the beat and the remaining wheels, exports it to cut |
| Teacher, museum | runs a movement in slow motion on a screen, prints the same movement ten times as large |

## 2. Paid programs in this field

| Program | What we know | Price |
|---|---|---|
| TELL Watch, Polysoft (Switzerland), successor of Tell from 1985 | gear and tooth-standard sheet linked to Excel, 2D train, 3D with motion, built-in stress analysis, part library, bridges, complications. The article names large Swiss houses as users. We found no public description of how it treats the escapement. [Source](https://relojes-especiales.com/blog/tellwatch-un-programa-para-movimientos-de-relojes/) | not public |
| KISSsoft | general gear calculation, about 100 modules; bought, or rented for five years. [Source](https://www.geartechnology.com/kisssoft-offers-different-software-license-and-price-models). Not confirmed: which watch tooth forms it knows | not public. One reseller page lists 15 to 30 lakh rupees, unofficial: [page](https://www.tradeindia.com/products/kisssoft-design-software-4893508.html) |
| General CAD (SolidWorks, Inventor) | a forum post says this is what most watchmakers use today. [Source](https://www.watchprozine.com/watchtech/simulation-and-mechanical-design-in-watchmaking/5772598/1223/), read as a search summary only | not checked |
| CADFEM with Ansys | simulation as a service for watchmakers. [Source](https://www.cadfem.net/en/cadfem-informs/advanced-simulations-for-watchmakers.html) | on request |
| watchmaking.com | Python library for trains with real tooth profiles, contact, efficiency and tolerances. [Source](https://watchmaking.com/), read as a search summary only | not found |

What this means: the paid tools are strong in solid modelling and part libraries. We do not try to beat them there. We can be better at one thing: the whole chain from spring to timing trace in one window, calculated at once after each change.

## 3. Open projects, checked 2026-12-24

| Project | Stars | Last push | What it does | What is missing |
|---|---|---|---|---|
| [3DPrintedClocks](https://github.com/MrBunsy/3DPrintedClocks) | 53 | 2026-12-17 | Python and CadQuery, whole printable clocks, deadbeat, grasshopper, recoil, Brocot | no window, no Swiss lever, no timing |
| [timegrapher](https://github.com/peterhudson/timegrapher) | 53 | 2026-12-24 | listens to a watch, shows rate, amplitude, beat error | no design |
| [advanced_timegrapher](https://github.com/SPQR14/advanced_timegrapher) | 4 | 2026-12-01 | same field | no design |
| [calibre-m01-tourbillon](https://github.com/RealTube/calibre-m01-tourbillon) | 2 | 2026-10-06 | 3D viewer of one movement | numbers are fixed |
| [lever-escapement-simulation](https://github.com/Almefty/lever-escapement-simulation) | 2 | 2026-08-08 | lever escapement | no train, no parts |
| [brocot-gear-finder](https://github.com/pisan-labs/brocot-gear-finder) | 2 | 2026-11-27 | tooth numbers | only that |
| [watchduck](https://github.com/alitrack/watchduck) | 1 | 2026-11-14 | watch project, not tried | |
| [escapement](https://github.com/charlfourie/escapement) | 1 | 2026-11-16 | escapement, not tried | |
| [theconstanttick](https://github.com/freddysccheung-067/theconstanttick) | 1 | 2026-10-13 | not tried | |
| [calibre-bench](https://github.com/csciuto/calibre-bench) | 0 | 2026-12-04 | drawing with pallet contact | tooth counts are for show |
| [Involute](https://github.com/notadev99/Involute) | 0 | 2026-07-24 | gear train solver | no escapement |
| [parametric-3d-printed-clock-generator](https://github.com/vothanhhuy161/parametric-3d-printed-clock-generator) | 0 | 2026-11-04 | printable clock | no timing |
| [ETA-6497_Watch_Movement_Sim](https://github.com/jmogl/ETA-6497_Watch_Movement_Sim) | 0 | 2025-09-21 | shows one movement | not a design tool |

Useful for tests: the open movement OM10 (3.5 Hz) has free STEP files, see [Worn & Wound](https://wornandwound.com/introducing-the-openmovement-om10-the-first-open-source-watch-movement/) and [Hackaday](https://hackaday.com/2025/06/03/open-source-watch-movement-really-ticks-all-the-boxes). The licence of the files must be read before we ship anything made from them.

## 4. Features

"Paid" is what the article on TELL Watch describes, unless another program is named. "?" means we could not find out.

| Feature | Paid | When | How we check it is right |
|---|---|---|---|
| Find all exact trains for beat, hours and escape teeth | ? | first | multiply back with whole numbers; every result must give the beat with no remainder |
| A new train or beat comes with a balance, hairspring and mainspring that fit it. In the design it keeps the old ones: at 28 800 A/h the balance then swings only 89° at the end | ? | first | amplitude in the six positions stays between 220° and 320° for every beat offered |
| Mark pairs without a common divisor (hunting teeth) | ? | first | greatest common divisor |
| Trains that miss by a little, with the error in seconds a day | ? | later | same product, compared with the exact beat |
| Cycloidal teeth after B.S. 978 | yes, by standard sheet | first | published formulas and preferred modules, section 9.2 |
| Involute teeth with profile shift | yes; KISSsoft | first | base circle and span over teeth from textbook formulas; pinion angle error must be zero |
| Ogival teeth after NIHS 20-02 and 20-25 | likely | later | needs the paid standard; see section 9.2 |
| Real contact of each tooth pair, force, sliding, efficiency | KISSsoft | first | energy balance: work in = work out + friction |
| Pinion angle error over one tooth | KISSsoft | first | zero for involute; zero after the line of centres for a true epicycloid |
| Swiss lever from angles, with contact of stone and tooth | ? | better | the same angles measured again on the moving outline |
| Entry and exit lock, draw, drop, lift, recoil | ? | first | measured from the contact, not repeated from the input |
| Drag a stone along its slot | ? | better | total lock must change by the same angle as the drag |
| Balance and hairspring moving in time, with impulse and friction | ? | better | free swing against the known solution, section 9.5 |
| Amplitude, rate, beat error from the calculated beats | ? | better | section 9.6 |
| Trace like a timing machine, from the same beats | separate machine | better | slope of the trace must equal the rate |
| Listen to a real watch and lay its trace over the calculated one | timing machine | later | compare with recordings made on a known machine |
| Amplitude and rate as the spring runs down | ? | first | energy taken from the spring = energy used |
| Six positions, poise error, hanging rate as a circle | timing machine | first | known poise formula, zero near 220 degrees |
| Mainspring in the barrel, torque and turns | ? | first | turns and length from textbook geometry |
| Hairspring from inertia and beat | ? | first | beat calculated back from the spring |
| Hairspring end curves (Phillips) | ? | later | centre of gravity of the curve and its published condition |
| Large running picture, slow motion down to 1/200 | motion yes | better | wheel angles come from the solved train |
| Take the movement apart, glass bridges | yes | first | looked at |
| Power from spring to balance as a stream with losses | ? | better | widths sum to the input |
| Part drawings with sizes and tolerances | yes | first | sizes read back from the exported outline |
| DXF export | yes | first | read the file again and compare area and hole count |
| STL export | yes | first | closed surface, volume equals area times thickness |
| STEP export | yes | first | open in two other programs, compare volume |
| Print play and shrinkage per machine | no | better | printed test comb, measured by the user |
| Solid modelling of free shapes | yes | never | use a CAD program and import the outline |
| Stress analysis of springs and bridges | yes | later | cantilever and ring with known answers |
| Calendar, chronograph, automatic winding | yes | later | tooth count per day |
| Other escapements | library ? | later | section 9.4 |
| Tolerance runs: many movements with random part errors | ? | later | same mean as the exact part for small errors |
| Report as PDF | yes | later | |
| Works from the command line and for agents | Excel link | better | each command has a test |

## 5. Views

**Start.** Three examples run as real pictures with their calculated numbers. Below: a form for beat, hours, escape teeth and fewest leaves, the exact trains it gives, one button that makes a movement from the first one, and the files.

**Movement.** The running picture with names, places to look at, bridges in metal, glass or off, and a slider that takes it apart. Left: power from barrel to balance with each loss, and the chosen part. Top: rate, amplitude, beat error, beat, hours left, escapement efficiency. Bottom: one beat with lever angle, wheel angle and push on the balance. Right: the paper trace.

**Train.** One table from barrel to escape wheel. The chosen pair is drawn large with contact point, force, path of contact and pitch circles. Two charts: torque passed on, pinion angle error. Right: tooth number finder and tooth sizes.

**Escapement.** Large, with all angles as dimension lines, a magnifier at the contact, stones to drag, buttons for each phase. Chart of the push on the balance; dragging in it turns the balance by hand. Right: what you set, what comes out of the contact, where the energy of one beat goes, and how lever and wheel share their angles between lock, stone, tooth and drop.

**Timing.** Wide trace; amplitude and rate while the spring runs down, for six positions; hanging rate as a circle; table of positions; sliders for winding, regulator, beat, poise, quality factor and friction; where the rate comes from; the same beat as a noise, with times from the calculation and a decay we chose.

**Parts.** List with material and weight, drawing with sizes, tolerances and one tooth enlarged, the solid part, export with scale and a preview of the file.

**Always there.** Tabs, menus, run and slow motion, position, log, command line with suggestions, checks, status bar.

## 6. Commands

| Command | Usage | What it does |
|---|---|---|
| view | `view train` | opens start, movement, train, escapement, timing or parts |
| open | `open pocket` | opens an example or a file |
| run | `run 200` | runs in real time or that many times slower |
| pause | `pause` | stops the time |
| wind | `wind 50` | sets how far the mainspring is wound, in percent |
| pos | `pos CD` | lays or hangs the watch: DU DD CU CD CL CR |
| teeth | `teeth 4 80 8` | sets wheel and pinion of one mesh and solves again |
| find | `find 28800 48 20` | lists exact trains for beat, hours, escape teeth |
| set | `set draw 12` | changes one value: reg offs U Q mu lift lock draw drawX run balLift stone tooth |
| look | `look balance` | moves the camera: whole, balance, escapement, barrel, above |
| apart | `apart 60` | takes the movement apart, in percent |
| bridges | `bridges glass` | metal, glass or off |
| part | `part third wheel` | opens the drawing of a part |
| measure | `measure` | runs all six positions and writes them to the log |
| export | `export dxf 10` | writes the chosen part at ten times the size |
| help | `help set` | lists commands |

These run in the draft. Planned as well:

| Command | Usage | What it does |
|---|---|---|
| save | `save my.tick` | saves the movement |
| new | `new 21600 60 15` | makes a movement from the best train |
| play | `play 0.15` | play between teeth for a printed model |
| scale | `scale 10` | makes the whole movement larger, with new spring and balance |
| spring | `spring 0.95 0.13` | width and thickness of the mainspring |
| balance | `balance 26` | inertia in mg cm2; the hairspring follows |
| exportall | `exportall stl` | writes all parts, one file each, and a list |
| listen | `listen beat.wav` | reads a recording and shows it over the trace |
| check | `check` | runs all checks; the exit code tells a script if one failed |

Without a window: `tickwright run file.tick -c "wind 50" -c "measure" --json`. The same commands are offered to agents over MCP.

## 7. Files

| Format | In | Out | Notes |
|---|---|---|---|
| .tick | yes | yes | plain text, one value per line, so changes can be compared |
| DXF R12 | yes | yes | outlines and holes on their own layers; in: bridges and plates |
| STEP AP242 | later | yes | exact arcs for shafts, fine line strings for tooth flanks at first |
| STL, 3MF | no | yes | 3MF keeps colour and names |
| SVG, PNG, PDF | no | yes | drawings, pictures |
| CSV | yes | yes | beats, tables, tooth numbers |
| WAV | later | yes | the ticking; in: recordings of a real watch |
| MP4 | no | later | slow motion clip |

## 8. Examples that ship with it

| File | Movement | Shows |
|---|---|---|
| pocket-t16.tick | 36.6 mm, 18 000 A/h, 80/10 80/10 75/10 80/8, 15 escape teeth, lift 44 degrees, 17 jewels | classic slow beat, cycloidal teeth, small seconds |
| wrist-w12.tick | 27.4 mm, 28 800 A/h, 77/11 72/9 75/10 84/7, 20 escape teeth, lift 50 degrees, 19 jewels | fast beat, few leaves, contact before the line of centres |
| model-d240.tick | 240 mm, 9 000 A/h, 75/12 60/12 60/12, involute, runs about 4 hours | to print and cut, with a steel mainspring |

Outer size, beat, lift angle, number of jewels and hours of the first one follow the published data of the ETA 6497-1. Its tooth numbers, spring and balance are our own; ETA does not print them in that sheet. None of the three has been built.

## 9. The calculation

### 9.1 Train
Beat = 2 x escape teeth x turns of the escape wheel per hour. The finder goes through all whole numbers in the limits and keeps only exact products. Hours = usable turns x barrel ratio. In the draft: 10 350 trains for 18 000 A/h, 15 teeth and 46 to 51 hours, in about 50 milliseconds; the list shows one row for each set of ratios, 17 of them, with the tooth numbers as different as possible.

Test: 18 000 A/h with 15 teeth needs 10 turns a minute of the escape wheel; 28 800 with 20 teeth needs 12.

### 9.2 Tooth shapes
- **B.S. 978 part 2**, cycloidal: head of the wheel is an epicycloid, rolled by a circle of half the pinion pitch radius; practical head = 0.95 x theoretical; thickness of pinion leaves 1.05 m up to 10 leaves and 1.25 m from 11. Formulas are published by [csparks](https://www.csparks.com/watchmaking/CycloidalGears/index.jxl); the standard is sold by [BSI](https://knowledge.bsigroup.com/products/specification-for-fine-pitch-gears-cycloidal-type-gears/standard).
- **NIHS 20-02 and 20-25** define Swiss watch teeth. A [patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10409222) names both. We have not seen the tables, they are sold. Until we have them the app must not claim NIHS teeth.
- **Involute** 20 degrees with profile shift, mainly for printed models with 12 leaves and more.
- Background: [SJX on watch teeth](https://watchesbysjx.com/2026/08/insight-watch-gears-and-profiles.html) gives about 95 % per mesh for old profiles and above 97 % for new ones.

Method: for each wheel angle, turn the pinion until the outlines touch. This gives contact point, normal, arm, sliding and angle error. Friction by Coulomb.

Tests: involute angle error is 0; torque ratio without friction equals speed ratio; 11 leaves have no contact before the line of centres, fewer leaves have more. In the draft our meshes pass on 95 to 96 %, near the old value above.

### 9.3 Mainspring and barrel
Strip of width b, thickness h, length L in a drum. Turns = free coils on the arbor minus coils at the wall, from areas. Torque = E b h^3 / (12 L) x 2 pi x (turns + preset), times an efficiency for rubbing coils. Bending stress = E h / 2 x change of curvature.

Tests: area of strip equals area of coils; stress in a strip bent to a known radius. Later: measured torque curves with source.

### 9.4 Escapements
**Swiss lever.** Input: lift, lock, run, draw, widths, span of 2.5 teeth. Three contacts: tooth corner on the locking face, tooth corner on the impulse face of the stone, stone corner on the impulse face of the tooth. The largest one that is allowed holds. The torque comes from the balance of forces with friction. The wheel is free when the lever moves away faster than the train can follow, then it falls and hits.

Published numbers to compare with: geometric efficiency about 91 % for 15 teeth ([SJX](https://watchesbysjx.com/2024/08/geometric-efficiency-escapements.html)); about 43 % in use at 4 Hz ([US 8529122](https://patents.google.com/patent/US8529122)); dynamics in Du and Xie, *The Mechanics of Mechanical Watches and Clocks*, 2013 ([chapter](https://doi.org/10.1007/978-3-642-29308-5_3)); drawing rules in Headrick, *Clock and Watch Escapement Mechanics*. The draft gives 52 to 54 % for the two watches, higher than the patent figure. That gap is open: oil and impacts are too simple.

Later, in this order: anchor with recoil, deadbeat (Graham), pin lever, detent, coaxial. The first two need a pendulum: T = 2 pi sqrt(L/g) with the known series for larger swings as the test.

### 9.5 Balance and hairspring
I x a = -k x angle - air and coil loss - pivot friction + push of the lever + poise. k = I x (2 pi / T)^2. Length of the hairspring L = E b h^3 / (12 k).

Tests with known answers: free swing keeps period and energy; with only viscous loss the amplitude falls by exp(-pi / Q) a period; with only dry friction it falls by the same angle each swing; push before the dead point speeds up, after it slows down (Airy).

### 9.6 Rate, beat error, amplitude
Rate and beat error come from a straight line through the times of ticks and tocks, as a timing machine does. Amplitude is known from the balance itself. Next to it stands what a machine would read from lift angle and the time between two noises, and why it differs.

Test: poise error against the closed formula, rate = U g J1(A) / (k A). Our core gave 0.577 for 0.577 s/d at 232 degrees, 1.792 for 1.79 at 304 degrees. The formula is zero at about 220 degrees.

### 9.7 Known movements

| Movement | Published | Source | What we compare |
|---|---|---|---|
| ETA 6497-1 | 36.60 mm, 4.50 mm high, 17 jewels, 46 h, lift 44 degrees, 18 000 A/h | [ETA technical sheet](https://www.beco-technic.com/media/0c/44/c0/1619813136/eta_6497-1_de_en_fr.pdf) | hours, beat, lift. Tooth numbers must be counted on a real one |
| ETA C07.111 | 18.5 mg cm2, 21 600 A/h, 80 h, 193 µW in the balance | [SJX](https://watchesbysjx.com/2020/12/quantifying-performance-movement-design-hdf.html) | power of the balance |
| Peseux 7001, JLC 839 | 105 µW, 18 µW | same page | power of the balance |
| OM10 | 3.5 Hz, STEP files | links in section 3 | outlines, tooth numbers, inertia from the solid |

No movement has been compared yet. Before version 1 at least two of these must be entered completely, and the app shows the difference in a table, also when it looks bad.

### 9.8 Shock and position
First version: poise error, pivot friction lying and hanging, tilt of gravity. Later: knock (balance goes past the banking pin), a blow as a sudden turn of the case, sag of the hairspring, temperature, magnetism. Test for the blow: a step in speed changes amplitude and phase by the known formula for an oscillator.

### 9.9 Large models that run
- Weight grows with the cube, friction with it. The scale command must choose a new spring and balance and must not only enlarge.
- Play: start at 0.10 to 0.15 mm a flank for a 0.4 mm nozzle (estimate); the user prints a comb and enters what fits.
- Teeth of module 1 and more, 12 leaves and more, steel pins as shafts, printed bores drilled (estimate).
- First check: is the push at the escape wheel at least five times the friction of its shaft (estimate).
- Hairspring of a printed model: steel strip. Printed springs creep; the app says so.
- One tolerance table for cut brass (ISO 286 formula), one for printing. Neither replaces a trial piece.

## 10. Hard parts, in order of building

1. **Contact solver for teeth.** Two outlines, one unknown angle, robust at corners. Done in the draft by search and halving; the app needs the exact flank formula with corners as arcs.
2. **Swiss lever with catch-up and drop.** Changing contact makes a normal solver jump. Fixed small steps inside the lift, exact hits at the start and end, long steps in the free swing.
3. **Steady swing without waiting.** A watch needs minutes to settle. We look for the amplitude that returns to itself after one period, about 5 to 20 ms per case. This makes the curves over hours and six positions quick.
4. **Trust.** All tests above run on every build. Each number in the window opens the equation and the test behind it.
5. **Bridges.** Drawn as distance fields from the wheel places, then outlined. They must stay clear of wheels and leave room for screws. Users will want their own outline: DXF in.
6. **Picture.** Real light on brushed metal in a small shader: grain direction per part, soft boxes, one shadow map, corner shading, little blur by depth. Runs in one wgpu view inside egui. No ray tracing in version 1.
7. **STEP.** Straight walls from outlines, shafts from turned profiles. Only these two kinds, so a small writer is enough.
8. **NIHS tables.** Buy or leave out.
9. **Real recordings.** Finding the first and third noise in a noisy recording. Start from clean ones.

Open: what watch schools use today, prices of the paid tools, whether an existing patent covers any part of the later escapements.
