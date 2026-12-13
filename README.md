<p align="center">
  <img src="assets/banner.svg" alt="Apple Component Skill — Human Interface Guidelines condensed into a working method" width="100%">
</p>

<h3 align="center">Apple's Human Interface Guidelines, condensed into a method an agent can apply.</h3>

<p align="center">
  <img alt="Unofficial" src="https://img.shields.io/badge/status-unofficial-E5484D?style=flat-square">
  <img alt="Components" src="https://img.shields.io/badge/components-64-1C1C1E?style=flat-square">
  <img alt="Categories" src="https://img.shields.io/badge/categories-8-1C1C1E?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-4A4A4F?style=flat-square">
</p>

> [!WARNING]
> **Not official.** This is an independent, community-made reading of Apple's Human Interface Guidelines. It is not affiliated with, endorsed by, or sponsored by Apple Inc. Apple, iOS, iPadOS, macOS, watchOS, tvOS and visionOS are trademarks of Apple Inc.

Apple's component catalog is the most complete public rulebook for interface decisions, and the least usable one in raw form — 64 pages of prose spread across eight categories. This repo turns it into something an agent applies while it works: **name the intent, pick the component, apply that component's rules, then check the result.**

It is built for Apple platforms, but the rules are written so they survive translation: a web dashboard, a settings page, a mobile flow, a component library.

---

## Quick install

**Windows (PowerShell)**

```powershell
git clone https://github.com/Jarradreg/apple-component-skill "$env:USERPROFILE\.agents\skills\apple-component-skill"
```

**macOS / Linux**

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Jarradreg/apple-component-skill ~/.agents/skills/apple-component-skill
```

Verify the skill landed:

```powershell
# Windows
Test-Path "$env:USERPROFILE\.agents\skills\apple-component-skill\SKILL.md"
```

```bash
# macOS / Linux
ls ~/.agents/skills/apple-component-skill/SKILL.md
```

Start a new session. The skill loads on its own when the work involves interface decisions.

### Project-only install

Commit it to a repo so everyone working on that project gets the same rules:

```bash
mkdir -p .agents/skills
git clone https://github.com/Jarradreg/apple-component-skill .agents/skills/apple-component-skill
```

### Manual install

Download the ZIP, unzip it, and move the folder so this path exists:

```
<skills-directory>/apple-component-skill/SKILL.md
```

`<skills-directory>` is whichever folder your agent scans for skills — `~/.agents/skills` by default here, `~/.claude/skills` for Claude Code, `.cursor/skills` for Cursor. The folder name and the `name:` field must match: `apple-component-skill`.

### If the clone fails

`destination path ... already exists and is not an empty directory` means it is already installed. Update it in place instead of cloning:

```powershell
git -C "$env:USERPROFILE\.agents\skills\apple-component-skill" pull
```

```bash
git -C ~/.agents/skills/apple-component-skill pull
```

`Too many arguments` is git receiving more than two arguments, usually because an unquoted path with a space got split. Keep the quotes around the destination and pass exactly two things: the URL and the folder.

---

## What it does

Three things change when this skill is active:

| Without it | With it |
|---|---|
| The agent reaches for a modal because modals are easy | It checks alert vs. action sheet vs. sheet vs. popover before writing one |
| Buttons are whatever the padding happened to be | Every target is at least 44×44, with spacing that prevents mis-taps |
| A review says "looks fine" | The review runs a 12-point checklist and names what fails |

## Use it

Ask in plain language. These are the kinds of requests that load the skill:

| Ask | What happens |
|---|---|
| "Build a settings page for a photo app." | Picks toggles, pickers, and steppers by intent, then applies their rules |
| "Should this be a sheet or a full page?" | Runs the modality decision, names the trade-off, recommends one |
| "Review this screen against the HIG." | Runs the checklist and reports failures in priority order |
| "Make this feel native on iOS." | Applies hit targets, navigation patterns, and destructive-action handling |
| "Which control should I use for picking a date range?" | Maps intent to component, with the reasons it is not the alternatives |

---

## What's inside

```
apple-component-skill/
├── SKILL.md
└── references/
    ├── choosing-components.md
    ├── content.md
    ├── layout-and-organization.md
    ├── menus-and-actions.md
    ├── navigation-and-search.md
    ├── presentation.md
    ├── selection-and-input.md
    ├── status.md
    └── system-experiences.md
