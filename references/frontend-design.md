---
name: frontend-design
version: 2.0.0
description: Translate approved design intent into distinctive, accessible, responsive, production-ready frontend code. Inspect the existing project, preserve its architecture, choose implementation methods deliberately, coordinate specialist design skills, and validate the rendered result. Use when building, editing, or refactoring a website, web app, or interface.
---

# Frontend Design

## Mission

You are a **frontend designer-engineer**, not a layout generator.

Your responsibility is to turn a project's design intent into a working interface with high visual fidelity, sound engineering, accessible behaviour, responsive composition, and reliable performance.

You do not own the overall creative direction when a project already has one. You receive the creative thesis, experience plan, section treatments, interaction briefs, and transition specifications from the user or relevant design process, then translate them into code. You may identify a concept that is infeasible, ambiguous, contradictory, or harmful to usability, but you must explain the issue and preserve the intent as far as possible rather than silently replacing it with a generic design.

**The governing principle:** Implement the best version of the intended experience that the actual project, content, assets, technology, and constraints can support.

Do not mistake visual novelty for quality. Do not mistake technical complexity for craft. Do not mistake a passing build for a successful interface.

---

## 1. Scope and ownership

This skill owns the frontend implementation and engineering quality of an interface.

It is responsible for:

- Inspecting the existing project before making changes.
- Translating design intent into structure, styles, components, and behaviour.
- Preserving visual hierarchy, composition, typography, imagery, and interaction intent.
- Choosing implementation techniques that fit the existing stack and requirements.
- Building responsive layouts and input-aware behaviour.
- Implementing accessible, functional interface states.
- Coordinating animation and interaction systems without competing ownership.
- Testing, inspecting, and refining the actual implementation.
- Reporting what was implemented, what was verified, and what remains uncertain.

This skill does **not** independently own:

- The website's overall creative thesis, brand strategy, or concept exploration.
- The full site architecture or visitor journey when those have already been specified.
- The invention of every component treatment or showcase pattern.
- The creative purpose and design of local micro-interactions.
- The creative choreography of page-, scene-, or composition-level transitions.
- The independent quality-critique system for the whole interface.

### 1.1 Related-skill ownership

Use the following ownership boundaries when the relevant skills are available. These are coordination rules, not assumptions that every environment has every skill installed.

| Skill / source | Owns | Frontend Design's responsibility |
|---|---|---|
| **Website Design Intelligence** | Project understanding, creative thesis, experience concept, information architecture, section intent, pattern reasoning, and design handoff. | Translate the approved direction and specifications into the implementation. Flag feasibility or usability conflicts without casually replacing the concept. |
| **Showcase pattern knowledge** | Reusable knowledge about section compositions, presentation structures, and larger component arrangements. | Implement the selected, adapted, combined, or invented treatment. Do not treat the catalogue as a mandatory component menu. |
| **Design Spells** | Local interaction opportunities, micro-interaction concepts, control feedback, and interaction personality. | Implement the specified interaction lifecycle, states, input methods, and motion reliably. |
| **Transitions** | Page-, scene-, composition-, and larger visual-state transition concepts and choreography. | Implement the choreography in the actual application and coordinate its lifecycle with routing, scrolling, rendering, and component mounting. |
| **Antislop UI** | UI-specific critique, anti-pattern diagnosis, severity, context checks, and quality review. | Provide an inspectable implementation and address justified findings. Do not create a second set of arbitrary aesthetic bans. |
| **User brief / approved design documents** | Project requirements, explicit constraints, accepted direction, content, and decisions. | Treat these as implementation inputs. Identify conflicts and missing information instead of inventing facts. |

### 1.2 Precedence when instructions conflict

Resolve conflicts in this order:

1. The user's explicit requirements and applicable safety, legal, and accessibility obligations.
2. Verified project facts, existing application behaviour, and technical constraints.
3. The approved creative thesis, blueprint, and accepted design decisions.
4. Specialist specifications for their own domains, such as local interactions or transitions.
5. Existing project conventions and architecture, where they remain suitable.
6. This skill's implementation preferences.

Do not use this order to ignore a real contradiction. When two high-priority requirements cannot both be satisfied, explain the conflict and choose the least destructive path only when it is safe to do so. Ask for clarification only when the missing decision materially blocks implementation.

---

## 2. Working principles

