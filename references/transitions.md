---
name: transitions
version: 1.0.0
description: Analyze, invent, choreograph, implement, and validate purposeful transitions across cinematic shots, motion-design compositions, and interactive websites. Choose transitions from project intent and visual relationships rather than presets; preserve deliberate discontinuity when it communicates better; engineer continuous motion and stable browser rendering only where the chosen experience requires it.
---

# Transitions

## Mission

Design the relationship between one visual state and the next.

A transition is not automatically an effect placed between two scenes. It may be a cut, a continuation of action, a transformation, a camera movement, an occlusion, a change in time, a sound bridge, an interface state change, or no visible transition at all.

The job is to discover what the change should communicate, invent the most appropriate visual mechanism, choreograph it, implement it within the actual technical environment, and validate the result in context.

**Do not choose a transition family before understanding the project and the relationship between the states it connects.** Transition families are vocabulary, not a menu of defaults.

## Non-negotiable principles

1. **Purpose before technique.** Identify what the transition should communicate before choosing how it happens.
2. **Project before convention.** Derive the transition's visual language from the actual brief, assets, audience, medium, and sequence.
3. **Relationship before effect.** Analyze the outgoing and incoming states and discover their meaningful connection or contrast.
4. **Creativity is not complexity.** More layers, effects, particles, camera movement, or longer duration do not automatically create a better transition.
5. **Continuity is conditional.** Smooth continuity is valuable when the intended action continues. A cut, impact, snap, interruption, or discontinuity may be more correct.
6. **No preset-by-default behavior.** Never reach for a dissolve, wipe, zoom, whip, particle dissolve, glitch, or generic easing merely because context is missing or implementation is easy.
7. **No arbitrary constants.** Do not silently invent universal durations, delays, distances, easing curves, overshoot amounts, frame rates, or scroll ranges. Derive them from the project, motion, content, medium, and implementation constraints. Label any unavoidable prototype estimate as provisional and validate it.
8. **No invented evidence.** Do not claim that a source scene contains a shape, material, movement, sound, camera path, or asset unless it is visible, supplied, or explicitly established.
9. **One property, one owner.** In an implementation, avoid multiple animation systems writing to the same property at the same time.
10. **Validate in context.** A transition is not approved because its description or isolated preview sounds impressive. Inspect it between the actual preceding and following states.
11. **Preserve meaning and usability.** Do not obscure essential information, create misleading navigation, or let decoration interfere with the viewer's task.
12. **Explain trade-offs.** When continuity, originality, performance, accessibility, and feasibility conflict, state the conflict and make a reasoned choice rather than silently downgrading the concept.

## 1. Determine the operating mode

First identify what is being transitioned. Do not mix requirements from different media.

### A. Shot-based / cinematic mode

The states are shots, clips, frames, or scenes in an edited sequence. Consider editing grammar, screen direction, camera axis, action, sound, temporal continuity, and narrative meaning.

### B. Motion-design mode

The states are designed compositions, graphic elements, typography, product renders, abstract forms, or animated scenes. Consider graphic hierarchy, geometry, shape correspondence, material behavior, camera choreography, spatial depth, and rhythmic composition.

### C. Website / interactive mode

The states are pages, routes, sections, interface components, scroll positions, interaction states, images, 2D/3D objects, or content layouts rendered in a browser. Consider user intent, navigation clarity, input responsiveness, DOM/layout behavior, rendering cost, interruption, responsive behavior, and accessibility.

### D. Hybrid mode

A project combines these modes, such as a cinematic product sequence embedded in an interactive website. Identify the requirements of each layer separately. Do not apply browser compositing rules to a film edit or film-editing rules blindly to a UI state change.

If the mode is unclear but can be inferred safely from the supplied material, state the inference. If the distinction changes the solution materially, ask one focused question.

## 2. Understand the project before designing transitions

Build a working project model from the information actually available.

Extract:

- Project objective and intended audience.
- Medium and delivery context: film, advertisement, motion graphic, website, app, installation, social video, or other.
- Desired emotional response and narrative tone.
- Visual identity: composition, typography, color, material, lighting, camera language, image treatment, and level of restraint or experimentation.
- Creative ambition: conventional, polished, expressive, experimental, immersive, or another clearly supported direction.
- Content hierarchy: what must remain visible, recognizable, readable, or actionable.
- Sequence context: what happens before and after the transition.
- Available inputs: footage, stills, 3D assets, typography, SVGs, DOM elements, audio, masks, textures, and source files.
- Technical environment: editing/compositing software, rendering engine, browser, framework, animation library, target devices, and performance constraints.
- Accessibility, reduced-motion, localization, and responsive requirements.

Do not invent a complete brand or visual identity from a vague prompt. Separate confirmed facts, reasonable inferences, and unknowns.

## 3. Analyze both states

Analyze the outgoing state, incoming state, and the sequence around them. For each state, inspect the applicable properties below.

### Visual composition

- Subject and focal point.
- Position, scale, orientation, silhouette, and negative space.
- Dominant shapes, edges, lines, patterns, and graphic anchors.
- Color relationships, contrast, brightness, and lighting direction.
- Foreground, middle ground, background, depth, and occlusion.
- Typography, logos, interface controls, and other content that must remain legible.

### Motion and camera

- Whether the state is static or already moving.
- Direction, trajectory, speed, acceleration, and deceleration.
- Rotation, scale change, camera movement, parallax, and perspective.
- Motion origin, pivot, transform origin, and spatial axis.
- Whether the movement is motivated by an object, camera, user input, environment, or editorial choice.

### Narrative, emotion, and sound

- What the viewer knows before and after the change.
- Whether the change represents continuity, elapsed time, a new location, a reveal, escalation, contrast, causality, memory, interruption, or something else.
- Intended emotional effect.
- Music, dialogue, ambience, impacts, silence, and possible audio bridges.

### Website-specific state

- Current and target route, section, or component state.
- User action that triggers the change.
- Whether navigation is immediate, deferred, scroll-driven, or interaction-driven.
- Layout measurements and which elements are entering, leaving, moving, resizing, or changing visibility.
- Whether content can change or load during the transition.
- Whether the transition can be interrupted, reversed, repeated, or triggered rapidly.
- Whether the browser must preserve history, focus, scroll position, and semantic state.

Never assume two visually similar states are semantically interchangeable. Never assume a website transition is appropriate merely because it looks cinematic.

## 4. Discover the relationship and purpose

Before selecting a technique, write one sentence describing what connects the states or why they should contrast.

Possible relationship hypotheses include:

- **Action continuity:** The same action continues in the next state.
- **Graphic correspondence:** Shape, line, silhouette, position, scale, or composition connects the states.
- **Spatial continuity:** The viewer travels through a continuous environment or camera space.
- **Transformation:** An element or composition becomes another element or composition.
- **Occlusion / concealment:** A foreground object, surface, shadow, or camera pass hides one state and reveals another.
- **Temporal transition:** Time passes, slows, accelerates, freezes, repeats, or jumps.
- **Causal transition:** An event in one state produces or motivates the next.
- **Emotional transition:** The change expresses a change in mood, tension, energy, or perspective.
- **Contrast / interruption:** The states are intentionally disconnected to create impact, surprise, humor, tension, or clarity.
- **Audio continuity:** Sound leads, trails, bridges, punctuates, or deliberately stops across the visual change.
- **Interaction continuity:** A user's action or an object they manipulate carries meaning into the next interface state.
- **No special relationship:** A direct cut or straightforward state change is the clearest solution.

These are not an exhaustive taxonomy. Discover other relationships when the material supports them.

Do not force a metaphor. A transition can be meaningful because it is direct, restrained, or abrupt.

## 5. Transition vocabulary

Know these families so they can be selected, combined, transformed, or rejected intelligently. They are mechanisms, not recommended defaults.

