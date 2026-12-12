---
name: pixel-art-video
description: Create pixel-art videos, looping GIFs and short films in Python, from an initial story idea to a finished clip. Use this skill for 8-bit, 16-bit, retro, PICO-8 or Game Boy-style animation, lo-fi backgrounds, animated intros, Shorts, Reels and TikTok videos. It also covers story development for these formats. The bundled engine draws ASCII sprites, walking characters, weather, lighting and water effects, supports Latin and Cyrillic text, and synthesizes chiptune music and sound effects for MP4. Trigger on requests like “make a pixel cartoon about a cat” or “invent a story for a retro animation,” even when the user never mentions code or skills.
---

# Make a pixel-art video

Draw each frame on a small canvas, usually 320×180 pixels. Work in one palette,
scale up by an integer factor with nearest-neighbor sampling, then encode the
frames with a synthesized soundtrack. Each frame depends on its timestamp and
the scene's fixed seeds, so you can inspect any moment before rendering.

## Find the files

Resolve these paths from the directory containing `SKILL.md`. In Claude Code,
the default location is `~/.claude/skills/pixel-art-video/`.

- Import the engine from `scripts/pixelvid.py`.
- Copy `examples/template.py` to start a new film.
- Study `examples/lighthouse.py` for a 27-second story with a storm, a keeper
  carrying a lantern, moving water, dawn light, music and sound cues.
- See `examples/star_cat.py` for a 23-second rooftop story in `sweetie16`.
  Watch how the cat squashes and stretches on each jump, its tail follows the
  body, and the city recedes in layers behind it. The soundtrack is lo-fi.
- See `examples/super_pixel.py` for a 36-second side-scrolling platformer story
  with jump arcs, blocks, enemies, a power-up, a score display, a flag,
  fireworks and original game music.
- Read `references/story.md` to invent or refine a story. It covers formats,
  story beats, idea prompts and visual storytelling.
- Use `references/craft.md` for pixel-art techniques and the preview checklist.
- Look up drawing calls, timing and music notation in `references/api.md`.

## Check the environment

Run this once in the Python environment you plan to use.

```bash
python -c "import PIL, numpy, imageio_ffmpeg; print('ok')"
```

If a dependency is missing, run `pip install pillow numpy imageio imageio-ffmpeg scipy`.
The `imageio-ffmpeg` package bundles FFmpeg. SciPy is optional.

## Make the film

### 1. Plan the story

Read `references/story.md`. Choose the format, running time and aspect ratio
(16:9 or 9:16). A mood loop, a one-event story and a short film each need
a different number of scenes.

If the brief gives you only a topic, develop a one-sentence logline, a defining
image, a color progression and the story beats. Do the same for an open brief.
If the user wants a choice, offer three short alternatives. Otherwise, choose
the strongest idea and present it with the result.

Make a scene table with duration, framing, visible action, movement and sound.
Limit the cast to one or two characters. Show what changes through lighting,
weather, props and clear actions. Subtle facial acting and complicated fights
are hard to read at this scale.

### 2. Set up the project

Use the user's project directory if specified. Otherwise create
`~/pixel-films/<slug>/`. Copy `examples/template.py` there as `film.py`.

The template looks for the engine in `PIXELVID_DIR`, then in
`~/.claude/skills/pixel-art-video/scripts`. For a different installation, set
`PIXELVID_DIR` to its `scripts` directory or adjust `sys.path.insert` in
`film.py`. Record the logline and scene beats in the opening docstring so the
next edit has a clear starting point.

### 3. Draw the scenes

Each scene is a function `(c, x)`. Use `x.t` for the time in seconds since
that scene began. Draw the sky first, then the distant scenery, middle ground,
terrain, characters and props. Add weather and particles, apply `night` and
`glow`, then draw the text.

Build custom sprites with `Sprite.from_ascii`. Use the engine's scenery,
particles, `humanoid`, `keys` and `seg` to keep motion and timing consistent.
The drawing helpers handle pixel alignment, dithering and palette shading.
Fixed seeds and time-based animation let you render individual frames out of
order. See `references/api.md` and `examples/lighthouse.py`.

### 4. Review stills before rendering

Always make a contact sheet first. In the commands below, `out` is the output
directory. The first command samples 12 moments, the second selects exact times.

```bash
python film.py preview out
python film.py stills 3.5,7.2,9 out
```

Open the PNGs with an image viewer or the Read tool. Follow the checklist in
`references/craft.md`. Check the focal point, changes between scenes, motion,
text margins, dithering and the contrast of the climax. Fix problems and
review again. Two or three passes are common.

If the subject disappears at thumbnail size, try `sprite.scaled(2)` or
`sprite.scaled(3)`. If the foreground blends into the background, lighten
distant layers, darken near ones and add a bright rim to the foreground edge.

### 5. Score the action

Build a `Song` in `soundtrack()`. Start with a square-wave melody, triangle
bass and arpeggiated chords. Add drums as the genre suggests, then a layer of
rain, wind or sea sounds. Time effects to `mv.scene_start(...)`. Use the mood
table in `references/story.md` and the notation in `references/api.md`.

Include sound in the MP4. GIFs are silent.

### 6. Render

```bash
python film.py render out   # H.264 video with AAC audio
python film.py gif out      # silent GIF, if requested
```

For 1080p, use `scale=6` on a 320×180 canvas. For vertical 1080×1920 video,
use `Movie(180, 320, scale=6)`. A 27-second film at 720p took about 15 seconds
in the original test. Rendering time depends on the machine and the scene.

### 7. Deliver the result

Share the title, a one-sentence logline, a short scene table, the finished
video and its preview. Include the output paths. If `SendUserFile` is available,
use it to deliver the requested video and contact sheet. Suggest relevant
variations such as a longer cut, a vertical version, an alternate ending,
another palette or custom sprites.

## Keep the style consistent

- Use palette colors, hard pixel edges and integer scaling.
- Use dithering for translucent effects, lighting and gradients.
- Animate sprites at 6–12 fps within a 24 fps video.
- Keep something moving, even if it's only rain, stars or a flickering window.
- Cut to a separate close-up scene with a sprite scaled by 2 or 3.
- Give each story scene a visible change. Let the final colors reflect the
  journey. In a seamless loop, return to the opening state.

## Troubleshooting

- For `ModuleNotFoundError`, check the installed packages and the engine path.
- Some Windows consoles fail on Cyrillic output. Keep diagnostic messages
  ASCII-only there. Cyrillic still renders in the film's pixel font.
- An unsupported character appears as `?`. The font includes uppercase Latin
  and Cyrillic letters, digits and basic punctuation. It converts lowercase
  letters to uppercase automatically.
- If the engine lacks a drawing operation, implement it in `film.py` using
  `Canvas`. Read and write the NumPy array with `c.arr()` and `c.put(a)`.
  For a reusable engine addition, update both `scripts/pixelvid.py` and
  `references/api.md`.
