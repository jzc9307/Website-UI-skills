<h1 align="center">Clean UI</h1>

<p align="center">A web design skill for clear layouts, distinctive visual direction, and tactile interactions.</p>

<p align="center"><a href="SKILL.md">Read the skill</a> · <a href="#reference-library">Reference library</a> · <a href="#quick-start">Quick start</a></p>

![Three stages of a filter control. The rounded button rests, compresses on press, and expands into a panel with date and location controls.](assets/interaction-preview.svg)

Clean UI gives coding agents concrete design and interaction standards for websites and web apps. Apply it to an editorial site, a product configurator, a dashboard, or a small internal tool. Each can have its own palette, typography, density, and mood. The quality bar stays in the details people see and use.

## What it cares about

- **A clear first screen.** People can tell what the page is for and what to do next. Copy, imagery, spacing, and hierarchy support that job.
- **A complete menu shape.** The top and bottom corners stay rounded even as the first or last row highlights, the list scrolls, or the menu closes.
- **Motion with a source.** A popup can grow from the button that opened it, reverse while it is closing, and return focus to the right place. For an Apple-style brief, the motion guide includes a workflow for closely matching a specific recorded interaction.
- **The real workflow.** The skill calls out mistakes such as generic card grids, square clipping inside rounded menus, touch controls that depend on hover, fake progress, and retries that erase a draft.

## Reference library

| Guide | Use it for |
| --- | --- |
| [Visual design](references/visual-design.md) | Typography, palette, spacing, density, surfaces, icons, and imagery |
| [Page patterns](references/page-patterns.md) | Landing pages, reading, commerce, workspaces, search, and task flows |
| [Controls and menus](references/controls-and-menus.md) | Button and field states, tabs, filters, rounded menu shells, and keyboard interaction |
| [Popup and gesture motion](references/popup-motion.md) | Anchored transitions, spring tuning, interruption, and close motion matching |
| [States and verification](references/states-and-verification.md) | Loading, empty states, errors, responsive behavior, and acceptance checks |

## Quick start

From this repository’s root, copy the skill and its reference folder together.

```sh
mkdir -p ~/.agents/skills/clean-ui
cp -R SKILL.md references ~/.agents/skills/clean-ui/
```

For a shared project, place the same files in `.agents/skills/clean-ui/` inside that project. In Codex, invoke `$clean-ui`. In another tool that accepts Markdown instructions, give it `SKILL.md` and the guides relevant to the screen. [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```text
$clean-ui Build a photo-led portfolio with warm paper tones and room for the
work. Make the project list easy to scan on phones and keep the navigation calm.
```

```text
$clean-ui Refine our settings menu. Keep the current visual identity and use
the attached Apple recording as the close motion reference. Check the opening,
collapse direction, fast reopen, keyboard focus, and reduced-motion behavior.
```