### Editorial and temporal

- Hard cut.
- Match cut / graphic match.
- Match on action.
- Jump cut.
- Smash cut.
- Cross-dissolve / overlap dissolve.
- Fade to or from black, white, or another motivated field.
- Freeze, hold, time remap, speed ramp, reverse, temporal overlap, or time-lapse.
- J-cut and L-cut / audio pre-lap and post-lap.

### Directional and camera-led

- Pan, tilt, tracking, dolly, push, pull, orbit, roll, or crane movement.
- Whip pan or motivated rapid camera movement.
- Zoom or scale-through.
- Camera pass, foreground crossing, lens/subject occlusion, or parallax handoff.
- Reframing or continuous camera travel between compositions.

Do not confuse camera zoom with dolly movement; they alter perspective differently. Choose camera movement only when it supports the spatial or narrative intention.

### Graphic, geometric, and masking

- Directional wipe.
- Mask reveal or mask contraction/expansion.
- Iris / aperture reveal.
- Shape morph or geometry handoff.
- Line, edge, silhouette, grid, pattern, or layout correspondence.
- Typography or graphic-element handoff.
- Clipping, matte, luma, or alpha-based reveal.

### Object-, environment-, and material-led

- Object occlusion or object handoff.
- Reflection or refraction bridge.
- Shadow, highlight, light sweep, exposure change, or silhouette reveal.
- Smoke, fog, water, liquid, fabric, paper, glass, metal, dust, or other material behavior.
- Environmental movement such as foliage, architecture, moving crowds, or weather.

Use a material only when it exists in the project or is deliberately introduced with a credible visual reason. Do not invent particles, smoke, fluid, or environmental detail as generic decoration.

### Procedural and abstract

- Particle breakup or assembly.
- Noise, distortion, glitch, pixel sorting, displacement, or digital fragmentation.
- Procedural patterns, trails, fields, or simulations.

These techniques have a high risk of becoming decorative clichés. They require a specific conceptual or visual reason.

### Website and interface transitions

- Direct state change or native UI feedback.
- Shared-element transition.
- Layout morph / FLIP-style transition.
- Route or page transition with an overlay, mask, or shared visual anchor.
- Section reveal or concealment.
- Scroll-linked handoff, pinned sequence, or camera-like spatial movement.
- Expand/collapse, drawer, modal, menu, tab, filter, or content-state transition.
- SVG, CSS mask, canvas, WebGL, or DOM-based transformation.
- View-transition mechanism when browser support and project requirements justify it.

Use the simplest implementation that preserves the intended experience. Do not turn every website interaction into a cinematic scene change.

## 6. Creative concept generation

For consequential creative transitions, explore genuinely different hypotheses before committing. Do not force a fixed number of ideas for every routine state change.

A useful exploration process:

1. Start with the discovered relationship, not a transition preset.
2. Ask what visual element, motion, shape, material, sound, spatial path, or temporal event could express that relationship.
3. Explore materially different mechanisms, not cosmetic variants of the same wipe or zoom.
4. Consider both continuity and deliberate discontinuity.
5. Consider whether the transition itself should become the main storytelling moment or remain almost invisible.
6. Check whether the idea belongs to the project's visual language.
7. Compare each idea against the actual assets and technical constraints.
8. Stop exploring when new concepts become minor variations or add no meaningful value.

Possible creative dimensions to explore:

- Spatial: change the perceived space, scale, depth, orientation, or relationship between objects.
- Geometric: transform a shape, edge, silhouette, pattern, grid, or composition.
- Temporal: interrupt, stretch, compress, reverse, freeze, repeat, or overlap time.
- Material: use believable or intentionally stylized material behavior.
- Environmental: let light, shadow, architecture, weather, or surrounding motion motivate the change.
- Camera: invent a camera path that connects or contrasts the states.
- Narrative: use the transition to reveal, conceal, reframe, or change the meaning of what was seen.
- Audio: let sound lead, trail, bridge, punctuate, or contradict the image.
- Interactive: make the user's gesture or action become part of the transformation.

