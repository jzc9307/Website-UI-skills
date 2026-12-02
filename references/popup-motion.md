# Popup and gesture motion

Use motion to show where a surface came from, what changed, and what it returns to. Give immediate feedback on the initiating action. Keep the content legible and usable while the surface settles.

## Choose the behavior

| Surface | Open | Close |
| --- | --- | --- |
| Compact menu | Start with a small translation and scale from the trigger-facing side. Keep the origin clear and response brisk. | Recede toward the trigger or fade if it moved or disappeared. |
| Anchored popover | Place near the trigger, then animate out from its location with a short opacity reveal. The backing, border, and shadow move with the shell. | Return toward the source. Preserve top and bottom curves throughout. |
| Centered dialog | Settle the final layout first. Start at the initiating control when it has a meaningful relationship to the dialog. Fade the backdrop independently. | Collapse toward the same source when it is still on screen. Use a contained fade when the source has gone. |
| Drawer or sheet | Move from the relevant edge. Keep free corners rounded, with content and sticky controls inside the shape. Match stable geometry and keep near-full-screen travel restrained. | Return along the same edge. Restore focus and scroll state to the appropriate place. |
| Automatic dialog | Fade or rise a few pixels into place. | Fade in place or use the same short path in reverse. |
| Change inside a surface | Keep persistent title and controls anchored. Crossfade changed content, resize the shell if needed, or move one shared selection indicator. | Transition only the part that changes. |

### Measure geometry before starting

Measure the settled surface and the actual trigger in the same coordinate space. With a centered transform origin, the starting translation is the difference between their centers. Derive a restrained scale from their relative dimensions and clamp it to a plausible range. Use the control rectangle for keyboard, mouse, and touch activation. A pointer coordinate can be meaningful while dragging.

Animate the complete silhouette, including clipping and material layers. Separate scrim opacity from surface motion. Keep chrome stable while panel content changes. Routine effects should favor transform and opacity. When the point of the interaction is continuous geometry, animate the smallest surface that needs to change and check real frames for jank.

## Starting values

These are tunable reference values. Use the project’s motion system when it already supports the behavior.

| Interaction | Starting value |
| --- | --- |
| Button press | Scale to `0.96` over about `90 ms`. Release with a quick initial recovery. Keep the hit area stationary. |
| Compact menu | About `210 ms` open with `cubic-bezier(.22, 1, .36, 1)` and `120 ms` close. |
| Large anchored surface | A damped spring can take `440–480 ms` to settle. A modal scrim can enter over `180 ms`, with an exit around `220 ms`. Tune to travel and to the frequency of the action. |
| Content replacement | `180 ms` ease-in-out is a reasonable crossfade starting point. |
| Native spring baseline | A compact feedback spring can start at `0.26 s` response and `0.82` damping fraction. A geometry spring can start at `0.44 s` response, `0.84` damping fraction, and `0.12 s` blend. A spring response parameter differs from total playback duration. |
| Reduce Motion | Use an immediate state change or a short opacity fade, such as `80–90 ms`. Keep scale, large travel, parallax, and decorative loops out of this path. |

## Optional Apple motion matching

Someone can ask for a close or 1:1 match of a particular Apple interaction, such as the way a compact control expands into a panel. Match the motion on the project’s own surface. Use the reference footage, a reproducible comparison on the target platform, or native behavior the project already exposes.

1. **Pin down the target and conditions.** Name the exact interaction, surface sizes, device or capture frame rate when known, and motion preference. Capture opening, closing, and interruption. For a gesture, record both a slow partial drag and a normal release. Request the relevant recording or proceed with a clearly labelled approximation when the reference lacks motion evidence.
2. **Measure the sequence.** Mark activation, first visible response, content and scrim appearance, peak or overshoot if present, and steady rest. Sample origin, bounds, position, scale, corner shape, and opacity over those frames. Record exit separately. Use like-for-like geometry or normalize travel when implementations have different sizes.
3. **Implement the movement.** Reproduce the ordering, anchor, first response, and settle with native spring behavior, a damped spring, or sampled keyframes as suitable. Fit the motion to measured points. Preserve continuity through a mid-flight reversal. Check the chosen platform and reduced-motion path independently.
4. **Compare side by side.** Use the same trigger, input conditions, and display scale where possible. Compare the motion at equivalent frame offsets and verify the end state. Report which timing, geometry, and interruption behavior matched within the recording’s precision, and which parts are approximate or unmeasured. Use a 1:1 claim only for the scoped interaction where that comparison supports it.

A still reference can establish layout, the initial or final silhouette, and relative geometry. Use moving footage or equivalent runtime evidence to establish timing and trajectories.

## Handle the whole lifecycle

1. **Open.** Record the trigger and the workflow’s focus return target. Establish ownership and show the surface at its settled layout before computing the entering transform. Move focus when the surface type requires it. The active modal owns Tab and Escape.
2. **Close.** Run the workflow’s cancellation or save rules. Keep native modal focus ownership until native close where applicable. Retire custom surfaces from pointer and keyboard interaction as they leave. Clear sensitive inputs according to the workflow and keep them out of any retained visual layer.
3. **Interrupt.** When the user reverses direction, sample current translation, scale, opacity, and scrim before canceling the previous run. Start the next run from there. Use a run ID or equivalent ownership check so a superseded completion cannot hide a reopened surface, tear down its portal, reset scroll, or steal focus.
4. **Settle.** Release temporary CSS, observers, and motion handles. Restore focus only if the target still exists and a newer surface has not taken it. If the trigger was removed, use the next logical control. Unsupported animation can complete the same workflow immediately.

Direct manipulation tracks the gesture on the affected surface. Retain the gesture’s intended axis and starting region through its momentum tail. Allow inner scrolling to keep its own input. On release, animate from the current position and velocity where that data is available. A second gesture can start immediately. Give a reliable click or keyboard equivalent for important actions.

### Watch for

- Motion whose first response happens only after a network request, or entrances that block the next action.
- Closing that teleports to the start, fades the wrong layer, exposes square clipping, or finishes in a stale state after a rapid reopen.
- Global movement when one control changes, content bouncing after the panel has stopped, or extra motion that makes dense work slower.
- A gesture that steals scrolling from a list, moves a target away from the pointer, or requires a precise drag for an essential action.

Use the actual runtime for checks. Open, close during opening, and reopen during closing. Repeat with keyboard, reduced motion, a missing anchor, and relevant nested or scrolling content. Confirm one live surface, correct focus and draft state, and the expected final scroll position.
