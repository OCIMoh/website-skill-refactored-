# Website Design Simulation — Steps & Rules

A non-technical, wireframe-first workflow for simulating a website in chat.  
**Your role:** Steer the vision, compare the 4 visual wireframe options, and lock in what feels right.  
**My role (on the bench):** Pitch 2–4 genuinely distinct component/layout options per section as interactive HTML wireframes (stopping once you run out of real ideas instead of faking filler), explain the reasoning, and apply your picks.

---

## Bench Rules (Apply to Every Step)
1. **No vague open-ended questions:** Whenever a step needs a decision, the bench pitches 2–4 concrete, genuinely distinct options (stopping when out of real ideas, never faking filler) with a recommended pick and a short *why*.
2. **Consult the reference index first:** Check [resources.md](resources.md) (only the relevant section) before designing any section's 4 options so they come from distinct architectural families without aesthetic bias. Consult [grid-composition.md](references/grid-composition.md) when exploring structural geometry, spatial composition or alternative layouts. References are sources of possibilities, not templates or mandatory prescriptions. Research beyond these references whenever useful.
3. **Wireframe before polish:** Lock section structure and component layouts in grayscale wireframes *before* choosing colors or typography—so pretty styling never hides weak structure.
4. **Zero asset blockers:** Use clean, labeled placeholder boxes (e.g., `[ Hero Visual — 4:5 ]`, `[ Option Controls ]`) so we never wait on photos or logos.
5. **Log every decision:** Append each locked-in pick and its reasoning to [idea-brief.md](idea-brief.md) before moving on.
6. **Experience & impact over rigid content:** Experience, storytelling, visual hierarchy and impact matter more than preserving the initial placeholder arrangement, unless the user explicitly marks specific content as *must-stay*. Treat the initial content structure as a starting point, not a constraint.You have creative freedom to reorganize, reposition, regroup, split, combine or reorder content; change section structures; break grids; introduce overlapping or asymmetric compositions; and invent stronger layouts when they improve the experience.Preserve factual accuracy, product specifications, legal information and the meaning of approved claims. Never fabricate information or silently remove required content.Maintain coherent section-to-section storytelling. Transitions can be continuous, contrasting or abrupt when the creative direction justifies them.
7. **Freedom to scour the web:** Never limit yourself to local templates or one pattern file—actively research online (component registries, live sites, UI galleries) to find the best components for the use case, then adapt their structure cleanly without copying an unfitting aesthetic.
8. **Purposeful section handoffs:** Every section-to-section transition must have a deliberate visual decision. Use physical spatial continuity, a match cut, an intentional hard cut, tonal contrast or another appropriate transition. Consult [transitions.md](references/transitions.md) to evaluate the outgoing and incoming visual states. Do not force elaborate transitions when a simple cut communicates better. Passive gradients alone do not constitute a meaningful transition.
9. **Pinned-stage boundaries:** When pinning a section to cycle through items, keep scroll travel proportional (never endless), show a clear progress indicator, and always allow direct click-to-select so visitors are never trapped in a scroll lock.
10. **Intentional visual surfaces across ALL sections:** Every section must have a deliberate visual treatment, but not every section needs texture, lighting, WebGL, video or atmospheric effects. Flat colors, negative space, photography, material textures, lighting and living backgrounds are all valid choices. Choose based on the section's role, creative thesis, surrounding sections and visual rhythm. If the Hero establishes a distinctive visual atmosphere, consider how subsequent sections should relate to it through continuity, contrast or intentional separation. Never add effects merely to avoid an empty or flat background. Keep text contrast and readability high.
11. **Video and visual-medium discovery:** When a design direction could benefit from video, first check whether a suitable video-generation tool is available. If available, propose or use it as appropriate. If unavailable, provide a video prompt and visual reference for the user. If video cannot be supplied, evaluate alternatives such as WebGL/GLSL, still photography, frame sequences, CSS/SVG or DOM-based motion. Select the alternative that best preserves the original creative intent.
12. **Self-improving loop (promote & prune):** Whenever the user flags a weak or tame section and an architectural/motion fix wins, promote the core lesson directly into [steps.md](steps.md) or [resources.md](resources.md), and prune redundant notes so the rules stay short and sharp.
13. **Show, don't just describe (HTML previews for visual suggestions):** Whenever suggesting visual, layout, color/typography, or motion options (including Step 8 enhancements), accompany them with a **live interactive HTML comparison** so the user can *see and feel* the difference before committing. *(Skip HTML mockups only for pure copy edits or single-line bug fixes.)*

---

## Component Selection Metrics (How the 4 Options Are Built)
Every set of 4 component options must vary meaningfully across these 5 metrics—not just be 4 minor tweaks of the same layout:

1. **Spatial Geometry:** Distinct structural arrangements (e.g., *50/50 Split* vs. *Centered Stack* vs. *Full-Bleed Banner* vs. *Asymmetric / Bento Grid*).
2. **Eye-Scan Priority:** What the visitor sees first (*Headline-first*, *Photo-first*, or *Action/Picker-first*).
3. **Information Density:** How much is visible at once (*Airy/Minimal* vs. *Balanced* vs. *Compact All-in-One*).
4. **Interaction Clarity (Friction):** How obvious the clickable controls are, matched to the target audience (e.g., explicit text labels for broad/non-tech buyers vs. expressive/playful affordances for Gen-Z or creative audiences).
5. **Mobile Stacking:** How cleanly the layout collapses to a `390px` phone screen without squishing text or burying the primary button.
### Composition Exploration

Do not assume that every section must follow the same content container or conventional grid.

When a section presents a meaningful opportunity for a different composition:

- Explore whether its content is better served by preserving, modifying or abandoning the conventional grid.
- Consider different spatial arrangements, not merely different column counts.
- Include a conventional composition and a meaningfully different alternative when both are viable.
- Use the same content, approximate hierarchy and viewport when comparing alternatives so the user can judge the composition itself.
- Do not force grid-breaking alternatives when they offer no meaningful improvement.

Consult [grid-composition.md](references/grid-composition.md).

---

## Step 1: Goal & Audience
- **What you share:**
  - What you're offering (1 product with options, full catalog, service, portfolio, etc.).
  - Who it's for (age, habits, what they care about).
  - Whether you're ready to sell/launch today or still collecting interest.
  - How people decide (quick straightforward buy vs. compare/read first).
- **Bench support:** Suggest 3–4 concrete visitor actions, highlight the best fit with a short *why*, and log the locked-in choice in [idea-brief.md](idea-brief.md).

## Step 2: Page Map (Sections & Navbar)
- Decide the total number of sections and the top-to-bottom story flow.
- Decide the navbar role (sticky, static, minimal, or none).
- **Bench support:** Recommend the best section count and navbar style, then log the section-by-section content and component plan in [idea-brief.md](idea-brief.md).

## Step 3: Section-by-Section Wireframes (2–4 Option HTML Toggles)
Go **one section at a time** based on your Page Map:
- **Bench support:** Build a standalone grayscale HTML file with a **top toggle** switching between **2–4 genuinely distinct wireframe layouts** for that section (stop at 2–3 if a 4th would just be filler), scored against the 5 Component Metrics, with a recommended pick.
- **Your action:** Open the HTML, toggle through Options 1–4, and pick the winner (or mix parts of two).

## Step 4: Combined Full-Page Wireframe
- **Bench support:** Merge all winning section wireframes into one scrollable HTML page (desktop + mobile friendly) so you can inspect the end-to-end flow, section joins, and pacing.
- **Your action:** Scroll top-to-bottom and flag anything that feels repetitive, cramped, or out of order.
- **Composition continuity:** Evaluate whether the chosen sections work together as one experience. Identify repetitive geometry, excessive use of the same container, inconsistent spatial relationships and opportunities for deliberate visual contrast. Do not force every section to use a different composition.

## Step 5: Color System & Typography
Now that structure is locked:
- **Bench support:** Using the same research & creative freedom (scouring font pairings and color systems online, never limiting to 4 shades of the same palette), build a **4-option live HTML toggle** applying 4 genuinely distinct palettes and font pairings directly onto the combined wireframe so you can compare, lock one in, or mix palette + fonts.

## Step 6: Motion, Handoffs & Signature Moments
- Follow [transitions.md](references/transitions.md) to analyze outgoing/incoming states, pick purposeful interactive moments (or intentional hard cuts), enforce **one property, one owner**, and support `prefers-reduced-motion`.
- **Bench support:** Build a **2–4 option live HTML toggle** showing motion & handoff ideas matched to the Creative Thesis and target audience (calm & restrained for quiet brands; bold, kinetic, or alive for high-energy/Gen-Z brands).

## Step 7: Copy & Final Walkthrough
- Refine headlines, button labels, and microcopy so they are clear and consistent with the main action.
- Do a final desktop & mobile check before any real build or asset swap.

## Step 8: Post-Asset Enhancement Gate (Self-Audit)
Once real assets (videos, photos, shaders) are wired in, audit the **entire site** against its neighboring sections using the **4 Enhancement Levers** in [resources.md](resources.md) (*Depth/WebGL, 3D Perspective, Scrub/Clip-Path Physics, Tonal Bookends*):
- **Bench support:** Never settle for literal micro-tweaks if a section drops in energy compared to its neighbor. Proactively ask: **"Do you want to further enhance this website?"** and pitch concrete, non-literal upgrades only where a section feels flat—while keeping controls dead-simple for the target audience.
- **Self-improve:** When an enhancement wins, fold the pattern back into [resources.md](resources.md) or [steps.md](steps.md).
