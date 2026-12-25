# Sightwright: feature list

**One open-source app already does a large part of this job: [FalcoCV](https://github.com/jaesc/falcocv)** (GPL-3.0, Python, 11 stars, version 1.4.0, last push 2026-12-17). It has a workflow editor, shape matching, blobs, calipers, codes, text, neural defect detection, 3D depth, a web screen and machine protocols. Judging only by its file names, I saw no camera calibration, gauge study, long-run statistics, user rights or audit trail; I did not confirm this in its code. Sightwright is worth building only if it wins on exactly those points: **every number comes with its error**, and one small program without Python.

Sightwright is a working title. Facts marked "(estimate)" are not measured. Research as of 2026-12-24, numbers of the draft as of 2026-12-25.

## 1. Who it is for

- A small factory or workshop that checks parts by hand today and cannot pay for a vision system.
- A setter who must show the customer that the gauge is good enough (gauge study, calibration record).
- A student or lab with a USB camera and a turntable, a conveyor or a robot.

It teaches a camera what a good part looks like, measures the part, finds defects, counts good and bad, and tells a machine the result. It runs offline on an ordinary PC with a USB camera, a folder of pictures or a network camera.

## 2. Paid apps

| App | Price | What was read |
|---|---|---|
| MVTec MERLIC | not public, on quote; 45-day trial | [features and tools](https://www.mvtec.com/products/merlic/features-tools), [packages](https://www.mvtec.com/products/merlic/product-information/packages) |
| MVTec HALCON | not public, on quote | [editions and licences](https://www.mvtec.com/products/halcon/editions-licensing) |
| Cognex VisionPro | not public, on request; USB key, licences per tool | [licences](https://docs.cognex.com/vpro_980/web/EN/help/html/A8C739DC-BCD8-491f-8346-CDA1841DABF4.htm), [tools](https://docs.cognex.com/vpro_970/web/EN/help/html/f36c9fbe-115f-4c43-a423-259f2be8c218.htm) |
| Cognex In-Sight | not looked up | the camera and the software are one device |

The only public price I found in this field is for a different product, Teledyne Sherlock 8 PRO, at 2620 US dollars. One reseller site names "from 15000" for VisionPro Deep Learning; I could not confirm it.

## 3. Open-source rivals (stars and last push on 2026-12-24)

| Project | Stars | Last push | Licence | What it is |
|---|---|---|---|---|
| [FalcoCV](https://github.com/jaesc/falcocv) | 11 | 2026-12-17 | GPL-3.0 | closest rival, see the top; Python, installer about 560 MB |
| [XCcv](https://github.com/Arbhh/XCcv_Multi-functional-Platform) | 5 | 2026-12-24 | AGPL-3.0 | offline deep-learning platform with 59 operators, wants 6 to 8 GB |
| [CvInspect](https://github.com/cmir79/CvInspect) | 11 | 2026-12-21 | Apache-2.0 | C# toolkit with a demo, not a finished app |
| VisionSystem (Little-Han-Han) | 2 | 2026-11-29 | none given | C# |
| VisionInspect (zdm611) | 2 | not noted | not noted | needs a HALCON licence |
| AOI-Sheet… (JeffWang0325) | 97 | 2021 | not noted | one job only, not active |

Libraries, not apps: [OpenCV](https://github.com/opencv/opencv) 92161, [anomalib](https://github.com/open-edge-platform/anomalib) 6514, zxing-cpp 2160, shape_based_matching 1543, PatchCore 1474, aravis 1328 (LGPL-2.1), harvesters 620.

Rust parts that may be used: imageproc 995 (MIT), kornia-rs 784 (Apache-2.0), tokio-modbus 578 (Apache-2.0), rxing 348 (Apache-2.0), async-opcua 176 (MPL-2.0, active). The older `opcua` crate (580, MPL-2.0) had its last push in 2025-04.

## 4. Features

"Paid" means at least one of the apps in section 2 names it on the pages read; "?" means I did not find it there, which does not prove that it is missing. "Better" is a goal, not a result.

| Feature | Paid | When | How we check that it is right |
|---|---|---|---|
| **Pictures** | | | |
| Folder of pictures (PNG, BMP, TIFF, JPEG) | yes | first | same file gives the same numbers, twice and on two PCs |
| USB camera | yes | first | 10 000 frames without a lost or doubled frame number |
| Network camera, GigE Vision through aravis | yes | later | aravis test camera, then one real camera |
| Trigger by timer, by line, by software | yes | first | trigger to picture time logged for every part |
| Drawn camera with known truth | ? | first, better | this design already does it; the truth is exact by construction |
| **Location** | | | |
| Find by centre of mass and outline signature | yes | first | drawn parts: place and angle against the truth |
| Fine fit on taught edge points, below one pixel | yes | first | error in x, y, angle over 1000 drawn poses |
| Shape match with scale, part hidden up to 40 % | yes | later | the same poses with covered parts |
| Several parts in one picture | yes | later | count and place against the truth |
| All tools move with the part | yes | first | sizes must not depend on the place: gauge study with 3 places |
| **Measuring** | | | |
| Edge finder (caliper), polarity, first, last or strongest | yes | first | drawn edge at 0.05 px steps |
| Circle, line, width, distance, angle | yes | first | published least-squares test sets, drawn parts |
| Ellipse, thread pitch, gear tooth | partly | later | drawn parts |
| Bolt circle, worst hole, place error | partly | first | drawn flange with one hole moved |
| Shows every edge point used and every one thrown out | partly | first, better | visible in Run and Teach |
| True error of every size on drawn parts | ? | first, better | Accuracy view |
| Limits with nominal, warning before the limit | yes | first | unit test of the verdict at both limits |
| **Counting and presence** | | | |
| Blobs with area, place, length, width, direction | yes | first | drawn ellipses with known moments |
| Holes, teeth, pins, placed parts | yes | first | drawn parts with one missing |
| **Reading** | | | |
| Data Matrix ECC 200 | yes | first | own encoder, then flipped modules up to the limit |
| QR code, Code 128, EAN | yes | first, through rxing | the library's own test pictures |
| Code quality grade | yes | later | needs ISO/IEC 15415, a paid standard, not read |
| Fixed text (lot, date) against a rule | yes | first | drawn text with noise; a confusion table by letter |
| Free text by a neural network | yes | later | only with a model whose licence allows it |
| **Colour** | | | |
| Colour of a region against a taught colour (CIEDE2000) | yes | first | published CIEDE2000 test pairs |
| White balance on a grey card | yes | first | grey card must come out neutral |
| Wire order, cap colour, label colour | yes | later | drawn cables |
| **Learned defects** | | | |
| Mean and spread per place, from 4 to 32 good parts | partly | first | faults caught and false alarms on drawn parts and public sets |
| Says which kind of fault it was, by simple rules | partly | first | table "what it was, and what was found" |
| Neural features from good parts only (PatchCore style) | yes | later | public sets, image score against the paper |
| Names the training parts and the limit in every result | ? | first, better | read back from the audit trail |
| **Calibration** | | | |
| Dot plate or checkerboard: scale, tilt, lens bend | yes | first | drawn plate with known lens: centre, bend, scale |
| Shows what is left over at every dot | partly | first, better | Accuracy view |
| Warns when the camera was moved | ? | first, better | drawn plate shifted by 1 px |
| Real glass dot plate | yes | later | needs a plate with a certificate |
| **Light** | | | |
| Compares lamps on the same part with numbers | ? | first, better | the ranking must match the faults that are caught |
| Advice in words: exposure, focus, which lamp | ? | first, better | each sentence is tied to one number and one limit |
| **Line and machine** | | | |
| Recipes per product, with number and history | yes | first | an old recipe gives the old numbers again |
| Good and reject line, counters, last parts | yes | first | 100 000 simulated parts, counters must match the table |
| Modbus TCP, server and client | yes | first | frames against the public specification |
| OPC UA with the names of OPC 40100-1 | yes | later | the OPC Foundation test tool, if we get access |
| MQTT, TCP text, REST | yes | MQTT and TCP first | broker on the same PC |
| **Quality** | | | |
| Gauge study: repeatability, place, part (ANOVA) | ? | first, better | published SAS example, section 8 |
| Cg, Cgk, Cp, Cpk | ? | first, better | hand-computed cases |
| Control chart with run rules, drift, "limit in n parts" | ? | first, better | drawn tool wear with a known slope |
| Results as table, per day | yes | first | read back and compare |
| Rejected pictures kept with all marks | yes | first | disk limit is kept |
| **People** | | | |
| Rights: operator, setter, owner | yes | first | table of allowed actions tested one by one |
| Audit trail that shows later changes | ? | first, better | change one byte, the check must fail |
| **Speed** | | | |
| Time per tool shown for every part | yes | first | section 9 |

## 5. Views

Common frame: menus, eight tabs, example buttons, Step, Run and Stop, a command line with suggestions, a status bar with the camera, the scale and the place and grey value under the mouse.

1. **Start**: three examples with calculated pictures and their last results, how a new inspection is made in five steps, sources that can be opened, last inspections, keys, commands to try, and a list of what is real in the draft. No empty screen.
2. **Run**: verdict in large letters with the reason, counters, line speed, time per part. In the middle the picture with found edges, fitted circles, distances and defect outlines. On the right all tools with value, limits, a bar and the verdict; below them the trend of the selected tool with limits, true value and error. Beside the picture the place of the selected tool under a magnifier with its grey profile. Below, the strip of the last parts and the journal. A rejected part selects the tool that failed; a click on a past part shows it again.
3. **Teach**: tools and their regions on the good part, moved by handles; settings of the selected tool; one search line with the found edge, the points minus the fitted shape (or found minus true), the tool on all stored pictures, the place pixel by pixel; stored pictures to teach on; list of tools that can be added.
4. **Light**: the same part under four lamps, a movable line with its grey profile, histogram, the same fault close up under each lamp, a table with fault against noise, edge step, edge width and exposure, advice in words.
5. **Defects**: camera picture and heat map with a line to wipe between them, learned mean, learned spread, this part and the difference side by side, list of unusual places, the highest value of all parts with a limit to drag, faults caught and false alarms.
6. **Accuracy**: dot plate with the error left at every dot, gauge study of 10 parts in 3 places, 3 times, true error of every picture, what the calibration is worth, table of all sizes with Cg, Cgk, gauge R&R and steps.
7. **History**: control chart with limits and usual range, step to the next part, histogram, reasons for rejection, table of all parts with filter and export.
8. **Outputs**: links to machines, digital lines, what happens when after the trigger, the last message byte by byte, register map, messages so far, what is sent when something fails, time per part, example program for the controller.

Later: **Recipes** (versions side by side, what changed) and **People** (rights, audit trail) as views of their own.

## 6. Commands

These work in the design today, in the command line and in the menus.

| Name | Usage | What |
|---|---|---|
| open | `open flange \| washer \| board` | open one of the examples |
| view | `view start \| run \| teach \| light \| defects \| accuracy \| history \| outputs` | go to a view |
| run | `run` | let the line run |
| stop | `stop` | stop the line |
| step | `step` | take one picture and judge it |
| fast | `fast 100` | run this many parts at full speed |
| rate | `rate 40` | parts per minute |
| part | `part 1057` | show one part again |
| tool | `tool bore` | select a tool |
| limit | `limit bore 19.96 20.05` | set lower and upper limit |
| add | `add circle \| width \| grey` | add a tool |
| remove | `remove x1` | remove a tool that you added |
| learn | `learn 16` | learn again from so many good parts |
| threshold | `threshold 3.2` | how unusual a place must be |
| fault | `fault scratch` | put this fault on the next part |
| light | `light ring \| dome \| low \| back` | look at another lamp |
| exposure | `exposure 1.2` | longer or shorter exposure |
| calibrate | `calibrate` | picture of the dot plate, then fit the lens |
| study | `study` | run the gauge study again |
| export | `export csv` | save all results as a table |
| reset | `reset` | set the counters to zero |
| help | `help` | list all commands |

The app adds these:

| Name | Usage | What |
|---|---|---|
| camera | `camera list \| usb 0 \| folder parts` | choose where pictures come from |
| trigger | `trigger timer 500 \| line 1 \| soft` | choose what starts a picture |
| save | `save` | save the recipe as a new version |
| recipe | `recipe 13` | go back to an older version |
| compare | `compare 13 14` | show what changed between two versions |
| link | `link modbus on` | switch a link to a machine |
| user | `user operator` | change the user |
| trail | `trail check` | check that the audit trail was not changed |
| report | `report accuracy` | write the gauge study as a page to print |
| test | `test folder` | run a folder with known answers and show the score |

Without a window: `sightwright check recipe.sight folder --csv out.csv`. The exit code is 0 when all parts are good, 1 when a part is rejected, 2 on an error.

## 7. Files and examples

| File | In | Out | Note |
|---|---|---|---|
| PNG, BMP, TIFF, JPEG, 8 bit | yes | PNG | 12 and 16 bit later |
| `.sight` recipe | yes | yes | one text file (TOML) plus the learned maps, can be compared with git |
| CSV results | no | yes | one file a day, `;` between columns |
| JSON result per part | no | yes | the same as the MQTT message |
| Audit trail, text lines | no | yes | each line holds the hash of the line before |
| Report, HTML | no | yes | one file without links |
| DXF outline as the taught shape | later | no | |

Three examples ship with the app; all are drawn, so the truth is known.

1. **Flange FL-6204**, ring light, 14 tools: outer, bore, bolt circle, six holes, keyway, groove, burr, Data Matrix, lot text, learned surface.
2. **Lock washer MB-06**, back light, 7 tools: inner diameter, tooth circle, 13 teeth, tooth length, tongue, outline.
3. **Controller board MC-104**, 9 tools: two fiducials, chip U1 in x, y and angle, 44 gaps between pins, 28 placed parts, text, learned surface.

## 8. The calculation

| Step | Method | Tested against |
|---|---|---|
| Lens and tilt | division model for the bend, homography for the plane, Levenberg-Marquardt over 11 values | drawn plate with known values |
| Rough place | Otsu threshold, centre of mass, correlation of rings around it for the angle | drawn poses |
| Fine place | Gauss-Newton on taught edge points, Tukey weights | drawn poses |
| Edge | mean across the caliper, derivative, parabola through the logarithm of three values | drawn edge; the edge of the drawn camera is a normal distribution, so its place is exact |
| Circle, line | least squares with outliers thrown out | drawn parts; NIST and PTB have reference sets for such fits (not opened yet) |
| Data Matrix | ISO/IEC 16022 layout, Reed-Solomon over GF(256) | own encoder and flipped modules |
| Text | normalised correlation with stroke letters | drawn text |
| Unusual places | mean and spread per place after matching the brightness, then blobs by moments | drawn faults, public sets |
| Gauge study | two-way ANOVA with random effects | SAS example below |
| Capability | Cg, Cgk, Cp, Cpk, number of distinct steps | hand-computed cases |
| Control chart | individuals and moving range (1.128 and 3.267), three run rules, straight line for drift | drawn wear |

Results so far, all from the design draft on **drawn** pictures. They say that the method works on such pictures and nothing about a real camera.

- Gauge ANOVA on the [published SAS example](https://support.sas.com/documentation/cdl/en/qcug/68161/HTML/default/qcug_grr_sect011.htm) (10 gaskets, 3 operators, 2 trials, 5.15 sigma): 0.18509, 0.15553, 0.24340 and 0.99282 for repeat, operator, interaction and part. All four agree with the published digits.
- Lens fit on a drawn plate: 135 dots, 0.0058 px left over (rms), bend −0.03000 where −0.030 was drawn, centre 646.0 / 396.0 where 646 / 396 was drawn.
- Data Matrix with four modules flipped: read, four errors corrected.
- 160 parts of each example, one drawing seed, limits and threshold as shipped in the draft. "Named right" means that the reason shown is the fault that was drawn.

| Example | Good parts | False alarms | Parts with a fault | Rejected | Named right |
|---|---|---|---|---|---|
| Flange | 123 | 3 | 37 | 36 | 36 |
| Washer | 130 | 1 | 30 | 30 | 29 |
| Board | 123 | 1 | 37 | 37 | 36 |

- All five false alarms come from the learned surface. The flange ones are small (0.5 to 0.9 mm² with a limit of 0.45), the washer one is 1.6 mm² (limit 0.35) and the board one 4.0 mm² (limit 1.2), so a wider limit alone does not cure them. The one part that passed has a damaged code that error correction could still read.
- Mean error on good parts, spread in brackets: outer diameter +4.1 µm (3.0), bore +1.4 µm (1.1), bolt circle +4.3 µm (2.5), hole place +1.1 µm (3.6), keyway +0.6 µm (1.2), washer inner diameter +2.0 µm (1.6), tooth circle +3.5 µm (5.7), chip place −2.2 and +0.4 µm (9), chip angle −0.001° (0.030). One pixel is 94 µm.
- Groove width: −7.2 µm (0.7). This error is systematic and not explained yet.
- The three turned chips (1.3° to 1.9°) were rejected and named, but the angle comes out about 11 to 16 % too small (−1.65° for −1.88°).
- Gauge study of the flange: the bore uses 8.1 % of the tolerance, Cg 2.26, Cgk 1.81. The bolt circle uses 10.1 % and is marked "usable", all other sizes "capable".
- Without the lens fit, with one scale only, the bore is 20.2 µm too small on average; with it, 1.5 µm too large.

### Public data sets

Many of them forbid commercial use. So they may test the method, but they must not ship with the app, and a model trained on them must not ship either.

| Set | Licence | Use here |
|---|---|---|
| [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad), [AD 2](https://www.mvtec.com/company/research/datasets/mvtec-ad-2), [LOCO](https://mvtec.com/company/research/datasets/mvtec-loco) | CC BY-NC-SA 4.0, **no commercial use** | private test only, name the source |
| [KolektorSDD2](https://www.vicos.si/resources/kolektorsdd2/) | CC BY-NC-SA 4.0, **no commercial use** | 3335 pictures, 356 with defects; private test only |
| [VisA](https://github.com/amazon-science/spot-diff) | CC BY 4.0 by its own page and the [AWS registry](https://registry.opendata.aws/visa/); the anomalib documents say CC BY-NC-SA | 10 821 pictures, 1200 with defects. First choice, but read the licence file first |
| Real-IAD, DAGM 2007 | not confirmed | do not use before the licence is read |

How to test: the user downloads the set, `test folder` runs it. Learn from the "good" training pictures only, then report the area under the ROC curve per picture and per pixel, faults caught at the chosen limit and false alarms. Print the split, the limit and the version with every score. Choose the limit from good parts, never from the test pictures.

## 9. Machine side

**Protocols that are open and realistic**

| Protocol | State | Plan |
|---|---|---|
| Modbus TCP | open specification, simple, most controllers can speak it | first; the design builds the real frame (function 16) |
| Digital lines | a small coupler with Modbus or USB | first |
| MQTT, TCP text | open | first |
| OPC UA | open; [OPC 40100-1](https://reference.opcfoundation.org/specs/OPC-40100-1) "Machine Vision" 1.0 from 2019-08-01 describes states, recipes and results | later, with async-opcua |
| Siemens S7, Beckhoff ADS, Mitsubishi MELSEC | company protocols; MERLIC and FalcoCV offer some of them | later, only through open libraries |
| Profinet, EtherNet/IP, EtherCAT | need membership, tests or special hardware | no; use a coupler |

**A reject must be safe.** The good line is high only after a finished good verdict. No picture, a tool error, a full disk or a crash all mean "not good". A counter that rises with every part shows the controller that the app is alive. Sightwright is not a safety device in the sense of machine safety, and it says so.

**Recipes**: one file per product, a new number with every save, the old ones stay. The controller can choose a recipe by number. Changing a recipe stops the line first.

**Rights**

| Action | Operator | Setter | Owner |
|---|---|---|---|
| run, stop, look at parts | yes | yes | yes |
| reset counters, change the recipe in use | yes | yes | yes |
| move tools, set limits, learn, calibrate | no | yes | yes |
| links to machines, users, delete pictures | no | no | yes |

**Audit trail**: who, when, what, old value, new value, recipe number. Every line carries the SHA-256 hash of the line before, so a later change is found. It does not stop somebody who rewrites the whole file, so the last hash can also be sent out by MQTT. This is not a claim to meet 21 CFR Part 11.

**Speed per part**: median 25 ms (flange), 14 ms (washer) and 23 ms (board) for measuring 1280 × 800 pixels in JavaScript on a loaded office PC, without the camera; single parts took up to 290 ms while the PC was busy. Goal for Rust: under 10 ms (estimate). A 5 megapixel picture has five times the pixels: about 30 to 50 ms (estimate). At 40 parts a minute there are 1500 ms per part, so accuracy matters more than speed here.

## 10. Hard parts, in order of building

Times are for one person with help from an agent, all estimates.

1. **Core without a window** (2 weeks): pictures, edges, fits, location, calibration, drawn camera. Everything is tested against the drawn truth before any window exists.
2. **Chamfers and shiny edges** (1 week): one edge in the part gives two or three in the picture. In the draft the outer diameter was 0.57 mm too small until the caliper took the last edge instead of the strongest. Solution: first, last or strongest edge, polarity, and a clear view of what was chosen.
3. **Height of the part** (3 days): a part that lies 0.1 mm higher looks larger. Solution: calibrate at the height of the measured edge, show the error per 0.1 mm, advise a telecentric lens where it matters.
4. **Teach view** (2 weeks): handles that feel right. All regions live in part coordinates, so they can be moved on any picture.
5. **Learned defects** (2 weeks): places near edges vary most and hide small faults. Solution: spread per place with a lower bound, 3 × 3 average, brightness matched. With the present limit about 1 good part in 75 is rejected wrongly (5 of 376 drawn ones), all by this tool; neural features later.
6. **Which limit** (1 week): the app shows both kinds of error over the limit and never picks it silently.
7. **Cameras** (2 weeks): each driver behaves differently. USB first, aravis later; it is LGPL, so it is linked as a separate library.
8. **Gauge study with real parts** (1 week): the app leads through 10 parts, 3 places, 3 times. With a real camera there is no truth, so the offset needs a reference part with a certificate.
9. **Links and safe reject** (2 weeks): test with a simulated controller, pull the cable, stop the disk.
10. **Rights, trail, recipes, report** (1 week).
11. **Text and codes on real parts** (2 weeks): dot-peened and laser codes have weak contrast. rxing first, own finder for weak ones.
12. **Neural features** (3 weeks): run by an open runtime on the CPU. The model needs a licence that allows shipping, which must be checked for the weights, not only for the code.

## 11. What the first version does not do

3D height maps, line-scan cameras, free text by a neural network, training of neural networks, robot guidance with a moving camera, code grading by ISO standards. The paid apps do these; the page says so instead of hiding it.

## 12. When it is good enough

- On the three drawn examples: no false alarm in 1000 good parts (the draft has 5 in 376); every fault of the listed kinds above a stated size is rejected. That size is printed.
- Gauge R&R below 10 % of the tolerance for all sizes of the flange example, or the size is marked "usable" or "not good".
- One real test: a turned part, a USB camera with a fixed lens, a printed dot plate, compared with a caliper or micrometer reading. Until that is done, no text may say how accurate the app is on real parts.
- Somebody who has not seen it teaches a new part in 10 minutes without help (goal).
