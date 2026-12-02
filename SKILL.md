---
name: clean-ui
description: Design, build, polish, or review user interfaces for websites and web apps. Apply to landing pages, stores, portfolios, dashboards, forms, tools, and existing design systems. Use for visual direction, responsive layout, tactile controls, rounded floating menus, accessible states, and reference-matched motion when requested.
---

# Clean UI

Give each screen a clear purpose, an identity of its own, and controls people can trust. Apply the same care to a quiet editorial site, a vivid storefront, and a dense web app. The audience, task, and approved design determine the look.

## Decide before building

1. **Start with the screen’s job.** Identify who uses it, what they must understand, the primary next action, and which information must stay visible while they act. Inspect the current screen and a nearby approved screen when extending a product.
2. **Make the direction concrete.** Choose the visual hierarchy, reading order at narrow widths, typography, palette, content width, spacing, density, and image crop. Use existing tokens and shared components wherever they fit. When a brief says “clean” or “premium,” translate it into choices that someone can see or test.
3. **Build the complete interaction.** Use realistic copy and data. Give controls distinct resting, focus, pressed, selected, unavailable, and pending states where relevant. Include loading, empty, error, and recovery paths as part of the screen.
4. **Fit motion to the task.** Use quiet default feedback for routine work. When someone requests a close or 1:1 Apple motion match, identify the specific reference interaction and use the measurement and verification steps in [Popup and gesture motion](references/popup-motion.md). Apply the motion to the product’s own interface and assets.

## Interaction requirements

- **Round the whole floating menu.** Keep both top corners and both bottom corners visibly rounded during entry, scrolling, and exit. The outer shell owns the radius, backing, and border. Clip first and last row fills, pinned header and footer surfaces, and material layers inside it. Fit the radius to the product.
- **Keep targets dependable.** Give buttons immediate feedback with a stable hit area. Make keyboard focus visible and preserve native semantics. Use text, icons or shape in addition to color for important states. Keep the primary task usable on touch.
- **Keep overlays coherent.** Connect a popup to its actual trigger when that relationship helps. Align each layer with its stacking and focus owner. Handle rapid open–close–reopen, Escape, and focus return. Honor Reduce Motion and make translucent surfaces readable with a solid fallback.
- **Keep the workflow intact.** Preserve input, filtering scope, confirmed selections, validation, permissions, and save or cancel rules. Give completion and errors truthful feedback. Distinguish an estimate, missing data, and recorded zero.

## What to avoid

- **Template styling.** Avoid automatic hero copy, decorative badges or eyebrow text, a wall of interchangeable cards, and default blue or purple gradients. Choose a visual direction for the brief. Give each element a job.
- **Material and shape shortcuts.** Reject glass behind dense reading or editing, heavy shadows on every layer, inconsistent radii, and a floating menu whose square header or last row cuts through its corners.
- **Fragile responsive layouts.** Reject clipped labels, document-wide overflow, nonessential elements that crowd out the primary action, and controls that depend on hover, precise dragging, or a mouse. Preserve normal keyboard and touch scrolling.
- **Animation shortcuts.** Avoid delayed button feedback, every element animating at once, decorative loops during work, popups that jump in from an unrelated point, and delays that hold up the first usable state. Reject timers or transition callbacks that can hide a reopened overlay.
- **Incomplete workflows.** Reject dead buttons, functionality that only works in the demo state, faux progress, success shown before confirmation, a disappearing draft after recoverable failure, and permission or selection state inferred from styling.
- **Cosmetic changes with hidden side effects.** Avoid adding a parallel component system for a local change, breaking native focus order, swallowing a nested control’s click, or changing product rules through presentation code.

## Open the reference that fits the work

| Work | Reference |
| --- | --- |
| Choosing typography, palette, density, spacing, materials, and imagery | [Visual design](references/visual-design.md) |
| Composing homepages, storefronts, content sites, dashboards, search, or guides | [Page patterns](references/page-patterns.md) |
| Buttons, fields, tabs, filters, menus, scrolling, and keyboard behavior | [Controls and menus](references/controls-and-menus.md) |
| Dialogs, menus, drawers, gesture response, and reference-matched motion | [Popup and gesture motion](references/popup-motion.md) |
| Workflow states, accessibility, and practical acceptance checks | [States and verification](references/states-and-verification.md) |

## Verify the changed experience

Use the normal entry point and representative content. Check a desktop size, the narrowest supported size, and a width near the layout change. Complete the main task and a recovery path using real controls. For overlays, watch opening, dismissal, and a fast reopen, then check focus, state, and all four corners. Run the project’s relevant checks and report what you actually exercised.
