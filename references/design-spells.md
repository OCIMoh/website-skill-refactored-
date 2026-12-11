---
name: design-spells
description: Discover, invent, adapt, implement, and validate thoughtful micro-interactions and interface details that improve usability, communicate personality, and create memorable moments without adding unnecessary effects.
risk: safe
source: community
date_added: "2026-03-07"
updated: "2026-12-11"
---

# Design Spells

## Purpose

Help the agent make the small moments of an interface feel intentionally designed: a button response, a product detail reveal, a loading state, a copy confirmation, a gesture, an empty state, or a playful discovery.

This is **not** an instruction to add animation or novelty to every component. It is a system for discovering when a small interaction can make an experience clearer, easier, more expressive, or more memorable—and for deciding when the existing behaviour should remain unchanged.

The goal is not to make users notice the effects. The goal is to make the interface feel considered.

## Governing principle

> Make every interaction as thoughtful as it needs to be. Add delight only when it supports the user's task, the product's character, or a meaningful moment. Restraint is a valid design decision.

Use this priority order when goals conflict:

1. User safety, task completion, and truthful system behaviour.
2. Clarity, predictability, and useful feedback.
3. Accessibility, reliability, and consistency.
4. Product identity and emotional quality.
5. Surprise, playfulness, and decorative delight.

A lower-priority goal must not damage a higher-priority one.

---

## 1. Scope and boundaries

Use this skill for **local interface interactions and details**, including:

- Controls: buttons, toggles, selectors, sliders, tabs, menus, tooltips, and contextual actions.
- Feedback: pressed, selected, copied, saved, submitted, loading, success, warning, and error states.
- Content interactions: image inspection, galleries, product variants, expandable details, previews, and disclosure.
- Forms: focus, validation, submission, progress, recovery, and confirmation.
- Navigation details: menu opening, active-item feedback, breadcrumbs, and small navigation responses.
- Gestures: drag, swipe, long press, pull to refresh, and other touch or pointer actions.
- Empty, unavailable, permission, and 404 states.
- Small moments of personality, playfulness, celebration, and discovery.

### Boundaries with related skills

- **Website design intelligence** owns the overall experience, creative thesis, information architecture, and project-wide design direction.
- **Transitions** owns how larger scenes, pages, compositions, or visual states connect. This skill may own a local control-state animation, but should hand off page-level or scene-level choreography.
- **Design Spells** owns the details of how a local action is presented, how its state is communicated, and how its interaction feels.

---

## 2. When to use & when not to add a spell

Activate when designing/refining an interactive component, auditing unclear feedback, or adding loading/empty/error/success states.

**Keep or Remove** instead of adding a spell when the interaction is already clear, would slow down a frequent task, relies on hover-only on touch, or adds fragility without proportionate benefit.

---

## 3. Opportunity discovery & lifecycle (§4–§8)

Before designing a non-trivial interaction, state the problem:
> When [user/context], they need to [goal]. The current interface [problem or gap]. A better interaction should [desired user outcome].

Define all applicable lifecycle states (Idle, Hover, Focus-visible, Pressed, Selected, Loading, Success, Error, Interrupted, Repeated activation):
- Visual state must reflect real application state (never leave stale success stamps after inputs change).
- Never rely on colour or animation alone to communicate status.
- Respect `prefers-reduced-motion` and provide keyboard + touch parity (`<button>`, `:focus-visible`, `aria-pressed`, arrow-key navigation where appropriate, `aria-live="polite"` for status updates).

---

## 4. Performance, project language & final quality rules (§12–§19)

- Follow the project's existing stack (GSAP, CSS, etc.)—do not introduce a new animation library for a tiny interaction.
- Never let multiple animation systems compete for ownership of the same property.
- **Remove-or-keep test:** If removing the detail wouldn't make the experience less clear, usable, expressive, or memorable, remove it.
- Always consider the simpler alternative and be willing to leave a good interaction alone.
