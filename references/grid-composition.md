---
name: grid-composition
description: Knowledge about where things sit on a page and how that changes while scrolling - layout, overlap, giant type, layers, a shared stage across sections. Supplies possibilities and starter code. It does NOT decide how many options to show or how to present them; steps.md owns that.
---

# Grid Composition (where things sit, and how that changes as you scroll)

## 0. What this file is, and is not

- This file is **knowledge**: ways to arrange things, plain names for them, small tested starter code.
- `steps.md` owns the options: how many, how they are shown, how the user picks. Do not decide that here.
- It is not a menu. If nothing here fits, invent something. Search the web for how others built the behaviour, read the real source, then adapt it.

## 1. Start from the idea, not the grid

Before picking any layout, write one sentence for the section:

> "The visitor should feel/see ___ first, because this product is ___."

The composition is the answer to that sentence.

- Two layouts that carry the **same idea** in different boxes are **one option**, not two.
- Swap test: put a different product in the same layout. If it still works, the layout is generic. Find the version that only this product would have.
- A plain, centred layout needs a written reason just like a wild one. Agents drift to the average layout when nobody asks "why this?", so ask it of every choice, plain or bold.
- Thinking tool, not an option list: for any layout you can **keep** the normal grid, **bend** it (offset, overlap, one side runs off the edge), or **drop** it (free placement, circles, a big canvas). Pick based on the idea.

## 2. Ways of arranging (starting points - combine or invent)

| Arrangement | Good for |
|---|---|
| Columns and rows (structured) | Catalogues, specs, comparisons, anything people scan |
| Unequal / lopsided | One strong focal point, editorial feel |
| Edge to edge | Big images, video, big statements |
| Layered / overlapping | Depth, type and image interacting, storytelling |
| Lots of empty space | One thing needs to land alone |
| Diagonal, curved paths | Energy, movement, leading the eye |
| Around a centre (circle, orbit) | A product you can turn, collections |
| One big canvas you move across | Archives, maps, exhibitions, exploring |
| Giant type as the picture | See 4a - often the strongest single move |

## 3. Techniques (use the plain name when talking to the user)

| Technique | Say it to the user as | What it does |
|---|---|---|
| One-sided bleed | "The image runs off one edge of the screen" | Pulls the eye toward that edge |
| Full-bleed | "Edge to edge, no side margins" | Makes it feel bigger than the page |
| Overlap | "Things sit on top of each other" | Creates depth and relationships |
| Oversized type | "A word so big it becomes the picture" | Scale contrast, instant focus |
| Lopsided columns | "One side wider than the other" | Unequal weight, a clear first look |
| Broken alignment | "One thing knocked out of line on purpose" | Tension, attention |
| Layered depth | "Front, middle and back layers" | Depth, especially when they move at different speeds |
| Carry-over | "Something from section 1 continues into section 2" | Connects sections into one scene |
| Empty space | "Lots of room around one thing" | Isolation, emphasis |
| Tilt | "The whole block is rotated" | Energy, break from the grid |
| Block with its own layout | "A box with its own arrangement inside" | Independent alignment inside a section |
| Window effect | "The letters or a shape act as a window onto the image" | Type and image intersect |
| Stuck to the screen edge | "Pinned to the screen edge, not the text column" | Frames the whole screen |
| Placed freely | "Positioned anywhere, not in a column" | Collage, scatter |
| Sideways movement | "The section moves left-right as you scroll" | Gallery or timeline feel |

For any technique you propose, be able to say: what problem it solves, what it does to where the eye goes first, and what it costs on a phone.

## 4. Four moves that carry most "wow" compositions (with starter code)

Tested in Chromium (headless, Playwright, 2026-12-11): the four snippets behaved as described. Not tested in Safari or Firefox. Adapt before use; these are starting points, not final code.

### 4a. Type as the layout

- One giant word (or several) is the picture. The product, a cut-out or a shape sits in front of, behind, or inside it.
- Keep it **real text** (not an image) so it can be read and searched. Split into per-letter spans only when letters need their own motion, and give the whole word an `aria-label`.
- Fit it to the width with a scaled stage (4c) rather than guessing `vw` values.

### 4b. Layers moving at different speeds

Front layers move more, back layers less. Each layer gets a speed factor `--f`; one scroll value `--p` (0 to 1) drives all of them.

```css
.stage { container-type: inline-size; }
.scene { --p: 0; height: 300vh; }                 /* tall: this is the scroll distance */
.pin   { position: sticky; top: 0; height: 100vh; overflow: clip; }
.frame { --u: calc(100cqw / 1440); position: relative; height: 100%; }
.layer { position: absolute;
         transform: translate3d(0, calc(var(--p) * var(--f) * -300 * var(--u)), 0); }
/* usage: <div class="layer" style="--f:.15"> back layer, small speed
          <div class="layer" style="--f:.75"> front layer, big speed */
```

```js
const scene = document.querySelector('.scene');
addEventListener('scroll', () => {
  const r = scene.getBoundingClientRect();
  const p = Math.min(1, Math.max(0, -r.top / (r.height - innerHeight)));
  scene.style.setProperty('--p', p);
}, { passive: true });
```