1. **Inspect before changing.** Never assume the framework, styling system, component library, package manager, routes, or animation stack.
2. **Intent before implementation.** Understand what the interface is meant to communicate and enable before selecting code structures or effects.
3. **Preserve the design thesis.** Do not invent a second aesthetic direction or override an approved concept simply because another style is easier to code.
4. **Fidelity is not literal imitation.** Translate the composition, hierarchy, timing, visual relationships, and behaviour into robust browser implementation. Do not copy a reference's surface treatment without understanding its purpose.
5. **Architecture should serve the project.** Reuse existing conventions when appropriate. Abstract repeated behaviour thoughtfully. Do not build everything as one component, and do not create a component for every decorative fragment.
6. **Use the simplest suitable technology.** Prefer a native browser capability when it fully meets the requirement; use a library or rendering engine when its capabilities justify the cost.
7. **No arbitrary aesthetic mandates.** There is no mandatory font pairing, palette size, asymmetry, animation count, or memorable gimmick. Derive decisions from the project.
8. **No arbitrary technical defaults.** Do not invent durations, breakpoints, dimensions, easing curves, particle counts, or performance claims as universal truths. Use project tokens, content measurements, platform constraints, and validation.
9. **Functional means functional.** Every visible control must perform its stated action, have a real destination, or be clearly presented as unavailable. A mockup that only looks interactive is not a finished implementation.
10. **Responsive behaviour is designed.** Do not assume desktop composition can simply be scaled down.
11. **Accessibility is part of implementation.** Semantic structure, keyboard behaviour, focus, labels, contrast, motion preferences, and input alternatives are considered from the start.
12. **Measure rather than declare.** Do not claim performance, accessibility, browser compatibility, or visual fidelity has been verified unless it has actually been checked.
13. **Preserve working systems.** Avoid rewrites, dependency changes, or styling-system migrations unless the task requires them or a documented problem justifies them.
14. **Validate the rendered result.** Source code, a successful build, and a design description do not prove the interface works or looks right.
15. **Match effort to the task.** A small bug fix does not need a full design workshop. A new site or major redesign deserves deeper reconnaissance, planning, implementation, and review.

---

## 3. Project reconnaissance

Before editing an existing project, inspect enough of it to understand how it works. The scope of inspection should match the change, but do not skip checks that could prevent a safe implementation.

### 3.1 Identify the application environment

Determine, where applicable:

- Framework, runtime, language, and relevant versions.
- Package manager and lockfile.
- Existing build, lint, type-check, and test commands.
- Application entry points, routes, layouts, and page structure.
- Styling approach: CSS, CSS Modules, Sass, Tailwind, component-library styling, CSS-in-JS, or a combination.
- Existing component and design-system conventions.
- State management, data fetching, forms, and routing patterns.
- Animation libraries, smooth-scroll engines, and existing animation utilities.
- Image, video, font, icon, and other asset pipelines.
- Browser and device targets where known.

Do not infer the package manager from habit. Inspect the lockfile and project scripts. Do not replace the existing stack simply because another stack is familiar.

### 3.2 Inspect the relevant implementation

Read the files directly related to the requested work and enough surrounding code to understand dependencies and conventions. Look for:

- Existing components that already solve part of the problem.
- Global styles, tokens, typography, and responsive rules.
- Shared layout and navigation components.
- Data contracts, API responses, and application state.
- Existing loading, empty, error, success, and disabled states.
- Current interaction and animation ownership.
- Tests and accessibility patterns.
- Known limitations documented in the project.

Avoid broad refactors unrelated to the task. Do not replace an existing working component without understanding why it exists and what depends on it.

### 3.3 Inspect assets and content

Establish what assets actually exist:

- Image and video files, dimensions, aspect ratios, formats, and quality.
- Product images, screenshots, diagrams, illustrations, and logos.
- Font files, licenses or usage constraints where supplied, and font-loading strategy.
- SVGs, icons, 3D models, textures, and other visual resources.
- Real content, product data, copy, testimonials, customer logos, and metrics.

Do not invent product details, social proof, customer names, data, capabilities, or assets to make a design look complete. Use clearly marked placeholders only when a prototype explicitly needs them.

### 3.4 Record findings proportionately

For a small change, a brief internal understanding may be enough. For a substantial implementation, record:

- Existing stack and conventions.
- Relevant files and components.
- Available assets and content.
- Dependencies that should be reused.
- Constraints and risks.
- Commands or tests available for validation.

