
# Coded Paintings 🎨

I created these 3D coded paintings just for fun, and learnt something new along the way. There are no image files or 3D models behind the water lilies: every shape and colour is calculated by code.

I first worked through a small lab to understand the basics, and then created my paintings.

## The paintings

| Painting | About |
|---|---|
| [Water Lilies](water-lilies.html) | A living 3D pond where water lilies bloom on dark, rippling water. |
| [Mother Bird](mother_bird%20.html) | A coded painting of a mother bird. |
| [Ocean Whales](ocean_whales.html) | A coded painting of whales in the ocean. |
| [Origami Dragon](origami_dragon.html) | A coded animation of an  origami dragon in origami world. |

## How to see them

1. Download this repository (**Code → Download ZIP**, then unzip it) or clone it.
2. Double-click any `.html` file to open it in a modern browser such as Chrome, Edge or Firefox.

Clicking a file on GitHub shows only its code, so open it in a browser to see the painting.

In **Water Lilies** you can:

- Drag to turn the pond
- Scroll or pinch to zoom
- Press **Bloom again** to replay the opening
- Pick pink, blue or white flowers using the coloured dots

It needs WebGL, which most modern browsers have turned on.

## What I learnt in the lab

### 1. Who does what
- **JavaScript** is the director: it decides what to draw and with which settings.
- The **vertex shader** decides *where* each corner point goes.
- The **fragment shader** decides *what colour* each pixel is.
- `mix()` blends one colour into another, and tiling the space creates speckles.

### 2. Bending a flat grid into a petal
- Every point has an address: `u` runs from the base to the tip, and `v` runs across from edge to edge.
- A petal takes shape by curling it, giving it an outline, cupping its edges and turning it into place.

### 3. Colour, veins and light
- `smoothstep()` makes soft colour gradients.
- `sin()` makes stripes, and `pow()` makes them thin enough to look like veins.
- Comparing the direction a surface faces with the direction of the light gives it depth.

### 4. From one petal to a whole flower
- The same petal is repeated in rings, with long open petals outside and short upright ones inside.
- Petals are spaced around a circle, with each ring shifted a little.
- The golden angle (about 137.5°) arranges the stamens naturally.

### 5. Water, reflections and movement
- Sine waves that move and fade make ripples.
- A reflection is the flower drawn again, upside down and faint.
- Draw order works like layers of paint: water, reflections, lily pads, flowers, then glow.
- Easing makes the bloom start gently and finish gently.

## Technical drawbacks

These are the trade-offs of making a 3D painting like **Water Lilies** entirely in code:

| Drawback | What it means |
|---|---|
| **Heavy GPU work** | The scene is redrawn nonstop, so a laptop can heat up, drain its battery or stutter. |
| **Resolution is costly** | Doubling both width and height means about four times the pixel work. |
| **Too many draw calls** | Each petal and stamen is sent separately, well over 1,000 calls per frame, which keeps the CPU busy too. |
| **Faked realism** | Reflections are upside-down copies, and flowers cast no real shadows on each other or the pads. |
| **Hard to design** | There is no drag-and-drop. I change numbers, refresh and look. |
| **Hard to debug** | Shaders can't print values, and one small mistake can give a blank screen. |
| **Device differences** | Old or weak devices may run it slowly or not at all. There is no recovery if the browser loses the graphics context. |
| **Complex shapes are tough** | Petals suit maths well, but realistic animals are much harder, and a tool like Blender may suit them better. |

For a small art project like this, I think these trade-offs are reasonable. Try it on your phone too, which is a good test of how heavy it is.

## Folder structure

```
Coded_Paintings/
├── Coded_Paintings_Lab/
│       ├── lesson_1.html   # shaders, colour, veins and light (topics 1 and 3)
│       ├── lesson_2.html   # petal shape
│       ├── lesson_4.html   # flower rings and golden angle
│       └── lesson_5.html   # ripples, reflection and bloom
├── mother_bird .html
├── ocean_whales.html
├── origami_dragon.html
├── water-lilies.html
└── README.md
```
