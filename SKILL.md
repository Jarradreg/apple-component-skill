---
name: apple-component-skill
description: An unofficial, community-made application of Apple's Human Interface Guidelines component rules to interface work on any platform - picking the right control, sizing hit targets, structuring navigation, presenting modals, and reviewing UI. Not affiliated with Apple Inc. Use when building, designing, restyling, or reviewing any app, website, dashboard, mobile screen, settings page, or component library; when choosing between a sheet, popover, alert, or action sheet; or when the user mentions Apple HIG, Human Interface Guidelines, native-feeling UI, iOS or macOS design, or asks which control to use.
---

# Apple Component Skill

> **Not official.** An independent, community-made reading of Apple's Human Interface Guidelines. Not affiliated with, endorsed by, or sponsored by Apple Inc. Apple, iOS, iPadOS, macOS, watchOS, tvOS and visionOS are trademarks of Apple Inc.
>
> **By Jarrad Reg** · GitHub: [@Jarradreg](https://github.com/Jarradreg)

Apple's component catalog is the most complete public rulebook for interface decisions. This skill turns it into a working method: pick the component by intent, apply the rules that belong to it, then check the result.

The rules are Apple's. Their *reasoning* is platform-neutral. On an Apple platform, follow a rule literally. Anywhere else, keep the behavior and drop the styling.

## When this applies

- Any screen, view, panel, dialog, form, list, or navigation structure being built or changed.
- Any design review or "does this look right?" question.
- Any component library, design system, or UI kit being defined.
- Any decision between similar controls (sheet vs. popover, alert vs. action sheet, tab bar vs. sidebar).

It does not apply to logos, marketing illustration, or brand typography, which follow brand rules instead.

## Workflow

1. **Fix the context.** Platform, input methods (touch, pointer, keyboard, remote, eyes), window sizes, and whether the app is native.
2. **State the intent in a sentence.** "The person needs to confirm deleting a project." Never start from "add a modal."
3. **Pick the component.** Find the intent in [references/choosing-components.md](references/choosing-components.md). If two components are plausible, read the "Choices that are easy to get wrong" section there before deciding.
4. **Read that component's entry.** Open the category file listed in the table and read the entry for the chosen component. Apply every rule in it, including the numbers.
5. **Run the universal rules below.** They outrank local preferences and design-system habits.
6. **Check the result** against the review checklist at the end.

If the project already has a design system, map its components to the HIG entries rather than replacing them. Correct the behavior and the measurements; leave the visual language alone unless asked.

## Rules that survive translation

These are the rules that hold on every platform and in every design system.

**Targets**
- Give every interactive element a hit region of at least 44x44 pt; 60x60 pt in visionOS; at least 44x44 CSS px on the web.
- Space targets far enough apart that a miss does not hit the neighbor. Visual size may be smaller than the hit region, but never the reverse.

**Hierarchy**
- One primary action per screen, sheet, or dialog. Make it the visually dominant control and place it where the platform expects it.
- Navigation goes in navigation components; actions go in action components. A tab bar holds destinations, never commands.
- Keep the number of top-level destinations small. Five is the practical ceiling for a bottom bar.

**Actions**
- Destructive actions are visually distinct, never the default, and confirm before irreversible loss.
- Label buttons with the verb and object ("Delete Project"), not "OK" or "Yes", except for the standard cancel/confirm pair.
- Disable a control only when its unavailability is obvious. Otherwise keep it enabled and explain the problem on use.

**Feedback**
- Respond to input immediately, even if the work is not done.
- If work takes more than a moment, show determinate progress when you can estimate it and indeterminate progress when you cannot. Never fake a percentage.
- Explain failures in the interface, in the person's terms, with a way forward. Do not surface error codes alone.

**Modality**
- Modal presentation is a last resort. Use it for a scoped task, a critical decision, or a destructive confirmation, not for navigation.
- Show one modal at a time. Give every modal an explicit, obvious way out. Do not dismiss on outside tap when the content is a decision.
- Preserve context: the person should be able to tell where they came from and return without losing work.

**Content and text**
- Text scales. Support Dynamic Type, browser zoom, and large accessibility sizes without clipping or overlap.
- Truncate with an ellipsis at the end, or in the middle for paths and file names. Never clip mid-glyph.
- Do not encode meaning in color, shape, or position alone. Pair it with text, an icon, or a label.
- Empty states say what belongs here and how to start. They are not blank screens with an error.

**Chrome**
- Let content lead. Standard margins, restrained backgrounds, no decorative frames around content that already has structure.
- Use the platform's standard margins and safe areas. Never place a control under a system gesture area or a notch.
- Use system typography and system colors unless the brand requires otherwise. Custom fonts are for brand surfaces, not controls.

**Consistency**
- Follow platform conventions for placement and gestures. Novelty in a control costs the person more than it earns the designer.
- When you must diverge, diverge in style, not in behavior. A button that does not behave like a button is a bug.

## Platform translation

Use this when the target is not an Apple platform. Keep the left column's behavior; use the right column's idiom.

| Apple component | Web / cross-platform equivalent |
|---|---|
| Tab bar | Bottom navigation on mobile; top-level nav in the header on desktop |
| Sidebar | Persistent left nav rail on wide screens; drawer on narrow screens |
| Sheet | Modal dialog or bottom sheet, with a clear close control |
| Popover | Anchored popover attached to the trigger, dismissed by outside click or Escape |
| Alert | Modal dialog, reserved for decisions that block progress |
| Action sheet | Bottom sheet or confirmation dialog listing the choices |
| Context menu | Right-click menu plus a visible overflow (kebab) menu for touch |
| Toolbar | Header or app bar with the screen's frequent actions |
| Segmented control | Segmented tab group or filter chips |
| Toggle | Switch for immediate settings; checkbox where a form is submitted |
| Stepper | Number input with increment and decrement buttons |
| Picker / pop-up button | Select, listbox, or radio group depending on option count |
| Progress indicator | Skeleton or spinner for unknown duration; progress bar for known |
| Widget | Dashboard card, or an embedded summary on a home screen |
| Live Activity | Persistent status strip or banner for an ongoing task |
| Notification | In-app inbox or toast; never a toast for errors that need action |
| Page controls | Carousel dots with accessible labels and keyboard control |

Do not copy iOS chrome onto the web. Copy the decision: what is modal, what is persistent, what is destructive, what is primary.

## Review checklist

Run this before calling interface work done.

- [ ] Every interactive target is at least 44x44 pt (or 44 CSS px), with spacing between neighbors.
- [ ] Exactly one primary action per screen, sheet, or dialog.
- [ ] Every destructive action is styled, confirmed if irreversible, and never the default.
- [ ] The component choice matches the intent in `choosing-components.md`, including the ambiguous cases.
- [ ] At most five top-level destinations, and none of them are commands.
- [ ] One modal at a time, each with an explicit way out.
- [ ] Every icon-only control has an accessible label; no meaning is carried by color alone.
- [ ] Text scales without clipping; long strings truncate with an ellipsis.
- [ ] Loading, empty, and error states exist and explain themselves.
- [ ] Buttons say what they do; alerts say what happened and what to do next.
- [ ] Spacing and margins come from the platform's standard values, not ad-hoc numbers.
- [ ] Keyboard, pointer, and assistive technology can reach and operate everything touch can.

## References

Read only the file the task needs.

| File | Covers |
|---|---|
| [references/choosing-components.md](references/choosing-components.md) | Intent to component map, and rules for the choices that are easy to get wrong |
| [references/content.md](references/content.md) | Charts, image views, text views, web views |
| [references/layout-and-organization.md](references/layout-and-organization.md) | Boxes, collections, column views, disclosure controls, labels, lists and tables, lockups, outline views, split views, tab views |
| [references/menus-and-actions.md](references/menus-and-actions.md) | Activity views, buttons, context menus, dock menus, edit menus, Home Screen quick actions, menus, ornaments, pop-up buttons, pull-down buttons, the menu bar, toolbars |
| [references/navigation-and-search.md](references/navigation-and-search.md) | Path controls, search fields, sidebars, tab bars, token fields |
| [references/presentation.md](references/presentation.md) | Action sheets, alerts, page controls, panels, popovers, scroll views, sheets, windows |
| [references/selection-and-input.md](references/selection-and-input.md) | Color wells, combo boxes, digit entry views, image wells, pickers, segmented controls, sliders, steppers, text fields, toggles, virtual keyboards |
| [references/status.md](references/status.md) | Activity rings, gauges, progress indicators, rating indicators |
| [references/system-experiences.md](references/system-experiences.md) | App Shortcuts, complications, controls, Live Activities, notifications, snippets, status bars, Top Shelf, watch faces, widgets |

Source: Apple Human Interface Guidelines, Components. Rules are condensed for application; when a detail matters and the reference is ambiguous, the authoritative page is `https://developer.apple.com/design/human-interface-guidelines/<component>` (Markdown at the same URL with `.md` appended).
