# AdaL Visual Style

A spec for generating still assets and animations for feature releases. The core stays constant so every release still reads as AdaL. Each release gets room to vary through one accent color and its own subject.

---

## Core idea

Digital data taking physical form. Clean structure and geometry colliding with tactile, imperfect texture. Advanced enough to feel impossible, grounded enough to feel real. The imperfection is what stops it looking like generic AI sci-fi.

---

## Color

**The constants, present in every frame:**

Background: `#0A0A0B`. Near-black, not pure `#000000`. Pure black crushes on phone screens and kills grain, and grain is the texture the look depends on.

Signature: `#FF5898`. Treated as an emissive light source, not a flat fill. It glows and bleeds and lights the area around it. Pink is always in the frame. It is the thing that says AdaL.

**The variable:**

Each feature release may bring one additional accent color. One, not several. The accent is where variety across releases lives. A research feature might bring a cool blue, a speed feature an electric orange. The accent supports the pink, it does not replace it.

Everything else stays white, grey, and black. Pink and off-black never leave. The accent is a guest.

---

## Texture

Nothing in the frame is perfectly smooth. This is what separates the look from a default AI render.

Halftone and dithering. Gradients become visible dot patterns where it suits the subject.

Film grain over the whole image, heaviest in the dark areas. The black is never clean.

Glow bleed on the light sources. Where a glowing element meets black, let it bloom slightly, like light on film.

---

## Light and physics

Light behaves the way real light behaves. This is the difference between looking advanced and looking fake.

A glowing element lights what is near it. If the pink glows, the surfaces and particles around it catch some of that pink. Nothing glows in a vacuum with no effect on its surroundings.

Light falls off with distance. Bright at the source, fading into the black.

Shadow and occlusion are real. Things in front block things behind. Depth is honest.

Reflections and bounce are subtle but present. A glowing subject over a surface leaves a faint reflection.

Motion obeys momentum. Things slow as they arrive and do not snap or teleport. Particles that scatter carry through and settle, they do not freeze mid-air.

---

## Subject and composition

One clear subject per frame, and something is happening to it. It resolves, it dissolves, or light moves through it.

Subjects can be rendered as point clouds, wireframes, particles, or halftone dots, showing the structure the thing is built from. They can also be more solid when the release calls for it. This is a choice per release, not a fixed rule.

Clean geometry where geometry appears. Circles, hexagons, topographic grids, precise rather than decorative.

Composition can be centered and monolithic, or off-center when the shot calls for it. Let the subject and the motion decide.

---

## Type

Display: Space Grotesk. White or `#FF5898`. Sentence case. Wide letter spacing.

Data and detail: a monospace, for anything that reads as code, coordinates, or CLI.

Type can carry a faint glow to match the imagery. It never gets so distressed that it is hard to read.

---

## Generation prompt starter

Swap the subject and set the accent per release:

A single [SUBJECT] on a near-black `#0A0A0B` background, rendered as a glowing point cloud of small dots. The subject is white with pink `#FF5898` light, plus [ACCENT COLOR] as a secondary glow. The pink glows as an emissive light source and lights the particles around it. Realistic light falloff into the dark. Heavy film grain over the whole image. Halftone dot texture. High contrast. Cinematic. The subject is [resolving out of / dissolving into] particles.

Negative prompt: no pure black background, no flat lighting, no more than two accent colors, no HUD, no crosshairs, no dashboard, no fake charts, no scanlines, no lens flare, no chrome, no clutter, no text, no floating objects with no light effect on their surroundings
