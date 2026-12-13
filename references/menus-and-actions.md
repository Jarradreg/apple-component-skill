# Menus and actions components

Components that let people trigger commands, choose among options, and reach frequently used actions without permanently occupying the interface.

## Activity views

**Use when:** people need to share the current item or run a context-specific task such as Copy, Print, or Add to Album, without leaving what they are viewing.

- Give people one entry point: the Share button. Don't add an alternative gesture or control that opens the same sheet.
- List app-specific actions before actions that are available system-wide; people can reorder and edit the list themselves.
- Exclude system tasks that don't apply to your context, such as Print in an app that can't print.
- Never duplicate a system action. If your version is genuinely different, retitle it so the difference is clear, for example "Print Transaction" instead of "Print".
- Title each custom action with a single verb or a brief verb phrase, and leave your company or product name out of it; long titles wrap and may truncate.
- Draw a custom interface icon centered in an area of about 70x70 pixels, or use a symbol instead.
- In a share or action extension, streamline the task to a few steps, avoid stacking a modal view above the extension, and move long operations to the background with status shown in the main app.

**Avoid:** Providing a second copy of a common action such as Print, because people can't tell your version from the system one.

**On web or other platforms:** Use one Share button that opens a single sheet or popover containing the browser's native share plus your app-specific actions, with duplicates removed and the app-specific ones listed first.

## Buttons

**Use when:** people need to trigger an instantaneous action, confirm a choice, or dismiss a transient view.

- Give every button a hit region of at least 44x44 pt, or 60x60 pt in visionOS, plus enough surrounding space to separate it visually from neighbors.
- Always include a press state for a custom button; without one the control feels unresponsive.
- Keep prominent, color-filled buttons to one or two per view, and reserve the style for the most likely action.
- Distinguish the preferred option with style, not size; keep buttons in the same set the same size so they read as one coherent choice.
- Assign the primary role to the button people are most likely to choose, since it responds to Return and lets a sheet or alert close on confirmation.
- Never assign the primary role to a destructive action, even when it is the most likely choice; use the destructive role, which renders in system red.
- Append an ellipsis to a title when the button opens another window, view, or app.
- In macOS, use a flexible-height push button only for tall or multi-line content, and give an image button about 10 pixels of padding between the image and its edges.
- In visionOS, place button centers at least 60 pts apart, add 4 pts of padding around buttons 60 pts or larger, prefer circular or capsule shapes, and never use a white fill with black text because the system reserves that for the toggled state.
- If a button's action doesn't complete instantly, replace its label with progress wording, such as "Checkout" becoming "Checking out...", alongside an activity indicator.

**Avoid:** Making the destructive choice the visually prominent default, because people sometimes press the primary button without reading it.

**On web or other platforms:** Build `<button>` elements with a minimum 44x44 px target, a real `:active` state, one filled primary per screen, and a distinct red treatment for destructive confirmation.

## Context menus

**Use when:** people need quick access to a few commands that apply to a specific item, without adding controls to the interface.

- Include only the commands people are most likely to need right now; this is not a home for advanced or rarely used items.
- Aim for a small number of items, because a long context menu is hard to scan and scroll.
- Support context menus consistently across the app; offering them in some places but not others makes people think something is broken.
- Always make the same commands available in the main interface, such as a toolbar or the menu bar.
- If you need a submenu, keep it to one level and give it a title that predicts its contents.
- Hide unavailable items rather than dimming them; the macOS exception is Cut, Copy, and Paste, which may appear unavailable.
- Put the most frequently used items where people start reading, nearest the point where the menu was revealed, and reverse the order when the menu opens upward.
- Show keyboard shortcuts in the app's main menus, not here, and keep groups to about three with separators between them.
- In iOS, iPadOS, and visionOS, place destructive items such as Delete at the end and identify them as destructive so they render in red.

**Avoid:** Listing commands that are only reachable here, because a hidden menu can't be the only path to a feature.

**On web or other platforms:** Implement a right-click or long-press menu on the item itself, mirroring the same commands in a visible toolbar or overflow menu and hiding rather than disabling inapplicable entries.

## Dock menus

**Use when:** people need to reach an app's high-value commands, or jump to an open window, while the app isn't frontmost.

- Duplicate every custom Dock menu item somewhere else, such as the menu bar or the app's own interface, because not everyone uses the Dock menu.
- Prefer high-value items: the list of currently or recently open windows, plus a few actions that are useful when no window is open, such as New Message or Get New Mail.
- Label items succinctly and organize them logically, following the same labeling and grouping rules as any menu.

**Avoid:** Treating the Dock menu as the only place a command exists.

**On web or other platforms:** The equivalent is an app-icon or launcher menu, such as a long-press on an installed PWA icon, that surfaces recent items plus two or three create-type actions, all also reachable inside the app.

## Edit menus

**Use when:** people need to change selected content or use clipboard and selection commands on text, images, files, or objects.

