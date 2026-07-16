# AdaL Visual Style

A spec for generating still animations for feature releases. The core stays constant so every release still reads as AdaL. Each release gets room to vary through one accent color and its own subject.

---

## Core idea

Digital data taking physical form. Clean structure and geometry colliding with tactile, imperfect texture. Futuristic and minimal, advanced. The imperfection is what stops it looking like generic AI sci-fi.

---

## Color

**The constants, present in every frame:**

Unless specifically told otherwise, background: `#0A0A0B`. Near-black, not pure `#000000`. 

Signature: `#FF5898`. Treated as an emissive light source, not a flat fill. It glows and bleeds and lights the area around it. Pink #FF5898 is always in the frame. It is the brand accent color.

**The variable:**

Each feature release may bring one additional accent color. One, not several. The accent is where variety across releases lives. A research feature might bring a cool blue, a speed feature an electric orange. The accent supports the pink, it does not replace it.

Everything else stays white, grey, and black. Pink and off-black never leave. The accent is a guest.

---

## Texture

Nothing in the frame is perfectly smooth. This is what separates the look from a default AI render.

Halftone and dithering. Gradients become visible dot patterns where it suits the subject.

light film grain over the whole image, heaviest in the dark areas. The black is never clean.

Glow bleed on the light sources. Where a glowing element meets black, let it bloom slightly, like light on film.

---

## Light and physics

Light behaves the way real light behaves. This is the difference between looking advanced and looking fake.

A glowing element lights what is near it. If the pink glows, the surfaces and particles around it catch some of that pink. Nothing glows in a vacuum with no effect on its surroundings. Follow laws of physics. 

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
Text should be made after the main asset render

Display: Manrope font or space grotesk. White or gray. 

Data and detail: a monospace, for anything that reads as code, coordinates, or CLI.