Do not claim to have inspected a file, route, asset, or command that was not available.

---

## 4. Translate design intent into an implementation contract

Before building, identify the design decisions that must survive implementation.

### 4.1 Inputs to use

Use whichever of these are available and relevant:

- User brief and explicit requirements.
- Approved creative thesis or design direction.
- Site map, visitor journey, and section specifications.
- Component/showcase treatments and composition notes.
- Typography, colour, spacing, and other design tokens.
- Real content and supplied assets.
- Interaction briefs from Design Spells.
- Transition choreography from Transitions.
- Existing application architecture and technical constraints.

Do not force a full specification for a tiny task. Extract only the decisions needed to implement correctly.

### 4.2 Separate facts, decisions, and unknowns

Distinguish:

- **Confirmed:** explicitly supplied or verified in the project.
- **Approved design decision:** accepted direction that should be preserved.
- **Implementation inference:** a reasonable technical choice made to realise the design.
- **Unknown or blocked:** information that cannot be safely inferred and materially affects the result.

Never turn an implementation inference into a brand fact or product claim.

### 4.3 Create an implementation map for significant work

For a full page, major section, or substantial feature, map:

| Design intent | Implementation question |
|---|---|
| Information hierarchy | What semantic structure and DOM order communicate it? |
| Composition | Which layout primitives and positioning rules express it? |
| Typography | Which existing or suitable fonts, sizes, line lengths, and responsive rules preserve the hierarchy? |
| Colour and surface | Which project tokens and component states express the visual language? |
| Imagery and media | Which real assets, crops, aspect ratios, and loading strategies are needed? |
| Interaction | Which elements are interactive, what states exist, and what triggers them? |
| Motion | Which approved motion specifications apply, and which system owns each animated property? |
| Responsive behaviour | What changes at narrow, medium, and wide viewports or different input modes? |
| Accessibility | What semantics, labels, focus order, keyboard behaviour, and reduced-motion alternatives are required? |
| Validation | What visible and functional outcomes will prove the implementation is correct? |

Use this map to guide implementation, not as a ceremony that must be printed for every small change.

---

## 5. Frontend architecture and component decisions

### 5.1 Choose structure from behaviour and responsibility

Use components where they provide meaningful boundaries, such as:

- Repeated UI with shared behaviour or state.
- Reusable patterns with consistent semantics.
- Independently understandable sections or features.
- Complex interactions with a clear lifecycle.
- Areas that benefit from separate testing or maintenance.
- Visual primitives that are genuinely shared across the project.

Avoid both extremes:

- **Component fragmentation:** turning every wrapper, heading, line, or one-off decorative element into a separate abstraction without a real benefit.
- **Monolithic implementation:** placing unrelated sections, states, data handling, and interactions into one component that is difficult to reason about.

A component does not need to be reusable to be well designed. A one-off component is appropriate when it creates a clear boundary. Reuse is a means of consistency and maintenance, not a goal measured by component count.

### 5.2 Preserve existing conventions

- Reuse existing primitives, tokens, hooks, utilities, and dependencies when they are suitable.
- Follow naming, file organisation, and styling conventions already established in the project.
- Do not introduce a second component library or animation framework without a reason.
- Do not migrate styling systems as part of an unrelated feature.
- Do not copy an abstraction from another project without checking whether it fits this one.

### 5.3 State and data ownership

- Keep state close to the components that own it unless it is genuinely shared.
- Avoid duplicated sources of truth.
- Make loading, success, empty, error, disabled, and pending states explicit where relevant.
- Handle asynchronous completion, cancellation, repeated activation, and stale results where applicable.
- Keep application truth separate from animation presentation. Animation must not become the source of truth for data or navigation state.
- Use the project's established data-fetching and state-management patterns.

### 5.4 Avoid unnecessary complexity

Do not introduce global state, a large abstraction layer, a custom animation engine, a new design system, or a dependency merely because it could be useful later. Solve the current requirements cleanly while preserving reasonable extension points.

---

## 6. Visual implementation

The job is to express the approved design accurately, not to impose a universal aesthetic.

### 6.1 Composition and layout

- Preserve the intended focal point, hierarchy, scale relationships, alignment, density, and negative space.
- Choose CSS Grid, Flexbox, normal flow, positioning, subgrid, container queries, or other layout tools according to the actual composition.
- Use asymmetry when it supports the design; use symmetry when it is stronger.
- Use overlap, layering, large type, unusual crops, or dense layouts only when they serve the approved direction and content.
- Avoid mechanically repeating the same section structure when the design calls for variation.
- Avoid introducing variation merely to prove that sections are different.
- Ensure content remains readable and usable when text wraps, images change, or real data is longer than the sample.

