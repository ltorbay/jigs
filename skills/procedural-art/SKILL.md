---
name: procedural-art
description: Turn one piece of hand-made 2D pixel art with a repetitive structure (a wall, a floor, a panel, a frame) into a seeded generator that draws the same look at any size and with features placed by the host, through a builder agent, blind critic agents and a written art bible that the critic's findings correct each round. Use when the user asks to make art procedural, to make a backdrop or texture scale to other resolutions or orientations, to "generate more of this art", or to rebuild an image so that slots, openings or labels can move. Not for characters, icons or one-off illustrations.
metadata:
  version: "1.0"
---

Validated once, on one subject: a 330 x 103 four-colour stone wall with a round opening and two square wells, in a Godot mobile game (2026-12, six generator rounds, three blind reviews, shipped as a baked image). One subject does not prove the method for all art. The record of what failed is below; read it before you trust the rest.

## What the method is

Three roles and one document.

- **Art bible.** A description of the reference in words and numbers: structure, line weights, light, wear, features, edges, and the rules of its irregularity. It holds no implementation advice. It is the only authority on the look.
- **Builder.** One agent that writes the generator and its checks. It reads the bible and the reference.
- **Critic.** A fresh agent each round. It sees the reference, the outputs and the bible. It never sees code, the builder's report or an earlier review. It writes findings by severity and a list of what the bible says wrongly about the reference.
- **You (the main thread).** You write the bible, brief both agents, correct the bible from each review, decide what the next round changes, and show the user a comparison sheet at every round.

The step that the usual builder and critic loop does not have is the third one: **the critic corrects the description, not only the output.** The first bible is always wrong in places (in the validated run it had the light on the wrong edge and a line that the reference does not have). Without the correction, the builder converges on the wrong target.

## Before you start

1. **Check that the subject fits.** It fits when the art is a structure that repeats with variation (courses of blocks, planks, tiles, panels) and the user needs other sizes or movable features. It does not fit a figure, a face or a composition.
2. **Agree on the delivery with the user before the first round.** The options, cheapest first:
   - baked images at a known list of sizes, made by an offline tool with a drift check (the validated case);
   - a bake on the device in a background thread with a cache, when the size is not known before the build;
   - a run-time shader. Do not choose this for detailed pixel art (see What failed).
3. **Do not crop or scale a larger render.** Line weights are fixed in pixels and the border blocks must close on the image edge. Each size is its own render.
4. **State the hard constraints** in the bible: the exact palette, alpha 0 or 255 only, the pixel grid, the same seed and size give the same bytes, and the size range.

## Write the art bible

Measure the reference; do not describe it from a glance. Count colour shares, run lengths of lines, the sizes of repeated units and how they are distributed (in the validated run the block widths were bimodal, not spread around a mean), how often a line breaks, where the light is. Then write:

1. Vision: what it must read as, and what it must never read as (a tiled texture, a noise field, a blurred image).
2. Hard constraints.
3. Anatomy, one section per element, with numbers.
4. Irregularity rules. This is the hard part. Say that variation is structured: each unit has a character (clean, cracked, worn), and its details agree with it. Say that wear is concentrated, not sprinkled. Say that no shape repeats on one screen.
5. A rubric: severities (Critical, Major, Moderate, Minor), what belongs to each, and yes or no tests such as "side by side at x4, could one person have drawn both?" Done means nothing above Minor, or the user accepts.

## The generator

Build it as a program that draws like an artist, on the CPU:

1. **Layout as data.** Decide every unit (position, size) first, as a list. Features that the host places (wells, openings) are objects in that list, and the units around them are cut to fit, with a minimum sliver size.
2. **A recipe per unit.** An outline recipe (which corners, which edges bow) and a character, both from the seed. Reject a recipe that equals a neighbour's.
3. **Drawing primitives** that keep pixel-art discipline: 1 px lines, slopes with constant step runs, no doubled corner pixels.
4. **Marks as objects** (cracks, chips, carved signs), placed with rules: where they start, what they must not cross, how far apart two of the same family must be.
5. **Global passes** that a per-pixel method cannot do: remove orphan pixels, measure colour shares and steer them through the mix of characters (not by thickening every line), reject repeats in a window.
6. **Determinism.** Integers only, your own hash and random stream, no library random and no floating point in the path that decides a pixel. This makes a later port to another language give the same bytes.

