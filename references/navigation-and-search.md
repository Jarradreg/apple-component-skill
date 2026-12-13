# Navigation and search components

Controls that move people between top-level sections, collections, and file locations, and that help them find a specific item inside a collection.

## Tab bars

**Use when:** people need to move between the top-level sections of an app and come back to each one in the state they left it.

- Map each tab to a top-level section and let it preserve that section's navigation state; put controls that act on the current view in a toolbar instead.
- Keep the tab bar visible as people move between sections; hide it only under a modal view, which is temporary and self-contained.
- Keep the tab count small and sized to the space, since fewer tabs are easier to navigate; on iOS and iPadOS the trailing tab becomes a More tab when space runs out, burying the remaining items in a separate list that people notice and reach less easily.
- Never disable or hide a tab button when its content is unavailable; if a section is empty, explain why.
- Label every tab, using single words when possible, and prefer filled SF Symbols so icons match the platform and adapt between regular and compact layouts.
- Reserve badges, a red oval with white text holding a number or exclamation point, for critical information so they keep their impact.
- If people can customize tabs, aim for a default of five or fewer so the layout stays consistent between compact and regular sizes.
- On tvOS, design to the fixed tab bar: it is 68 points tall with its top edge 46 points from the top of the screen, and an overflowing rightmost item is truncated by a fade that begins at the right edge.

**Avoid:** Filling a tab bar with actions that act on the current view; tabs are for moving between sections.

**On web or other platforms:** Use a fixed bottom bar (or a leading rail on wide viewports) that swaps sections while preserving each section's scroll position and route state, with persistent text labels and an `aria-current` marker; keep in-view actions in the page header, not in the bar.

## Sidebars

**Use when:** people need to move between areas of an app or top-level collections such as folders and playlists, and the window has room for a wide, tall list.

- Reserve a sidebar for layouts with space to spare; it needs a large amount of vertical and horizontal space, so use a compact control such as a tab bar when space is limited.
- Show no more than two levels of hierarchy; when the data goes deeper, use a split view with a content list between the sidebar items and the detail view.
- Title each of the two levels with succinct, descriptive labels, omitting unnecessary words.
- Group a long list with disclosure controls to keep vertical space manageable.
- Let people customize which areas appear and in what order, since the sidebar marks what matters most to them.
- Let people hide and show the sidebar with interactions they already know (edge swipe on iPadOS, a button or View menu commands on macOS), and avoid hiding it by default so it stays discoverable.
- Extend rich content beneath the sidebar, by letting it scroll horizontally or by mirroring it with a background extension effect, to reinforce the separation from content.
- Keep sidebar icons in the app accent color so they follow the system accent color people choose; use fixed colors sparingly and only to carry meaning.

**Avoid:** Putting critical information or actions at the bottom of a sidebar, because people often move a window in a way that hides its bottom edge.

**On web or other platforms:** Build a leading rail that collapses to a drawer below a width breakpoint, keeps a persistent toggle instead of starting closed, blurs or mirrors content behind a translucent panel, and stores each person's order and visibility choices.

## Path controls

**Use when:** people need to see and move through the file-system path of a selected file or folder.

- Place the path control inside the window body, aligned with the content it describes, as the Finder does at the bottom of its window.
- Use the standard style for a linear list of the root disk, parent folders, and the selected item, each shown with an icon and a name.
- Hide the names between the first and last items when the path is too long to fit, so the root and the current selection always stay visible.
- Use the pop-up style when width is scarce: show the selected item's icon and name, and open a menu containing the root disk, parent folders, and the selected item.
- If you make the control editable, accept an item dragged onto it as a selection and display that item's path.
- Add a Choose command to the pop-up menu when the control is editable, so people can pick an item without dragging.

**Avoid:** Building a path control into the toolbar or status bar; it belongs to the window body.

**On web or other platforms:** Apple ships this control on macOS only, so on web use a breadcrumb row in the page body rather than the app header, collapse middle segments into an overflow menu while keeping the root and current item, and accept drops onto it to navigate.

## Search fields

**Use when:** people need to search a collection of content for specific terms they enter.

- Show a Search icon, a Clear button, and placeholder text; use the placeholder to reinforce the scope of the search or teach people which content search can reach.
- Start search as soon as a person types, so results keep refining as the text gets more specific.
- Show recent searches before search begins and predictive suggestions as people type.
- Put the most relevant results first and consider categorizing them, so people rarely need to scroll.
- Add a scope bar to filter among clearly defined categories, and default to the broader scope so people see the full set of results before narrowing it.
- Use tokens, which wrap a term in a visual treatment people can select and edit as one item, to filter by common terms or attributes; pair them with suggestions so people learn which tokens exist.
- On iOS, choose one entry point: a standard search tab with a landing page for suggestions, a button-style tab that opens the keyboard at once, a bottom toolbar when there is room, a top toolbar when bottom content must stay visible, or an inline field tied to one view.
- On iPadOS and macOS, put search at the trailing side of the toolbar, at the top of the sidebar when filtering it, or in a dedicated area when suggestions need room; focus a dedicated field on arrival except on iPad when only a virtual keyboard is available, and keep both platforms consistent.

**Avoid:** Placing search in a top toolbar when it covers content at the bottom of the screen that people need while searching.

**On web or other platforms:** Use an input with a magnifier icon, a clear affordance, and live-filtered results below it; render the scope bar as a segmented control of categories above the results, tokens as removable chips inside the field, and debounce typing while cancelling stale requests.

## Token fields

**Use when:** people need to enter several discrete values, such as recipients or filters, and then select, reorder, or edit each one as a unit.

- Convert entered text into a token whenever the person types a comma, and consider adding other shortcuts such as Return.
- Offer a list of suggestions as people type, and insert a chosen suggestion as a token.
- Give each token a context menu with information about it and editing options.
- Increase the delay before showing suggested tokens if instant suggestions distract people while they type.
- Let people drag tokens to reorder them or move them into a different field, as Mail does with recipients.

**Avoid:** Showing suggested tokens the instant someone types when the suggestions pull attention away from the text being entered.

**On web or other platforms:** Apple ships token fields on macOS only, so on web build a tag input with a chip per value, commit on Enter or comma, a popover menu on each chip, and drag-and-drop reordering backed by keyboard alternatives.
