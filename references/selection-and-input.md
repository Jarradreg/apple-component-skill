# Selection and input components

Controls that let people choose among options, enter values, and adjust settings, from single toggles to full-screen digit entry.

## Color wells

**Use when:** people need to adjust the color of text, shapes, guides, or other onscreen elements.

- Show a color picker when people tap or click the well; the picker can be the system-provided one or a custom interface you design.
- Consider the system-provided color picker for a familiar experience: it stays consistent and lets people save a set of colors they can reach from any app.
- Support drag and drop so people can drag colors from one color well to another, and from the color picker into a well.
- On macOS, highlight the well on click to confirm it is active, then open the picker and update the well to show the chosen color.

**Avoid:** Building a bespoke picker when the system one would do; it breaks cross-app familiarity and loses saved colors.

**On web or other platforms:** Use a swatch button that opens a native `<input type="color">` or a saved-palette popover, and make the swatch a drop target for dragged colors.

## Combo boxes

**Use when:** people need to either type a custom value or pick one from a list of likely values.

- Populate the field with a meaningful default value drawn from the list; it need not be the first item, but it should refer to the hidden choices.
- Add an introductory label naming the kind of items to expect, in title-style capitalization, ending with a colon.
- Provide relevant choices so people get the convenience of the list plus the freedom to type something new.
- Keep every list item no wider than the text field, or the field may truncate it and make it hard to read.
- Leave a custom value out of the list of choices; entering one does not add it.

**Avoid:** Leaving the field empty by default when a sensible value from the list could orient people.

**On web or other platforms:** This is the HTML `<input list>` plus `<datalist>` pattern: a free-text input with a pull-down of suggestions that typed values do not join.

## Digit entry views

**Use when:** people need to enter a short series of digits, such as a PIN, on a screen dedicated to that task.

- Fill the entire screen with the view and present a digit-specific keyboard, so the task has no competing content.
- Use secure digit fields, which show asterisks instead of the entered digits, whenever the app asks for sensitive data.
- State the purpose clearly with an optional title and prompt above the row of digits, explaining why the digits are needed.

**Avoid:** Showing entered digits in the clear when the data is sensitive.

**On web or other platforms:** Use a full-page or full-modal step with `inputmode="numeric"`, `autocomplete="one-time-code"`, and masked characters, plus a heading that says why the code is required.

## Image wells

**Use when:** people need to view and replace an image in place, with editing built into the view.

- Let people select the well to copy, paste, or delete its image.
- Accept a drag of a new image into the well without requiring people to select it first.
- Revert to a default image when a required image is cleared, rather than leaving an empty hole.
- Keep the standard copy and paste menu items, and the standard keyboard shortcuts, available whenever the well supports them.

**Avoid:** Dropping the standard edit menu items, which makes a familiar object feel broken.

**On web or other platforms:** Make the thumbnail a focusable drop zone that also supports paste from the clipboard, and fall back to a placeholder graphic when the image is removed.

## Pickers

**Use when:** people need to choose from a medium-to-long list of distinct values, often multipart ones.

- Use a picker for medium-to-long lists; for a fairly short list use a pull-down button, which carries less visual weight, and for a very large set use a list or table that can grow and be indexed.
- Order values predictably and logically, such as alphabetically by country, so people can predict the hidden values and move quickly.
- Keep the picker in context, below or near the field being edited, typically at the bottom of a window or in a popover; avoid switching views to show it.
- For minutes in a date picker, consider a coarser interval that divides evenly into 60, such as quarter hours (0, 15, 30, 45) instead of all 60 values.
- Use a compact date picker when space is constrained: a button showing the current value in the accent color that opens a modal calendar and time editor where people can make several edits before tapping outside to confirm.
- Cap a countdown timer at 23 hours and 59 minutes, and remember that mode is unavailable in the inline and compact styles.

**Avoid:** Forcing a view change to reveal a picker, which loses the context of the field being edited.

**On web or other platforms:** Use a `<select>` or a scrollable listbox anchored to its trigger, ordered predictably, with the same value in the closed state as in the open list.

## Segmented controls

**Use when:** people need to pick one closely related choice, or a few, that affects an object, state, or view.

- Use it for closely related choices: an inspector attribute to apply, or a set of actions on the current view; use a tab bar for entirely separate sections of an app.
- Keep every segment in one control the same type: either all segments show selection state, or all perform actions, never a mix.
- Limit segments to about five to seven in a wide interface and about five on iPhone.
- Keep segment widths equal, and keep icon and title widths consistent too.
- Use either text or images across the control, not a mix, and keep content in each segment of similar size.
- Label segments with nouns or noun phrases in title-style capitalization; a text-labeled control needs no introductory text.
- On macOS, add introductory text or labels beneath icon segments, and a tooltip for each segment; on tvOS, keep other focusable elements away, because segments select on focus rather than on click.

**Avoid:** Cramming in more segments than people can parse; visual weight and navigation time grow fast.

**On web or other platforms:** Build it as a `role="radiogroup"` of equal-width buttons, or a wrapping set of toggle buttons in React/Tailwind, and never mix action buttons with state buttons in the same group.

## Sliders

**Use when:** people need to set a value along a continuous or stepped range between a minimum and a maximum.

