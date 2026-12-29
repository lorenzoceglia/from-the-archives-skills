---
name: from-the-archives-video-carousel
description: Create a set of 12 s FROM THE ARCHIVES video slides for one Instagram carousel, each using the same layout as the single reel (soft band, bottom-left text, sleeve end card), through the Instagram Edits MCP tools.
---

# FROM THE ARCHIVES: Video Carousel

One video per slide, one project per slide. Read `../from-the-archives-single-reel/SKILL.md` first and follow it exactly: input fields, assets, layers, text table, fades, check, volume rule and export settings. Only the points below differ.

## Input

The number of slides and their order, then one input block of the single reel per slide. Ask only for what is missing.

## Length

Every slide is exactly 12 s: `D` = 12, so `E` = 9. Trim the end of longer clips. Ask if a clip is shorter than 12 s (this replaces the reel's 15 s minimum).

Start times are the same as the reel. Every formula using `D` or `E` uses these values.

## Differences

- Audio fade out 0.8 s.
- Signature (both the top one and the end card one): `FROM THE ARCHIVES / <NNN>` if the slides are numbered episodes. Otherwise `FROM THE ARCHIVES / SELECTION <NNN>`, the same on every slide, with the number taken from `episodes.md` (add a selection row there).
- No cover slide unless the user asks. No transitions between slides.

## Export

`~/Movies/from_the_archives_sel_<NNN>/slide_01.mp4`, `slide_02.mp4`, and so on. Keep each slide's assets in its own subfolder `slide_01/`, `slide_02/`.
Edits does not assemble or publish carousels, so tell the user to upload the files in order.