Options that paid off: an edge mode (the reference's edge, and a closed rectangle), a density that falls with image area for rare marks, and a coarse per-region layer for very large images.

## Mechanical checks

Write them in the first round and run them every round. They do not judge beauty; they stop regressions and they settle arguments.

- palette and alpha exactness; a second run gives the same bytes;
- colour shares against the reference;
- orphan pixels per area;
- run-length statistics of the main lines;
- repeated patches in a sliding window at the largest size;
- for each host feature: its measured frame against the nominal rectangle, and the centring of a group. State any offset between the nominal rectangle and the drawn one, because the scene must use the drawn one.

When the builder and the critic disagree on a fact, have the builder measure it on both the reference and the output. In the validated run the critic said "the strokes are 1 px"; the measurement said 2 px, and the real fault was a missing lit edge.

## The loop

1. Builder round: outputs at the reference size (several seeds), a version without features, one or two larger sizes, the check report and the times.
2. Build a comparison sheet: the reference on top, the outputs under it, nearest-neighbour x3 or x4, **on a bright background** if the art has transparent parts (a dark background hid 2 px edge notches from the user for one round).
3. Look at it yourself and say what you see before you read the builder's opinion.
4. Show the user. Ask a small number of concrete questions.
5. Run a blind critic when you need a strict second eye: at the start, after a large change, and before you call it done. Not every round; the user's eye is cheaper and is the one that decides.
6. Correct the bible from the critic's addendum. Then brief the next round with: what to keep byte-identical, what to change, the numbers to reach, and "if the look gets worse before the numbers arrive, keep the look and report".

Give the builder small steps once the user likes the result. A critic finding fixed too hard is a regression: a "lighting too thick" fix made the next round flat, and the cure was more strong units, not thicker lines everywhere.

When the user and the critic disagree, tell the user what the critic found and let the user decide. The critic judges against the bible; the user judges the game.

## Variants of the look

For a second screen that must look related but different, add options to the same generator and do not fork it: other features, an extra mark family, a full remap of the colour ramp to other palette swatches. Remap whole ramps; a shift of one tone looks muddy. Show several candidates on one sheet with the base on top.

## Put it in the game

1. One bake tool with a table (size, seed, feature rectangles, output path) and a `--verify` mode that fails when a shipped image differs from a fresh render.
2. Keep the hand-made reference in the repository, outside the engine's import path.
3. Place the scene's widgets on the drawn features, and add a test that the widgets sit on them.
4. Take screenshots in the real screen at the smallest and a tall viewport. A sheet is not the game: the art sits beside other chrome there.
5. Write down, for the next person, how to bake another size and what the generator needs from the scene.

## What failed

- **A fragment shader as the generator.** Tried first. After three rounds it lost a blind comparison to the first round of the CPU generator, because a per-pixel function has no cleanup pass, no global balance and no knowledge of its neighbours' decisions. It also grew to about 1000 lines of GLSL and froze real browsers for 10 seconds at compile time. Stop this track early.
- **A cost budget during the look phase.** It made the builder trade look for speed before the look was right. Set a budget only when the delivery needs one.
- **Numbers as the target.** Colour shares within a point of the reference did not make a round better than one that was two points off. Use the numbers to explain what the eye sees, not to replace it.
- **A browser playground of the shader for the user.** It did not load. If the user wants to play with sizes, build it from the CPU generator.

## Cost

The validated run took one builder agent resumed across nine rounds (three for the failed shader method), four critic runs, and about one user answer per round. Expect the first usable result at round one or two of the CPU method and the last 20 percent to take as long as the first 80.
