# Presentation components

Surfaces that appear above or around the main content to deliver information, request a decision, or hold a scoped task, plus the containers that hold content on Apple platforms.

## Action sheets

**Use when:** people need to choose among a few alternatives related to an intentional action they just started.

- Use an action sheet, not an alert, to offer choices related to an intentional action, such as deleting or saving a draft.
- Use an action sheet, not a menu, for choices tied to an action; people expect a menu when they choose to reveal it.
- Use action sheets sparingly, because they interrupt the current task to deliver important information and choices.
- Keep the title short enough to display on a single line; long titles truncate or force scrolling.
- Provide a message only if necessary; the title plus the context of the current action usually explains the choices.
- Include a Cancel button when an action might destroy data, at the bottom of the sheet (or upper-left in watchOS).
- Apply the destructive style to destructive buttons and place them at the top of the sheet, where they are most noticeable.
- Do not let an action sheet scroll; in watchOS show no more than four buttons including Cancel, so at most three other choices.

**Avoid:** Piling on so many buttons that the sheet must scroll, which costs time and invites accidental taps.

**On web or other platforms:** Render a bottom sheet or confirmation dialog with a clearly separated Cancel action and the destructive choice listed first in a distinct danger style.

## Alerts

**Use when:** people need critical information right away, or must confirm an uncommon action that could destroy data.

- Use alerts sparingly, and make certain each one offers only essential information and useful actions.
- Avoid an alert that merely informs; if you have only information to give, surface it in the relevant context instead.
- Avoid alerts for common, undoable actions even when they are destructive; do alert for uncommon destructive actions people cannot undo.
- Avoid showing an alert when the app starts; make the information discoverable or show cached data with a nonintrusive label.
- Write a title that says what happened, in what context, and why; never "Error" or "Error 329347", and never more than two lines.
- Include informative text only if it adds value, in complete sentences with sentence-style capitalization and ending punctuation.
- Keep to three buttons with one- or two-word verb titles that describe the result; use "Cancel" to cancel and reserve "OK" for informational alerts only.
- Place the default or most likely button on the trailing side of a row or the top of a stack, and Cancel on the leading side or at the bottom.
- Apply the destructive style only to a destructive action people did not deliberately choose; a deliberately chosen action like Empty Trash keeps its normal style.
- Never make Cancel the default button, and if a single-button alert must be default, use Done rather than Cancel.
- Offer alternative ways to cancel: Escape or Command-Period on a keyboard, Menu on the tvOS remote, Home on iOS and iPadOS.
- Keep titles short and text brief so the alert does not scroll; in visionOS an accessory view maxes out at 154 pt with a 16-pt corner radius.

**Avoid:** Interrupting people with an alert that is informative but not actionable.

**On web or other platforms:** Build a real dialog with role="alertdialog", put the safe action first in focus order, and wire Escape to cancel rather than calling window.confirm.

## Page controls

**Use when:** people need to move between a flat, ordered list of peer pages and see which one they are on.

- Use page controls only for an ordered list of pages, never for hierarchical or nonsequential relationships; use a sidebar or split view for complex navigation.
- Center the control horizontally near the bottom of the view or window so people always know where to find it.
- Keep to about 10 dots or fewer; beyond that people cannot count them at a glance, so use a grid or other arrangement for peer pages.
- Keep custom indicator images simple, with no negative space, text, or inner lines that turn muddy at very small sizes.
- Use no more than two different indicator images in one page control; several unique images force people to memorize meanings.
- Do not color indicator images; let the system color them so contrast between the current page and the rest survives.
- Animate page transitions only for taps, never while people scrub, which can lag and flash.
- Prefer the automatic background style; reserve prominent for when the control is the primary navigation and minimal for position only, and do not support scrubbing with minimal.

**Avoid:** Using a page control to represent complex, hierarchical navigation that it cannot express.

**On web or other platforms:** Use a horizontal scroll container with CSS scroll snap, small dots pinned to the bottom center, and a filled dot for the current slide.

## Panels

**Use when:** people need quick access to controls or information about the content or selection in the active window.

- Use a panel for controls or settings that affect the selected item in the active document or window.
- Use a panel for an inspector that updates as the selection changes; use a regular window, not a panel, for an Info window whose contents never change.
- Prefer sliders and steppers over controls that require typing text or selecting items, which take multiple steps.
- Give the panel a brief noun or noun-phrase title in title-style capitalization, like "Fonts", "Colors", or "Inspector".
- Bring all open panels to the front when the app becomes active, regardless of which window was active when they opened, and hide them all when the app is inactive.
- Keep panels out of the Window menu's documents list, and generally do not offer a panel a minimize button.
- Refer to a panel by title without the word "panel" ("Show Fonts", "Show Inspector"), and add "window" only in help documentation when it clarifies.
- Prefer standard panels over HUDs; a HUD suits only media-oriented apps, cases where a standard panel would obscure essential content, and displays with no controls, and it should stay small with color used sparingly.

**Avoid:** Using a HUD when there is no logical reason for its presence, since it distracts and may not match the current appearance setting.