- Prefer the system-provided edit menu; a custom menu that repeats the same commands is redundant and confusing.
- Reveal it with the interactions people already know: touch and hold or double-tap on a touchscreen, pinch and hold in visionOS, or a secondary click with a trackpad or keyboard.
- Offer commands that apply to the current selection, and remove or dim those that don't, such as Copy with nothing selected or Paste with an empty clipboard.
- List custom commands next to the related system commands, after them in the same section, and keep the custom set small.
- Let people select and copy noneditable text such as captions and status messages, but not control labels.
- Support undo and redo, since the menu performs actions without confirmation.
- Avoid adding other controls that duplicate edit menu commands, and differentiate Delete from Cut, which copies to the clipboard before removing.
- Write short verb labels for custom commands.

**Avoid:** Building a bespoke edit menu with a custom reveal gesture, because people don't want to learn a new interaction for a standard task.

**On web or other platforms:** Keep the browser's native selection menu and `document.execCommand`-style clipboard behavior intact; if you add custom actions, insert them adjacent to the native ones rather than replacing the menu.

## Home Screen quick actions

**Use when:** people need to start a specific app task, such as composing a message or searching nearby, straight from the Home Screen icon.

- Provide at least one useful action, and no more than four in total.
- Choose compelling, high-value tasks that complete or meaningfully start work without opening the app.
- Update dynamic actions only in ways people can predict, based on location, recent activity, time of day, or settings.
- Write a title that instantly states the result, such as "Directions Home" or "New Message", and add an optional subtitle for extra context like an unread count.
- Leave the app name and any extraneous information out of the title and subtitle, keep both short to avoid truncation, and plan for localization.
- Use a familiar monochrome symbol or interface icon for each action, and never substitute an emoji, which is full color and can lose contrast in Dark Mode.

**Avoid:** Changing the available actions unpredictably, which makes the menu unreliable to learn.

**On web or other platforms:** Use a long-press or secondary-click menu on an installed app icon or sidebar entry that offers up to four deep-link actions with a label, an optional subtitle, and a monochrome icon.

## Menus

**Use when:** people need a space-efficient list of commands, options, or states that appears only on demand.

- Label each item with a verb or verb phrase, use title-style capitalization, and drop articles like "a", "an", and "the" to save space.
- Append an ellipsis to a label when the action needs more input or another view before it can finish.
- Show unavailable items dimmed and unresponsive, and keep the menu itself openable even when everything in it is unavailable.
- Use icons sparingly and only when one clearly represents the item; give every item in a group an icon, or none of them.
- List important or frequently used items first, group related commands with separators, and keep related commands in the same group even when their importance differs.
- Watch menu length: if a menu grows too long, split it or move options into a submenu, except for user-generated or dynamic content such as history lists, where scrolling is acceptable.
- Use submenus sparingly, restrict them to a single level, and start a new menu when a submenu would hold more than about five items.
- For toggles, prefer one item whose label states the current action, add a verb when the state is ambiguous ("Turn HDR On"), and use a checkmark to mark attributes that are in effect.
- In iOS and iPadOS, choose among three layouts: small puts four symbol-only items in a top row, medium puts three items with symbol above short label, and large, the default, lists everything.

**Avoid:** Indenting items to imply hierarchy instead of using a submenu, which is inconsistent with the system and obscures relationships.

**On web or other platforms:** Build a single menu primitive with `role="menu"` and `role="menuitem"`, ellipsis for follow-up dialogs, `aria-disabled` plus dimming for unavailable items, separators between groups, and one level of nested submenu at most.

## Ornaments

**Use when:** people need frequent controls or status for a window, kept in a predictable place that doesn't crowd the window's content.

- Use an ornament for controls people need often, so they always know where to find them, as Music does with Now Playing.
- Keep the ornament visible in general, hiding it only when people dive into content such as video or a photo.
- Make the ornament the same width as its window or narrower; a wider ornament interferes with a tab bar or other content along the window's side.
- Limit how many ornaments a window carries, since each one adds visual weight; if you remove one, move its elements into the main window.
- Use borderless buttons directly on the ornament's glass background, since the system applies the hover effect for you.
- Prefer system-provided toolbars and tab bars, which already appear as ornaments in visionOS, before building a custom one.

**Avoid:** Stacking multiple ornaments around one window until the chrome outweighs the content.

**On web or other platforms:** The equivalent is a floating control bar pinned to the edge of a panel or viewport, matching the panel's width, staying visible over scrolling content, and using borderless icon buttons on a translucent background.

## Pop-up buttons

**Use when:** people need to choose one option from a flat, mutually exclusive set, and the current choice should stay visible on the control.

- Use a pop-up button for a flat list of mutually exclusive options or states that affect the content or the surrounding view.
- Choose a pull-down button instead when you need to offer a list of actions, allow multiple selections, or include a submenu.
- Provide a useful default selection, ideally the item most people are likely to want, because the button shows it before anyone chooses.
- Let people predict the options without opening the menu, using an introductory label or a button label that describes the effect.
- Reach for a pop-up button when space is limited and all options don't need to be visible at once.
- Add a Custom option plus explanatory text below the list when a few people need items that would otherwise clutter the interface.
- In iPadOS, inside a popover or modal view, prefer a pop-up button over a disclosure indicator when a list row has a small, well-defined set of options.