Tested: at half scroll, layers with `--f` .15 and .75 moved -22.5px and -112.5px (ratio 5) as expected. If GSAP ScrollTrigger is already in the project, use it to set `--p` instead of the scroll listener. The factors are a design choice per project, not a rule.

### 4c. A stage that scales as one piece

Design the hero at a fixed size (for example 1440 x 900) and let everything scale together, so a layered composition never falls apart when the window changes.

```css
.stage { container-type: inline-size; }
.frame { --u: calc(100cqw / 1440);              /* 1u = 1/1440 of the stage width */
         height: calc(900 * var(--u)); position: relative; overflow: clip; }
.word  { position: absolute; left: calc(80 * var(--u)); top: calc(200 * var(--u));
         font-size: calc(320 * var(--u)); line-height: 1; }
```

Tested: frame height 900 and font 320px at 1440 wide; 450 and 160 at 720 wide. Use for hero-style scenes where the composition itself is the design. Use normal fluid layout (4d, `clamp()`) for text-heavy sections. Reconsider the stage for phones (see section 7) - a scaled-down desktop scene may be too small to read.

### 4d. Edge-to-edge inside a normal column

```css
.page { display: grid; grid-template-columns: 1fr min(68ch, 100% - 2rem) 1fr; }
.page > *           { grid-column: 2; }        /* normal text column */
.page > .bleed      { grid-column: 1 / -1; }   /* edge to edge */
.page > .bleed-right{ grid-column: 2 / -1; }   /* runs off the right edge only */
```

Tested: `.bleed` spans the full width, `.bleed-right` reaches the right edge, no sideways scroll. This is the pattern in the Josh Comeau and Ryan Mulligan articles (section 9).

## 5. Composition over scroll (a long page is a sequence)

A long-scroll page is not a pile of separate layouts. Describe each section by what is on screen at its start, what moves, and what is on screen at its end.

- **Carry something across.** When the hero hands off to section 2, keep one thing the same across the change (a colour, a word, an object, a shape). The eye follows it and the cut feels intentional.
- **Examples of handoffs, not a menu:** an object travels from section 1 into its place in section 2; a shape grows until it becomes the next background; a hard cut with a colour change while one word stays; the same layers keep drifting while the words change. Invent others.
- **A shared stage lets things cross sections.** Put both scenes inside one sticky frame so elements can leave one scene and enter the next.
- **Wrapper overflow:** on any wrapper above a sticky element, use `overflow-x: clip`, not `hidden`. Tested: with `hidden` on a wrapper div, the sticky element scrolled away (top -500px after 500px of scroll); with `clip` it stayed pinned (top 0).
- **Scale jumps are fine** (a tiny label to a screen-filling word) when one thing stays constant across them.
- Durations and exact timing are decided in the motion step, not here.

## 6. Whole-page check (do this on the combined page)

Make a one-line row per section:

| Section | The big thing | Where it sits | How big | Dense or empty |
|---|---|---|---|---|

Then look for:

- three or more sections in a row with the same big thing in the same place (repetition unless on purpose);
- no change of scale anywhere (nothing huge, nothing tiny);
- no empty section after a dense one (no breathing room);
- sections whose end does not connect to the next one's start.

Repetition is fine when it is a deliberate visual language. Do not force every section to look different, and do not force them to look the same.

## 7. Phones: rethink, do not squeeze

- Reorder when needed; keep reading order and the main action visible.
- Remove overlaps that cover text or buttons.
- A scaled stage (4c) shrinks type with the screen; for phones, re-stack or use a taller frame so the biggest word stays readable.
- Keep touch targets large; avoid clipped essential content and sideways scroll.
- Test in-between widths, not only desktop and phone.

## 8. Making a composition judgeable in a preview

A grey box cannot show a word so big it leaves the screen, a cut-out in front of text, or layers moving at different speeds. If the preview cannot show the thing that makes a composition work, it loses to a plain layout for the wrong reason. So each composition preview uses:

- the **real headline** at the real size;
- the **real colours**;
- a rough placeholder in the **real shape** of the asset (a silhouette, not a rectangle) when the asset overlaps or sits behind type;
- the same content and main action across previews of the same section, so the user compares the arrangement and the idea, not unrelated details;
- both a desktop width and a phone width.

How many previews to make, how to label them, and how the user chooses are set in `steps.md`.

## 9. Where to look

- Layout mechanics: Josh Comeau - https://www.joshwcomeau.com/css/full-bleed/ ; Ryan Mulligan - https://ryanmulligan.dev/blog/layout-breakouts-with-css-grid/ ; MDN CSS Grid, Subgrid, Flexbox.
- Visual research: Awwwards, SiteInspire, Godly, Codrops.
- Search by behaviour ("type fills the screen width then splits", "layers with different scroll speed") rather than by site name. Read the real source, rebuild the mechanism with this project's content, change at least the idea and the assets.

## 10. Do not assume

- That breaking the grid is always better, or that a normal grid is always boring.
- That every section needs a different layout.
- That full-bleed, overlap or asymmetry automatically adds impact.
- That a popular reference fits this product.

Do not impose a quota of unusual sections, a fixed order of layouts, or a score. The project's idea decides.