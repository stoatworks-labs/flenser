# Flenser

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The model is measured rather than
> asserted. The wheel's optics exist twice, once in GLSL for the GPU and once in C++ for the
> OpenFX build, and an offline harness compares the two across 1.6 million values over every
> control, finding no disagreement past 5e-4. Both builds are separately proved to leave a
> picture exactly as they found it when the wheel is clear: 0 of 230,400 bytes differ through
> the Resolume build, 0 of 921,600 through the OpenFX one. As of v0.1.2 **both Resolume
> plugins load and register in Arena 7.27.1 on Windows**, checked with the build that release
> ships on a machine with no graphics card, so it says the plugin is correct and nothing about
> how fast it is. As of v0.1.7 both have had their preset menus checked in Arena 7.29 on
> macOS, which sets values and reads them back rather than looking at the picture. As of
> v0.1.6 the OpenFX build **renders on DaVinci Resolve's Fusion page** (Resolve Studio 21.1,
> macOS), where v0.1.5's failed every frame, and its generator moves
> there. No other page of Resolve has been tried, and the Linux build has never been run. The
> "what is actually verified" section of [AGENTS.md](AGENTS.md) has the rest. Check it in your
> own rig before you trust it in a show.

A liquid light show, as a plugin. All of the oil and none of the washing up.

Oil, water, alcohol and dye between two watch glasses on the stage of an overhead projector.
Cells of oil press against each other and join with a fillet. Each one is a dye filter, so
overlapping cells **multiply** (cyan over magenta is blue, not white), and the meniscus at
every edge is a lens that displaces what's behind it, splits it by wavelength, and throws a
bright caustic just inside a dark rim. Behind all of it there's a Fresnel condenser with a
visible hot spot, a colour temperature and a round gate.