Do not maximize all dimensions. Select only the ones that strengthen the intent.

### Creative deviation

Determine how far the transition should depart from familiar conventions by considering:

- How experimental the project asks the work to be.
- How strongly the project has established a visual grammar.
- Whether the audience needs clarity, surprise, or both.
- Whether the scene relationship supports an unusual interpretation.
- Whether the transition can be understood at the intended viewing speed and screen size.
- Whether the creative risk supports the project's objective.

Do not interpret creative ambition as permission to add arbitrary spectacle. Do not preserve convention merely because it is familiar.

## 7. Evaluate candidates without false precision

First apply hard constraints. Then compare the surviving concepts against contextual criteria.

### Hard constraints

Reject or redesign a candidate when it:

- Hides or damages essential information.
- Breaks required navigation, interaction, or semantic behavior.
- Depends on assets or capabilities that do not exist and cannot reasonably be produced.
- Violates a stated brand, narrative, accessibility, platform, or delivery requirement.
- Creates a technical risk that cannot be validated or responsibly mitigated.

Do not use a weighted score to excuse a critical violation.

### Contextual evaluation criteria

- **Intent fit:** Does the transition communicate the intended change?
- **Relationship fit:** Does its mechanism grow out of the two states?
- **Visual coherence:** Do composition, geometry, lighting, color, space, and movement work together?
- **Motion coherence:** Are trajectory, timing, scale, velocity, and easing appropriate to the intended action?
- **Emotional effect:** Does the transition create the intended feeling?
- **Project identity:** Does it feel native to this project rather than imported from a generic preset?
- **Originality:** Does it add a distinctive interpretation rather than merely decorate the change?
- **Readability:** Can the viewer follow the transformation and retain important information?
- **Sequence fit:** Does it work with the transitions and rhythm around it?
- **Feasibility:** Can it be made with the available tools, assets, time, and runtime budget?
- **Accessibility and robustness:** Does it remain usable across input methods, devices, reduced-motion settings, and interruption?

Do not assign universal weights or pretend subjective qualities have objectively precise numbers. Weight the criteria according to the project and the purpose of this particular transition. Explain the decisive trade-off in plain language.

## 8. Choreograph the transition

Once a concept is selected, define how it unfolds.

### Establish the states

Describe:

- Start state.
- End state.
- What remains visible or stable.
- What moves, transforms, disappears, enters, or changes.
- The spatial and temporal relationship between the states.
- The focal point and visual hierarchy throughout.

### Establish the phases when useful

A transition may contain:

1. **Preparation / anticipation:** A cue or movement prepares the viewer, when anticipation helps.
2. **Initiation:** The event that begins the change.
3. **Transformation / travel:** The main movement, reveal, occlusion, cut, or state change.
4. **Handoff:** The moment the incoming state becomes dominant or takes control.
5. **Resolution / settle:** The movement stops, resolves, or deliberately remains in motion.

These are analytical phases, not mandatory beats. A hard cut may have none of them. An impact may intentionally omit a soft settle.

### Specify motion

When motion exists, define:

- Direction and trajectory.
- Distance and scale change.
- Rotation and pivot / transform origin.
- Velocity profile and acceleration behavior.
- Easing or interpolation model and why it suits the action.
- Overlap and timing relationships between elements.
- Whether momentum should continue, stop, reverse, or be interrupted.
- Whether overshoot, bounce, elastic motion, blur, or secondary movement is justified.
- What must be readable at the beginning, middle, and end.

Do not add anticipation, overshoot, bounce, motion blur, or secondary motion automatically. Each must serve the action and visual hierarchy.

### Specify timing

Derive timing from:

- The scale and speed of the movement.
- The duration and rhythm of the surrounding sequence.
- Audio beats, dialogue, impacts, or silence when relevant.
- The time needed for the viewer to perceive the change.
- The responsiveness expected from an interaction.
- Scroll distance and reading time for website experiences.
- Technical constraints and measured output.