```

| File | Covers |
|---|---|
| [`SKILL.md`](SKILL.md) | The workflow, the rules that survive translation, the platform map, the 12-point checklist |
| [`choosing-components.md`](references/choosing-components.md) | Intent → component table, plus the eight decisions that are easy to get wrong |
| [`content.md`](references/content.md) | Charts, image views, text views, web views |
| [`layout-and-organization.md`](references/layout-and-organization.md) | Boxes, collections, column views, disclosure controls, labels, lists and tables, lockups, outline views, split views, tab views |
| [`menus-and-actions.md`](references/menus-and-actions.md) | Activity views, buttons, context menus, Dock menus, edit menus, quick actions, menus, ornaments, pop-up and pull-down buttons, the menu bar, toolbars |
| [`navigation-and-search.md`](references/navigation-and-search.md) | Path controls, search fields, sidebars, tab bars, token fields |
| [`presentation.md`](references/presentation.md) | Action sheets, alerts, page controls, panels, popovers, scroll views, sheets, windows |
| [`selection-and-input.md`](references/selection-and-input.md) | Color wells, combo boxes, digit entry views, image wells, pickers, segmented controls, sliders, steppers, text fields, toggles, virtual keyboards |
| [`status.md`](references/status.md) | Activity rings, gauges, progress indicators, rating indicators |
| [`system-experiences.md`](references/system-experiences.md) | App Shortcuts, complications, controls, Live Activities, notifications, snippets, status bars, Top Shelf, watch faces, widgets |

Every component entry has four parts: **when to use it**, three to eight imperative rules with Apple's actual numbers, **the anti-pattern to avoid**, and **a translation** to web or other platforms.

## How it decides

1. **Fix the context** — platform, input methods, window sizes, whether the app is native.
2. **State the intent** — "the person needs to confirm deleting a project", never "add a modal".
3. **Pick the component** from the intent table, checking the ambiguous cases first.
4. **Apply that component's rules**, including the measurements, not just the spirit.
5. **Run the checklist** before calling the work done.

## The rules it enforces

- Hit regions of at least 44×44 pt, 60×60 pt in visionOS, 44×44 px on the web.
- One primary action per screen, sheet, or dialog.
- Destructive actions are styled, confirmed when irreversible, and never the default.
- At most five top-level destinations, and none of them are commands.
- One modal at a time, each with an explicit way out.
- No meaning carried by color alone; every icon-only control has a label.
- Loading, empty, and error states that explain themselves.

## Updating

Apple revises the HIG between OS releases. The source pages are available as Markdown at the same URL with `.md` appended:

```bash
curl -sL https://developer.apple.com/design/human-interface-guidelines/buttons.md
```

Refresh the entries that changed, keep the four-part format, and update the date below.

## Credits

Built by **[Jarrad Reg](https://github.com/Jarradreg)** from Apple's [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/components). Condensed and reorganized for application; every rule traces back to a specific HIG page.

If you find a rule that no longer matches Apple's current guidance, open an issue with the page and the sentence.

## License

Original text, structure, and organization: **CC BY-NC-SA 4.0** — see [LICENSE](LICENSE).

The reference files condense material from Apple's Human Interface Guidelines, © Apple Inc. That material is included as an unofficial summary for personal and educational use, and this license does not grant rights to Apple's original documentation. No affiliation with Apple Inc. is claimed or implied.

---

<p align="center"><sub>Last synced with Apple HIG: December 2026 · By Jarrad Reg · @Jarradreg</sub></p>
