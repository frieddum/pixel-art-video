# pixel-art-video — a Claude skill for making pixel-art videos with code

Claude can develop a story and turn it into a pixel-art video using Python.
The bundled engine draws each frame and synthesizes 8-bit music and sound
effects. Export an MP4 with sound or a silent animated GIF.

## Prompts to try

- "make a pixel-art cartoon about a cat on a rooftop"
- "come up with a story and make a 30-second video in the style of old games"
- "a vertical Shorts clip: a robot finds a flower in a junkyard"
- "a lofi loop: a cozy room, rain outside the window"

| Lighthouse (27 s) | Star (23 s) | Super Pixel (36 s) |
|---|---|---|
| ![Lighthouse storyboard](previews/lighthouse_preview.png) | ![Star storyboard](previews/star_cat_preview.png) | ![Super Pixel storyboard](previews/super_pixel_preview.png) |

## What's inside

```
pixel-art-video/
├── SKILL.md              instructions for Claude: story → code → frame review → video
├── scripts/pixelvid.py   the engine: palettes, pixel font (Latin + Cyrillic),
│                         sprites from ASCII art, a walking character, rain/snow/fire/clouds,
│                         light and night, reflections, transitions, subtitles, scene timeline,
│                         chiptune synth (melody, bass, chords, drums, 15 sound effects)
├── references/
│   ├── story.md          how to invent stories: formats, beats, idea generator
│   ├── craft.md          pixel-art rules for video + review checklist
│   └── api.md            engine cheat sheet and music notation
├── examples/             template.py + three finished films (sources of the clips above)
└── previews/             preview images of the examples
```

## Installation

Use Python 3.10 or later and install the dependencies.

```bash
pip install pillow numpy imageio imageio-ffmpeg scipy
```

`imageio-ffmpeg` bundles FFmpeg. SciPy is optional.

- **Claude Code:** unzip so that you get `~/.claude/skills/pixel-art-video/SKILL.md`
  (on Windows: `C:\Users\<name>\.claude\skills\pixel-art-video\SKILL.md`),
  then start a new session.
- **Claude.ai / Claude Desktop:** upload the zip in Settings, under Skills
  (code execution must be enabled).

If the skill lives somewhere other than `~/.claude/skills/`, point the engine path to it
with the environment variable `PIXELVID_DIR=<path>/pixel-art-video/scripts`.
Claude can also fix the path in `film.py` itself.

## Running the examples without Claude

```bash
cd pixel-art-video/examples
python lighthouse.py preview out      # contact sheet of frames for review
python lighthouse.py render out       # 1280×720 MP4 with sound
python super_pixel.py gif out         # GIF
```

Use `preview` for a 12-frame contact sheet, `stills 1.5,7,12` to choose timestamps,
`render` for MP4, `gif` for animation or `wav` for the soundtrack alone.

## Credits

Palettes from [Lospec](https://lospec.com/palette-list): PICO-8 (Lexaloffle),
Sweetie 16 (GrafxKid), Endesga 32 (ENDESGA), SLSO8, NYX8, and the classic Game Boy palette.
The characters, graphics and music in *Super Pixel* were created for this original
platformer short.

## License

The [MIT license](LICENSE) permits use, modification and sharing, including
commercially. Keep the copyright and permission notices with the software.