- Fill the track from the minimum to the thumb so the current value reads at a glance, and optionally add left and right icons that explain the endpoints.
- Keep directions familiar: minimum on the leading side and maximum on the trailing side for horizontal sliders, minimum at the bottom and maximum at the top for vertical ones.
- Supplement a slider with a text field and a stepper, especially across a wide range, so people can see the exact value and type one if they want.
- On macOS, add tick marks for accuracy, label only the minimum and maximum in most cases, and show a tooltip with the thumb value on hover.
- Give live feedback as the value changes, so people see the result in real time.
- Choose horizontal for fixed start and end points and circular when values repeat or continue, such as rotation from 0 to 360 degrees.
- Prefer horizontal sliders on visionOS; gesturing side to side is easier than up and down.

**Avoid:** Using a slider to adjust audio volume on iOS or iPadOS; use a volume view, which also handles the active output device.

**On web or other platforms:** Use `<input type="range">` with a visible filled track, endpoint icons, and a linked number input for exact entry; add `aria-valuetext` so the value is announced.

## Steppers

**Use when:** people need to nudge an incremental value up or down by a small, known amount.

- Place the stepper next to a field that displays the current value, because the stepper itself shows no value.
- Make the value it affects obvious, since nothing in the control names it.
- Pair it with a text field when large changes are likely, as on a print screen where people set a number of copies and may swing widely.
- On macOS, consider supporting Shift-click to change the value by a larger step, such as 10 times the default increment.

**Avoid:** Leaving a bare stepper with no visible value or label, so people cannot tell what they are changing.

**On web or other platforms:** Use a minus/plus button pair bound to a visible number input, with the value adjacent and a modifier key for coarse steps.

## Text fields

**Use when:** people need to enter or edit a small, specific piece of text such as a name or an email address.

- Use a text view instead when people need to enter larger amounts of text.
- Show placeholder text such as "Email" or "Password" when the field is empty, and pair it with a separate label, since the placeholder disappears once typing starts.
- Use a secure text field whenever the app asks for sensitive data such as a password.
- Match the field width to the quantity of anticipated text, so size itself signals how much to type.
- Space multiple fields evenly, stack them vertically when possible, and reuse consistent widths by content type: first and last name at one width, address and city at another.
- Move focus in a logical order when people tab between fields.
- Validate at the right moment: for an email address, when people switch to another field; for a user name or password, before they can switch away.
- Use a number formatter to restrict input to numbers and to present decimals, percentages, or currency, without assuming a format, since locale changes it.

**Avoid:** Truncating input silently and leaving it unreadable; wrap or truncate with an ellipsis, and offer an expansion tooltip on hover for the full text.

**On web or other platforms:** Use `<label>` plus `placeholder`, `type="password"`, `inputmode`, and `pattern`; validate on blur for soft fields and on submit-blocking for credentials, and show the full value in a `title` or tooltip when clipped.

## Toggles

**Use when:** people need to choose between two opposing states, such as on and off, that affect content or a view.

- Use a toggle only for state, not for actions or for choosing from a list; use a pop-up button for choices.
- Make the affected setting, view, or content clear through surrounding context, or through a label where the context is thin, as often on macOS.
- Make the state difference obvious with fill, background shape, or inner detail such as a checkmark or dot.
- On iOS and iPadOS, use the switch style only in a list row, where the row supplies the context and no label is needed, and use a button that behaves like a toggle outside a list.
- Keep the default green switch color unless there is a reason to change it, and pick a color with enough contrast against the off appearance.
- On macOS, keep switches, checkboxes, and radio buttons in the window body, never in the toolbar or status bar, and use a mini switch for a single row in a grouped form.
- Show a mixed state in a checkbox that governs subordinate checkboxes with differing states, and prefer checkboxes over switches for a hierarchy of settings.
- Present mutually exclusive options as radio buttons in groups of two to five, and switch to a pop-up button beyond about five.

**Avoid:** Relying on color alone to signal state; not everyone perceives the difference.

**On web or other platforms:** Use a labeled checkbox or `role="switch"` inside a settings row, keep the label outside the control, and add a distinct icon or check glyph so state never depends on hue.

## Virtual keyboards

**Use when:** people need onscreen keys tuned to the kind of data they are entering.

- Choose the keyboard type that matches the content: email address, URL, number pad, decimal pad, phone pad, numbers and punctuation, or web search.
- Set a semantic content type on the field so the system can supply the right keyboard and refine its corrections.
- Customize the Return key type when it clarifies the task, such as a search key where the app starts a search.
- Create a custom input view when app-specific entry beats the system keyboard, and make its benefit obvious so people do not wonder why they cannot get the system keyboard back.
- Play the standard keyboard sound as people type, since they expect the same feedback they get from the system keyboard.
- Keep custom controls above the keyboard relevant to the task, and let the keyboard layout guide keep important views visible.
- Provide custom keyboards as app extensions only for systemwide functionality, offer an obvious way to switch keyboards with the Globe key, and avoid duplicating the system Emoji or Dictation keys.
- Teach a custom keyboard with a tutorial in your app, not with help content inside the keyboard itself.

**Avoid:** Letting the keyboard cover fields or buttons people still need; the layout must adapt while it is onscreen.

**On web or other platforms:** Set `inputmode`, `type`, `autocomplete`, and `enterkeyhint` to summon the right mobile keyboard, and keep the submit button in view with `scrollIntoView` or a sticky footer when the keyboard opens.
