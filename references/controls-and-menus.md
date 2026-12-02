# Controls and menus

Start with the platform’s native controls or the product’s shared primitives. Make each control understandable at rest and predictable after activation. Pair the treatment with the behavior that the control actually supports.

## Buttons and inputs

| State | What to implement |
| --- | --- |
| Resting | Use a clear action verb and the strongest emphasis for the primary action in each action group. Give icon-only buttons an accessible name. Use links for navigation and buttons for actions. |
| Hover | For a fine pointer, use a tint, edge change, or slight elevation on appropriate interactive surfaces. Keep dense rows, form fields, and frequently repeated targets steady. |
| Pressed | Respond as input goes down. Compress an inner visual layer or change its tone. Keep the actual hit area and focus outline stationary. A restrained scale such as `0.96` is a starting point for larger buttons. |
| Focused | Show a distinct focus ring or edge. Keep it inside any clipping or above adjacent surfaces. Support the normal keyboard activation of the control. |
| Selected | Use a check, indicator, selected shape, or accessible state with the color treatment. Keep keyboard highlight distinct from the confirmed selection. |
| Busy | Keep the button width and location stable. Use a label like **Saving…** or a status beside it. Guard repeat submission and keep Cancel available when the actual workflow supports it. |
| Disabled | Keep the label readable. An inactive control stays still. Explain the condition nearby when the user can change it. |
| Error | Put an actionable message beside the field or action. Keep the user’s draft and restore the action when retry becomes possible. |

Aim for a `44 px` touch area when spacing allows while retaining compact icon artwork and desktop density. For a button with a badge, trailing icon, or spinner, reserve that space from the start. End a visual press on release, pointer cancellation, or loss of focus. Under Reduce Motion, use tonal feedback with a stationary hit area.

Fields keep a visible label after typing begins. Place units and important constraints where they are needed. Use the input type and autocomplete expected by the platform. When an entire card opens details, give it a clear keyboard route. Nested downloads and filters keep their own actions, and selecting text leaves the card in place.

## Tabs, segmented controls, and filters

- Keep the current selection visually and programmatically clear. Use tabs for views, a radio group for a small exclusive choice, and toggles or checkboxes for independent settings. Give an inline checkbox and its caption one clickable row.
- On tabs, connect each tab to its panel. Hide inactive panels from keyboard and assistive technology and preserve state where people expect to return to it.
- Start with a native select when it serves the task, especially on touch. A custom picker preserves the underlying value, disabled options, keyboard navigation, and submission behavior. Keep the current option in view and issue a change only when the value actually changes.
- Give commands a menu, value selection a select or listbox, and content with fields a popover or dialog. For a custom listbox, support arrow movement, selection, Escape, and type-ahead where appropriate. Preserve a route out with Tab and a clear way to cancel.

## The rounded menu box

**Both top corners and both bottom corners must remain visibly rounded.** Apply this to the outer box of a floating profile, context, notification, action, filter, or navigation menu. Keep the shape during opening, scrolling, and closing. A fixed rail or top bar intentionally attached to the viewport follows its own layout. A floating surface revealed from it still keeps its four curves.

Give the outer shell the radius, single border, material, and elevation. Clip the backing layers and interior row fills to that shell. With a pinned header or footer, make a nested region handle scrolling. Give the first and last row enough inset to keep focus and selection whole. A flipped menu keeps the same geometry. A `15 px` shell radius, `6 px` inset, and `9 px` row radius make a starting set for a compact menu.

```css
.menu-shell {
  --menu-radius: 15px;
  display: flex;
  flex-direction: column;
  max-block-size: min(330px, var(--menu-available-height, 60vh));
  overflow: hidden;
  border: 1px solid var(--menu-border);
  border-radius: var(--menu-radius);
  background: var(--menu-surface);
  box-shadow: var(--menu-shadow);
}

@supports (height: 1dvh) {
  .menu-shell {
    max-block-size: min(330px, var(--menu-available-height, 60dvh));
  }
}

.menu-header,
.menu-footer {
  flex: 0 0 auto;
}

.menu-scroll {
  min-block-size: 0;
  overflow-y: auto;
  overscroll-behavior: contain;
  padding: 6px;
}

.menu-option {
  border-radius: 9px;
}

.menu-option:focus-visible {
  outline: 2px solid var(--menu-focus);
  outline-offset: -2px;
}
```

The project supplies tokens, semantics, focus behavior, and placement. If using material layers or pseudo-elements, give them the shell’s radius and keep them decorative. Test the tint over changing content. Use solid backing in reduced transparency and high contrast, with the same borders and clipping.

### Placement, scrolling, and dismissal

1. Anchor to the actual trigger. Measure available space and place the menu with a viewport gutter. Flip when the other side fits, constrain the scroll height, and allow long labels to wrap where possible. Respect safe areas and the visual viewport on mobile.
2. Use the project overlay layer if an ancestor would cut the box or its shadow. A portaled menu keeps its tokens and interactive relationship to the active modal or trigger. Its shadow belongs to the shell.
3. Keep keyboard focus or the active descendant visible as the list scrolls. Make the first and last actions reachable. Keep the menu open while scrolling inside it. If the anchor moves out of view, reposition or dismiss consistently.
4. Escape dismisses the active surface. On Escape return focus to a valid trigger. Preserve the new focus destination when a nonmodal menu closes because the user clicked or tabbed elsewhere. An outside click must never select a row as a side effect.

### Watch for

- A rounded drop shadow wrapped around a square backing, a clipped focus ring, or a sticky title that straightens the top corners.
- A menu that repositions to the center with no connection to its trigger, or opens partly behind a sheet.
- Keyboard state presented only as a hover tint, an active row offscreen, an option that submits twice, or disabled items that still activate.
- A horizontal scrolling group with no cue that more options exist, a custom scroll treatment that traps input, or hidden tracks that leave no discoverable way to reach lower actions.

Open one short and one long menu. Verify all four corners at rest, on the highlighted first row, at the bottom, and in the exit. Then run the actual action with pointer, touch, and keyboard where supported.
