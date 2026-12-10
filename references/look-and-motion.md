# The look and the motion

The exact choices both apps share. A new app should feel like part of the same family without being a copy: the owner asked for "not similar design, but the vibe and theme".

## Contents

- Colour
- Type
- Panels and light
- Motion
- Sound
- What "latest" means in practice
- What to avoid

## Colour

The base is a plum-tinted night. It is never neutral black or grey.

| Role | Vertex | DownBeat | Note |
| --- | --- | --- | --- |
| Background | `#15121c` | `#120f18` | DownBeat is a shade deeper: "a room with the lights off" |
| Raised surface | `#2b233d` | `#1b1724`, `#2a2238` | |
| Line | `#3a3150` | `#352d48` | |
| Text | `#f3effb` | `#f4f0fb` | |
| Quiet text | `#a69dbc` | `#a097b6` | |
| Lilac | `#b4a5ff` | `#b4a5ff` | The resting accent |
| Rose | `#ff4f7b` | `#ff4f7b` | Warm accent |
| Focus orange | `#ffa24a` | `#ffa24a` | The 3D editor's selection colour |

Rules:

- **Orange means focus.** Whatever is selected, playing or under the keyboard. It is the outline colour for `:focus-visible` in both apps. Do not use it for decoration.
- **The accent comes from the content.** Vertex sets `--accent` from the object of the day. DownBeat sets `--glow` from the dominant colour of the photo on screen, every frame. Pick the accent from what the app is showing, so the interface changes colour with its content.
- **A new app gets its own shade** of the same night and its own content-driven accent. Keep lilac, rose and orange as the family.

## Type

- Body: **Figtree** (variable), 15px, line height 1.45.
- Display: a characterful variable font, one per app. Vertex uses **Gabarito**, DownBeat uses **Bricolage Grotesque**. Pick a new one for a new app.
- Bundle the fonts with the app so it works offline.
- Numbers that change (time, counts, coordinates) should not jump: use tabular figures.

## Panels and light

- **Glass that needs no blur.** Panels are a faint white gradient over a half-clear dark fill, with a one-pixel light inner edge and a deep soft shadow. The light behind them is already soft, so nothing is blurred on top, which keeps it cheap.
- **Large radii.** About 18 to 22px on panels and the hero.
- **The room is lit by the content.** DownBeat draws the current frame onto a 40 by 24 pixel canvas, stretched across the window, so the whole window takes the picture's light. A glow in the photo's colour sits behind the stage.
- **Darker where things are read.** A gradient darkens the lower part of the window, where the controls are.

## Motion

- **One easing for presses and arrivals:** `cubic-bezier(0.23, 1, 0.32, 1)`, a strong ease-out. Fast start, soft landing.
- **Every press answers.** Buttons scale to 0.95 while held, over about 140ms.
- **Motion is tied to an event.** DownBeat sets a `--kick` value from 1 to 0 on every hit in the music, and the glow, the logo dot and the ambient light all read it. Vertex sends shards flying into the object when a task is done, and lights the wires along the route when a feature is built. If nothing happened, nothing moves.
- **Calm passages stay calm.** Where the music has no hits, DownBeat fades instead of cutting and nothing pulses. Do not animate to fill silence.
- **Fast passages must not strobe.** When events come quickly, shrink the effect per event.
- **Layout changes are animated** with view transitions, so the user sees where each part went.
- **Things wake near the pointer.** Vertex's version mark brightens as the pointer comes close. DownBeat's photo lane swells under the pointer and lifts a larger copy of the photo.
- **Respect reduced motion.** Both apps turn off the moving parts when the system asks.
- **Stay smooth.** Animate transform and opacity. Cap drawing at the screen's rate. Stop drawing when the window is hidden.

## Sound

Vertex has sound, made in code with no audio files: a sound on add, on tick-off, when shards land, and a steady sound that belongs to the object when it is full. One key mutes it. Sound is part of "amazing" where it fits the app. In tests, mute before playing so nothing comes out of the owner's speakers.

## What "latest" means in practice

Use what the platform can do now, when it earns its place:

- View transitions for layout changes
- `@property` so a colour can fade from one value to the next
- Container queries and `dvh` units
- Variable fonts
- Canvas and WebGL for the hero, Web Audio for sound, WebCodecs for video
- A Web Worker for anything heavy, so the screen never freezes

Check each one works in the desktop shell on both Windows and Mac. Where one platform lacks something, detect it and do the work another way, as DownBeat does for canvas blur and AAC sound on the Mac.

## What to avoid

- Neutral grey or pure black backgrounds
- A grid of stat cards, a sidebar of sections, a top bar of menus
- Gradients and glows that mean nothing
- Many accent colours at once
- Icons alone where a word is clearer, and words where the thing itself could show it
- Anything that looks like a template or a UI kit
