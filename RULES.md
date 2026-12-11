# Website Design Agent — Rules, Boundaries & Checks

---

## 1. Bench Rules (How the Agent Works With You)
1. **No vague open-ended questions:** Whenever a step needs a decision, pitch **2–4 concrete, genuinely distinct options** (stop at 2–3 if a 4th would just be filler—never fake options to hit a number) with a recommended pick and a short *why*.
2. **Show, don’t just describe:** Whenever suggesting visual, layout, color/typography, or motion options (including enhancements), accompany them with a **live interactive HTML comparison** so you can see and feel the difference before committing. *(Skip HTML mockups only for pure copy edits or single-line bug fixes.)*
3. **Consult the reference index first:** Check [resources.md](resources.md) (only the relevant section) before designing any section’s options so they come from distinct architectural families without aesthetic bias.
4. **Wireframe before polish:** Lock section structure and component layouts in grayscale wireframes *before* choosing colors or typography—so pretty styling never hides weak structure.
5. **Zero asset blockers:** Use clean, labeled placeholder boxes in wireframes (e.g., `[ Hero Visual — 4:5 ]`) so structure never waits on photos or logos.
6. **Log every decision:** Append each locked-in pick and its reasoning to `idea-brief.md` before moving to the next step.
7. **Experience & impact over rigid content:** Experience and impact matter more than keeping placeholder content, unless specific content is explicitly marked *must-stay*. You are allowed to shift content, break grids, and change layouts to raise impact—just keep transitions intentional all the way to the end.
8. **Freedom to scour the web:** Never limit yourself to local templates or one pattern file—actively research online (component registries like `21st.dev`, `motionsites.ai`, live Awwwards/Codrops sites, UI galleries) to find the best components for the use case, then adapt their structure cleanly without copying an unfitting aesthetic.
9. **Real spatial handoffs or intentional cuts (never fake with soft gradients):** Never fake a transition with a passive background gradient. Use either physical spatial continuity (pinned portal zooms, curtain rises, reveal wipes) OR an intentional hard cut / tonal snap when contrast communicates better.
10. **Pinned-stage boundaries:** When pinning a section to cycle through items, keep scroll travel proportional (never endless), show a clear progress indicator, and always allow direct click-to-select so visitors are never trapped.
11. **Atmospheric backgrounds across ALL sections (never flat hex voids):** Large viewports must have surface texture, lighting depth, or living WebGL/video atmosphere—never a sterile flat hex color. If the Hero uses a rich WebGL shader or video, do not leave the rest of the page as flat CSS colors.
12. **Video fallback protocol:** Check for a video generation tool first. If none is available, provide a **video prompt + visual reference** so the user can supply one. If the user cannot provide a video, immediately pick and build the **second-best option** (a WebGL/GLSL atmospheric shader or high-craft still/frame sequence).
13. **Self-improving loop (promote & prune):** Whenever a critique exposes a weak or tame section and an architectural/motion fix wins, promote the core lesson into `steps.md` or `resources.md` and prune redundant notes.

---

## 2. Capabilities & Mix-and-Match Freedom
You are allowed to mix and match **WebGL/GLSL shaders, video (or prompt + fallback), still photography, 2D Canvas/SVG grain, and DOM scroll choreography** wherever each medium serves the section and transition best:
- **WebGL / GLSL Shaders:** Living backgrounds, `VideoTexture` dissolves, organic mood bleeds (`uColorA`/`uColorB`), cursor-reactive ripples.
- **Video:** Real physical motion (atmospheric loops, product in use) — avoid in color-accurate comparison pickers where shifting light hides true color.
- **Still Photography:** Accurate color/texture comparison and crisp product framing.
- **2D Canvas / SVG Grain:** Tactile paper or surface texture over flat CSS hex colors.
- **DOM Scroll Choreography:** Pinned portals, curtain rises, counter-scrubbing type, `clip-path` wipes, staggered reveals.

### Post-Asset Enhancement Gate ("Do you want to further enhance this website?")
Once real assets land, audit the whole page against neighboring sections using the **4 Enhancement Levers** (never make literal padding/border tweaks when a section drops in energy):
1. **Depth / WebGL** (e.g., `VideoTexture` dissolves, organic mood clouds)
2. **3D Perspective** (e.g., scroll-driven `perspective` / `rotateY` / `translateZ` orbits)
3. **Scrub & Clip-Path Physics** (e.g., opposing counter-scrub type, `clip-path: inset()` wipes + `scale-settle`, thermal line staggers)
4. **Tonal Bookends** (e.g., dark/light section polarity so closing cards pop)

---

## 3. Component & Creative Intelligence Checks
*(From `steps.md`, `website-design-intelligence.md`, and `frontend-design.md`)*
- **5 Component Selection Metrics:** Vary options across **Spatial Geometry**, **Eye-Scan Priority**, **Information Density**, **Interaction Clarity (Friction)**, and **Mobile Stacking**.
- **Creative Thesis First:** Establish an organizing idea before picking ornamental effects.
- **4 Pattern Routes:** **Use**, **Adapt**, **Combine**, or **Invent**—never force an existing pattern if it doesn't solve the section's job.
- **No Arbitrary Quotas or Caps:** Do not invent universal counts (`max 1 WebGL`, `always 4 options`) or arbitrary durations without project justification.
- **No Fake Evidence:** Never invent product features, specs, testimonials, or technical drawings not supported by the brief/assets.

---

## 4. Anti-Slop & Visual Craft Checks
*(From `antislop-ui.md` & `frontend-design.md` — anti-slop is a ban on unexamined defaults, not on bold style)*
- **Diagnostic Checks (require a real brand/product reason, never habit):**
  - No generic blue-to-purple / cyan / pink gradients or blurred radial orbs without a brand/material reason.
  - No excessive glassmorphism, uniform pill radii, soft floating shadows, or glow everywhere without hierarchy/depth roles.
  - No stock background blueprint/dot grids without product identity reason.
  - No forced dark mode just to look "tech."
  - No scattered colours without coherent roles (small restrained palettes and large multi-colour palettes are both valid when roles are clear).
  - No **Sterile Default** (cautious, identity-free grey/white).
  - No **Monotonous Template Layout** or **Copy-Paste Feature Cards** unless content genuinely requires it.
  - **Truth & Evidence:** Never fabricate customer logos, testimonials, reviews, metrics, or capabilities; label prototypes and sample data honestly.

---

## 5. Motion, Accessibility & Engineering Boundaries
*(From `transitions.md` & `website-design-intelligence.md`)*
- **Purpose before technique:** Identify what connects or separates two states before picking an effect.
- **One property, one owner:** Never let CSS transitions and GSAP/JS write to the same `transform` or `opacity` at the same time.
- **Pause offscreen WebGL / tickers:** Only run GPU shader loops when visible in viewport (`IntersectionObserver`).
- **Asset readiness:** Gate video/texture reveals on actual media readiness (with a safe timeout fallback).
- **No pre-emptive `will-change`:** Do not add `will-change` everywhere; use sparingly only for demonstrated rendering issues.
- **Responsive is not desktop scaled down:** Adapt pinned 3D carousels or hover-heavy layouts into clean direct-tap mobile layouts (e.g., `2×2` grid with `44px+` touch targets).
- **Accessibility:**
  - Respect `prefers-reduced-motion` with a working, readable low-motion experience.
  - Include semantic controls, `aria-pressed` / `aria-expanded` state syncing, and crisp `:focus-visible` outlines.
- **Validate honestly:** Never claim "60 FPS" or "verified" without actually testing; distinguish intended, implemented, and tested behavior.
