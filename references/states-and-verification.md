# States and verification

A polished screen needs to handle the data, input, and interruptions people will give it. Use this guide when building a workflow, changing a shared component, or reviewing a finished interface.

## Show the actual state

| State | Design and behavior |
| --- | --- |
| First load | Reserve space for the content. Use a short status or structure that matches the expected layout. Keep available navigation and actions usable. |
| Refresh | Keep valid prior content visible when the user and scope are the same. Show that an update is in progress where it affects a decision. When the account, role, or scope changes, show content valid for the new context. |
| No data | Explain the specific situation. A new workspace can show a create action. An empty search can show the active filters and a clear reset. |
| Partial data | Keep the useful result. Label what is missing and show known limitations or freshness nearby. Distinguish a missing metric from an actual zero. |
| Busy or pending | Acknowledge the input immediately. Guard repeat submissions. Use a measured progress bar if the work supplies a reliable denominator and a named stage or spinner otherwise. |
| Error and retry | Keep the current place, input, and active selection. Put the error beside the affected control, state the next useful action, and make retry available when safe. |
| Success | Update the screen after confirmation, then communicate the result where it matters. Keep the user's scroll and focus context unless the next step requires moving them. |
| Unavailable | Label the reason or prerequisite when useful. Keep the visible state and actual permission or availability in sync. |

For asynchronous filters and searches, keep enough identity to ignore superseded responses. A slower prior request must never replace a newer result. Keep the view selection, control state, and data scope synchronized. Preserve the form’s save, confirmation, cancellation, and unsaved-change rules when replacing its presentation.

## Review the interface in use

1. **Use the real route and controls.** Complete a representative task using the normal UI. Check important links and actions with the actual button or field. Check that nested actions and text selection work independently of parent click targets.
2. **Check realistic sizes and content.** Use the supported narrow width, a breakpoint-adjacent width, and a desktop width. Examples are `320–390 px`, `768 px`, and `1280 px`. Try browser zoom, long localized labels, a missing image, changing data, and relevant portrait or landscape sizes. Check safe areas and the mobile keyboard for sticky headers, footers, and overlays.
3. **Use keyboard and touch.** Reach and activate the primary action without a mouse. Follow focus across navigation, a menu, and a dialog. Check visible focus, close and return, and reachability of the first and last action in a long scroller. On touch, check that essential actions are available without hover or precision gestures.
4. **Check materials and motion in context.** Try supported light and dark appearances, contrasting backdrops, the solid backing, and Reduce Motion. Watch the actual open, close, and rapid reopen. A moving or clipped surface still needs a readable border, the expected focus owner, and a correct final state.
5. **Exercise a failure.** Load slowly, trigger an empty case, preserve and retry a failed draft, and change filters quickly. Check that status reflects what happened. In a checkout or committing flow, verify duplicate activation, cancellation, and confirmation at the committing step.
6. **Use relevant engines and report scope.** For changes involving layout, clipping, or motion, check Chromium and WebKit when available. Run relevant project checks. State what you exercised, including device widths, input paths, and any remaining unverified behavior.

### Acceptance examples

| Scenario | Observable pass |
| --- | --- |
| Scroll a floating menu to its last item | The header and footer stay inside the curves. The last option and its focus treatment are fully reachable. The page keeps its own scroll. |
| Close a dialog before it finishes opening, then reopen | One active surface settles, the earlier completion does not close it, the current draft remains, and focus belongs to the active dialog. |
| Open a menu with the keyboard and press Escape | A usable initial focus or active row is apparent. The menu closes and focus returns to its visible trigger when available. |
| Submit with a slow or failed response | The UI acknowledges the press, prevents duplicate submissions, and reports the actual outcome. A recoverable failure keeps the draft. |
| Change filters while a previous request is pending | The latest filters stay selected, and the visible result belongs to them. |
| Use zoom and a long label on a narrow screen | The task retains its reading order, accessible labels, and action reachability. Any genuinely wide content has its own scroll area. |
| Enable Reduce Motion | The same actions, state changes, and focus behavior work with instant or brief nonmoving feedback. |
