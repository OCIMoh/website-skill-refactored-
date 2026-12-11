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
- **Grid Composition & Spatial Geometry:** [grid-composition.md](references/grid-composition.md)  
  *Use for:* Understanding conventional grids, alternative spatial systems, grid-breaking techniques, asymmetry, overlap, full-bleed layouts and responsive composition. Helps the agent decide when to preserve, modify or abandon a conventional grid.
  ## 1B. External Composition & Layout Research

Explore external sources when investigating different ways to organize content spatially.

- **CSS Grid & Layout Mechanics:**
  - [Josh Comeau — Full-Bleed Layout Using CSS Grid](https://www.joshwcomeau.com/css/full-bleed/)
  - [Ryan Mulligan — Layout Breakouts with CSS Grid](https://ryanmulligan.dev/blog/layout-breakouts-with-css-grid/)
  - [MDN — CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
  - [MDN — Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid)

- **Visual Inspiration & Composition Research:**
  - [Awwwards](https://www.awwwards.com/)
  - [SiteInspire](https://www.siteinspire.com/)
  - [Godly](https://godly.website/)
  - [Codrops](https://tympanus.net/codrops/)

**Research rule:** Do not copy complete layouts or assume popular examples are automatically appropriate. Extract the underlying spatial relationships, hierarchy and interaction ideas, then adapt them to the project's creative thesis and audience.

---

## 2B. Choosing WebGL / Shaders / Video Across Any Section

WebGL, GLSL shaders and video are creative mediums, not default requirements.

Consider them when they offer something meaningfully better than simpler techniques:

- **WebGL / GLSL:** Interactive visual environments, fluid distortion, procedural materials, dynamic lighting, complex image reveals or continuous shader-driven visual experiences.
- **VideoTexture:** Real captured or generated motion, atmospheric movement, cinematic surfaces or image-based transitions.
- **Scroll-driven shaders:** When changes in lighting, color or distortion genuinely reinforce the page's narrative or section progression.
- **Simpler alternatives:** CSS, SVG, still photography, gradients, Canvas and DOM animation may achieve the same goal with less complexity.

Evaluate each medium against the creative thesis, visual impact, implementation cost, performance, accessibility and mobile behaviour.

**Readability and accuracy:**
- Keep shader contrast controlled behind text and preserve readable content.
- Keep product photography crisp when accurate color or material comparison matters.
- Avoid expensive effects that add little to the experience.
- Do not introduce a medium simply because the surrounding sections use it.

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

## 4. Enhancement Levers (Post-Asset & Whole-Page Audit)

When a section feels flat, weak, repetitive or disconnected from its neighbours, diagnose the actual problem before choosing an enhancement.

Use these levers as a creative diagnostic library, not a mandatory checklist.

| Lever | What it can improve | Possible techniques |
|---|---|---|
| **1. Composition & Spatial Geometry** | Predictable layouts, weak focal points, repetitive sections | Grid-breaking, asymmetry, overlap, full-bleed media, scale contrast, spatial layering |
| **2. Depth & Visual Atmosphere** | Flat surfaces, weak visual separation, lifeless environments | Lighting, material textures, WebGL, shaders, video, photography, subtle shadows |
| **3. Motion & Interaction** | Static experiences, weak storytelling, unresponsive interfaces | Scroll choreography, 3D perspective, clip-path reveals, interactive objects, meaningful micro-interactions |
| **4. Typography & Information Hierarchy** | Weak messaging, poor scan paths, monotonous content | Oversized type, editorial composition, typographic contrast, spatial text placement |
| **5. Rhythm & Section Relationships** | Repetitive pacing, disconnected sections, anticlimactic endings | Tonal bookends, visual contrast, match cuts, spatial handoffs, intentional pauses |
| **6. Interaction & Usability** | Unclear controls, friction, weak feedback | Better affordances, direct selection, responsive states, accessible interaction patterns |

### Enhancement Decision

1. Identify the actual weakness before proposing a solution.
2. Consider more than one possible approach when meaningful alternatives exist.
3. Prefer the solution that strengthens the creative thesis and visitor experience.
4. Do not automatically add motion, depth, shaders or visual complexity.
5. Evaluate the result against neighbouring sections and the complete page.
6. Preserve usability, accessibility, responsive behaviour and performance.

An enhancement is successful when it improves the experience, not merely when it makes the section more visually complicated.
---

## 5. Anti-Bias Check (Before Presenting 4 Options)
1. Are all 4 options from **different structural families** (not 4 tweaks of one layout)?
2. Are we borrowing only the **structure/mechanic**—not a trendy tech aesthetic that clashes with the product?
3. Does every option work cleanly in **grayscale wireframe** with zero real photos?
