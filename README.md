# Four app designs you can click

Four engineering tools, designed in full before a line of the real program is written. Each one is a single web page that **really calculates**: the watch ticks from its own equations, the walking robot stands or falls over by its own weight.

They are **designs, not finished apps**. There is nothing to install, and the parts, motors and measurements in them are example data. Open a page, click around, type `help`.

<table>
<tr>
<td width="50%"><a href="https://diellirexhaj.github.io/app-designs/gaitwright/"><img src="gaitwright/film.webp" alt="Film of the walking robot designer: a leg is made longer, the steps are changed, the robot climbs stairs"></a></td>
<td width="50%"><a href="https://diellirexhaj.github.io/app-designs/tickwright/"><img src="tickwright/film.webp" alt="Film of the watch designer: gears are chosen, the movement comes apart, the escapement is turned by hand"></a></td>
</tr>
<tr>
<td valign="top"><b>Gaitwright</b>: draw a walking robot, see it walk, build it.<br>Legs, steps, motor loads, stairs, plates to cut, wiring and code.<br><a href="https://diellirexhaj.github.io/app-designs/gaitwright/">Open it</a> · <a href="gaitwright/features.md">All features</a></td>
<td valign="top"><b>Tickwright</b>: design a mechanical watch, and see it tick.<br>Gears for any beat, tooth shapes, escapement, timing in six positions, drawings of every part.<br><a href="https://diellirexhaj.github.io/app-designs/tickwright/">Open it</a> · <a href="tickwright/features.md">All features</a></td>
</tr>
<tr>
<td><a href="https://diellirexhaj.github.io/app-designs/heatwright/"><img src="heatwright/film.webp" alt="Film of the heat simulator: air flows through a box of electronics, the heatsink and the fan are changed"></a></td>
<td><a href="https://diellirexhaj.github.io/app-designs/sightwright/"><img src="sightwright/film.webp" alt="Film of the vision inspection: a metal part is measured, a scratch is found, a bad part is thrown out"></a></td>
</tr>
<tr>
<td valign="top"><b>Heatwright</b>: see the heat before you build the box.<br>Air and heat in a box of electronics, fan curves, heatsinks, the part that gets too hot.<br><a href="https://diellirexhaj.github.io/app-designs/heatwright/">Open it</a> · <a href="heatwright/features.md">All features</a></td>
<td valign="top"><b>Sightwright</b>: teach a camera what a good part looks like.<br>Measuring finer than one pixel, light, learned defects, gauge study.<br><a href="https://diellirexhaj.github.io/app-designs/sightwright/">Open it</a> · <a href="sightwright/features.md">All features</a></td>
</tr>
</table>

## What is real, and what is not

| | Calculated in the page | Example data | Never tested |
|---|---|---|---|
| Gaitwright | leg angles, balance, motor loads, stairs | robots, servo channels | the code on a real board |
| Tickwright | gears, tooth contact, escapement, swing, timing | the three movements | against a real watch |
| Heatwright | air flow and heat in the box, on a coarse grid | boards, parts, fan | against a real box |
| Sightwright | finding, measuring, reading codes, defects | the parts are drawn, no camera is connected | with a real camera |

Each `features.md` holds the whole plan: who it is for, what the paid programs do, which open source programs come close, how every feature would be checked, and what is weak.

## Close relatives

If you need something today: [FalcoCV](https://github.com/jaesc/falcocv) already does a large part of what Sightwright plans. The other files name the nearest projects too.

The names are working titles. "Tickwright" in particular is already used by other projects.

## Files

Every folder has `index.html` (the design, one file, works without internet), `features.md`, `film.mp4` and `pictures/`. A graphics card with WebGL 2 and a window of at least 1280 x 720 are needed. They are made for a computer, not for a phone.

Designs and code: [MIT](LICENSE). The fonts inside the pages are listed in [THIRD-PARTY.md](THIRD-PARTY.md).
