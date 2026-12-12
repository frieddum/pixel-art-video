# pixelvid API quick reference

The snippets below share a Python session. Run the setup first. The timeline
and soundtrack examples form a small movie. The drawing examples use a
separate canvas so you can try each operation before adding it to a scene.

```python
import os
import sys

scripts = os.environ.get("PIXELVID_DIR") or "~/.claude/skills/pixel-art-video/scripts"
sys.path.insert(0, os.path.expanduser(scripts))
from pixelvid import *
```

For drawing operations, a color can be a palette index (`8`), a name (`"red"`),
a hex string (`"#ff8800"`) or an RGB tuple (`(255, 136, 0)`). Make each frame
a function of time and use fixed seeds to render frames in any order.

## Movie timeline

```python
mv = Movie(w=320, h=180, fps=24, scale=4, pal="pico8", strict_palette=False)

@mv.scene(4.0, name="storm", fade_in=0.4, fade_out=0, fade_col="black")
def storm(c, x):
    c.clear("darkblue")
    rain(c, x.t, "lightgray", n=75)
    if 1 <= x.t < 1.15:
        c.fade(1 - (x.t - 1) / 0.15, "white")

def dawn(c, x):
    c.vgradient(0, c.h, ["pink", "orange", "yellow"])
    sea(c, 115, x.t, "blue", light="white")

mv.add(dawn, 3.0, name="dawn", fade_out=0.5)
dawn_start = mv.scene_start("dawn")
duration = mv.duration

@mv.overlay
def caption_bar(c, T):
    if T < 0.5:
        c.text("STORM", c.w // 2, 20, "white", align="center")

mv.subtitle("DAWN", dawn_start, duration - 0.5, col="white", bg="black",
            typing=True, cps=24, y=None)
mv.letterbox(bar=14, col="black", start=0, end=None)
mv.scanlines(0.18)
```

- `c` is the low-resolution `Canvas`. Creating a movie also sets the default
  palette for sprites.
- `x.t` measures seconds within the scene, `x.p` is progress from 0 to 1,
  `x.dur` is scene duration and `x.f` is the local frame number.
- `x.T` measures seconds from the start of the movie. Overlays receive this
  global time directly as `T`.
- Use `mv.add` to register scenes without a decorator, for example in a loop.
  Use `mv.scene_start` to synchronize sound. Scanlines are applied at output
  resolution.

## Sprites

```python
sprite = Sprite.from_ascii("""
..00..
.0880.
""", legend={"0": "black", "8": "red"})
left = sprite.flipped()
inverted = sprite.vflipped()
large = sprite.scaled(2)
outline = sprite.outlined("black")
shadow = sprite.silhouette("black")
blue = sprite.recolored({"red": "blue"})
compressed = sprite.squashed(0.2)
size = (sprite.w, sprite.h)

hero = humanoid(hair="brown", skin="peach", eye="black", coat="red",
                coat_shade="darkpurple", pants="darkgray", pants_back="black",
                boots="black", outline="black", hood=False)
t = 1.25
walking = anim_frame(hero["walk"], t, fps=8, loop=True)
blinking = anim_frame(hero["idle"], t, fps=6, loop=True)
hand_x, hand_y = hero["hand"]
```

Without a legend, `0–9` and `a–v` represent palette indices in base 32.
A dot or space is transparent. Positive values of `squashed` compress the
sprite vertically and negative ones stretch it. The walking cycle has four
frames. The idle cycle includes a blink. The hand anchor is relative to the
sprite's top-left corner.

Start with 8–16 pixels for props, 12–24 for characters and two to four
drawings per animation. Review the results on a contact sheet.

## Canvas drawing

```python
c = Canvas(mv.w, mv.h, mv.pal)
c.clear("darkblue")
c.vgradient(0, 110, ["darkblue", "purple", "pink"])
c.px(18, 12, "white")
c.rect(0, 110, 320, 70, "black", fill=True)
c.line(0, 110, 319, 110, "orange", width=1)
c.circ(212, 56, 14, "yellow", fill=True)
c.ellipse(212, 82, 16, 3, "pink")
points = [(14, 110), (33, 75), (53, 110)]
c.poly(points, "black")
c.blit(sprite, 70, 105, flip=False)
c.blit_center(walking, 148, 110, flip=False)
c.text("HOME", 160, 20, "white", align="center", scale=1, shadow="black", outline=None)

mask = c.mask_poly(points) | c.mask_circle(212, 56, 15) | c.mask_rect(70, 80, 8, 30)
c.dither_fill(mask, "yellow", 0.3)
c.dither_rect(0, 109, 320, 2, "yellow", 0.2)
c.glow(212, 56, 26, "yellow", strength=0.5)
c.night(amount=0.8, lights=[(212, 56, 26)])
c.tint_area(mask, factor=0.6, tint=(0, 0, 0), level=1)
c.reflect(110, t, amp=1)
c.fade(0.1, "white")
c.iris(160, 90, 150, "black")
c.shift(1, -1)
c.quantize()
```

Use `"left"`, `"center"` or `"right"` for text alignment. Dithering accepts a
level from 0 to 1 or a height-by-width array for a varying fill. Use it for
mist, glows, gradients and fades. Call `reflect` after drawing everything
above the waterline. Use `iris` to close the frame around a point, `shift`
for screen shake and `quantize` to map pixels to palette colors.

## Scenery and particles

Use the calls that fit the scene. The scroll value is a camera offset in pixels.

