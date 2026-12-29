# From the Archives skills

Claude Code skills that turn a video of a vinyl record into a 9:16 video for Instagram and TikTok. They use the same layout every time.

| Skill | Output |
| --- | --- |
| `from-the-archives-single-reel` | One Reel for one record |
| `from-the-archives-video-carousel` | A set of 12 s slides for one Instagram carousel (not yet tested) |

## Requirements

- Claude Code on macOS.
- The Instagram Edits app with its MCP server connected.
- `ffmpeg`.

## Install

Clone the repository and start Claude Code in its folder:

```bash
git clone https://github.com/lorenzoceglia/from-the-archives-skills.git
cd from-the-archives-skills
claude
```

## Use

Run `/from-the-archives-single-reel` and fill in the record data:

```text
video:    <file or folder>
track:    <title, with remix>
artist:   <name>
release:  <EP title>
label:    <name>
catalog:  <number>
year:     <yyyy>
sleeve:   <URL or file>
```

`video`, `track` and `artist` are required. The clip must be at least 15 s long.

The skills keep episode numbers in a local `episodes.md` file, which is not part of the repository.