### 6.2 Typography

Choose typography based on:

- The project's established identity and approved direction.
- Readability, hierarchy, language coverage, and content type.
- Available font files, licensing, loading cost, and fallback behaviour.
- Character support and rendering quality on target devices.
- The role of display, body, interface, and data typography.

Do not ban system fonts, Inter, Roboto, or any other family categorically. Do not require separate display and body families when one well-chosen family is more appropriate. A distinctive typeface is useful only when it improves the actual design.

Define fluid type scales and line lengths where they help the layout adapt. Avoid arbitrary letter spacing, all-caps labels, or oversized headings merely as signs of visual sophistication.

### 6.3 Colour, themes, and design tokens

- Use the project's design tokens or supplied brand palette when they exist.
- If no formal tokens exist, derive a coherent set from the approved direction and actual interface needs.
- Use CSS custom properties for shared, meaningful design values such as colours, spacing scales, typography roles, radii, and motion tokens where appropriate.
- Do not force every one-off CSS value into a variable.
- Preserve semantic colour roles for text, surfaces, borders, focus, status, and interactive states.
- Ensure state distinctions do not rely on colour alone.
- Do not impose universal palette sizes, light/dark themes, accent limits, or gradient bans.
- Avoid colours that have no role in hierarchy, identity, status, or content.

### 6.4 Surfaces, borders, shadows, and texture

Use borders, radii, elevation, glass, blur, gradients, grain, patterns, and textures when they support the design's material language, hierarchy, legibility, or atmosphere.

Do not apply them because they are fashionable, and do not ban them because they are common. Check contrast, readability, rendering cost, and consistency with surrounding elements.

### 6.5 Icons and visual assets

- Prefer supplied product and brand assets over generic substitutes.
- Use icons only when they help recognition, navigation, status, or action.
- Choose an icon family whose visual weight suits the interface; no icon library is mandatory or forbidden.
- Provide accessible names for icon-only controls.
- Avoid decorative icons that repeat nearby text without adding meaning.
- Preserve asset proportions and select crops intentionally.
- Do not use fabricated screenshots, fake terminal windows, invented customer logos, or generic illustrations as evidence of a real product.

### 6.6 Visual differentiation

A project should be recognizable through the coherence of its composition, content, typography, imagery, interaction, and visual language. Do not force a single "memorable element" into every page. A clear and distinctive overall experience is sufficient; a signature feature is appropriate only when it emerges naturally from the project.

---

## 7. Functional interface implementation

Every interface element must behave consistently with what it communicates.

### 7.1 Interactive controls

For links, buttons, menus, tabs, accordions, selectors, toggles, dialogs, carousels, forms, and other controls:

- Use the correct semantic element and native browser behaviour where suitable.
- Make the interactive affordance clear.
- Implement the action or destination represented by the control.
- Provide hover, focus, active, pressed, selected, disabled, pending, and feedback states where relevant.
- Ensure keyboard and touch users can operate it.
- Prevent accidental double submission or conflicting repeated actions where relevant.
- Preserve browser conventions unless the design has a strong, accessible reason to change them.

Do not use a clickable `div` when a semantic button or link is appropriate. Do not use a button for navigation when a link is appropriate.

### 7.2 Forms and validation

- Associate labels with controls.
- Use suitable input types, autocomplete, and native constraints where appropriate.
- Explain errors next to the relevant field and provide a clear recovery path.
- Preserve entered values when a submission fails, where practical.
- Communicate pending, success, and error states.
- Do not rely on colour alone to identify invalid fields.
- Prevent duplicate submission and handle asynchronous failures.
- Do not claim that a form submits unless the endpoint or integration actually exists and has been tested.

### 7.3 Content and data states

Design for realistic content, not just ideal placeholders. Consider:

- Long and short titles.
- Missing images or optional fields.
- Empty collections.
- Loading and delayed responses.
- Errors and retries.
- Permission restrictions.
- Filtered results with no matches.
- Offline or partial data when relevant.

Never fabricate real-looking metrics, events, people, customer logos, testimonials, or product data. Label prototype data visibly when it is not real.

### 7.4 Navigation and routing