```python
stars(c, t, n=60, seed=1, cols=("white", "lightgray"), y_max=78)
moon(c, 220, 28, 12, "white", dark_col="darkblue", phase=0.3, halo=None)
clouds(c, t, "gray", shade="darkgray", highlight="white", n=5, seed=3,
       y0=10, y1=60, speed=4, size=(10, 26))
mountains(c, 100, 42, "purple", seed=0, scroll=t * 2, rim="pink")
hills(c, 112, 26, "darkpurple", seed=0, scroll=t * 3, rim=None)
city(c, 126, "black", win_col="yellow", seed=0, scroll=t * 5, t=t,
     min_h=15, max_h=60, lit=0.25)
sea(c, 126, t, "darkblue", light="blue", highlight="white", n=40)
tree(c, 60, 126, 28, "brown", "green", shade="darkgreen", kind="pine", t=t)
rain(c, t, "blue", n=120, speed=220, slant=0.25, length=5, splash=None, ground=None)
snow(c, t, cols=("white",), n=90, speed=18, drift=6)
fireflies(c, t, "yellow", glow_col="orange", n=14, box=(0, 60, 320, 72))
fire(c, 120, 126, t, w=8, h=14, cols=("white", "yellow", "orange", "red"))
embers(c, t, ("yellow", "orange"), n=25, box=None)
lightning(c, 48, 0, 99, col="white", seed=0)
dialog_box(c, "LOOK UP!", t=t, cps=25, name="KEEPER")
```

Mountain ridges tile seamlessly for parallax. Use `kind="round"` for a
round-canopied tree. The base of a campfire or torch flame is at the supplied
coordinates. Passing `t` to `dialog_box` reveals text character by character.

## Timing and animation

```python
progress = seg(t, 0, 2)
x = keys(t, [(0, 10), (2, 80), (3, 80)], ease=ease_in_out)
pos = keys(t, [(0, (10, 20)), (2, (80, 50))])
distance = lerp(10, 80, clamp(progress))
clock = stepped(t, 12)
swing = pingpong(t, 2.0)
color = ramp(["darkblue", "indigo", "lightgray", "white"], progress)
sparkle = hrand(7, int(t * 8))
letters = typewriter("HELLO", t, 12)
caption = wrap_text("A LONGER CAPTION", 90)
pixels = text_width(caption, scale=1)
```

`seg` maps a time interval to 0–1. Use `ease_in`, `ease_out`, `ease_in_out`,
`ease_back` or `bounce` for keyframe interpolation. Use `stepped` to update
at a lower frame rate and `hrand` for a repeatable value between 0 and 1.

## Chiptune music and sound effects

```python
song = Song(bpm=100, steps_per_beat=4)
song.track("C4 - E4 - G4 - . . | A4+C5+E5 - - -",
           wave="square", duty=0.25, vol=0.15, octave=0,
           adsr=(0.005, 0.08, 0.6, 0.04), vibrato=0.006,
           start=0, end=None, loop=True, cutoff=None)
song.drums("k . h . s . h . k k h . s . h o", vol=0.3)
song.sfx("thunder", at=mv.scene_start("storm") + 1.0, vol=0.4)
song.ambience("rain", vol=0.1, start=0, end=None, fade=1)
```

With four steps per beat, one step is a sixteenth note. A 4/4 bar spans
16 steps, or 240 divided by the tempo in bpm, in seconds.

- Write pitches as `C4`, `C#5` or `Eb3`. Use `-` to sustain a note, `.` for
  a rest, `C4+E4+G4` for an arpeggiated chord and `|` to mark bars.
- Choose `square`, `triangle`, `saw`, `sine` or `noise`. Try a square-wave
  melody at 0.12–0.18 volume with a duty cycle of 0.125, 0.25 or 0.5.
- For bass, try a triangle wave at 0.25–0.35. For harmony, try square-wave
  arpeggios at 0.04–0.07 with `cutoff=2500`.
- Drum tokens are `k` for kick, `s` for snare, `h` for closed hi-hat and
  `o` for open hi-hat. Try a volume of 0.2–0.35.
- Effects include `blip`, `select`, `jump`, `coin`, `powerup`, `hit`, `hurt`,
  `step`, `explosion`, `thunder`, `whoosh`, `laser`, `door`, `chime` and `heartbeat`.
- Ambient tracks include `rain`, `wind`, `sea`, `hum` and `crowd`.
- Patterns loop by default. The soundtrack normally fades over the final
  1.5 seconds.

For a sad theme, try Am–F–C–G. For a heroic theme, use C–G–Am–F at
130–150 bpm. Try Dm–B♭–Gm–A for mystery or arpeggiate Cmaj7–Am7–Dm7–G7 at
70–85 bpm for warmth. A low sustained note and `heartbeat` build tension.

## Preview and export

```python
mv.stills([1.5, 3.0, 5.2], "sheet.png", cols=3)
mv.still(1.5, "frame.png")
mv.render("out.mp4", audio=song, crf=16)
mv.render("out.gif")
song.save_wav("score.wav", duration)
```

MP4 rendering already handles the audio. Save a separate WAV only if needed.
For a command-line script, replace the export block with the standard entry
point. Pass a `Song` or a zero-argument function that returns one.

```python
if __name__ == "__main__":
    main(mv, audio=song)
```

The available modes are `preview`, `stills 1,5,6`, `render`, `gif` and `wav`.
An optional output directory comes last.

## Color names

Each palette has its own names. Inspect `PALETTES["endesga32"].names` to
see one set. Common color names include `black`, `white`, `gray`, `darkgray`,
`lightgray`, `red`, `orange`, `yellow`, `gold`, `green`, `darkgreen`, `blue`,
`darkblue`, `navy`, `sky`, `cyan`, `purple`, `pink`, `magenta`, `brown`, `peach`,
`skin`, `sand` and `cream`. When a common name is missing, the drawing helpers
choose the nearest available color. For precise control, pass a name or index
from the chosen palette.
