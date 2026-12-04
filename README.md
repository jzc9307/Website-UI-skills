<div align="center">

<h1>Clean UI</h1>

<p><strong>A design skill for websites that read clearly and respond naturally.</strong><br />
Give pages a visual identity of their own, then get the details right on desktop and mobile.</p>

<p>
  <img src="assets/readme-feature-badges-1.svg" width="420" alt="Visual design · Rounded menus · Popup motion" />
  <img src="assets/readme-feature-badges-2.svg" width="420" alt="Responsive UI · Keyboard UX · Design QA" />
</p>

<p><a href="SKILL.md">Read the skill</a> · <a href="#quick-start">Install</a> · <a href="#website-examples">Website examples</a> · <a href="#reference-library">Reference library</a></p>

<a href="assets/examples/storefront-desktop.png"><img src="assets/examples/storefront-desktop.png" width="1080" alt="Form &amp; Ember desktop storefront with an ember-red table lamp, warm paper background, and light-setting picker" /></a>

<p><img src="assets/readme-metadata-badges.svg" alt="Specification: SKILL.md · 5 guides · Markdown · Manual copy setup" /></p>

</div>

Clean UI gives coding agents concrete design and interaction standards for websites and web apps. Apply it to an editorial site, a product configurator, a dashboard, or a small internal tool. Each can have its own palette, typography, density, and mood. The quality bar stays in the details people see and use.

## What it cares about

- **A clear first screen.** People can tell what the page is for and what to do next. Copy, imagery, spacing, and hierarchy support that job.
- **A complete menu shape.** The top and bottom corners stay rounded even as the first or last row highlights, the list scrolls, or the menu closes.
- **Motion with a source.** A popup can grow from the button that opened it, reverse while it is closing, and return focus to the right place. For an Apple-style brief, the motion guide includes a workflow for closely matching a specific recorded interaction.
- **The real workflow.** The skill calls out mistakes such as generic card grids, square clipping inside rounded menus, touch controls that depend on hover, fake progress, and retries that erase a draft.

## Website examples

Browser captures from a lighting storefront demo. The desktop view pairs warm paper tones and serif typography with a product image that carries the color.

### A rounded menu in motion

The light picker opens from its trigger and closes toward it. The highlighted row sits inside one shell with visibly rounded top and bottom edges.

<p align="center">
  <a href="assets/examples/rounded-menu-closeup.png"><img src="assets/examples/rounded-menu-closeup.png" width="506" alt="Close-up of the light picker with all four corners rounded, an inset selected row, and a checkmark" /></a>
</p>

<details>
<summary><strong>Watch the menu open and close (GIF)</strong></summary>
<br />

<p align="center">
  <img src="assets/examples/rounded-menu-motion.gif" width="506" alt="The light-setting button compresses, the rounded menu opens from the button, and the menu recedes toward the same button" />
</p>

</details>

[Popup motion guide](references/popup-motion.md) · [Rounded menus guide](references/controls-and-menus.md#the-rounded-menu-box)

### The storefront on a phone

The photograph leads, then the product details, picker, and bag action follow in a single column. The picker can open above its trigger when space below is tight.

<p align="center">
  <a href="assets/examples/storefront-mobile.png"><img src="assets/examples/storefront-mobile.png" width="350" alt="Phone-sized storefront showing the lamp, its price and light options, and the Add to bag button" /></a>
</p>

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