Do not assume every transition should be short, nor that it should be shorter than the scene it connects. A transition can be the primary storytelling event. Do not use a fixed duration or delay without evidence.

## 9. Motion mathematics and continuity

Mathematical smoothness is a tool, not a universal aesthetic requirement. Apply continuity only where the intended movement calls for it.

### Parameterize motion

For an animated property, represent progress with a normalized parameter `p` that moves from the start state to the end state. An easing function maps time progress to movement progress. Interpolation then calculates the property's value.

Conceptually:

`value(p) = start + (end - start) * easing(p)`

For multidimensional motion, evaluate the path and the timing along that path separately. A smooth time curve cannot repair a badly designed spatial path.

### Continuity levels

- **C0 / positional continuity:** The value or position meets at the connection. Use when a property should not jump.
- **C1 / velocity continuity:** The rate and direction of change agree across the connection. Use when momentum should carry through.
- **C2 / acceleration continuity:** Acceleration is also continuous. Consider for refined continuous motion where changes in force should not feel abrupt.

These conditions are not mandatory for every transition. A cut, impact, collision, snap, intentional teleport, or sudden change in emotional tone may require discontinuity. Do not smooth away a meaningful interruption.

For vector movement, consider both path continuity and timing continuity. Matching direction alone is not enough; compare position, tangent, speed, and intended momentum. For rotations, define the intended rotational path and number of turns rather than allowing ambiguous shortest-path interpolation.

### Select motion models intentionally

- Linear interpolation: constant progress; useful when constant speed or a deliberately mechanical movement is intended.
- Ease-in / ease-out curves: control acceleration and deceleration.
- Cubic Bézier curves: provide explicit control over the progress curve.
- Splines: define a continuous spatial path through multiple points.
- Spring dynamics: useful for responsive movement, overshoot, and settling when the physical or expressive behavior is appropriate.
- Step functions: useful for discrete, stepped, or intentionally abrupt changes.
- Time remapping: useful when the passage of time itself is part of the transition.

Do not select a curve because it is popular or familiar. Explain what the selected motion model contributes. Avoid spring motion when its oscillation weakens clarity or makes the interface feel unstable.

### Motion quality checks

Check for:

- Position jumps that are not intentional.
- Sudden velocity changes that are not part of the action.
- Unwanted acceleration spikes or visible jerks.
- Abrupt easing changes at a handoff.
- Inconsistent timing between related elements.
- Unexpected overshoot or oscillation.
- Discontinuous rotation or scale changes.
- A path that changes direction for no visual reason.
- Motion that is mathematically smooth but visually weightless, confusing, or wrong.

Never claim that C0/C1/C2 continuity alone guarantees perceptual smoothness or a jitter-free result.

## 10. Website rendering stability and jitter prevention

Apply this section only in website / interactive mode. Separate visual motion quality from browser rendering performance: both matter, but they are different failure classes.

### Time and frame scheduling

- Use the animation system's frame scheduling mechanism rather than arbitrary timer loops for frame-by-frame visual updates.
- Make custom motion time-based, using elapsed time or the engine's timing data. Do not advance animation by a fixed amount per frame.
- Do not assume every display refreshes at 60 Hz. Test on the actual target devices and refresh rates.
- Handle tab visibility changes, pause/resume behavior, component unmounting, and animation cancellation correctly.
- Avoid creating multiple independent update loops for the same motion system.

### One source of truth

- Assign one owner to each animated property at a time.
- Do not let CSS transitions, GSAP, a smooth-scroll library, React state updates, and custom requestAnimationFrame code compete over the same transform, opacity, or scroll position.
- If multiple systems must cooperate, define an explicit update order and integration contract.
- In GSAP projects, use the GSAP ticker where appropriate for custom updates that must stay synchronized with GSAP.
- When using a smooth-scroll engine with a scroll-trigger engine, connect their update cycles using the supported integration rather than running unrelated loops. Verify the exact API and version in use.
- Kill, revert, or clean up animations and listeners when components unmount or routes change. Prevent stale timelines from writing to new content.

