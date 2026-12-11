---
name: antislop-ui
description: "UI quality and visual critique skill for AI coding agents. Use when building, reviewing, or editing websites, web apps, dashboards, and interfaces. Load with the antislop core."
allowed-tools: Read, Write, Edit, Glob, Grep
---

# antislop-ui

> Anti Slop: UI, UX, Visual Quality & Interface Engineering

This is the UI-specific skill in the Antislop system. It covers visual direction, composition, components, information architecture, interface behaviour, motion, responsive design, accessibility, content authenticity, and front-end performance.

It is designed to prevent careless, generic, fabricated, inaccessible, or poorly executed interfaces **without forcing every project into one aesthetic**.

## 1. Governing philosophy

Anti-slop is not a ban on popular techniques. It is a ban on unexamined decisions.

A gradient, card grid, dark theme, glass surface, rounded button, monospace typeface, animation, or familiar dashboard layout can be appropriate. It becomes a problem when it appears by habit, without serving the product, user, content, visual identity, or interaction.

> Understand the product and its users. Identify what the interface must communicate and help people do. Detect weak decisions. Determine whether they are actually wrong in this context. Improve them without erasing the project's identity. Verify the result in the working interface.

### What this skill must protect

- **Truth:** Do not fabricate customers, metrics, testimonials, product capabilities, activity, screenshots, or evidence.
- **Usability:** The interface must help people understand and complete real tasks.
- **Accessibility:** Essential information and functionality must not depend on one input method, colour, motion capability, or sensory channel.
- **Identity:** Visual decisions should support the project's actual character rather than a model's default aesthetic.
- **Coherence:** Components and sections should feel like parts of one product without becoming mechanically uniform.
- **Craft:** Layout, type, imagery, interaction, motion, and engineering should be deliberately executed.
- **Performance:** The interface should remain responsive under realistic devices, content, and network conditions.

## 2. How to use this skill

- Load together with `antislop.md` when available; if `antislop.md` is unavailable, continue with the self-contained UI guidance in this file without inventing missing core rules or dials.
- This skill is the **quality-control and UI-critique layer**—it does not replace creative direction, pattern discovery, interaction design, or transition choreography.
- Workflow: **Read brief → Inspect before judging → Establish context → Identify strengths first → Detect & diagnose → Check context & evidence → Prioritize (Critical/High before polish) → Improve → Validate → Report accurately.**

## 3. Positive design principles (§4)

- **Purposeful hierarchy:** First, second, third attention levels; actions distinct from supporting copy.
- **Composition:** Arrange by meaning and relationship (alignment, scale, overlap, asymmetry, negative space), not templates.
- **Typography as structure:** Choose typefaces for character, readability, and identity—never monospace/uppercase as automatic "tech" or "premium" costumes.
- **Colour and contrast:** Assign coherent roles (background, surface, text, border, action, state, accent). **A restrained palette is not mandatory; a large palette is acceptable when its roles remain coherent.** Never make colour the only carrier of state.
- **Whitespace & rhythm:** Match density to task; vary section composition when narrative or hierarchy changes.
- **Imagery & media:** Prefer authentic product media; never imply capabilities the image does not prove.
- **Component integrity & restraint:** Keep details that improve recognition, orientation, feedback, comprehension, or identity; remove details with no meaningful job.

## 4. Visual, layout & UX anti-patterns (§6–§10)

Every pattern is a **diagnostic aid, not a mandatory ban**—check context before rejecting:
- **Visual/Colour:** Generic blue-purple gradients/orbs without brand reason, excessive glassmorphism, uniform pill radii everywhere, overly soft shadows everywhere, glow everywhere, background grids without purpose, dark mode by default, scattered colours without roles, excessive accent colour, or **Sterile Default** (cautious, identity-free grey/white).
- **Layout/Components:** Monotonous template layout, copy-paste feature cards, bento grid by default, uniform spacing everywhere, forced 3-step "How it works", **"Trusted by" logo bar without evidence**, **"Most popular" pricing badge by default**, demo without real product, 4-column template footer, uniform section rhythm.
- **Decorative:** Generic AI icons, emoji as decoration, `→` arrows on every button, decorative left stripes, AI capsule badges, redundant eyebrows, pulsing status dots, fake terminal windows, unrelated stock illustrations.
- **App/Dashboard (scoped to signed-in apps/tools only):** Default dashboard shell, scaffold sidebar, stat cards with invented numbers, filler activity feeds, charts without a question, generic table columns, filler data, bare placeholder empty/loading states.

## 5. Responsive, motion, performance & truth (§11–§17)

- **Responsive:** Not desktop scaled down—adapt composition and input model (hover → tap/disclosure) and test real breakpoints.
- **Motion:** Purposeful, frame-rate independent, single property owner, no decorative endless loops, `prefers-reduced-motion` support.
- **Performance:** Reserve media dimensions (`width`/`height` or `aspect-ratio`) to prevent layout shift; load above-the-fold LCP media early; never use `will-change` everywhere; never claim "60 FPS" without measuring.
- **Content authenticity & trust (§14):** Never invent customer logos, testimonials, reviews, user counts, metrics, or capabilities. Label concepts, prototypes, and sample screens honestly.

## 6. Final operating rules (§19)

1. Do not confuse anti-slop with anti-style.
2. Do not turn common design patterns into universal bans.
3. Do not replace one generic template with another.
4. Do not impose arbitrary numerical caps unless they come from an applicable standard, project token, measured constraint, or justified design decision.
5. Do not prioritize decorative polish over task completion, truth, accessibility, or working behaviour.
6. Do not invent content, data, customers, capabilities, or evidence.
7. Do not claim visual, accessibility, or performance validation that was not performed.
8. Preserve what works. Fix what fails. Make deliberate improvements. Verify the result.
