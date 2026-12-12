# Story ideas for pixel-art videos

Build the short around **one feeling the viewer can see and hear**. With a
small cast, a few pixels and little time, one decisive action and a memorable
last image can carry the whole story.

## Contents

1. Choose a format
2. Turn a starting idea into a shot list
3. Match the structure to the duration
4. Mix and match story ideas
5. Tell the story without dialogue
6. Check for common problems
7. Present the plan

## 1. Choose a format

| Format | Duration | Scenes | What fits |
|---|---|---|---|
| Loop, lo-fi backdrop or live wallpaper | 4–20 s | 1 | Sustain a mood with repeating movements. The last frame should flow into the first. |
| Micro-story | 15–40 s | 3–5 | One event and its consequence. A good fit for Shorts or Reels. |
| Short film | 45–120 s | 6–12 | A full arc from desire through obstacle and choice to change. |
| Trailer or intro | 10–30 s | 4–8 brief shots | Give a glimpse of the world. Build to the title reveal. |

For a vertical 9:16 clip on Shorts, Reels or TikTok, make the character larger,
center one point of interest, catch the eye in the first 1–2 seconds and keep
text away from the edges.

## 2. Turn a starting idea into a shot list

1. **Start small.** A word, a mood, a place or “a cat in the rain” is enough.
   If the user has no starting idea and wants to choose, offer three ideas
   in different genres or moods. If they leave the choice to you, pick one.
2. **Write a one-sentence logline.** Give the character a goal, put something
   in the way and show how their response changes the outcome. For example,
   “When a storm puts out the lighthouse lamp, the old keeper climbs the tower
   with a lantern to save a boat from the rocks.”
3. **Choose the defining image.** Which frame would you use for the thumbnail?
   In *Lighthouse*, the keeper raises the lantern and the beacon flares back
   to life. Every earlier shot builds toward that moment.
4. **Plan the colors.** Shift from cool to warm for hope, warm to cool for
   loss, or monochrome to full color for an awakening.
5. **Map the beats.** Use the timing guide below. Each scene should change
   the light, a character's position or state, the weather or something else
   the audience can see. Cut scenes that leave everything unchanged.
6. **List the shots.** For each one, record the scene, duration, visible
   action, framing (wide, medium or close), movement, sound and transition.
   Use this list to write the scene functions.
7. **Plan the sound.** Thunder, footsteps, a click or a pause before the
   climax can tell part of the story. Try shifting the melody into a major
   key as the ending lands.

## 3. Match the structure to the duration

### Loop, one scene lasting 8–16 seconds

Give the background three to five motions with different periods. Each period
should divide the loop duration evenly. Try rain, a flickering window, steam
above a cup, a character blinking or passing clouds. Add a small event once
per cycle, such as a cat flicking an ear or a bird flying past.

### Micro-story, five beats in 20–30 seconds

| Beat | Portion | Aim |
|---|---|---|
| Hook | 0–10% | Start with an unusual image or movement. The title can appear here. |
| Setup | 10–35% | Establish the world and what the character cares about. |
| Turn | 35–55% | Something breaks or appears. Change the light or sound abruptly. |
| Climax | 55–80% | Show the character taking action in the brightest shot. |
| Payoff | 80–100% | Let a quiet image answer the opening. Optionally add the title or “THE END.” |

### Short film, 60–90 seconds

Give the character a failed attempt before the climax. Try three attempts in
which the first fails, the second nearly works and the third succeeds. Show
what the character had to give up to win.

## 4. Mix and match story ideas

Choose an item from each column. Ask which single image the viewer will
remember.

