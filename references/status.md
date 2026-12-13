# Status components

Status components report how far a value or an operation has come, so people can judge where things stand and decide whether to wait, continue, or stop.

## Activity rings

**Use when:** people need to check their daily Move, Exercise, and Stand progress during a workout or on a summary screen.

- Display Activity rings only when they serve the app's purpose: a health or fitness app that feeds HealthKit, a workout metrics screen, or a summary shown at the end of a session.
- Use rings only for Move, Exercise, and Stand; never display other data in a ring, never show this progress in another ring-like element, and never use rings for decoration, labels, background graphics, or branding.
- Show progress for a single person, and make it obvious whose progress it is with a label, photo, or avatar.
- Never change ring colors - no filters, no modified opacity - and always place the rings on a black background with no gradient, shadow, or other effect.
- Keep black visible around the outermost ring, adding a thin black stroke at its outer edge if needed.
- Make the enclosing view circular by adjusting its corner radius, not by applying a circular mask, and scale the rings so they never look disconnected or out of place.
- Keep an outer margin no smaller than the distance between rings, and never let other elements crop, obstruct, or encroach on the rings or that margin.
- Color ring labels and current/goal values to match their ring: Move RGB 250,17,79, Exercise RGB 166,255,0, Stand RGB 0,255,246.

**Avoid:** Repurposing or restyling the rings for other data, decoration, or branding.

**On web or other platforms:** Draw fixed-color SVG arcs on a black panel inside a border-radius wrapper (not a clipped circle), pad by the inter-ring gap, apply no CSS filters or opacity, and expose each ring's current and goal values to assistive tech.

## Gauges

**Use when:** people need to read a precise value inside a known range, such as temperature or remaining capacity.

- Write succinct labels describing the current value and both endpoints of the range - VoiceOver reads the visible labels aloud.
- Choose a circular or linear path, and a standard style (an indicator marks the value) or capacity style (a fill stops at the value).
- Use the accessory variant - the complication-like style - in Lock Screen widgets and anywhere you want to echo complications.
- Fill the path with a gradient to communicate purpose, such as red-to-blue for hot-to-cold temperature.
- Change the fill color when the value crosses meaningful levels such as very low, very high, or just past the middle, and use the tiered state to show a sequence of colors in one gauge.
- Prefer the continuous capacity style for large ranges, where discrete segments shrink until they are no longer useful.
- In discrete capacity, use equally sized rectangular segments matching the total capacity and fill them completely - never partially.
- On macOS, reserve the rarely used relevance style - a shaded horizontal bar - for cases such as comparing the relevancy of search results.

**Avoid:** Splitting a wide range into discrete segments too small to read.

**On web or other platforms:** Build a track with a gradient fill whose width is the percentage, switch to equal flex segments only for small discrete ranges, and expose min, max, and current value through ARIA meter semantics.

## Progress indicators

**Use when:** people need to know the app is not stalled while it loads content or performs a lengthy operation.

- Use a determinate indicator whenever the duration is well defined; it lets people decide to wait, restart later, or abandon the task.
- Report advancement accurately and even out the pace - showing 90 percent completion in five seconds and the last 10 percent in five minutes can feel deceptive.
- Keep the indicator moving so people know something is happening; a stationary indicator reads as a stalled process or frozen app, so explain any stall.
- Switch an indeterminate indicator to determinate once the duration becomes knowable, but never switch from the circular style to the bar style.
- Add a short, accurate description only if it adds value, and avoid vague terms like loading or authenticating.
- Place the indicator in a consistent location so people can reliably find the status of an operation.
- Let people halt processing when it is safe; add a Pause button alongside Cancel when interrupting would lose work such as the downloaded portion of a file.
- When halting loses progress, say so in an alert that offers to confirm the cancellation or resume the process.

**Avoid:** Leaving an indicator static, which people read as a stall or a crash.

**On web or other platforms:** Use a spinner only for unknown durations and a determinate bar for known ones, never swap one shape for the other mid-task, keep it in one fixed spot, and mark the region busy with a progressbar role and current value.

## Refresh content controls

**Use when:** people need to reload content immediately, such as a message list, rather than wait for the next automatic update.

- Keep the control hidden by default and reveal it when people drag down the view they want to reload.
- Run automatic updates anyway; never make people responsible for initiating every refresh.
- Add a short title only if it carries information of value, such as when the content last updated, and never use it to explain how to refresh.

**Avoid:** A title that instructs people to pull down, or manual refresh as the only source of fresh data.

**On web or other platforms:** Support pull-to-refresh with a spinner pinned to the top of the list, poll or revalidate in the background, and label the gesture's result with a last-updated time rather than instructions.

## Rating indicators

**Use when:** people need to read or set a ranking level, such as three out of five stars.

- Display complete symbols only; round the value instead of rendering partial symbols.
- Keep symbols a fixed distance apart, and never expand or shrink them to fit the component's width.
- Let people adjust the rank of items inline in a list, without navigating to a separate editing screen.
- Keep the star if you can; if you substitute a custom symbol, make sure its purpose as a ranking scale is unmistakable.
- Treat this as a macOS element: Apple does not support rating indicators on iOS, iPadOS, tvOS, visionOS, or watchOS.

**Avoid:** Swapping the recognizable star for a custom symbol whose ranking meaning is unclear.

**On web or other platforms:** Render five stars as a radio group or segmented buttons, round display values to whole stars, and give the group an accessible name such as "3 out of 5 stars".
