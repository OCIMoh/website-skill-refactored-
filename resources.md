# Component & Design Reference Library

A neutral, non-biased index of skills, pattern libraries, and external component sources to consult when designing the 4 wireframe options per section.

**Rule:** You have full freedom to scour the internet and research any component registry, live site, or gallery—never limit yourself to one local file. Extract **structural geometry** and **interaction mechanics**, then filter them through `idea-brief.md` (your product & audience) and the **5 Component Selection Metrics** in [steps.md](steps.md).

---

## 1. Local References (Inside `making-workflow/references/`)
- **Design Reasoning & Pattern Catalogue:** [website-design-intelligence.md](references/website-design-intelligence.md)  
  *Use for:* Forming a creative thesis, exploring materially distinct directions (Use / Adapt / Combine / Invent), avoiding filler variants, and checking accessibility/cost before locking components.
- **Craft & Memorability:** [frontend-design.md](references/frontend-design.md)  
  *Use for:* Avoiding generic template layouts and ensuring each option has a clear focal point.
- **Anti-Boilerplate & Human Usability:** [antislop-ui.md](references/antislop-ui.md) & [antislop-human.md](references/antislop-human.md)  
  *Use for:* Catching sterile/generic defaults, checking contrast, readable labels, and touch/click clarity.
- **Micro-Interactions & Transitions:** [design-spells.md](references/design-spells.md) & [transitions.md](references/transitions.md)  
  *Use for:* Purposeful hover/click/scroll continuity in Step 6 without adding noisy animation.
- **Atmospheric WebGL / GLSL Shaders & Video Textures:** [shader-programming-glsl.md](references/shader-programming-glsl.md) & [threejs-shaders.md](references/threejs-shaders.md)  
  *Use for:* Full-bleed `VideoTexture` noise dissolves, cursor-reactive fluid ripples, and **continuous multi-section GLSL ambient mood shaders** (`uScroll`, `uColor`, `uIntro` driven by GSAP).
  *External refs:* **Codrops (`tympanus.net/codrops`)** — *Creative WebGL Image Transitions*, *Cinematic Scroll Animations with GSAP & Three.js*, *Ping-Pong FBO Cursor Displacement*; **Awwwards SOTD** — *SplitText Masked Staggers*, *Box-to-Fullscreen Expansion*.

---

## 2B. When to Use WebGL / Shaders / Video Across ANY Section (Not Just the Hero)
- **Use a WebGL `VideoTexture` or GLSL Shader when:**
  1. A section has a wide viewport (`>= 40%` empty background) that feels flat next to an atmospheric Hero.
  2. You want **scroll-driven mood shifts** (`uColor` / `uScroll` uniforms synced with GSAP `ScrollTrigger`) instead of abrupt CSS hex swaps.
  3. You want a physical opening/closing reveal (e.g. noise dissolve, heat-shimmer, or radial wipe).
- **Keep contrast & readability safe when:**
  - Text sits over the shader: keep shader contrast controlled behind body copy, or place high-contrast cards on top of a dark/moody shader ground.
  - Comparing exact product colors: keep the **product photos** crisp and un-distorted, and put the living WebGL mood **behind** the cards.

---

## 2. External Component & Pattern Sources
- **Interactive / Motion Components:** `motionsites.ai` (components), `21st.dev`, `Magic UI`, `Aceternity UI`  
  *Filter:* Borrow the **interaction or layout idea**, strip out dark-mode/neon/tech styling unless the product actually calls for it.
- **Clean Structural Blocks:** `shadcn/ui` blocks, `Tailwind UI / Catalyst`, `Relume` (wireframe sections)  
  *Filter:* Good for navbars, option pickers, FAQs, and footers where clarity beats novelty.
- **Real-World UX & Accessibility:** `Mobbin`, `Laws of UX`, `Refactoring UI`, `W3C ARIA Authoring Practices`  
  *Filter:* Sanity-check tap targets, scan paths, and zero-friction controls for the target age group.

---

## 3. Capabilities & Gritty Mix-and-Match Mediums
You are not locked into one medium per site. Mix and match **WebGL/GLSL shaders, video (or prompt + fallback), still photography, 2D Canvas/SVG grain, and DOM scroll choreography** wherever each medium serves the section and transition best:

| Medium | When it wins | When to avoid |
| :--- | :--- | :--- |
| **WebGL / GLSL Shaders** | Living backgrounds, steam/light drift, organic mood bleeds, fluid reveals | Behind dense body text where low contrast hurts reading |
| **Video (Prompt + Fallback)** | Real physical motion (atmosphere, product in use, kinetic loops) | Product color-comparison pickers where shifting light hides true color |
| **Still Photography** | Accurate color/texture comparison and crisp product framing | Leaving wide dark/empty viewports around a small photo without atmosphere |
| **2D Canvas / SVG Grain** | Tactile paper or surface texture over flat CSS hex colors | Heavy blur or glow spam (`antislop-ui` R-10/R-13) |
| **DOM Scroll Choreography** | Pinned portals, curtain rises, type drift, staggered reveals | Endless scroll-jacks with no click-to-skip/select |

---

## 4. The 4 Enhancement Levers (Post-Asset & "Too Tame" Audit)
When a section feels flat, empty, or weak compared to its neighbors, diagnose across these 4 levers instead of making literal padding/border tweaks:

| Lever | What it fixes | Concrete moves |
| :--- | :--- | :--- |
| **1. Depth / WebGL** | Empty hex backgrounds, flat hero/closing voids | `VideoTexture` noise dissolves, organic mood-cloud shaders (`uColorA`/`uColorB` tweened via GSAP), ambient light shaders |
| **2. 3D Perspective** | Flat 2D card rows that sit static on scroll | True `perspective` / `rotateY` / `translateZ` orbit driven continuously by scroll progress |
| **3. Scrub & Clip-Path Physics** | Static media boxes, sudden entrances | Opposing counter-scrubbing giant type, `clip-path: inset()` wipes + `scale-settle`, staggered line reveals |
| **4. Tonal Bookends** | Anticlimactic endings, low card contrast | Dark/light section polarity so closing cards and CTAs pop |

---

## 5. Anti-Bias Check (Before Presenting 4 Options)
1. Are all 4 options from **different structural families** (not 4 tweaks of one layout)?
2. Are we borrowing only the **structure/mechanic**—not a trendy tech aesthetic that clashes with the product?
3. Does every option work cleanly in **grayscale wireframe** with zero real photos?