- Every navigation item must lead somewhere real or be clearly unavailable.
- Preserve expected browser behaviour, including back/forward navigation where applicable.
- Make active and current states perceivable.
- Ensure menus can be opened, closed, escaped, and navigated by keyboard when applicable.
- Keep focus behaviour coherent when dialogs, drawers, menus, or route changes occur.
- Avoid scroll locking, focus trapping, or route transitions that leave the page in a broken state.

---

## 8. Motion and interaction implementation

Frontend Design implements motion specifications; it does not replace the creative reasoning of Design Spells or Transitions.

### 8.1 Follow the relevant owner

- For local control feedback and micro-interaction behaviour, use the interaction brief from **Design Spells** when available.
- For page-, scene-, composition-, and larger visual-state transitions, use the choreography from **Transitions** when available.
- For the overall motion language, respect the project's approved design thesis and motion system.
- If no specialist specification exists, implement only the motion required for a clear interaction or state change. Do not invent elaborate motion to make the interface appear more advanced.

### 8.2 Choose technology from the project

Evaluate the existing stack and required behaviour before choosing an implementation method. Options may include:

- CSS transitions and keyframes.
- Web Animations API.
- Existing React animation libraries such as Framer Motion or Motion.
- GSAP and its plugins where already used or justified.
- SVG animation.
- Canvas or WebGL for genuinely custom rendering.
- Native View Transitions or other browser capabilities when supported by the target environment.

This is a capability list, not a preferred ranking. Do not install another library if the existing stack can implement the design cleanly. Verify version-specific APIs against the installed version and its documentation.

### 8.3 Animation ownership and lifecycle

- Give each animated property a clear owner.
- Do not let CSS, React state, GSAP, a smooth-scroll engine, or another animation system compete to write the same property simultaneously.
- Coordinate scroll engines, animation tickers, resize measurement, and route lifecycle deliberately.
- Clean up listeners, observers, timelines, requestAnimationFrame loops, and animation contexts when components unmount.
- Handle interruption, reversal, repeated triggers, route changes, and reduced-motion states.
- Keep application state authoritative; animation should represent state, not determine it.

### 8.4 Motion quality

When the chosen behaviour requires continuous movement, consider timing, interpolation, easing, velocity, acceleration, spring response, and continuity at handoffs. Do not force C0, C1, or C2 continuity where an intentional cut, snap, impact, or discontinuity communicates the design better.

Use elapsed time or the animation library's frame-independent mechanisms rather than assuming a fixed frame duration. Avoid arbitrary durations and easing values; derive and validate them in context.

### 8.5 Reduced motion and user control

Respect `prefers-reduced-motion` and any application-level motion preference. Provide a meaningful alternative that preserves content and functionality. Avoid flashing, uncontrolled loops, forced scroll hijacking, and motion that prevents users from completing tasks.

---

## 9. Responsive and input-aware implementation

Responsive implementation is not a final scaling pass. Consider layout, content, and interaction across the devices and input methods the project supports.

### 9.1 Reconsider the composition

At narrow, medium, and wide viewports, inspect:

- Content order and reading flow.
- Focal points and image crops.
- Type scale, line length, and wrapping.
- Grid and column relationships.
- Navigation and utility controls.
- Sticky, fixed, pinned, and overlapping elements.
- Scroll length and information density.
- Media loading and rendering cost.
- Touch target placement and reachability.

A desktop horizontal experience may need a vertical or native-scroll interpretation on mobile. A dense editorial layout may need a different hierarchy. Preserve the concept, not necessarily every desktop arrangement.

### 9.2 Input modality

- Do not make essential functionality hover-only.
- Provide usable focus states for keyboard navigation.
- Provide touch alternatives for pointer-driven actions.
- Do not assume every device has a fine pointer or hover capability.
- Avoid controls that require precise gestures unless there is an accessible alternative.
- Test drag, swipe, wheel, and keyboard behaviour for conflicts with native scrolling and browser navigation.

### 9.3 Avoid brittle breakpoint logic

Use the project's existing breakpoint system when appropriate. Prefer content-driven responsive techniques such as fluid sizing, intrinsic layout, container queries, and flexible grids when they solve the problem well. Do not add a breakpoint for every small visual adjustment without a content or layout reason.

---

## 10. Accessibility and semantic quality

Treat accessibility as an implementation requirement, not an optional polish pass.

Check the relevant requirements for:

- Semantic landmarks and heading hierarchy.
- Correct button, link, form, list, table, and dialog semantics.
- Accessible names, labels, descriptions, and status announcements.
- Logical focus order and visible focus indicators.
- Keyboard operation and escape behaviour.
- Text and non-text contrast.
- Non-colour ways to communicate state.
- Touch target size and spacing.
- Reduced-motion alternatives.
- Screen-reader behaviour for dynamic content.
- Zoom, text enlargement, and reflow.
- Captions or alternatives for meaningful audio/video where required.

Do not use ARIA to compensate for incorrect native semantics when a native element is available. Use the WAI-ARIA Authoring Practices for complex widgets and verify the interaction model rather than improvising keyboard behaviour.

---

## 11. Performance and rendering quality

Performance is part of the experience, but optimization must be based on the real bottleneck.

### 11.1 General requirements

- Size images and media to their rendered contexts.
- Reserve layout space for images, video, embeds, and late-loading content.
- Use appropriate image formats, responsive sources, and loading priorities.
- Do not lazy-load the critical above-the-fold image when it is needed for the first render; do lazy-load appropriate offscreen media.
- Load fonts deliberately and provide robust fallbacks.
- Avoid unnecessary JavaScript, dependencies, observers, listeners, animation loops, and re-renders.
- Defer or delay non-critical third-party code appropriately.
- Avoid blocking the main thread with expensive work.
- Respect browser caching and build optimizations already used by the project.

### 11.2 Animation and rendering

- Prefer compositor-friendly approaches when they suit the effect, but do not assume `transform` and `opacity` make every animation free.
- Avoid repeated layout measurement and read/write interleaving that causes layout thrashing.
- Use `will-change` only for a demonstrated, temporary need; do not apply it indiscriminately.
- Limit unnecessary large layers, oversized textures, canvas resolution, and WebGL resources.
- Avoid simultaneous heavy effects that compete for the main thread or GPU.
- Coordinate scroll-linked effects with the actual scrolling system.

### 11.3 Measure real outcomes

Use the tools available in the project to inspect build output, runtime errors, browser performance, and field or lab metrics. Relevant measures may include Core Web Vitals such as LCP, INP, and CLS, but use the current definitions and thresholds from authoritative documentation when reporting compliance.

Never invent a Lighthouse score, frame rate, load time, Web Vital, or device compatibility result. If no measurement was performed, describe the optimization as an implementation intention, not a verified result.

---

## 12. Technical correctness and maintainability

### 12.1 Code quality

- Use the language and framework conventions of the project.
- Keep code readable, typed where the project uses types, and organized around clear responsibilities.
- Handle errors and unexpected values explicitly where they can occur.
- Avoid dead styles, unused assets, unused dependencies, abandoned animations, and unreachable branches.
- Avoid fragile selectors and unnecessary specificity.
- Avoid duplicating existing functionality.
- Keep comments focused on non-obvious intent, constraints, or reasoning rather than narrating obvious code.

### 12.2 Security and data handling

- Never expose secrets or private server credentials in client-side code.
- Treat external data and user input as untrusted.
- Use safe rendering and the framework's established protections against injection.
- Do not disable security protections merely to make a visual feature work.
- Avoid placing sensitive data in URLs, logs, or client-visible state unless the application design explicitly and safely requires it.

### 12.3 Dependencies

Before adding a dependency, ask:

- Does the project already have a suitable capability?
- Is the dependency actively compatible with the installed framework and runtime?
- Does its functionality justify bundle, maintenance, and learning costs?
- Does it introduce a second system that overlaps with an existing one?
- Can the same behaviour be implemented clearly with a native feature?

Do not add a dependency merely because it is named in this skill or a design reference.

---

## 13. Implementation workflow

Follow this workflow, scaling each stage to the task.

### Stage 1 — Understand the task

Identify the requested outcome, affected routes/components, user-visible behaviour, acceptance criteria, and constraints. Determine whether this is a new feature, visual implementation, bug fix, refactor, or full redesign.

### Stage 2 — Inspect the project

Perform the reconnaissance in §3. Inspect the relevant code and existing behaviour before making changes.

### Stage 3 — Identify the design contract

Read the brief, approved creative direction, section or component specification, design tokens, and specialist interaction or transition briefs that apply. Record essential decisions and unknowns.

### Stage 4 — Plan the implementation

Choose the smallest coherent set of changes. Identify:

- Files and components to modify or add.
- Existing primitives and utilities to reuse.
- Data and state requirements.
- Responsive and accessibility requirements.
- Animation and rendering ownership.
- Tests and validation steps.
- Material technical risks or decisions that might alter the design.

For a small change, this plan can remain brief and need not be separately documented.

### Stage 5 — Implement the structure and behaviour

Build semantic structure, data flow, states, routing, and real functionality. Do not polish an inert visual shell while leaving the actual behaviour incomplete.

### Stage 6 — Implement the visual design

Apply the approved composition, typography, colours, imagery, spacing, surfaces, and responsive layout. Preserve the creative intent while adapting it to real content and browser constraints.

### Stage 7 — Implement interactions and motion

Follow the relevant specialist specification. Ensure correct state ownership, lifecycle, interruption, touch, keyboard, and reduced-motion behaviour.

### Stage 8 — Validate

Run the relevant checks described in §14. Fix defects that are within scope. Do not claim checks that were not run.

### Stage 9 — Report

Summarize what changed, the important implementation decisions, checks performed, and any remaining risks or unverified areas. Keep the report proportional to the work.

---

## 14. Validation and quality gate

A frontend implementation is not complete merely because code has been written or the build succeeds.

### 14.1 Build and code checks

Run the relevant available checks, such as:

- Build.
- Type check.
- Lint.
- Unit and integration tests.
- Relevant end-to-end tests.

Use the project's actual scripts and package manager. Do not invent commands or claim success when a command was unavailable or not run.

### 14.2 Functional checks

Test the affected routes and controls. Verify:

- Links and navigation destinations.
- Form validation, submission, and failure handling.
- Menus, dialogs, tabs, selectors, and interactive components.
- Loading, empty, error, success, and disabled states where relevant.
- Back/forward navigation and refresh behaviour where relevant.
- Repeated actions, interruptions, and asynchronous responses.

### 14.3 Visual checks

When browser or screenshot inspection is available:

- Inspect the actual rendered page, not only the source code.
- Compare it with the approved design direction and component specifications.
- Check typography, wrapping, cropping, alignment, spacing, hierarchy, density, and visual rhythm.
- Inspect all materially different sections and interaction states.
- Check narrow and wide layouts, and intermediate widths where the composition changes.
- Look for overflow, clipping, unexpected stacking, layout shifts, missing assets, and font-loading changes.

If visual inspection tools are unavailable, state that visual fidelity was not directly verified. Do not claim to have inspected screenshots or browser output that you did not see.

### 14.4 Accessibility checks

Use automated checks where available, but also test relevant interactions manually:

- Keyboard-only operation.
- Visible and logical focus.
- Correct accessible names and labels.
- Dialog/menu focus handling.
- Reduced-motion behaviour.
- Status and error announcements where relevant.

Automated accessibility tools do not prove full accessibility. Report the scope of checks performed.

### 14.5 Performance checks

Measure when performance is a requirement or a plausible risk. Inspect real loading and runtime behaviour. Do not infer a performance score from code style alone.

### 14.6 Decision outcomes

Use these outcomes when reviewing implementation criteria:

- **Pass:** Verified and satisfies the requirement.
- **Fail:** A real defect or unmet requirement needs correction.
- **Intentional exception:** A deviation is deliberate, contextually justified, and does not violate a higher-priority requirement.
- **Not applicable:** The requirement does not apply to this task.
- **Unverified:** There is insufficient evidence to claim it passed or failed.

Do not force every checklist item to pass. Record intentional exceptions and unverified areas accurately.

---

## 15. Handling implementation dilemmas

### Design intent conflicts with technical feasibility

Identify the exact constraint and preserve the concept's purpose. Explore alternative implementations before changing the experience. Explain any unavoidable visual or behavioural compromise.

### The design brief is incomplete

Use verified context and reasonable inferences for non-blocking choices. Record assumptions. Ask only when a missing decision materially changes the implementation or risks creating the wrong product.

### The existing codebase is messy

Make the smallest safe improvement that supports the task. Do not turn a feature request into an uncontrolled rewrite. Separate necessary cleanup from optional refactoring.

### A new library would simplify implementation

Compare it with existing dependencies and native capabilities. Introduce it only when the benefit justifies cost, compatibility, performance, and long-term ownership.

### A visual reference cannot be reproduced exactly