The [project page](https://stoatworks-labs.com/software/flenser/) has the downloads, the [user guide](https://stoatworks-labs.com/software/flenser/guide/) and the video.

It ships as four plugins from one model:

| | Resolume (FFGL) | Resolve, Nuke, Natron, Vegas (OpenFX) |
| --- | --- | --- |
| the wheel on its own | **SW Flenser** | **Flenser** |
| the clip as the lamp | **SW Flenser Lamp** | **Flenser Lamp** |

`Flenser Lamp` puts the incoming clip where the projector's lamp was: the
footage is what shines through the oil, gets dyed by it, and bends at every
meniscus.

> **Not affiliated with Optikinetics** or with any other maker of liquid-wheel
> projectors. The presets are named after the formats they imitate.

---

<!-- downloads:start -->

## Download

**[v0.1.7](https://github.com/stoatworks-labs/flenser/releases/tag/v0.1.7)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`flenser-0.1.7-macos-universal.dmg`](https://github.com/stoatworks-labs/flenser/releases/download/v0.1.7/flenser-0.1.7-macos-universal.dmg) | 565 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`flenser-macos-universal.zip`](https://github.com/stoatworks-labs/flenser/releases/latest/download/flenser-macos-universal.zip) | 495 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`flenser-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/flenser/releases/latest/download/flenser-ofx-macos-universal.zip) | 248 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`flenser-0.1.7-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/flenser/releases/download/v0.1.7/flenser-0.1.7-windows-x86_64-setup.exe) | 278 KB |
| x64 · .zip archive | [`flenser-windows-x86_64.zip`](https://github.com/stoatworks-labs/flenser/releases/latest/download/flenser-windows-x86_64.zip) | 304 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`flenser-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/flenser/releases/latest/download/flenser-ofx-windows-x86_64.zip) | 77 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`flenser-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/flenser/releases/latest/download/flenser-ofx-linux-x86_64.zip) | 722 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/flenser/releases](https://github.com/stoatworks-labs/flenser/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it looks like

Eight factory presets, in both builds, from one table:

| | |
| --- | --- |
| **Overhead Projector** | The DIY article: a clock glass on an OHP. A handful of big pools, barely moving, warm tungsten light, the round gate of the glass well inside the frame. |
| **Optikinetics** | The purpose-built unit: more cells, smaller, evenly packed, full frame, cold discharge lamp. |
| **Alcohol Burn** | The moment the alcohol goes in and the surface tension collapses. |
| **Ink in Water** | The subtractive primaries, thick and slow. The preset that shows what the dye stack is doing. |
| **Sodium** | The hot end of the palette only, dense, hot spot wide open. |
| **Clear Water** | No dye at all — every mark on the screen is refraction, a caustic or a meniscus line. |
| **Beading** | Merge at zero: separate hard-edged beads. A mask, a pixel-map driver, a title background. |
| **Slow Bloom** | Three enormous cells nearly filling the gate. Almost a colour wash. |

**Resolume's own preset menu** (the dropdown at the top of the source's or the
effect's panel) has twelve from v0.1.7, in both SW Flenser and SW Flenser Lamp:
the eight above, which also set the Preset control so the two agree, plus four
the control doesn't have. **Single Dye** charges the wheel with one bottle and
turns the lamp up; **Spectrum Wheel** spreads every colour there is round a
wheel that turns in its holder; **Duotone Drift** is two complementary dyes,
cells drifting a long way, slowly; **Hot Lamp** drives the lamp hard, with a
strong hot spot and the cold blue-white of a discharge head, through a soft
round gate. There's nothing to
install: the first time Arena or Avenue loads each plugin, it writes its own
into `Documents/Resolume Arena/Presets/Sources/SW Flenser/` or
`Documents/Resolume Arena/Presets/Video Effects/SW Flenser Lamp/` (Avenue's own
folder in Avenue) before Resolume reads that folder. Loaded anywhere but
Resolume, it writes nothing. Like the Preset control, they leave Seed, Mix,
Mode, Simmer and Smear alone, and on the Lamp Arena's Opacity too. Flenser only
replaces a preset it wrote and you haven't changed: edit one and yours stays,
delete one and it stays gone. Delete a plugin's folder to get all of its back,
or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

[![Flenser — a liquid light show as a Resolume plugin](docs/video-thumb.png)](https://www.youtube.com/watch?v=QJ50vPvVlDc)

*[Watch it running](https://www.youtube.com/watch?v=QJ50vPvVlDc) (48 seconds), rendered
by the plugin's own harness.*

There's also a browser demo that runs the plugin's own shaders, with nothing
uploaded: **https://flenser-demo.stoatworks-labs.com**

---

## Installing

[`docs/UNSIGNED.md`](docs/UNSIGNED.md) covers Gatekeeper, SmartScreen and the
firewall prompts, and how to verify a download.

**macOS.**

- Resolume: put `Flenser.bundle` and `Flenser Lamp.bundle` in
  `~/Documents/Resolume Arena/Extra Effects` (or the Avenue equivalent).
- Resolve and other OFX hosts: put `Flenser.ofx.bundle` in
  `/Library/OFX/Plugins`.

**Windows.** `Flenser.dll` and `Flenser Lamp.dll` into Resolume's extra effects
folder; `Flenser.ofx.bundle` into `C:\Program Files\Common Files\OFX\Plugins`.

**Linux.** Just the OpenFX build, as Resolume hasn't got a Linux version. Put
`Flenser.ofx.bundle` in `/usr/OFX/Plugins`. It's built against glibc 2.28 so that it loads
on Rocky 8, which is the Linux Resolve supports, and anything newer loads it too.

**Resolve's Fusion page reports the frame rate on the effect but not on its clips.**
The first OpenFX builds read a clip's rate, which Fusion leaves out, and failed every
render there. Now Flenser asks the output clip, then the source clip, then the effect, so in
Fusion the oil moves at the timeline's own rate (checked at 24 and 25 fps). It only assumes
24 fps, Resolve's default timeline rate, where a host doesn't report a rate at all.

---

## The controls

There are thirty-three of them, in seven groups. The long version is
[`docs/USER-GUIDE.md`](docs/USER-GUIDE.md); the short version is that the four worth
reaching for first are **Cells**, **Merge**, **Density** and **Churn**.

- **Wheel**: Cells, Size, Variation, Merge, Spread, Scatter, Seed.
  `Merge` is the one that decides whether the wheel is holding beads or pools.
- **Motion**: Speed, Drift, Spin, Churn, Grain, Boil.
  `Churn` is what stops the cells being circles, and it's expressed as a fraction
  of the noise's own wavelength so that it deforms the oil rather than folding
  it.
- **Optics**: Density, Refraction, Dispersion, Meniscus, Caustic, Rim.
  `Density` is what makes the effect subtractive.
- **Colour**: Palette, Hue, Hue Spread, Saturation.
- **Lamp**: Lamp, Hotspot, Temperature, Gate, Gate Soft.
- **Simmer**: Simmer, Smear. **Resolume only**, and off by default; see below.
- **Output**: Mode, Mix.

`Mode` has four settings, and the first three only mean anything in Flenser Lamp:
**Project** puts the clip where the lamp was, **Over** lights the oil itself and
lays it on the clip, and **Colourise** takes only the clip's brightness and lets
the dye supply all the colour. **Matte** leaves the clip out and lays the lit oil
over transparency, so it works in both plugins.

---

## The one difference between the two builds

**Simmer is in the Resolume build and not in the OpenFX one.**

Everything else in this plugin is a pure function of position and time, with no advection,
accumulator or frame history. That's what lets any frame render on its own, lets the GPU and
the CPU be proved to agree, and makes scrubbing show the wheel at that moment rather than
restarting it.

Simmer is the exception, on purpose: a feedback buffer, advected along the churn field and
carried forward under a ceiling. It's the one thing a closed-form field can't do, which is
leave a trail behind a moving cell, because that needs to know where the oil *was*.

From v0.1.7 Simmer steps once per instant, not once per draw. Resolume draws each instant for
the preview and the output, so before v0.1.7 the buffer stepped twice a frame there: the old oil
faded twice as fast as Simmer said, and the preview and the output were a step apart. Now a
draw at the same host time, to within half a millisecond, shows what the last frame left. More
than eight of those in a row is taken as a stopped clock, and then every draw steps it again,
as before.

OpenFX hosts render frames in any order, each on its own, on several threads at once. Resolve
will quite normally render frame 500 before frame 4. A feedback buffer in that host either
serialises it or renders differently every time, and an effect that doesn't match its own
preview on the second export is worse than one that's missing a control. So the OpenFX build
doesn't have it, and says so in its own plugin description.

---

## Building

```bash
git clone --recursive https://github.com/stoatworks-labs/flenser
cd flenser
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

`CLAUDE.md` is the command reference. `AGENTS.md` is the *why*, including the list of traps
and a straight account of what's verified and what's only assumed. **Read that before
telling anybody this works in a host**, because the only real hosts it's met are Resolume
Arena on a Windows machine with no graphics card, Arena 7.29 on a Mac for a check of its
preset menus, and Resolve's Fusion page.

Verify without a host:

```bash
tools/verify.sh
```

Among other things, that checks that a clear wheel leaves the picture exactly as it found it
(0/255), and that the GLSL half of the model and the C++ half still agree with each other
across a million and a half comparisons. It also checks that thirty frames with Simmer on,
drawn three times each at the same time as Resolume does, come out the same to the byte as
the same thirty drawn once, in both Resolume plugins (`fltest --repeat 3`), and that
Resolume's preset menu still matches the Preset control (`tools/arena_presets_table.py
--check`, and the preset kit's `build . --check` on the compiled-in XML).

---

## Licence

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