| Character | Setting | Catalyst | Ending |
|---|---|---|---|
| Lighthouse keeper | Lighthouse in a storm | The light goes out | The light returns in a different form |
| Tiny robot | Junkyard under the stars | A seed, letter or stray puppy turns up | The robot gives the discovery away |
| Cat | City rooftop at night | A star falls | The cat falls asleep beside it |
| Elderly gardener | Garden on an asteroid | The first snow falls | The garden blooms in winter |
| Frog courier | Neon city in the rain | One parcel remains | The parcel is addressed to the courier |
| Knight without armor | Pixel forest | The dragon turns out to be a child | They swap roles |
| Ghost | Empty house | A family moves in | The ghost learns to make itself seen |
| Fisher | Frozen lake | Something shines beneath a hole in the ice | The fisher lets the catch go |
| Airship pilot | Above the clouds | Fuel runs out | The airship lands on a whale |
| Girl with a flashlight | Basement or cave | The shadows come alive | The shadows become her friends |
| Snowman | Courtyard in spring | The sun comes out | The melting snow feeds a stream and a flower |
| Last pixel | Old console screen | Someone switches off the power | The picture shrinks to a dot and fades |

### Match the palette and music to the mood

| Genre or mood | Palette | Music |
|---|---|---|
| Cozy lo-fi | `sweetie16` or `slso8` | 70–85 bpm, major sevenths and arpeggios. Omit drums or add soft hi-hats (`h`). |
| Melancholy night | `nyx8` or dark `pico8` colors | 70–90 bpm, Am–F–C–G in a minor key, triangle-wave bass |
| Adventure | `endesga32` or `pico8` | 130–150 bpm, C–G–Am–F, 12.5% square-wave duty cycle, kick and snare (`k` and `s`) |
| Horror or mystery | `nyx8` or `gameboy` | 60–80 bpm, sustained low notes, `heartbeat` and silence |
| Retro game or comedy | `pico8` or `gameboy` | 140–170 bpm, quick arpeggios, `jump` and `coin` effects |
| Science fiction | Cyan and magenta in `endesga32` | 100–120 bpm, sawtooth arpeggios, `hum` ambience |

For a twist, pull back to reveal the huge object is tiny. Reveal that a
monster is a friend's shadow, swap the characters' roles, return to a changed
version of the opening image or let the hero pay a price for success.

## 5. Tell the story without dialogue

- **Test the silhouette.** On a 320×180 canvas a face may span only 2–4 pixels.
  Convey emotion through posture, movement and light. For a facial reaction,
  cut to a close-up using `sprite.scaled(3)`.
- **Let light signal change.** A lamp going out or flicking on reads instantly.
  Try `night()` with light sources, `glow()` and flashes of `fade(k, "white")`.
- **Play with scale.** A tiny figure in a vast landscape suggests solitude or
  a long journey.
- **Use color to show the arc.** In a story, let the final scene's colors
  differ from the opening palette.
- **Show cause and effect together.** Keep both visible in one shot.
- **Repeat with a difference.** Revisit the opening composition after the
  character has changed it.
- **Let sound lead.** Try starting an effect 2–4 frames before the visible event.
- **Keep text short.** A title, one or two captions and “THE END” are plenty.
  The font uses 7-pixel uppercase letters. Aim for at most 40 characters per
  line on a 320-pixel canvas at scale 1. Check scaled text with `text_width`.

### When a game is the reference

If the user mentions a game such as Mario, Zelda or Tetris, build on familiar
genre conventions. Platforms, bonus blocks, coins, a score display, a
“WORLD 1-1” card or a finish flag can establish the setting. Create original
characters, sprites and music. In `examples/super_pixel.py` the runner fails,
loses a life, finds a power-up on the second attempt and wins.

## 6. Check for common problems

- Keep micro-stories to one or two characters.
- Show the key event on screen. Avoid explaining it with captions.
- Outside a loop, trim shots that go 6–8 seconds without a change.
- Check whether a subject smaller than about 20 pixels still reads in a wide shot.
- Leave 3–6 seconds of quiet after the climax.
- Simplify elaborate fights, dances or facial acting. Use weather, light,
  props and actions such as walking, lifting, looking or falling.

## 7. Present the plan

Keep the story pitch brief. A plan for a 30-second clip might look like this.

```markdown
TITLE — One-sentence logline.
30 seconds, 16:9, pico8 palette, a minor-key theme at 84 bpm and rain.
Key image — [Describe the defining frame.]

| # | Scene | Duration | Framing and action | Movement | Sound |
|---|---|---|---|---|---|
```

If the user wants the finished video right away, proceed without waiting for
approval and include the story with the finished clip.
