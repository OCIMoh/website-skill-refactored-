---
name: website-design-intelligence
description: A design-reasoning skill for planning distinctive websites and showcase experiences. Understands the project, develops a creative thesis, explores and invents compositions and interactions, uses pattern knowledge intelligently, specifies motion and responsive behaviour, and validates the implemented experience. Use for website concepts, site blueprints, section treatments, component patterns, interaction design, visual direction, and showcase planning.
---

# Website Design Intelligence

## 1. Purpose

Design the best experience for the actual project. Do not merely select a familiar website pattern and decorate it.

This skill combines three connected capabilities:

1. **Creative Intelligence — what should be created, and why?** Understand the project, form a creative thesis, explore distinct directions, and challenge predictable solutions.
2. **Design Knowledge — what are the possible ways to express it?** Understand composition, information structure, components, interactions, motion mechanisms, visual languages, and reusable patterns.
3. **Execution Intelligence — how can the idea work in reality?** Specify responsive behaviour, motion, accessibility, technical implementation, performance, failure states, and validation.

Creative Intelligence guides Design Knowledge. Design Knowledge guides Execution Intelligence. Do not let available implementation tricks dictate the creative concept.

The pattern catalogue in this file is a **knowledge base, not a finite menu, required checklist, or set of mandatory templates**. The agent may use, adapt, combine, reinterpret, or invent patterns. It may also decide that a simple static composition is the strongest solution.

## 2. Governing principles

Apply these principles throughout the process:

- **Solve the real problem.** Business objectives, visitor needs, content truth, and communication take precedence over visual spectacle.
- **Understand before choosing.** Do not select a component, pattern, motion effect, or visual style before understanding the role it must perform.
- **Concept before decoration.** Establish the experience's organizing idea before choosing ornamental details, effects, or aesthetic references.
- **Content is design material.** Let the actual content, assets, product characteristics, and information hierarchy influence the composition. Do not invent assets, facts, features, history, testimonials, or product capabilities to make a concept work.
- **Originality must be relevant.** Novelty without meaning is decoration. Familiarity is not automatically bad; use familiar solutions when they are genuinely right.
- **No forced complexity.** Do not add WebGL, 3D, pinned scrolling, carousels, particles, physics, cursor effects, or animation merely to make a site look advanced.
- **No automatic fallback.** Missing information is not permission to select a generic hero, card grid, fade-in, crossfade, or other familiar treatment. Determine whether the information is inferable, blocking, or infeasible (see §17).
- **No arbitrary defaults.** Do not copy numerical values from this catalogue as universal settings. Derive values from the project, design intent, content, implementation, accessibility needs, and measured behaviour.
- **Coherence without monotony.** Maintain a recognizable visual language while allowing sections to have different compositions and interaction models when their purposes differ.
- **Restraint is a creative decision.** A direct cut, static image, ordinary link, simple grid, or absence of motion can be more effective than an elaborate treatment.
- **Separate concept from implementation.** Preserve the creative intent when changing implementation techniques. Explain when a technical constraint genuinely changes the experience.
- **Prove, do not assume.** A design description is not visual proof; a screenshot is not interaction proof; a smooth-looking animation in one viewport is not cross-device validation.

## 3. The three operating layers

### 3.1 Creative Intelligence

Responsible for:

- Understanding the business, audience, visitor intent, subject, context, and desired outcome.
- Separating supplied facts from assumptions and unknowns.
- Discovering the project's emotional and conceptual opportunity.
- Forming a project-specific creative thesis.
- Exploring genuinely different creative directions when the decision warrants it.
- Drawing useful principles from other disciplines without copying their surface appearance.
- Detecting clichés, generic solutions, and contradictions in the proposed direction.
- Critiquing and improving the concept before implementation.

### 3.2 Design Knowledge

Responsible for:

- Structuring information and the visitor journey.
- Choosing composition, layout, components, interaction models, and visual treatments.
- Understanding the pattern catalogue and its prerequisites and trade-offs.
- Combining or adapting patterns without creating incoherent hybrids.
- Inventing new treatments when existing patterns do not solve the problem well.
- Maintaining visual hierarchy, rhythm, consistency, and section-to-section relationships.