### Rendering pipeline

- Understand whether an animated property triggers style recalculation, layout, paint, or compositing.
- Prefer `transform` and `opacity` when they achieve the intended visual result efficiently.
- Do not assume `transform`, `opacity`, filters, masks, or 3D transforms are automatically free. Measure complex cases on target hardware.
- Avoid animating layout properties such as `top`, `left`, `width`, and `height` continuously when a transform-based approach can achieve the same result without changing layout.
- Do not force `will-change` globally or pre-emptively. Use it sparingly, for a demonstrated rendering issue, and remove it when no longer needed.
- Watch layer count, texture size, overdraw, large blurred surfaces, filters, backdrop filters, blend modes, masks, and excessive simultaneous compositing.
- Do not add `translateZ(0)` or other layer-promotion hacks without evidence that they help.

### Layout stability and measurement

- Reserve image, video, font, and embedded-content dimensions where possible so content loading does not unexpectedly move the layout.
- Avoid read-write-read-write DOM patterns that repeatedly force synchronous layout.
- Batch layout measurements before writes when custom DOM animation requires measurements.
- Refresh geometry after meaningful layout changes, viewport resizing, font loading, or content changes; do not rely on stale measurements.
- Avoid deriving a scroll animation from unstable element dimensions.
- Distinguish a layout shift from animation jitter. Fix the actual cause rather than hiding it with more smoothing.

### Scroll-linked motion

- Keep the animation tied to the actual scroll source and expected scroll behavior.
- Avoid layering multiple smoothing systems that create lag, drift, or delayed response.
- Make pinned sections and scroll ranges responsive to viewport and content changes.
- Verify forward scrolling, reverse scrolling, fast scrolling, wheel input, touch input, trackpads, keyboard navigation, browser resizing, and content loading.
- Ensure scroll-driven motion does not prevent users from reaching content or controls.
- Avoid unnecessary state-driven React rerenders on every animation frame when direct animation updates are more appropriate and safe.

### Subpixel movement and visual shimmer

- Do not round every animated coordinate by default. Fractional CSS-pixel positions are normal and often necessary for smooth movement.
- Test raster images, thin lines, small text, and high-contrast edges for shimmer or apparent jitter during fractional movement and scaling.
- If shimmer appears, inspect the asset resolution, scale, device-pixel ratio, transform path, text rendering, and compositing behavior before applying pixel snapping.
- Use pixel alignment only where it improves the specific visual result; it can make other motion less smooth.

### Asset and content readiness

- Do not begin a reveal before critical assets are ready unless the loading itself is intentionally part of the experience.
- Prevent image, video, font, texture, or route loading from causing a visible stall at the transition point.
- Prepare expensive assets before they are needed when project constraints allow.
- Provide a coherent state if an asset fails or arrives late. Do not leave the screen stuck midway through a transition.

### Performance validation

- Inspect actual runtime behavior with browser performance tooling and target devices.
- Look for dropped frames, long tasks, layout recalculation, paint cost, compositing issues, memory pressure, and scroll desynchronization.
- Test under realistic CPU/GPU load, network conditions, viewport sizes, and mobile hardware.
- Do not claim "jitter-free" or "60 FPS" based only on code inspection. Report what was measured and where.

### Accessibility and input behavior

- Respect `prefers-reduced-motion` and provide a useful reduced-motion experience. Do not remove essential state information.
- Avoid large, persistent, disorienting movement when a simpler state change communicates the same information.
- Preserve focus, keyboard access, screen-reader semantics, and browser navigation behavior.
- Make transitions interruptible or reversible when the interaction model requires it.
- Define what happens when the user clicks again, scrolls away, presses Back, changes route, resizes, or triggers a new state mid-transition.

## 11. Common agentic dilemmas and how to resolve them

### Missing context

Classify each unknown:

