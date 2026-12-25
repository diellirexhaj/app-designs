# Gaitwright, full feature list

No open source app found on 24 December 2026 does the whole job (legs, gait, stability, servo load, parts and code in one). The nearest ones show a hexapod moving, but do not say whether its servos are strong enough.

Gaitwright (working title) designs walking robots with 4, 6 or 8 legs. Choose the legs, draw how the feet move, set the gait, see at once whether the robot stands and whether the servos hold it, then get the parts and the code.

Marks used below: **[C]** confirmed on a page read on 24 December 2026. **[M]** from memory, not checked again. **[E]** an estimate.

## 1. Who it is for

- **Students** who have to show why a robot stands, with numbers and a drawing.
- **Makers** who are about to buy 12 to 24 servos and want to know which ones, before they pay.
- **Robot clubs** that build one robot together and need one file with sizes, parts and code.

The question it answers first: *will it stand, and will the servos hold it?*

## 2. Paid tools and what they do for this job

There is no affordable paid app for exactly this. These are the closest.

| Tool | What it does here | Price | What is missing for a walking robot |
|---|---|---|---|
| [SAM 8.5](https://www.artas.nl/en/sam), ARTAS | flat linkages: synthesis, motion, forces, optimising, DXF [C] | [one user, for ever: 1,775 / 2,375 / 3,075 euros without VAT (Light, Standard, Professional); per year: 440 / 590 / 765 euros](https://www.artas.nl/en/prices) [C] | only flat mechanisms, no gait, no support polygon, no servo list, no code |
| [CoppeliaSim](https://coppeliarobotics.com/licensing) | robot simulation in 3D with physics; free for teaching, Pro is paid | a price page exists, the number could not be read [not confirmed] | build the robot elsewhere first; no answer to "which servo", no parts, no gait time line |
| MATLAB with Simscape Multibody | everything, if you write it yourself [M] | not looked up | weeks of work before the first step |

What has to be matched from them: exact motion, forces in every joint (SAM), a robot that walks in 3D over ground (CoppeliaSim), and a clean way out to other programs (both).

## 3. Open source, state of 24 December 2026

Stars and last push come from the GitHub search service on that day [C]. What each one can do is from its description and from memory [M] unless marked.

| Project | Stars | Last push | What it is |
|---|---|---|---|
| [mithi/hexapod-robot-simulator](https://github.com/mithi/hexapod-robot-simulator) | 892 | 2026-01-01 | hexapod kinematics in Python, "from first principles" |
| [mithi/hexapod](https://github.com/mithi/hexapod) | 809 | 2026-01-22 | the same idea in the web browser, with walking |
| [mithi/hexapod-irl](https://github.com/mithi/hexapod-irl) | 84 | 2021-01-11 | version that moves a real robot |
| [dilums/hexapod-robot-simulator](https://github.com/dilums/hexapod-robot-simulator) | 54 | 2025-11-06 | web simulator |
| [mut-ex/hexapod-simulator](https://github.com/mut-ex/hexapod-simulator) | 36 | 2025-02-24 | solver in TypeScript with a 3D picture |
| [hansj66/stride-mechanica](https://github.com/hansj66/stride-mechanica) | 3 | 2026-10-11 | hexapod simulator in Go |
| [nofear/Hexapod](https://github.com/nofear/Hexapod) | 3 | 2026-05-31 | hexapod simulator |
| [PRIBINKBENNY/05-quadruped](https://github.com/PRIBINKBENNY/05-quadruped) | 0 | 2026-11-25 | robot dog code (MG996R, PCA9685) with a live simulator in the browser |
| [Webots](https://en.wikipedia.org/wiki/Webots) | not looked up | not looked up | general robot simulator, Apache 2 licence since December 2018 |
| [URDF-Studio](https://github.com/OpenLegged/URDF-Studio) | not looked up | not looked up | editor for robot files, not a designer for gaits and servos |

The search covered three phrases on GitHub, so something with an unusual name may be missing. Search again right before building.

## 4. Features

"Paid" says whether SAM or CoppeliaSim offers it for this job. "When": **1** first version, **2** later, **+** better than the paid tools.

### Robot and legs

| Feature | Paid | When | How we check it |
|---|---|---|---|
| 4, 6 or 8 legs, left and right change together or alone | by hand | 1 | mirrored legs give mirrored angles to 1e-9 rad |
| Leg type crawler: yaw, pitch, pitch | by hand | 1 | foot from angles and angles from foot must agree, 4,000 random points |
| Leg type dog: roll, pitch, pitch, with side offset | by hand | 1 | same test |
| Dog with linkage knee: both servos at the hip, parallel rod | SAM | 1 | joint power before and after the rod is the same |
| Five-bar leg, two servos at the hip | SAM | 2 | circle intersections against a drawn solution |
| One-motor linkage legs: Klann and Jansen | SAM | 2 | foot curve against the published link lengths; the crank has to turn fully |
| Own linkage from bars and pins, moved by one or two servos | SAM | 2 | closing error of every loop below 1e-9 mm |
| Two joints per leg (cheap crawler), four joints per leg | no | 2 | same foot and angle test |
| Different leg lengths front and rear | by hand | 2 | the level body stays level |
| Body plate drawn from the hips, or from an own DXF outline | no | 1, DXF 2 | area against known shapes |
| Pull any foot, joint, height or bar with the pointer, all views follow | no | **1 +** | the same change by number and by pointer gives the same file |
| List of changes: every change with margin and worst load after it | no | **1 +** | undo to any row gives the same numbers again |

### Gait and foot path

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Time line over the full width, one row for each leg | no | **1 +** | feet on the ground counted from the phases and from the poses agree |
| Wave, ripple, tripod, tetrapod, crawl, amble, trot, pace, custom | no | 1 | closed form for the margin of wave gaits, see section 8 |
| Pull a bar: when a leg lands. Pull its end: share on the ground | no | **1 +** | same as the typed numbers |
| Foot path as a curve with 4 handles, dots every 20 ms | SAM as target path | 1 | end points and highest point against the formula of the curve |
| "Land with ground speed": the foot touches down without sliding | no | **1 +** | speed over ground at touch-down is 0 |
| Walk forward, sideways, at an angle, turn on the spot | by hand | 1 | feet on the ground stay in one place in the world to 1e-9 mm |
| Body height, roll, pitch, sway over the carrying feet | by hand | 1 | sway follows the first harmonic of the middle of the feet |
| Comparison of all gaits of this robot in one table | no | **1 +** | each row is the full calculation, equal to opening that gait |
| Change from one gait to another without falling | no | 2 | margin above zero during the whole change |
| Search for the best gait for speed, energy or margin | SAM, for linkages | 2 | must find the known best phase for the quadruped crawl |

### Stability

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Support polygon and distance of the weight to its edge, all the time | no | 1 | square, triangle, line and single point done by hand |
| The same with moving masses (zero moment point) | CoppeliaSim, by script | 1 | with very slow walking it becomes the resting value |
| Least margin with its moment, marked in the time line | no | 1 | finer steps change it by less than 0.1 mm |
| A plain word when a gait cannot stand still (trot, pace): "tips" | no | **1 +** | two feet always give a negative margin |
| Energy margin on slopes (how high the weight must rise to tip) | no | 2 | formula for a box on a slope |
| Push test: which push at the body tips the robot | yes | 2 | force times height against weight times margin |

### Loads, servos, power

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Share of the weight on every foot | yes | 1 | sum of forces and of moments is zero |
| Torque in every joint over the cycle, weight only or with moving masses | yes | 1 | joint power equals the change of energy |
| Table of all servos: now, worst, when, mean, share of stall, speed, state | no | **1 +** | hand calculation of one leg |
| Picture of one leg at its worst moment with force and lever arm | no | **1 +** | force times arm plus leg weight gives the number in the table |
| Torque and speed against the line of the servo | no | 1 | the line goes through the two data sheet values |
| "Which servo is right": every servo put in with its own weight, all calculated again | no | **1 +** | choosing it gives the numbers shown before |
| "What helps": small changes and what they do to load, margin and power | no | **1 +** | same as making the change |
| Power, battery time, highest current, fuse, cost of transport | no | 1 | sum over the servos; battery time by hand |
| Heating from the mean torque against the rated load | no | 1 | only where the sheet gives a rated load |
| Friction and play in the gears, bending of the plates | partly | 2 | measured on one real leg |
| Battery voltage falls under load, servo gets weaker | no | 2 | against a measured discharge |

### Space and collision

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Reach of a foot in the plane of the leg and on the floor | by hand | 1 | border points lie exactly on a joint limit |
| Joint limits, marked where a path leaves them | yes | 1 | limit set just below the used angle must be reported |
| Shortest way between neighbour legs over the cycle | yes | 1 | parallel, crossing and touching bars with known distance |
| Exact collision of the real parts, also leg against body and floor | yes | 2 | boxes with known overlap |
| Cable room at the hips | no | 2 | by eye only |

### Terrain

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Flat, stairs, slope, block, gap | by hand | 1 | flat ground gives the same as no ground |
| Feet keep away from edges, body follows the ground | no | **1 +** | no foothold closer than the set distance |
| Room below the body and below the swinging feet | yes | 1 | step that is just too high is reported |
| "Limits of this robot": highest step, steepest slope, widest gap, and what fails first | no | **1 +** | one step more fails, one less works |
| Own ground from a height picture | yes | 2 | plane and stairs as pictures give the built-in results |
| Slipping: friction needed at each foot | yes | 2 | block on a slope slides at the known angle |

### Build and real robot

| Feature | Paid | When | How we check it |
|---|---|---|---|
| Parts list with pieces, material, weight | no | 1 | weight in the list equals weight in the calculation |
| Plates placed on stock sheets, DXF and SVG | DXF | 1 | areas in the file equal the areas in the app; no overlap |
| 3MF and STL of every printed part, with holes for the chosen servo | no | 1 | closed surface, volume times density equals the weight |
| STEP of the parts | no | 2 | opened again in another CAD program |
| Wiring plan for bus servos and for PWM drivers | no | 1 | every channel used once |
| Code for ESP32 and Arduino, with a self test inside | no | **1 +** | the board calculates three poses and compares them with the app |
| URDF for other programs, robot file for Stridewright | CoppeliaSim reads URDF | 1 | total mass, number of joints, foot position after reading it back |
| Calibration of real servos: centre, direction, limits, one by one | no | 1 | see section 7 |
| Live control over the serial port: robot follows the picture | by script | 1 | test with a simulated board, then with a real one |
| Read back angle, load and temperature of bus servos and draw them over the calculated curve | no | **2 +** | known weight on one leg |
| Printed drawing sheet as PDF, with dimensions and title block | drawing only | 1 | scale checked with a 100 mm line |

## 5. Views

All views show the same robot at the same moment. The chosen leg is vermilion everywhere. Space walks or pauses, 1 to 6 change the sheet.

1. **Start.** Three examples walk side by side (hexapod, small dog, spider), each with side and top view, seven calculated numbers and its gait. Below: new robot by legs and leg type, recent files, the six steps from idea to robot.
2. **Sheet.** The drawing: front, side and top view in first angle projection, the chosen leg in its own plane, the foot path, notes, the walking robot in 3D with item numbers, parts list, title block. Left: all sizes, weight by group, list of changes. Right: checks, servo load for every leg, walk and power, the chosen leg now. Below: gait time line.
3. **Gait.** Time line over the full width, margin, ten pictures of the support polygon in line with the time. Foot path editor with handles, table of all gaits, three joint angle charts, gait numbers, dial for direction and turn.
4. **Loads.** Table of all servos, torque of the chosen joint over the cycle, the leg at its worst moment with force and lever arm, torque against speed, servo comparison, power, battery, "what helps".
5. **Terrain.** The robot on the cut ground with the foot tracks of the whole way, margin and load over the distance, 3D and top view, results on this ground, limits of this robot, table of the feet.
6. **Build.** Parts list, servo channels, values on the board, plates on stock sheets, wiring, code, URDF, DXF and joint table.

Version 1 gets a seventh view, **Bench**: port, calibration step by step, sliders for single joints, calculated and measured curves. The page shows its small form at the lower left of Build. It is left out as a full view here, because without a real board there would be nothing true to show.

## 6. Commands

The command line completes commands and names with Tab. Everything in the menus is also a command.

| Command | Usage | What it does |
|---|---|---|
| `open` | `open <robot>` | open an example or a file |
| `view` | `view <sheet>` | go to a sheet |
| `gait` | `gait <name>` | set the order of the legs |
| `duty` | `duty <percent>` | share of the cycle on the ground |
| `phase` | `phase <leg> <percent>` | when one leg lands |
| `step` `cycle` `lift` | `step <mm>` `cycle <s>` `lift <mm>` | length, time and height of a step |
| `dir` `turn` | `dir <degrees>` `turn <degrees>` | walking direction, turn per step |
| `height` `tilt` | `height <mm>` `tilt <roll> <pitch>` | body above ground, lean |
| `coxa` `femur` `tibia` | `femur <mm>` | length of a leg part |
| `reach` | `reach <mm>` | foot distance from the hip |
| `servo` | `servo <type>` | use this servo in all joints |
| `payload` | `payload <g>` | extra weight on the body |
| `limit` | `limit <percent>` | allowed share of the stall torque |
| `select` | `select <leg>` | pick a leg |
| `terrain` | `terrain <kind>` | flat, steps, slope, block, gap |
| `play` `pause` `speed` | `speed <factor>` | walk, stop, playback speed |
| `dynamic` | `dynamic <on\|off>` | count the forces of moving parts |
| `hidden` `mirror` | `hidden <on\|off>` | hidden lines dashed; legs change together |
| `match` | `match` | land with the speed of the ground |
| `export` | `export <what>` | code, urdf, dxf, svg, csv, robot |
| `undo` `redo` `help` | `undo` | back, forward, list of commands |
| `connect` `send` `centre` | `connect <port>` `send <on\|off>` `centre <joint> <value>` | real robot, not in the page yet |
| `check` | `check` | run all tests of section 8 inside the app, not in the page yet |

The same commands run without a window: `gaitwright run robot.gait.json "gait tripod" "export csv"`. That makes the app usable in scripts and by AI agents, and it is how the tests drive it.

## 7. Files, servos, real robot

**Files in:** `.gait.json` (own robot file), `.dxf` (own body outline, later), `.png` (ground heights, later), servo list as `.csv`.
**Files out:** `.gait.json`, `.ino`, `.urdf`, `.3mf`, `.stl`, `.dxf`, `.svg`, `.csv` (angles, torques, margin, power over the cycle), `.pdf` (drawing). Later `.step`.

**Three examples that ship with the app** (numbers calculated by the draft page):

| Example | Legs | Servo | Weight | Gait | Speed | Least margin | Worst servo | Why it is there |
|---|---|---|---|---|---|---|---|---|
| Hexapod 18 | 6 × (48 + 80 + 128 mm) | STS3215 | 2.09 kg | ripple | 76 mm/s | 103 mm | 31 % of stall | everything is fine, good for playing |
| Small dog | 4 × (34 + 62 + 68 mm), linkage knee | MG90S | 0.40 kg | crawl | 36 mm/s | 7 mm | 47 % of stall | at the border: shows sway, and why trot "tips" |
| Spider | 8 × (26 + 48 + 74 mm) | MG90S | 0.67 kg | ripple | 40 mm/s | 89 mm | 39 % of stall | 24 servos, two drivers, legs come close to each other |

**Servo list.** Only values from data sheets or from the page of the maker or seller, each with its source. A missing value stays empty, and anything calculated from an estimate says so.

| Servo | Stall torque | Speed without load | Stall current | Weight | Size, mm | Source |
|---|---|---|---|---|---|---|
| TowerPro MG90S | 1.8 kgf cm at 4.8 V | 0.10 s for 60° | not given | 13.4 g | 22.8 × 12.2 × 28.5 | [maker](https://www.towerpro.com.tw/product/mg90s-3/) [C] |
| TowerPro MG996R | 11 kgf cm at 6 V | 0.14 s for 60° | 2.5 A | 55 g | 40.7 × 19.7 × 42.9 | [data sheet](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2017/kmv48_rp625/kmv48_rp625/kmv48_rp625/MG996RTowerPro.pdf) [C] |
| Robotis AX-12A | 1.5 N m at 12 V | 59 rev/min | 1.5 A | 54.6 g | 32 × 50 × 40 | [maker](https://emanual.robotis.com/docs/en/dxl/ax/ax-12a/) [C] |
| Robotis XL430-W250 | 1.4 N m at 11.1 V | 57 rev/min | 1.3 A | 57.2 g | 28.5 × 46.5 × 34 | [maker](https://emanual.robotis.com/docs/en/dxl/x/xl430-w250/) [C] |
| Feetech STS3215 | 19.5 kgf cm at 7.4 V, rated 5 | 52 rev/min | 2.5 A | 55 g | 45.2 × 24.7 × 35 | [DFRobot](https://www.dfrobot.com/product-2961.html), [Waveshare](https://docs.waveshare.com/ST3215_Servo), read in search results, open the sheet before use |

Two things found while collecting: sellers give 11 to 15 kgf cm for the same MG996R, so the app shows the source next to the number. And for the four servos with a stall current, stall torque times free speed is 52 to 58 % of volts times stall current. The page uses 55 % to estimate the missing current of the MG90S **[E]**. The no-load current (6 % of stall) and 1.2 W for the board are also assumed **[E]**.

**Calibration of the real robot**, one joint at a time:
1. The app moves one servo a little. The user clicks the joint that moved. That gives the channel and the direction.
2. The joint is brought to a position that can be seen or measured: femur level with a spirit level, tibia upright against a square. The user sets the centre with small steps.
3. A second position (45° against a printed gauge) gives the pulse per degree. Cheap servos differ here.
4. The app drives slowly to both ends and stops on the first sign of contact (current of bus servos, or the user presses Space). That sets the limits.
5. Test: the robot stands up and all feet have to touch. The app shows which foot is high and corrects the centre.

**Live control.** Same data as the generated code: 50 frames a second, each with the angles, a counter and a check sum. The board keeps the last pose and lets go after 0.5 s without a frame. Speed is limited at first contact. A stop button and Space cut the power of all servos. The app never sends anything until the user turns "send" on.

**Code.** ESP32 and Arduino Uno/Nano with PCA9685, ESP32 with bus servos. Plain C++ without other libraries for the calculation. The code has the sizes, the gait, the calibration, the equations of section 8, and three poses with known angles. If the board gets other angles, it does not start walking.

## 8. The calculation and how it is tested

| Part | Method |
|---|---|
| Angles from foot | closed form: plane of the leg, then law of cosines for the two long parts; knee up for crawlers, knee back for dogs |
| Foot from angles | rotation by rotation, gives joint points, axes and frames |
| Feet on the ground | constant motion of the body with turn, solved exactly (exponential map in the plane) |
| Foot in the air | Bezier curve of degree 5; points 1 and 4 follow from the ground speed |
| Wave family of gaits | each leg lands (1 - duty) after the one behind it, left and right half a cycle apart; duty 1/2 gives tripod and trot |
| Weight | plates from their real area and thickness, servos from the sheet, as point masses that move with the legs |
| Stability | convex hull of the feet on the ground, signed distance of the centre of mass or of the zero moment point |
| Share of the weight | least squares among all shares that balance; a foot that would pull is taken out and it is solved again |
| Joint torque | moments of the foot force, of the weights and of the mass forces around the joint axis |
| Linkage knee | virtual work: the hip servo carries the difference of both joint torques |
| Current and power | direct current motor: current grows in line with torque up to the stall current |
| Distance between legs | shortest way between two line segments |
| Terrain | footholds with distance to edges, body on the straight line fitted through the ground below |
| Limits | halving the range, 7 times, with all checks at 900 moments of the walk on each try, rounded down |

**Already checked** with a script on the calculation part of this page:

| Known solution | Result |
|---|---|
| Foot to angles and back, 3 leg types, about 16,000 random points | largest error 1e-13 mm |
| Joint power equals the change of potential energy, weight only, flat floor | largest error 0.0001 W of 0.18 W with 240 steps, 16 times smaller with 960 steps, as expected for this method |
| Feet carry the weight and balance its moment, 3,000 random cases | 1e-14 N and 2e-12 N mm |
| Tripod: the single foot on one side carries half the weight | exact |
| Least margin along the walking direction of wave gaits: S = (n/2 - 1) P + (1 - 3 / (4 b)) R, with n legs on each side, P distance of the feet, R step length, b duty. 10 cases: 4, 6 and 8 legs, duty 0.5 to 0.9 | difference 0.01 to 0.03 mm, from the step size |
| Speed over ground at touch-down after "match" | below 1e-12 mm/s |
| Highest step of the hexapod, searched with more and more moments | 64 moments: 38 mm (too high), about 220: 32 mm, 1,500: 30 mm. The page uses 900. The app has to solve for the exact moment instead |
| Generated code against the app: its self test translated and run | at most 0.0007 rad, the board accepts 0.002 |

The margin formula is from the work of McGhee and Frank (1968) and Song and Waldron (1987) **[M]**: written from memory, the papers were not opened. It agrees with the calculation in all ten cases, but the source has to be looked up before it is quoted.

**Still to do in the app:**
- The same tests in Rust, run on every change, plus `check` inside the app.
- One leg against a rigid body simulator (MuJoCo) with the exported URDF: torque curves within 2 % when slow.
- The generated code compiled for each board and run in an emulator, then on a real board.
- **One real leg on a scale**: known weight at the foot, current of a bus servo against the calculated torque. Without this, power and battery time stay estimates.

**What the calculation leaves out**, and says so: friction and play in the servos, bending, slipping, impact at touch-down, turning inertia of the parts (only point masses), and the swinging of the body in trot and pace. A trotting robot is shown as "tips", not as walking.

## 9. Hard parts, in the order of building

1. **Core without window** (kinematics, gait, stability, loads) with all tests of section 8. The page holds a working version of about 360 lines of JavaScript to move over. About 3 days **[E]**.
2. **Fast enough to follow the pointer.** One cycle with 120 steps takes about 20 ms in the page; Rust should need under 1 ms **[E]**. While dragging, use fewer steps, then the full calculation on release.
3. **Line drawing in 3D.** One shader viewport: fill the faces with polygon offset, then draw edges as thin rectangles. An edge is drawn when it is sharp, or when one side faces the viewer and the other does not. That gives outlines of round parts without extra work. The page does exactly this in WebGL2, so it moves to wgpu directly. Hidden lines come from a second pass with the depth test turned around.
4. **Dimensions that do not collide.** Fixed places for each figure, text outside when the line is short, always readable from below or from the right. For free drawings a simple search: try eight places, take the one with the least overlap.
5. **Lettering.** Letters are drawn as strokes from a table of about 50 signs, so they look like a technical pen and scale without a font file.
6. **Parts that really fit.** Holes and distances have to match the real servo. Start with the five servos of the list, print each bracket once, and measure. This needs a printer and time, and nothing can replace it.
7. **Solid export.** Plates are outlines with a thickness, so 3MF and STL are simple. Brackets with bends need a solid kernel: later.
8. **Linkage legs.** Solve the loops with Newton steps from the last position, and stop at dead points instead of jumping to the other solution.
9. **Serial port and calibration** with a simulated board first, so that the whole path can be tested without hardware.
10. **Honest limits.** Wherever a value is an estimate, the app shows the word next to it and does not hide it in a help page.

Total for version 1: about 4 weeks of work **[E]**, without printing and measuring.

## 10. Rules of the look

- Warm paper, dark ink, one accent. Vermilion means: this is the leg you hold, and this is the moment you look at. Nothing else is vermilion except the support area, the margin and the error strip.
- States are words with a form: *ok* plain, *near* hatched, *over* black. They work without colour.
- Everything in the page can be drawn in egui: flat fills, lines, text, triangles, and one shader viewport for the robot. The clip hatching is lines cut at an outline, done by the app itself.
- Thick border and outlines, thin dimension lines, dash and dot for axes: line widths follow the habits of technical drawings.