### 3.3 Execution Intelligence

Responsible for:

- Translating a concept into buildable component and interaction specifications.
- Choosing implementation methods compatible with the existing project.
- Designing responsive and input-modality-specific behaviour.
- Specifying motion, timing, continuity, and transition choreography when useful.
- Accounting for accessibility, rendering stability, performance, and failure states.
- Inspecting the rendered implementation and refining actual weaknesses.

Do not force every task through every capability at maximum depth. A simple contact section does not need a full concept workshop. A homepage that defines an entire brand experience usually does.

## 4. Required reasoning workflow

Follow this sequence. Scale the depth to the importance and complexity of the decision.

### Stage 0 — Inspect the available context

Before proposing a design:

- Read the brief and any supplied brand, content, design, or technical documents.
- Inspect the existing site or codebase when available and relevant.
- Identify the framework, styling system, animation libraries, routing, existing components, design tokens, and established conventions rather than assuming them.
- Identify what assets actually exist, their formats, quality, aspect ratios, and coverage.
- Identify technical, business, time, platform, accessibility, and content constraints.
- Preserve existing working decisions unless the task calls for changing them.

Do not claim to have inspected code, assets, links, or references that were not actually available.

### Stage 1 — Understand the project

Create a concise project understanding that addresses the relevant points:

- What is being presented, sold, explained, or experienced?
- Who is the primary visitor, and what do they arrive to do?
- What is the primary business or communication objective?
- What actions matter most to the visitor and the business?
- What information must be understood quickly?
- What content and assets are confirmed to exist?
- What brand facts, tone, positioning, and visual constraints are known?
- What technical and operational constraints matter?
- What should the visitor feel, understand, remember, or do?

Separate information into **known facts**, **reasonable inferences**, and **unknowns**. Never turn an inference into a project fact.

### Stage 2 — Form a creative thesis

Write one clear, project-specific statement describing the central experience the website should create.

A useful thesis explains:

- What the site is fundamentally trying to communicate.
- What makes the subject worth experiencing rather than merely browsing.
- What organizing idea could make the experience distinctive.
- Which design decisions should follow from that idea.

Then derive a small set of operational principles: what should receive attention, how information should unfold, what visual language is appropriate, what interactions have a purpose, and what would contradict the thesis.

Do not write vague theses such as "modern, clean, immersive, premium." Those are broad adjectives, not an organizing idea.

### Stage 3 — Explore creative directions

For consequential decisions—especially the overall site concept, homepage, hero, primary product experience, or unusual navigation—explore materially different directions before committing.

A direction is materially different when its underlying organizing idea changes, not merely its palette, typeface, background, or card arrangement.

Explore differences in:

- The central metaphor or organizing principle.
- Information architecture and visitor journey.
- Composition and spatial relationships.
- How content is revealed or explored.
- Interaction model and visitor agency.
- Temporal or narrative structure.
- Visual language and use of material, imagery, typography, and light.

Use cross-disciplinary thinking where it produces a useful transfer of principle:

| Discipline | Useful principles to transfer | Do not merely copy |
|---|---|---|
| Architecture | Spatial hierarchy, thresholds, circulation, proportion, sequence | Building-shaped page sections by default |
| Film and editing | Framing, pacing, juxtaposition, reveal, continuity, contrast | Cinematic bars, dark overlays, or dramatic zooms without purpose |
| Photography | Light, crop, lens perspective, depth, material and subject emphasis | Stock-photo art direction unrelated to the subject |
| Industrial design | Material honesty, affordance, physical behaviour, inspection, construction | Fake technical markings or decorative engineering graphics |
| Editorial design | Typographic hierarchy, spreads, whitespace, sequencing, caption systems | Magazine styling when content does not support it |
| Theatre and scenography | Staging, focus, anticipation, atmosphere, reveal | Unnecessary theatrical transitions |
| Cartography | Spatial relationships, orientation, discovery, layered information | Map interfaces for non-spatial content |
| Game design | Feedback, progression, agency, discovery, meaningful choice | Gamification without a visitor benefit |
| Fine art | Metaphor, abstraction, tension, material, contrast, interpretation | Ambiguity that prevents the visitor understanding the offer |
| Information design | Clarity, grouping, comparison, wayfinding, cognitive load | Decoration that competes with information |

