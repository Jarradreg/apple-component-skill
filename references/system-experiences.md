# System experiences components

Components that live outside your app's own screens - in the system shell, on the Lock Screen, watch face, Home Screen, or TV home row - where a person gets one glance and no navigation.

## App Shortcuts

**Use when:** people need to run your app's most common tasks from Siri, Spotlight, the Shortcuts app, the Action button, or Apple Pencil without opening the app.

- Offer App Shortcuts only for your most common and important tasks, and prefer straightforward tasks people can finish without leaving their current context.
- Offer up to 10 App Shortcuts per app, and order them by importance: your order sets how they first appear in Spotlight and the Shortcuts app, after which the system prioritizes the ones people use most.
- Allow one optional parameter at most, and fill it with predictable, familiar values because people won't have the list in front of them.
- Ask for clarification when optional information is missing, suggesting the most likely choice - recent use or time of day - as the default with a short list of alternatives.
- Keep voice phrases simple: if the phrase feels complicated when said aloud, it is too hard to remember or say right, so move extra information into a later step.
- Surface shortcuts in the app with occasional tips when people perform the common action, since people only use shortcuts they know exist.
- Put all critical information in the full dialogue text, because responses also arrive on audio-only devices like AirPods and HomePod.
- Include your app name in the phrase, write "App Shortcuts" and "Shortcuts" in title case with a plural "Shortcuts", and lowercase individual shortcuts.

**Avoid:** A phrase with two parameters or any wording you stumble over aloud.

**On web or other platforms:** Expose the same tasks as short, memorable command-palette or slash-command entries with one optional argument, and prompt discovery with inline tips.

## Complications

**Use when:** people need one piece of live, essential data visible every time they raise their wrist.

- Identify essential, dynamic content people want at a glance; a static complication with no meaningful data won't stay in a prominent slot.
- Support all complication families, and if a family can't show useful data, ship an app image so the slot still launches the app.
- Consider several complications per family - a triathlon app can offer one circular complication per race segment - and give each its own deep link to the matching area of the app.
- Protect privacy on the Always-On display, where the face can be read by people other than the wearer.
- Update as a timeline of timed entries; updates per day and stored entries per app are both limited, so choose times that add value - an hour before a meeting, at the time a forecast applies.
- Choose the gauge style by the data: closed for a percentage of a whole, open for arbitrary minimum and maximum values, segmented for an app-defined range with rapid change.
- Survive tinted mode, where the system desaturates full-color images and applies one color: never encode meaning in color alone, and supply tinted-mode image variants when desaturation ruins an image.
- Use line widths of two points or greater, and provide static placeholder images for every complication you support.

**Avoid:** Treating the complication as a launch button instead of a live readout.

**On web or other platforms:** Build the same thing as a small persistent status tile in chrome the person already watches - a menu bar item, dashboard header, or avatar strip - and make it legible in monochrome.

## Controls

**Use when:** people need to trigger or toggle one app function from Control Center, the Lock Screen, or the Action button.

- Build the control from a symbol, a title, and an optional value, knowing Control Center shows symbol plus title and value at larger sizes, the Lock Screen shows only the symbol, and the Action button shows symbol and value in the Dynamic Island.
- Offer actions that deliver benefit without launching the app, such as starting a Live Activity so progress is visible without navigating.
- Update the control on interaction, on action completion, and remotely via push so it always reflects real state and shows work still in progress.
- Choose a symbol that suggests the behavior on its own, since title and value may never appear, and give toggles a distinct symbol for each state.
- Animate state changes: transition between on and off, and animate indefinitely for the duration of a button action, stopping when it completes.
- Pick a brand tint, which the system applies to a toggle's on-state symbol and to the Dynamic Island when the Action button fires.
- Prompt for configuration the first time someone adds a control, keep it reconfigurable, and write Action button hint text with a verb, like "Hold for Silent".
- Redact title and value when the device is locked, and require authentication for security actions such as unlocking a door or starting a car.

**Avoid:** A symbol that only makes sense next to its title.

**On web or other platforms:** Treat these as quick-settings tiles: icon-first, state-reflecting, tinted when active, with a setup step on first add and sensitive values masked until re-authentication.

## Live Activities

**Use when:** people need to follow one task or event with frequent updates for a defined stretch of time, up to eight hours.

