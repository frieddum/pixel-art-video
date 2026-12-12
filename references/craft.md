# Pixel art for video

## Resolution and scaling

Draw on a small canvas and enlarge it by an **integer factor** using
nearest-neighbor sampling. An even factor keeps the edges of each source
pixel aligned with the 2×2 chroma blocks in H.264 video encoded as YUV 4:2:0.
That helps prevent color bleeding along sharp edges.

| Canvas | Scale | Output | Best fit |
|---|---|---|---|
| 320×180 | 4 or 6 | 1280×720 or 1920×1080 | Default 16-bit look |
| 256×144 | 5 | 1280×720 | Chunkier 8-bit pixels. The odd scale is an acceptable compromise. |
| 480×270 | 4 | 1920×1080 | More detail and smaller pixels |
| 180×320 | 6 | 1080×1920 | Vertical Shorts, Reels or TikTok |
| 128×128 | 6 | 768×768 | Square frame with a PICO-8 feel |

## Palette

- Pick one palette for the entire film. If you also use custom RGB values,
  `Movie(strict_palette=True)` maps the finished frame to the palette.
- Try `pico8` for bright, versatile colors, `sweetie16` for a softer modern
  look and `endesga32` for detailed scenes. Use `slso8` for warm sunsets,
  `nyx8` for a melancholy night or `gameboy` for four shades of retro green.
- Shift shadows toward blue or violet and highlights toward yellow.
  Use the `tint` parameter of `night()` or `tint_area()` to guide the shift.
- Build skies with dithered bands of color using `vgradient`.

## Composition and depth

Use three or four layers. The sky and celestial objects sit farthest away.
Move mountains and city silhouettes at about 0.2–0.4 times the camera speed.
The ground and characters move at full speed. Passing drops, leaves and
silhouettes near the edge can move at 1.2–1.5 times camera speed.

Lower contrast and shift distant colors toward the sky. Give nearby objects
darker shadows and stronger contrast. Try the horizon one third of the way
down and place the character on a vertical third.

For parallax, start with `mountains(..., scroll=cam_x*0.2)` and
`city(..., scroll=cam_x*0.5)`.

## Readability

- In a wide shot, aim for a character at least 16–24 pixels tall and a main
  prop at least 30 pixels across. Try `sprite.scaled(2)` if either looks too
  small. Cut to a separate scene at `sprite.scaled(3)` for a close-up.
- Separate a sprite from the background with `sprite.outlined("black")`.
- Try `sprite.silhouette("black")`. Can you recognize the character by shape
  alone?
- Check the contrast in brightness. A pale character needs a darker backdrop.

## Motion

- Export at 24 fps and cycle sprite drawings at 6–12 fps with
  `anim_frame(frames, t, fps=8)`. The camera and objects can move smoothly.
  The engine rounds screen positions to whole pixels.
- Use four walk frames, alternating contact and passing poses for each foot.
  To avoid foot sliding, start with a travel speed in pixels per second of
  about half the step length in pixels times the animation frame rate.
- Show a crouch before a jump. Squash and stretch on impact. Let hair, a
  cloak or a lantern trail the body by a frame. Shape the timing with
  `ease_out`, `ease_back` and `keys`.
- Keep a window flickering, smoke drifting or a character blinking. One
  second of complete stillness can look like stalled playback.
- Draw intermediate poses by hand for rotations and size changes. Use integer
  scaling such as `scaled(2)` on a cut.

## Light and atmosphere

- Place a lantern, a lit window or a campfire inside
  `night(amount, lights=[(x, y, r)])`.
- Add a dithered halo with `glow(x, y, r, col, strength)`. Start at 0.25–0.5.
  Higher values can introduce distracting noise.
- For a beam or patch of fog, use `dither_fill(mask_poly(...), col, 0.3)`.
- Flash `fade(k, "white")` for 2–6 frames and add a camera shake with
  `shift()` timed to a sound effect.
- Draw everything above the waterline before calling `reflect(y_line, t)`.
- On a bright background, give particles a dark outline and a contrasting
  fill. Try 2×2 pixels for fireworks against a blue sky.
- For weather and particles, use `rain`, `snow`, `fireflies`, `embers`,
  `fire`, `clouds` and `lightning`.

## Editing and transitions

- Cut on action. Start with scenes lasting 3–7 seconds.
- Set `fade_in` and `fade_out` on a scene to get a retro dithered dissolve.
- Close an iris around the character with `iris(cx, cy, r)`.
- Reveal text or an object by stepping through a palette with
  `ramp(["darkblue", "indigo", "lightgray", "white"], k)`.
- Add cinematic bars with `mv.letterbox(14)`.

## Common pitfalls

Avoid anti-aliasing, blur, fractional scaling and arbitrary sprite rotations.
Check for stray colors and smooth gradients outside the palette. If a slow
move jitters as it crosses pixel boundaries, try `stepped(t, 12)` or increase
the speed. Keep dithering local to the light, gradient or transition.
Dithering an entire frame too heavily can obscure the subject.

## Review every contact sheet

1. Can you recognize the subject at thumbnail size?
2. Does each scene change the lighting, framing or color?
3. Does anything freeze unintentionally?
4. Is every title and caption legible, within the frame and clear of important
   action? Would a shadow or outline help?
5. Are there stray pixels, heavy dithering or exposed edges after `shift()`?
6. Do the opening and closing colors convey the emotional arc?
7. Does the climax have the strongest light or contrast?