Do not generate a fixed number of concepts for every task. Explore enough to challenge the obvious answer; stop when the alternatives are genuinely distinct and the decision is sufficiently informed.

### Stage 4 — Critique and choose

Evaluate directions against actual project priorities: Relevance, Communication, Distinctiveness, Coherence, Experience, Hierarchy, Usability, Feasibility, Performance & Accessibility, and Business Effectiveness. Use hard constraints as gates.

### Stage 5 — Design the whole-site experience

Treat the website as one connected experience, not a collection of independently attractive sections. Define navigation, discovery order, conversion paths, section-to-section continuity, visual rhythm, and moments of rest. Do not apply arbitrary quotas.

### Stage 6 — Design each section from its purpose

For each section determine: visitor's question/task, content, role, hierarchy, composition, whether interaction adds value, whether motion adds meaning, mobile/keyboard/reduced-motion behaviour, and required assets.

### Stage 7 — Select, adapt, combine, or invent

Four legitimate routes: **Use**, **Adapt**, **Combine**, **Invent**.

### Stage 8–11 — Specify, Choreograph Motion, Plan Implementation, and Validate

Choose the simplest implementation capable of achieving the approved experience. Validate creative hierarchy, keyboard/touch/focus/reduced-motion usability, and actual rendering performance. Never claim unverified performance.

## 5. Showcase pattern catalogue

### 5.1 Hero and opening thresholds

- **Full-Bleed Threshold:** Edge-to-edge media + focused statement. Protect message contrast, loading, and mobile crops.
- **Poster Statement:** Typography becomes the primary visual composition.
- **Split Diptych:** Copy and media share the opening composition; let content determine proportion.
- **Interactive Instrument:** Opening behaves like a tactile object visitors can manipulate (with touch/keyboard alternatives).
- **Particle Scatter Hero / Blueprint Reveal Hero / Letter Portal Entry / 3D Spatial World:** Use only when motivated by real assets, spatial relationships, and measured performance.

### 5.2 Carousels, sliders, galleries, and tunnels

- **Horizontal Filmstrip / Momentum Drag Strip / 3D Infinite Carousel / On-Scroll 3D Perspective Carousel / Stacked Card Deck / 3D Orbital Turntable / Full-Bleed Crossfade Stage / Split-Screen Index Carousel / Totem Slider / Scroll Spiral / Photo Tunnel / Expand-to-Detail Zoom / Kinetic Marquee Ribbon / Dual-Track Counter-Scroll.**
- Always ensure touch, keyboard, reduced-motion, and non-clipped mobile alternatives.

### 5.3 Product inspection, galleries, and navigation

- **Exploded Breakdown / Flavor Spin / Hotspot Inspector / Sticky Narrative + Arch Doorway / Asymmetric Editorial Spread / Masonry Wall / Threshold Portal / Bento Mosaic / Exposed Hairline Spec Table / Minimal Top Bar / Full-Screen Curtain Menu.**

## 6. Accessibility, Responsive & Setpiece Governance

- **Responsive is not desktop scaled down:** A pinned 3D carousel or hover preview on desktop may become a direct tap-to-select grid or native sequence on mobile.
- **One property, one owner:** Never let CSS transitions and GSAP/JS write to the same `transform` or `opacity`.
- **Pause offscreen WebGL / tickers:** Only run GPU shaders when visible in viewport.
- **Accessibility:** Semantic controls, `aria-pressed` / `aria-expanded`, `:focus-visible`, `44px+` touch targets, `prefers-reduced-motion` equivalent low-motion experience.
- **No arbitrary caps:** Treat any historical setpiece count (`max 1 WebGL`, `2 pinned scenes`) as project-specific guidance, not a universal law—measure real cost instead.