- Support every presentation - compact, minimal, expanded, and Lock Screen - because the system composes the appearance for each location; multiple active activities collapse into minimal, which shows up to three in the Dynamic Island.
- Prioritize what people need at a glance and let a tap open the app for the rest; never use a Live Activity for ads or promotions.
- Avoid sensitive content, which is visible to anyone nearby on the Lock Screen or Always-On display: show an innocuous summary or redact the view and let people opt in to details.
- Set text in medium weight or heavier, use small text sparingly, and keep key information legible at a glance.
- Fit compact and minimal content into a 28-point-diameter circle for limited-width contexts such as landscape, substituting a short abbreviation or graphic; if both sides don't make sense, keep the leading view only and let the system hide the trailing view.
- Keep margins even and concentric to the outer edge so content never pokes into the rounded shape, use a container-relative corner radius instead of a hard-coded value, and separate content blocks with an inset container or a thick line rather than drawing to the edge.
- Change height with content on the Lock Screen and in the expanded presentation, shrinking when there is little to show and growing as details arrive.
- Animate for no more than two seconds, animate layout changes by moving existing elements rather than removing and re-adding them, and expect no animation on Always-On displays with reduced luminance.

**Avoid:** Lighting up the screen for routine updates - alert only for essential ones, and never alongside a push notification for the same update.

**On web or other platforms:** Build a persistent progress strip or status pill that appears when a job starts, updates in place, opens the job detail on click, and disappears when the job ends - not a stream of toasts.

## Notifications

**Use when:** people need timely, high-value information they can understand at a glance without opening the app.

- Get consent before sending anything, and keep each notification concise and informative.
- Send one notification per event; repeats fill Notification Center and can cost you all notifications from that app.
- Never tell people to go perform steps inside the app - offer a notification action if the task is simple, because instructions are forgotten once the notification is dismissed.
- Use an alert, not a notification, for error messages.
- Handle foreground arrival gracefully: the notification doesn't display but the data still arrives, so increment a badge or insert the new item into the current view.
- Keep sensitive, personal, or confidential information out, since you can't predict who is looking.
- Write titles in title-style capitalization with no ending punctuation, and let the system show your app name instead when the only title you can offer is generic like "New Document".
- Write body text in complete sentences and sentence case without truncating, and provide generic preview text such as "Friend request" or "Shipment" for when previews are hidden.

**Avoid:** Including your app name or app icon - the system already shows a large icon at the leading edge.

**On web or other platforms:** Match this with toast or inbox items that carry one inline primary action, contain no promotional copy, and degrade to a generic summary when previews are suppressed.

## Snippets

**Use when:** people need to confirm an action or see its result right after asking Siri, Spotlight, or the Shortcuts app to do it.

- Pick the type by need: a confirmation snippet lets people confirm or cancel and may change the outcome, while a result snippet just reports and needs no further action.
- Compose the anatomy the system expects - spoken dialogue above, your custom view in the middle, and system buttons below - and remember a confirmation gets a secondary Cancel plus a customizable primary, while a result gets a single Done.
- Keep the custom view at or under the 400-point maximum height, and deep-link into the app when a result needs more detail.
- Verify contrast against the system-provided background in both light and dark appearances, and keep margins consistent inside the view.
- Label the primary button with the actual outcome - "Order" rather than "OK" or "Proceed"; the system default is "Continue".
- Communicate purpose visually and leave the dialogue out of the visual representation, even though the spoken text stays essential for people who aren't looking at the screen.

**Avoid:** Repeating the dialogue text at the top of the custom view.

**On web or other platforms:** Use a small inline confirmation card capped in height, with one clearly named primary action, a secondary cancel, and no restatement of the prompt inside the card.

## Status bars

**Use when:** people need to read time, connectivity, and battery while your content runs to the top edge of the screen.

- Keep the status bar readable by obscuring whatever sits beneath it, preferring a blurred scroll edge effect behind it.
- Don't imply that content behind the status bar is interactive - people will try to tap controls they can see but can't reach.
- Hide the status bar temporarily for full-screen media so nothing competes with the content.
- Never hide it permanently, or people must leave your app to check the time or their connection; restore it with a simple, discoverable gesture such as a single tap.

