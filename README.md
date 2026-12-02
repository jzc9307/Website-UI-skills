<div align="center">

<h1>Clean UI</h1>

<p><strong>A design skill for websites that read clearly and respond naturally.</strong><br />
Give pages a visual identity of their own, then get the details right on desktop and mobile.</p>

<p>
  <img src="assets/readme-feature-badges-1.svg" width="420" alt="Visual design · Rounded menus · Popup motion" />
  <img src="assets/readme-feature-badges-2.svg" width="420" alt="Responsive UI · Keyboard UX · Design QA" />
</p>

<p><a href="SKILL.md">Read the skill</a> · <a href="#quick-start">Install</a> · <a href="#website-examples">Website examples</a> · <a href="#reference-library">Reference library</a></p>

<img src="assets/examples/catalog-rounded-menu.png" width="900" alt="Actual catalog website showing a rounded Sort by menu beside its focused trigger" />

<p><img src="assets/readme-metadata-badges.svg" alt="Specification: SKILL.md · 5 guides · Markdown · Manual copy setup" /></p>

</div>

Clean UI gives coding agents concrete design and interaction standards for websites and web apps. Apply it to an editorial site, a product configurator, a dashboard, or a small internal tool. Each can have its own palette, typography, density, and mood. The quality bar stays in the details people see and use.

## What it cares about

- **A clear first screen.** People can tell what the page is for and what to do next. Copy, imagery, spacing, and hierarchy support that job.
- **A complete menu shape.** The top and bottom corners stay rounded even as the first or last row highlights, the list scrolls, or the menu closes.
- **Motion with a source.** A popup can grow from the button that opened it, reverse while it is closing, and return focus to the right place. For an Apple-style brief, the motion guide includes a workflow for closely matching a specific recorded interaction.
- **The real workflow.** The skill calls out mistakes such as generic card grids, square clipping inside rounded menus, touch controls that depend on hover, fake progress, and retries that erase a draft.

## Website examples

Screenshots captured from existing web interfaces using sample data.

### Rounded dropdown and settings drawer

The dropdown is one continuous rounded box. The selected row sits inside it, with room for both the top and bottom curves. The phone drawer carries the same treatment across its header, body, and action area.

<p align="center">
  <img src="assets/examples/rounded-menu-detail.png" width="420" alt="Actual catalog sort menu with rounded top and bottom corners, a focused trigger, and an inset blue selected row" />
  <img src="assets/examples/appearance-drawer-mobile.jpg" width="260" alt="Actual phone settings drawer with visibly rounded top and bottom corners, a finish picker, and a Done button" />
</p>

### Inventory detail on desktop and phone

The desktop detail groups quantities, batches, and actions in a wide rounded panel. The phone view stacks the same workflow and keeps the bottom actions within reach.

![Desktop inventory detail with a rounded shell, a pinned footer, and a batch ledger](assets/examples/inventory-detail-desktop.png)

<details>
<summary><strong>See the inventory detail on a phone</strong></summary>
<br />

<p align="center"><img src="assets/examples/inventory-detail-mobile.png" width="295" alt="Phone inventory sheet with rounded top and bottom corners and a pinned Restock action" /></p>

</details>

<details>
<summary><strong>How the trigger and popup move together</strong></summary>
<br />

![An illustration of a filter button at rest, pressed, and expanded into a panel](assets/interaction-preview.svg)

Read the [motion guide](references/popup-motion.md) for the opening, closing, and interruption behavior.

</details>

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