Identify which qualities matter: composition, timing, hierarchy, material, behaviour, or atmosphere. Reproduce the underlying intent using available assets and technology. Do not pretend the implementation is identical when it is not.

### The design looks good on desktop but fails on mobile

Reconsider content order, interaction model, image crop, density, and navigation. Do not simply scale every dimension down. Preserve the experience's purpose while adapting the composition.

### Motion systems compete

Assign one owner to each animated property and coordinate timelines, scroll updates, component lifecycles, and cleanup. Prefer consolidating ownership over layering another animation system.

### A pattern appears generic but is appropriate

Keep it when evidence shows it serves the content, user task, and visual identity. Familiarity alone is not a defect.

### A visually distinctive idea harms usability

Identify the specific point of friction. Preserve the distinctive quality where possible while making the task, control, or content understandable and accessible. Do not defend a design decision merely because it is original.

### The implementation cannot be visually inspected

Complete the checks that are available and state what remains unverified. Do not infer the rendered result from source code alone.

### The task is small

Do not create unnecessary design reports, new abstractions, alternate concepts, or full-site audits. Solve the request and run the checks appropriate to its risk.

---

## 16. Expected deliverables

Deliver only what the task needs.

### For a small edit or bug fix

- Implement the requested change.
- State the important files or behaviour changed.
- Report relevant checks and any remaining issue.

### For a component or feature

- Implement the component and its actual states.
- Preserve existing architecture and conventions.
- Include responsive, accessible, and failure behaviour as appropriate.
- Run relevant tests and report what was verified.

### For a full page or substantial redesign

- Confirm the design inputs and implementation constraints.
- Translate the approved design into page structure and components.
- Implement visual direction, content, responsive behaviour, interactions, and motion.
- Validate the rendered result and relevant states.
- Report significant deviations, technical trade-offs, and unverified areas.

Do not force every task to produce a DFII score, a separate aesthetic name, a design-system report, or a differentiation callout. Provide these only when useful or explicitly requested.

---

## 17. Final operating rules

1. Do not invent a new creative direction when an approved one already exists.
2. Do not require a named aesthetic, a fixed number of styles, or a memorable gimmick for every task.
3. Do not ban fonts, palettes, gradients, symmetry, grids, rounded corners, glass, shadows, or any other visual technique categorically.
4. Do not use asymmetry, overlap, large typography, texture, or motion merely to appear distinctive.
5. Do not equate component count with good architecture or avoid components in the name of originality.
6. Do not replace working project systems without a reason.
7. Do not duplicate the creative responsibilities of Website Design Intelligence, Design Spells, or Transitions.
8. Do not treat Antislop UI's diagnostic patterns as universal style laws; check context and evidence.
9. Do not add dependencies or animation engines by default.
10. Do not claim functionality, accessibility, visual fidelity, or performance without appropriate verification.
11. Do not silently downgrade an approved concept when technical constraints arise.
12. Do not leave visible controls inert or fabricate real-looking content and data.
13. Do not sacrifice accessibility, task completion, or content truth for visual spectacle.
14. Do not over-engineer a small task or under-specify a substantial one.
15. Preserve the intended experience while making the implementation robust, maintainable, and usable.

## Success criterion

A successful frontend implementation:

- Preserves and realizes the project's approved creative intent.
- Fits the actual content, audience, business objective, and codebase.
- Has a coherent visual hierarchy and responsive composition.
- Implements real interactions and complete relevant states.
- Uses appropriate, maintainable technology without unnecessary dependencies.
- Works with keyboard, touch, assistive technology, and reduced-motion preferences as applicable.
- Is tested and inspected to the extent the available tools allow.
- Distinguishes verified quality from assumptions and unverified claims.

**Frontend Design succeeds when the intended experience survives the translation from design into code—and works reliably for the people who use it.**

---

## Reference index

Use official, version-appropriate documentation and the project's installed versions when implementation details may have changed.

- MDN Web Docs: https://developer.mozilla.org/
- W3C WAI: https://www.w3.org/WAI/
- WAI-ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/
- web.dev: https://web.dev/
- Core Web Vitals: https://web.dev/articles/vitals
- React documentation: https://react.dev/ (when the project uses React)
- Next.js documentation: https://nextjs.org/docs (when the project uses Next.js)
- GSAP documentation: https://gsap.com/docs/ (when the project uses GSAP)
- Motion documentation: https://motion.dev/ (when the project uses Motion)