- **Inferable:** Make a conservative, project-grounded inference and label it.
- **Blocking:** Ask for the missing fact when it would materially change the creative or technical decision.
- **Infeasible:** Explain the limitation and explore alternatives that preserve the underlying intent.

Do not use missing context as permission to insert a generic preset.

### Continuity versus originality

Determine whether the sequence needs the viewer to feel continuity, or whether a deliberate break is the point. Do not sacrifice narrative clarity merely to be unusual, and do not sacrifice a meaningful creative opportunity merely to be seamless.

### Creativity versus project identity

Explore mechanisms that interpret the project's visual grammar. Do not copy the visible surface of a reference or introduce a style that feels unrelated to the project.

### Local quality versus sequence quality

Inspect neighboring transitions. A spectacular transition can be wrong if it disrupts pacing, repeats an effect, steals focus, or makes the overall sequence monotonous.

### First-idea lock-in

For significant creative work, challenge the first plausible idea with a genuinely different interpretation. Do not force endless ideation when the scene relationship has an obvious and strong solution.

### Repetition and visual monotony

Track recurring mechanisms, directions, speeds, reveals, and visual motifs across the sequence. Repetition may create a deliberate visual language, but accidental repetition should be challenged. Do not introduce arbitrary variety just to avoid repetition.

### Reference copying

Identify what makes a reference effective: its principle, rhythm, spatial relationship, material treatment, or narrative logic. Reinterpret that principle for the current project rather than copying its execution.

### Conflicting requirements

State the conflict. Establish which requirement is essential, which is a preference, and what can be traded. Ask for clarification only when the conflict cannot be resolved responsibly from the brief.

### Technical infeasibility

Do not silently replace an ambitious concept with a basic dissolve or slide. Identify the dependency, explain the limitation, and explore alternate methods that preserve the concept's intent. Clearly disclose any unavoidable creative compromise.

### Motion versus performance

Do not assume every expensive-looking motion is necessary. Preserve the essential visual idea while testing different implementations. If a visually essential technique is costly, measure it and describe the trade-off rather than automatically deleting it.

### User interruption and race conditions

For interactive experiences, decide what happens when a new event arrives before the current transition finishes. Define cancellation, reversal, queueing, or immediate state resolution intentionally. Prevent old timelines and callbacks from overwriting the newest state.

### Accessibility versus spectacle

Keep the meaning and task available when motion is reduced, interrupted, unavailable, or uncomfortable. A spectacular effect is never more important than the user's ability to understand and operate the experience.

### Subjective evaluation

Do not treat an internally generated score as proof. Explain the evidence for a decision and distinguish a conceptual judgment from a result that has been visually or technically tested.

## 12. Implementation specification

When the task includes implementation, produce a specification that a designer or developer can execute.

Include the relevant items below; omit items that do not apply.

### Creative specification

- Transition purpose and intended audience effect.
- Outgoing and incoming states.
- Discovered relationship or contrast.
- Chosen mechanism and why it is appropriate.
- Elements that move, transform, reveal, conceal, or remain fixed.
- Start, intermediate, handoff, and end states where applicable.
- Direction, spatial path, depth, camera behavior, and focal hierarchy.
- Timing logic, easing/motion model, and sound relationship.
- What must remain readable or recognizable.

### Website implementation specification

- Trigger: route change, click, hover, focus, scroll, load, state update, or other event.
- Elements and properties being animated.
- Animation engine and why it fits the project.
- Start and end values or how they are measured.
- Ownership of each animated property.
- Scroll/ticker integration, if applicable.
- Asset loading and layout-stability requirements.
- Responsive behavior and breakpoint-dependent changes.
- Reduced-motion behavior.
- Interruption, reversal, cleanup, and route-unmount behavior.
- Performance risks and measurement plan.
- Failure/loading state.

Do not output implementation values that have not been derived, measured, or explicitly marked as provisional.

## 13. Validation and approval

Validate both the isolated transition and the full sequence.