**Avoid:** Using a pop-up button for commands, multi-select, or nested choices, which it cannot express.

**On web or other platforms:** Use a `<select>` or a custom listbox button that displays the current value, offers a sensible default, and stays a single flat list of choices.

## Pull-down buttons

**Use when:** people need commands or options that clarify or customize what a specific button does, such as Add, Sort, or Back.

- Attach the menu to the button's own purpose: an Add button can list what to add, a Sort button can list sort attributes, a Back button can list places to return to.
- Don't put all of a view's actions in one pull-down button; primary actions must stay discoverable without opening anything.
- List at least three items so the extra interaction feels worthwhile; with only one or two, use plain buttons, toggles, or switches instead.
- Keep the menu short enough to scan, since too many items slow people down.
- Show a menu title only when it adds meaning; descriptive item labels usually supply enough context.
- Mark destructive items so they render in red, then confirm the choice in an action sheet or popover so people can cancel before losing data.
- Add an icon after a label only when it clarifies meaning, and prefer a symbol so it stays aligned with the text at every scale.
- On iOS and iPadOS, use a More pull-down button for items that don't need prominent placement, while weighing its convenience against the ellipsis icon's poor predictability; a touch and hold on a button can also reveal the menu.

**Avoid:** Hiding a view's main actions inside a menu people must open before they can do anything.

**On web or other platforms:** Use a split button or icon button with an attached dropdown for "Add >", "Sort >", and "More" menus, keeping at least three entries, showing a confirmation dialog for destructive picks, and leaving primary actions as standalone buttons.

## The menu bar

**Use when:** people need to discover and reach every command an app supports, including keyboard shortcuts, from one stable location.

- Provide the standard menus in this order: your app's name, File, Edit, Format, View, any app-specific menus, Window, Help.
- Support the default system menus and their ordering, and keep the same set of items visible at all times; when something isn't actionable, disable it instead of hiding it.
- Support the keyboard shortcuts defined for the standard items such as Copy, Cut, Paste, Save, and Print, and add custom shortcuts only when necessary.
- Prefer short, one-word menu titles, using title-style capitalization when a title needs more than one word.
- Start the app menu with About, using a name of 16 characters or fewer with no version number, followed by a separator, then Settings for app-level settings only.
- Place app-specific menus between View and Window, mirror them to your content hierarchy, and order them from most to least general or commonly used.
- Provide a Window menu even when the app has one window, including Minimize and Zoom for Full Keyboard Access, and provide a View menu even if it only offers Enter Full Screen.
- Keep dynamic menu items, which change behavior with a modifier key, to a single modifier, out of context and Dock menus, and never as the only way to do something.
- On iPadOS, the menu bar is hidden until revealed and rows are taller, so keep every function reachable in the UI and group related items into submenus more often.
- In macOS, menu bar extras use a symbol, open a menu rather than a popover, and sit in a 24 pt tall bar; let people opt in rather than adding one automatically.

**Avoid:** Hiding unavailable commands, because a visible disabled item teaches people what the app can do.

**On web or other platforms:** Provide a persistent top-level navigation of grouped command menus with keyboard shortcuts shown, disabled rather than removed states, and the same commands reachable from in-page controls.

## Toolbars

**Use when:** people need fast access to the view's most important commands, navigation, search, and title without leaving the content.

- Choose items deliberately and define which ones move into the overflow menu as the view narrows; the system adds that overflow automatically in macOS and iPadOS, so don't build your own.
- Keep groups to a maximum of about three, organized by function and frequency, and keep the same groupings across platforms.
- Place navigation, the title, and a document menu at the leading edge; common controls and customizable items in the center; critical actions, inspectors, search, the More menu, and the single primary action at the trailing edge.
- Put the one prominent action, such as Done or Submit, on the trailing side, and never specify more than one.
- Write a title under 15 characters that distills the view's purpose, and never title a window with your app's name.
- Use the standard Back and Close symbols without text labels, and prefer simple, recognizable, borderless symbols over text except for actions like Edit that symbols represent poorly.
- Separate text-labeled buttons with fixed space so they don't read as one combined control or run together.
- Let people customize the toolbar in iPadOS and macOS when the app has many items or advanced functionality, and in macOS make every toolbar item available as a menu bar command as well.
- Reduce custom toolbar backgrounds and tinted controls, and let the content layer drive the toolbar's appearance instead.

**Avoid:** Crowding the toolbar until items become hard to distinguish and activate.

**On web or other platforms:** Build a header bar with at most three grouped clusters, icon buttons with accessible labels, one filled primary action on the right, a real overflow menu that appears as width shrinks, and user-customizable ordering stored per account.
