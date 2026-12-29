---
name: from-the-archives-single-reel
description: Create the standard FROM THE ARCHIVES Instagram Reel for one track / vinyl record. Give it the record's video and data and it builds the same layout every time (soft band, bottom-left text, sleeve end card) through the Instagram Edits MCP tools.
---

# FROM THE ARCHIVES: Single Reel

A fixed template. The user gives the record data, and the layout below is filled with it. Never redesign it or ask layout questions. Change a value only when the user asks, and then update this file.

## Input

```
video:    <file or folder>
track:    <title, with remix>
artist:   <name>
release:  <EP title>
label:    <name>
catalog:  <number>
year:     <yyyy>
sleeve:   <URL or file>
episode:  <NNN, optional>
audio:    camera (default) or <file>
```

Required: video, track, artist. Omit missing fields; never invent data or artwork. Never alter the artwork.
Ask only if a required field is missing or the video is shorter than 15 s.
Episode: if not given, highest number in `episodes.md` plus one. The same record keeps its number.

## Assets

In `~/Movies/from_the_archives_<NNN>/`:

- `main.mp4`: the video.
- `sleeve.png`: `ffmpeg -i <sleeve> -frames:v 1 sleeve.png` (download a URL with `curl` first).
- `band.png`:
  `ffmpeg -f lavfi -i "color=black:s=1440x2560,format=rgba" -vf "geq=r=13:g=11:b=10:a='150*clip((Y/H-0.60)/0.10,0,1)'" -frames:v 1 band.png`

`D` = clip length, capped at 22 s. `E` = `D - 3`, the start of the end card.

## Layers

Add in this order, so later items sit on top.

| # | Item | Start (s) | End (s) | x | y | scale |
|---|---|---|---|---|---|---|
| 1 | video | 0 | D | | | |
| 2 | `band.png` | 0.3 | E | 0.5 | 0.5 | 1 |
| 3 | record texts | see below | E | | | |
| 4 | end card shape | E | D | full canvas | | |
| 5 | `sleeve.png`, large | E | D | 0.5 | 0.39 | 0.76 |
| 6 | end card texts | E | D | | | |

End card shape: `addShape` color `#0D0B0A`, width 1, height 1, opacity 0.92. Edits draws it above texts added later, so after adding everything run `tracks`, then `moveToLayer` the shape to layer 1 (the band's track). Check the end card text is bright in a frame.

There is no small sleeve during the record footage.

`addOverlay` items start 3 s long. Set the end with `trimClip` side `right`, delta `3 - length` (negative lengthens).

## Safe area (Instagram Reels and TikTok)

One export serves both. Keep text and the end card sleeve inside x 0.06 to 0.89 and y 0.11 to 0.79 (pixels 60 to 960 and 210 to 1520 on 1080x1920). The right side holds TikTok's buttons, the bottom holds captions on both.

## Text

Font `Futura-Medium`, colour `#F3EFE6`, animation `none`.

| Line | Text | Size | Spacing | Align | boxWidth | x | y | Start |
|---|---|---|---|---|---|---|---|---|
| Track | `<track>` | 24 | 0 | left | 0.81 | 0.475 | 0.69 | 0.5 |
| Artist | `<ARTIST> · <year>` | 18 | 2 | left | 0.81 | 0.475 | 0.735 | 1.3 |
| Release | `<release> · <label> <catalog>` | 14 | 0 | left | 0.81 | 0.475 | 0.774 | 0.9 |
| Signature | `FROM THE ARCHIVES / <NNN>` | 13 | 2 | left | 0.81 | 0.475 | 0.12 | 3.0 |
| End track | `<track>` | 18 | 0 | center | 0.76 | 0.5 | 0.67 | E |
| End artist | `<ARTIST>` | 15 | 2 | center | 0.76 | 0.5 | 0.712 | E |
| End signature | `FROM THE ARCHIVES / <NNN>` | 11 | 2 | center | 0.76 | 0.5 | 0.775 | E |

- Set `size` first, then `boxWidth` in a separate `setTextStyle` call, then the position. Changing the size rescales the box and pushes text off screen.
- Text must never sit under the Instagram interface: nothing below y 0.79. Empty space at the bottom is intended.
- Missing field: drop it and its separator. An empty release line is left out: track moves to y 0.729 and artist to y 0.774.
- Line too long (track over 23 characters, release line over 40, artist line over 21): reduce it by 2 points. If a frame still shows wrapping, ask for a shorter form.

## Fades

Opacity keyframes only; never the `fadeIn` animation.

- Band, record texts, signature: 0 at start, 1 at start + 0.6, 1 at `E - 0.7`, 0 at `E - 0.05`.
- End card shape, large sleeve, end texts: 0 at `E`, 1 at `E + 0.6`.

`pause` first. For each keyframe: `seek`, `toggleKeyframe` (`opacity`), then `setOpacity` if 0. Create all value-1 keyframes before the value-0 ones.

## Colour

`applyAdjust` on the video clip only, never on the sleeve, band or text:

| contrast | blacks | exposure | whites | vibrance | clarity | temperature |
|---|---|---|---|---|---|---|
| 12 | -12 | 6 | 10 | 14 | 8 | 0 |

Keep temperature at 0: warming turns pink and magenta labels coral. Compare a frame before and after. If highlights clip or the footage was shot much brighter or darker than usual, tell the user and suggest new values instead of changing them silently.

## Audio and export

- Volume: run `loudness`, set `min(1, 10^((-1 - samplePeakDb) / 20))` rounded down to two decimals. If `samplePeakDb` is above 0, say the recording may be distorted.
- Audio fade in 0.3 s, fade out 1.5 s. Canvas 9:16, no filters, LUTs, effects or transitions.
- `setExportSettings` immediately before `export`: `HD`, `nineBySixteen`, `High`, `SDR`, 60.
- Path: `~/Movies/from_the_archives_<NNN>/from_the_archives_<NNN>.mp4`, adding `_v2`, `_v3` if it exists.
- Project name: `FROM THE ARCHIVES <NNN> - <artist> - <track>`.

## Check before export

`saveProject`, then `frameSheet` at `0.8, 2.5, 4, 10, E-0.3, E+1.2`.
Track visible at 0.8 s; three lines at 2.5 s; signature at 4 s; end card at `E+1.2` with bright sleeve and three centred lines; nothing wrapped or overlapping.
Then export, verify with `ffprobe` (1080x1920, length `D`), and report the path. Add a new episode to `episodes.md`. Never publish unless asked.

If `elements` disagrees with a rendered frame, `saveProject`, `closeProject`, `openProject`, then read again. Do not repeat an add.
