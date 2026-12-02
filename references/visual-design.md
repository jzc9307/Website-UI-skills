# Visual design

Use this guide to turn an open-ended brief into a visible direction. For an existing product, read its tokens, reusable components, and approved screens first. Borrow the intent of a reference through your own composition, content, and assets.

## Make the direction concrete

Answer these questions before laying out a meaningful new screen.

| Decision | What to specify |
| --- | --- |
| First view | Name the task, the first element the eye should land on, and the primary action or next step. |
| Composition | Set a content width, grid or column relationship, alignment, and the order in which things stack. Choose a clear focal point for a wide view and for a phone. |
| Type | Name the typefaces or system stack, display and body sizes, weights, line heights, and readable text width. Match the language and expected content length. |
| Color | Define canvas, surface, text, muted text, border, brand action, focus, and status tokens. Include colors on pressed, selected, and disabled controls. |
| Material | Decide which element is above the others, how much visual separation it needs, and whether to use an opaque surface, an outline, a shadow, or glass. |
| Imagery | Name the subject, crop, focal point, aspect ratio, background, and what to show if the asset fails. Match the asset to the page’s actual job. |

If the direction is clear, proceed with those choices. When exploration is useful, compare a few genuinely different compositions and explain which one fits the brief. Let the existing product and the audience guide the choice.

## Typography and density

- Start from three text levels for a small screen, such as title, section or item name, and body. Add a metadata role only when needed. Use weight, contrast, and spacing to make the reading order obvious before reaching for more type styles.
- On a fresh web project, `16 px` body text with roughly `1.5` line height is a practical starting point. Long-form prose often reads comfortably at about `60–72ch`. Compact metadata can use smaller text with sufficient contrast and room for real labels. Display text can scale with `clamp()` when the heading remains legible and wraps intentionally.
- Use one spacing scale across related components. For a new kit, `4, 8, 12, 16, 24, 32, 48, 64 px` is a workable start. Keep relationships tighter within a control or group than between sections. Align neighboring labels, numeric baselines, and action rows.
- Keep keyboard order and document order aligned with the reading order. Preserve receipt IDs or long codes with a copy action or a wrapping strategy. Keep currency, units, and contextual qualifiers close to the value. Use tabular numerals in comparable metrics and columns.

## Palettes and surfaces

| Possible direction | Concrete starting point |
| --- | --- |
| Quiet utility | Canvas `#F5F6F8`, surface `#FFFFFF`, ink `#141820`, muted text `#526070`, line `#D9DFE8`, action `#154FBF`. Use thin dividers and keep data surfaces opaque. |
| Warm editorial | Canvas `#F4F2EB`, surface `#FFFCF5`, ink `#20251F`, muted text `#566056`, line `#DADDD2`, action `#245E48`. Give photography and headlines space while keeping the reading column controlled. |

Treat these as starting points. Test the actual text and outlines on their intended backing. Keep focus and semantic states distinguishable from the brand accent. A dark treatment needs its own contrast and boundary decisions. Where a translucent surface crosses varied content, choose enough tint to keep text readable and provide a solid backing for reduced transparency, increased contrast, or unavailable blur.

Give corners a consistent scale. A compact control, a menu, and a large sheet can use different radii. On a floating menu, the outer curve is a requirement independent of the theme. The [controls guide](controls-and-menus.md#the-rounded-menu-box) covers clipping and scrolling. Use shadows to communicate depth, then check how they look against the lightest and darkest backgrounds underneath.

## Images, icons, and copy

- For a photograph or illustration, compose around what the user needs to recognize. A `3:2` product image might be supplied at `1200 × 800` with room for cropping. A horizontal feature still might start at `1600 × 900`. Preserve the subject and useful detail when stacking. Use a separate mobile crop when one image cannot serve both views.
- Reserve image or video geometry before assets load. Choose `cover` for planned crops and `contain` for diagrams, screenshots, and objects whose full outline matters. Select alt text by what the image contributes. Use one coherent icon family, optical weight, and alignment. Give named actions understandable labels.
- Use real, task-specific copy. Read the page with the color and decorative effects stripped away. The headings, content and actions should still make sense in order.

## Common failures

- **A polished template with the wrong job.** Replace generic hero promises and uniform feature cards with a concrete outcome, a short example, or a layout that helps people compare real options.
- **Decoration competing with evidence.** Reduce gradients, glow, busy backgrounds, and oversized section ornaments where they interfere with the first task. Keep the detail that gives the site its own identity.
- **Every block becomes a card.** Group content with spacing, headings, dividers, and layout. Reserve a boxed surface for a distinct function, a related group, or a genuine layer.
- **A clean screenshot that breaks with real content.** Try a long translated title, a missing image, mixed values, and zoom before settling the layout.