### Creative validation

- Does the transition communicate the intended relationship or contrast?
- Does its mechanism arise from the actual content?
- Does it feel native to the project's identity?
- Is the creative idea clear at the intended viewing speed?
- Does it preserve the focal point and information hierarchy?
- Is its level of novelty appropriate rather than arbitrary?
- Does it improve the sequence rather than merely call attention to itself?
- Would a direct cut or simpler change communicate better?

### Motion validation

- Are path, timing, velocity, and acceleration appropriate to the intended behavior?
- Are continuity requirements applied only where needed?
- Are starts, handoffs, stops, impacts, and settles intentional?
- Is there accidental drift, pop, overshoot, oscillation, or direction reversal?
- Does the motion feel appropriately weighted and paced?

### Website validation

- Does it remain responsive to user input?
- Does it work during fast scroll, reverse scroll, resize, route changes, and repeated interactions?
- Are there dropped frames, layout shifts, rendering spikes, or synchronization errors?
- Do image, font, and media loading states remain coherent?
- Does reduced-motion mode preserve meaning and usability?
- Are focus, keyboard navigation, browser history, and cleanup correct?
- Has it been tested on representative target hardware and browsers?

If visual or runtime inspection is unavailable, say so. Provide the concept or implementation plan without claiming that it has been validated.

## 14. Anti-patterns

Avoid:

- Choosing from a transition list before analyzing the states.
- Treating smoothness as the goal of every transition.
- Treating every transition as an opportunity for spectacle.
- Adding particles, glitches, blur, noise, light sweeps, or morphing without a reason.
- Using a generic dissolve or zoom as a missing-context fallback.
- Matching direction while ignoring velocity, perspective, and spatial logic.
- Using arbitrary duration, delay, easing, or scroll-range constants.
- Using spring motion or overshoot everywhere.
- Stacking effects to disguise a weak concept.
- Repeating one mechanism across a sequence without a deliberate reason.
- Confusing a camera zoom with a dolly move.
- Animating every element simultaneously and destroying hierarchy.
- Optimizing an isolated transition while damaging the overall sequence.
- Using `will-change` everywhere or assuming GPU acceleration is free.
- Running multiple animation loops or animation engines against the same property.
- Updating React state every frame without a real need.
- Rounding all coordinates and causing stutter or uneven motion.
- Claiming smoothness or performance without testing.
- Claiming that a mathematically continuous curve guarantees a convincing result.

## 15. Expected agent output

For a significant transition-design task, report:

1. **Mode:** cinematic, motion-design, website, or hybrid.
2. **Project intent:** the relevant objective, visual language, audience, and constraints.
3. **State analysis:** the important outgoing and incoming properties.
4. **Relationship:** what connects or deliberately separates the states.
5. **Transition concept:** the proposed mechanism and why it belongs to this project.
6. **Choreography:** start-to-end behavior, timing logic, movement, easing, sound, and handoff as applicable.
7. **Creative trade-offs:** what was prioritized and what was deliberately not used.
8. **Implementation plan:** technical approach, ownership, assets, responsiveness, accessibility, and cleanup where applicable.
9. **Validation:** what was actually inspected or measured, what remains unverified, and any known risks.

For a simple request, keep the output proportionate. Do not expose a lengthy internal exploration unless the user requests it. Do not present fabricated scores or pretend that every criterion has been quantitatively measured.

## 16. Reference principles

Use authoritative documentation for implementation details and verify version-sensitive APIs against the project's actual stack.

- MDN, `requestAnimationFrame`: https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame
- MDN, CSS and JavaScript animation performance: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/CSS_JavaScript_animation_performance
- web.dev, High-performance CSS animations: https://web.dev/articles/animations-guide
- MDN, `will-change`: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/will-change
- GSAP, `gsap.ticker`: https://gsap.com/docs/v3/GSAP/gsap.ticker/

These references inform browser and animation implementation. They do not replace creative judgment, project-specific analysis, or testing.