**Avoid:** Letting busy content scroll under a transparent status bar at full contrast.

**On web or other platforms:** Make the fixed header opaque or blurred once content scrolls beneath it, and hide it only in immersive media viewers with a tap-to-restore gesture.

## Top Shelf

**Use when:** people need a rich, full-screen showcase of your content on the Apple TV Home Screen when they focus your app in the Dock.

- Help people jump straight into content: the carousel actions and carousel details templates each ship a primary playback button and a More Info button that opens a detail view.
- Feature new releases, episodes, and upcoming titles, and avoid promoting what people already bought, rented, or watched.
- Personalize with targeted recommendations, resume points, and active gameplay.
- Skip advertisements and prices; focus on new and exciting content and show a price only once someone shows interest.
- Prefer layered, dynamic imagery over static images, and if you can't supply full-screen content, provide at least one static image sized 2320x720 pt (2320x720 px at 1x, 4640x1440 px at 2x), which tvOS flips and blurs to fit 1920 pixels wide at 16:9.
- Never imply interactivity in a static image, because a static Top Shelf image isn't focusable.
- For a sectioned content row, load enough images to span the full screen width and include at least one label; poster art is 404x608 pt, square 608x608 pt, and 16:9 908x512 pt, and mixed sizes scale up to the tallest image.
- For a scrolling inset banner, supply three to eight images at 1940x692 pt, and bake any text into the image plus its accessibility label because this layout shows no labels.

**Avoid:** Selling from the Top Shelf - ads and prices undercut the recommendation people already accepted.

**On web or other platforms:** Build the equivalent hero carousel on a TV or console home screen: full-bleed art, two actions (play and details), three to eight slides, and no promotional pricing.

## Watch faces

**Use when:** people need a shareable, preconfigured watch face that shows off your complications and gets them into your app.

- Support multiple complications so a shared face can showcase them and deliver a curated experience.
- Display a preview of every face you share, using the illustrated device bezel generated by the Watch app or a high-fidelity bezel composited onto the preview.
- Offer shareable faces for all Apple Watch devices: California, Chronograph Pro, Gradient, Infograph, Infograph Modular, Meridian, Modular Compact, and Solar Dial need Series 4 or later, and Explorer needs Series 3 with cellular, so pair such a face with a similar configuration on an older-compatible face.
- Label each shareable face with the devices it supports.
- Handle incompatibility gracefully by immediately offering an alternative configuration rather than showing an error, and say up front that people may receive an alternative face.
- Let people add the face from your app, your website, Messages, Mail, or social media, and prompt installation if they add a face without your app.

**Avoid:** Shipping a shared face that silently degrades on older hardware.

**On web or other platforms:** Ship presets or themes as one-click shareable configurations with a preview image, an explicit compatibility note, and a graceful fallback variant.

## Widgets

**Use when:** people need quick access to essential information and one or two focused actions from the Home Screen, Lock Screen, desktop, Smart Stack, or a spatial surface.

- Choose a simple idea tied to your app's main purpose; replicating your app icon adds little value and people drop it.
- Prefer content that changes through the day - widgets don't update minute to minute, so find ways to keep them fresh, and show when data was last updated if people check more often than you can refresh.
- Offer multiple sizes only when each adds value: small sizes hold one piece of information, larger sizes add layers; never stretch a small widget's content to fill a bigger frame.
- Balance density - sparse layouts feel pointless and dense ones stop being glanceable - and keep displaying only what serves the widget's main purpose as it grows.
- Use brand elements thoughtfully: a small logo in the top-right corner is enough, and only when the widget aggregates multiple sources.
- Don't mirror the widget's appearance inside your app; an element that looks like a widget but doesn't behave like one confuses people.
- Use 16-point margins for most widgets, 11 points when you need tighter groupings, and expect smaller margins on the Mac desktop and the Lock Screen, including StandBy.
- Keep text at 11 points or larger, prefer the system font and SF Symbols, and never rasterize text so it scales and VoiceOver can read it.

**Avoid:** Designing app-like layouts with many tap targets instead of a glanceable surface with one or two.

**On web or other platforms:** Build dashboard tiles on a fixed grid: one idea per tile, one or two actions, a system font at 11px or larger, 16px padding, and no fake widget chrome inside the app itself.
