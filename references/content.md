# Content components

The components that carry the content itself, from data charts and images to long-form text and web pages embedded in the app.

## Charts

**Use when:** people need to see a trend, compare values across categories, or grasp the point of a dataset quickly enough to act on it.

- Choose the mark type from the message: bars to compare categories or show parts of a whole, lines to show change over time and overall trend, points to expose individual values, outliers, and clusters.
- Use a fixed axis range when specific bounds carry meaning (a battery chart runs 0% to 100%); use a dynamic range when values vary widely and the marks should fill the plot area.
- Set the lower bound by mark type: zero for bars so heights stay comparable, a raised bound for heart rate so resting and active readings stay distinguishable.
- Label ticks with familiar sequences such as 0, 5, 10, not equally regular but uncommon ones like 1, 6, 11.
- In a compact width, maximize the plot area: keep vertical axis labels as short as clarity allows and move units into the title.
- Make the whole plot area the hit target so people can scrub for values instead of targeting small marks.
- Never rely on color alone: pair each series with a shape or pattern (Health uses a red circle for systolic and a black or white diamond for diastolic) and leave a narrow gap between contiguous color segments.
- Give each important mark an accessibility label with its real value and context (write "June 6", not "6/6"; "60 minutes", not "60m"), avoid subjective words like "rapidly", and hide axis and tick labels from assistive technologies.

**Avoid:** Requiring people to interact with a chart before they can see the information that matters.

**On web or other platforms:** Feed the same rules into SVG or a charting library: pick bar, line, or scatter from the question, keep axis bounds honest to the data, and expose each point through an aria-label or a data table so the chart does not depend on hue.

## Image views

**Use when:** people need to look at a single image, or a short animated sequence, without acting on it.

- Use an image view only when the view's primary job is showing an image; if the image must be tappable, use a system button that displays the image rather than adding button behavior to the view.
- Show icons as symbols or interface icons instead of image views; both can take on the accent color people choose.
- Accept rich image data in formats such as PNG, JPEG, and PDF.
- When placing text over an image, ensure the text contrasts with it and add a text shadow or background layer so both the image and the text stay legible.
- Prescale every frame of an animated sequence to the same size and shape so the system never has to scale it at runtime.
- On macOS, use an image well when people need to copy, paste, drag, or press Delete to clear an image, and an image button when the image itself is the control.

**Avoid:** Making an image view interactive by hand instead of putting the image inside a real button.

**On web or other platforms:** Use a plain `img` element with descriptive alt text, wrap it in `button` or `a` when it is clickable instead of attaching a click handler to the image, and set explicit dimensions so frames of an animation do not reflow.

## Text views

**Use when:** people need to read or edit text that is long, styled, or in a special format.

- Use a text view only for text that is long, editable, or specially formatted; for a small amount of static text use a label, and for a short editable value use a text field.
- Let the view take any height and scroll when content runs past it, keeping content aligned to the leading edge in the system label color by default.
- Keep text legible: adopt Dynamic Type and test the content with accessibility options such as bold text turned on.
- Make useful text selectable so people can copy error messages, serial numbers, or IP addresses.
- On iOS, iPadOS, and visionOS, bring up the keyboard type that matches the content when an editable text view is selected.
- On tvOS, use a text field for editable text, because text input there is minimal by design.

**Avoid:** Decorating text with multiple fonts, colors, and alignments until readability drops.

**On web or other platforms:** Reach for a `textarea` or a `contenteditable` region only for long or styled text, use a `p` for short static copy and an `input` for a single editable value, and keep the type readable at every user font-size setting.

## Web views

**Use when:** people need to read rich web content, such as an HTML message or a linked page, without leaving the app.

- Provide forward and back controls whenever people are likely to move between pages, because that navigation is not available by default.
- Use a web view to let people briefly access a site in context, not to reconstruct browser chrome.
- Expect it to render content produced elsewhere, the way Mail uses a web view to show HTML in messages.
- Leave it out on tvOS and watchOS, where it is not supported.

**Avoid:** Trying to replicate the functionality of Safari inside your app.

**On web or other platforms:** The analogue is an `iframe` for HTML you did not author: sandbox it, size it to the content, and give people a clear way back to where they were instead of rebuilding a browser around it.