**On web or other platforms:** Build a persistent inspector rail beside the content, or a floating utility card, that tracks the current selection instead of opening a new page.

## Popovers

**Use when:** people need a small amount of information or a few related tasks temporarily, without leaving the current context.

- Expose only a small amount of information or a few related tasks, because the popover disappears after people interact with it.
- Point the arrow as directly as possible at the element that revealed the popover, and avoid covering that element or essential content.
- Use a Close, Cancel, or Done button only when it adds clarity, such as exiting with or without saving changes.
- Save work when a nonmodal popover closes automatically, and discard changes only on an explicit Cancel.
- Show one popover at a time; never cascade or nest popovers, and close the open one before showing a new one.
- Never show another view on top of a popover, except for an alert.
- Size the popover only to its contents and animate any resize, so it does not look like a new popover replaced the old one.
- In compact-width views use a full-screen modal like a sheet instead, and reserve popovers for wide views; on macOS, consider letting people detach a popover into a panel with minimal appearance changes.

**Avoid:** Using a popover to show a warning, which people can miss or dismiss by accident.

**On web or other platforms:** Anchor a small absolutely positioned card to the trigger with an arrow, close it on outside click or Escape, and keep exactly one open at a time.

## Scroll views

**Use when:** people need to view content that is larger than the bounds of its container.

- Support the default scrolling gestures and keyboard shortcuts, including the elastic behavior people expect from scroll indicators.
- Make it apparent that content is scrollable, for example by showing partial content at the edge of the view.
- Never nest a scroll view inside another with the same orientation; a horizontal view inside a vertical one, or the reverse, is fine.
- Consider page-by-page scrolling with a page size equal to the current height or width, minus an overlap unit such as a line of text, a row of glyphs, or part of a picture.
- Scroll automatically only when context demands it, such as a selection or insertion point offscreen, a pointer past the edge, or a selection acted on after scrolling away, and only as far as necessary.
- If you support zoom, set appropriate minimum and maximum scale values rather than letting one character fill the screen.
- Prefer the automatic scroll edge effect, use one only where a scroll view sits behind floating elements, and apply one per view, keeping split-view panes consistent in height.
- In page-by-page mode consider a page control, but do not also show a scrolling indicator on the same axis.

**Avoid:** Nesting scroll views with the same orientation, which produces an unpredictable interface that is hard to control.

**On web or other platforms:** Rely on native overflow scrolling with overscroll behavior, use CSS scroll snap for paging, and keep only one scrolling axis per nested container.

## Sheets

**Use when:** people need to complete a scoped task that is closely related to their current context.

- Use a sheet for a scoped task; for complex or prolonged flows prefer a full-screen modal, a new window, or full-screen mode.
- Display only one sheet at a time from the main interface, and close the first sheet before showing another.
- Always pair a Done button with Cancel or Back, and never show Cancel, Done, and Back together.
- In a single-view iOS or iPadOS sheet, put Cancel on the leading edge of the top toolbar and Done on the trailing edge.
- Include a grabber in a resizable sheet so people can drag or tap to resize, and consider the medium detent (about half the fully expanded height) for progressive disclosure.
- Support swiping vertically to dismiss, and if there are unsaved changes, confirm with an action sheet first.
- On iPad, prefer the page or form sheet styles, which use a default size and center content over a dimmed background.
- On macOS, present a sheet at a reasonable default size, let people interact with other app windows without dismissing it, and use a panel instead when people must repeatedly provide input and observe results.

**Avoid:** Relying on a Done button alone, which implies that finishing the task is the only way out.

**On web or other platforms:** Use a modal sheet with a clear Cancel on the left and Done on the right, dismiss on Escape or backdrop click, and only when the task is short.

## Windows

**Use when:** people need to view, move, and arrange app content in a container that separates it from the rest of the system.

- Make windows adapt fluidly to different sizes to support multitasking and multiwindow workflows.
- Open a new window only at a moment that helps people multitask or preserve context, like Compose in Mail; avoid new windows as default behavior, but offer it through a context or File menu command.
- Never create custom window frames or controls, and do not replicate the system appearance, which makes an app feel broken.
- Call them "windows" in user-facing content, never "scenes".
- On iPadOS, move leading toolbar items inward when windowed so window controls do not overlap them.
- On macOS, keep critical information and actions out of the bottom bar, which people often hide by moving the window, and use it only for a small amount of related detail.
- On visionOS, keep the glass background, start near 1280x720 pt with a shape that suits the content, set minimum and maximum sizes, and keep 3D content shallow enough that the system does not clip it.
- For a visionOS volume, use it for rich 3D content viewable from any angle, place 2D content so it reads from multiple angles, prefer dynamic scaling unless the content represents a real-world object, and add at most one ornament.

**Avoid:** Building custom window UI that imperfectly mimics the system, which makes the whole app feel broken.

**On web or other platforms:** Use the browser's own chrome and resize behavior, make layouts fluid at every width, and offer "open in new window" as an option rather than the default.
