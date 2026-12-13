# Layout and organization components

Components that group related content and let people move through it: boxes, labels, collections, lists, trees, panes, and tabs.

## Boxes

**Use when:** people need to see that a set of logically related information and components forms one group.

- Keep a box relatively small compared with its containing view; as its size approaches the window or screen, it stops communicating separation and crowds other content.
- Use padding and alignment to communicate additional grouping inside a box instead of nesting boxes, which makes the interface feel busy and constrained.
- Separate a box's contents from the rest of the interface with a visible border or background color by default.
- Provide a succinct introductory title only if it clarifies the contents; it also helps VoiceOver users predict what they will encounter.
- Write the title as a brief phrase in sentence-style capitalization, with no ending punctuation unless the box is in a settings pane, where you append a colon.
- On iOS and iPadOS, use the secondary and tertiary background colors for boxes.
- On macOS, display the box's title above it.

**Avoid:** Adding nested boxes to define subgroups.

**On web or other platforms:** Render it as a `<fieldset>` or `<section>` with a subtle surface background or 1px border plus internal padding, kept well under the container's width.

## Collections

**Use when:** people need to browse and choose from an ordered, highly visual set of mostly image-based content.

- Use the standard row or grid layout whenever possible; avoid a custom layout that might confuse people or draw undue attention to itself.
- Consider a table instead of a collection for text, which people digest more simply and efficiently in a scrollable list.
- Leave adequate padding around images so selection or hover effects stay easy to see and content never overlaps.
- Keep tap to select, touch and hold to edit, and swipe to scroll as the defaults, and add custom gestures only when the app requires them.
- Use animations to give feedback when people insert, delete, or reorder items.
- On iOS and iPadOS, avoid changing the layout while people are viewing and interacting with it unless the change responds to an explicit action.

**Avoid:** A custom collection layout that confuses people or calls attention to itself.

**On web or other platforms:** Use a responsive CSS grid of cards with generous gutters, visible hover and focus rings, and animated reflow when items are filtered or reordered.

## Column views

**Use when:** people need to move back and forth between levels of a deep data hierarchy that does not need sorting.

- Show the root level of the hierarchy in the first column so people can scroll back and start from the top again.
- Mark each parent item that contains children with a triangle icon, and show its children in the next column when it is selected.
- Consider showing information about the selected item when it has no nested items, such as a preview plus creation date, modification date, file type, and size.
- Let people resize columns, especially when item names are too long for the default column width.
- Reach for a split view instead when managing hierarchical presentation in an iPadOS or visionOS app.

**Avoid:** Choosing a column view when people need the sorting capabilities of a list or table.

**On web or other platforms:** Lay out a horizontal row of independently scrolling columns, each a list of rows, with chevrons on parents and a details panel standing in for the final column.

## Disclosure controls

**Use when:** people need advanced or secondary detail hidden until it becomes relevant.

- Place the controls people are most likely to use at the top of the disclosure hierarchy so they are always visible, and hide advanced functionality by default.
- Point a disclosure triangle inward from the leading edge when its content is hidden and down when its content is visible.
- Point a disclosure button down when its content is hidden and up when its content is visible.
- Give a disclosure triangle a descriptive label naming what is disclosed or hidden, such as "Advanced Options."
- Place a disclosure button near the content it shows and hides to establish a clear relationship between control and expanded choices.
- Use no more than one disclosure button in a single view.

**Avoid:** Multiple disclosure buttons in one view, which add complexity and confuse people.

**On web or other platforms:** Use `<details>`/`<summary>` or a button with `aria-expanded` that rotates its chevron and animates the panel, and keep one disclosure per view.

## Labels

**Use when:** people need to read, and often copy, a small amount of text they cannot edit.

- Use a label for a small amount of text; use a text field when the text must be editable and a text view for large amounts of text.
- Prefer system fonts and let the label support Dynamic Type by default; if you adjust the style or use a custom font, keep the text legible.
- Communicate relative importance with the four system label colors: label for primary information, secondary label for a subheading or supplemental text, tertiary label for text describing an unavailable item or behavior, and quaternary label for watermark text.
- Make useful label text selectable - error messages, locations, IP addresses - so people can copy it elsewhere.
- Use the label inside a button to convey what the button does, such as Edit, Cancel, or Send.

**Avoid:** Restyling label text in a way that makes it hard to read.

**On web or other platforms:** Use a `<span>` or `<p>` on the system font stack with four text-emphasis tiers and `user-select: text` on anything worth copying.

## Lists and tables

**Use when:** people need to scan, navigate, and act on row-based data, including grouped and hierarchical data.

- Prefer displaying text in a list or table; if items vary widely in size or you need many images, use a collection instead.
- Let people edit when it makes sense - reordering is welcome even when items cannot be added or removed - and in iOS and iPadOS require an edit mode before items can be selected.
- Persistently highlight the selected row when the table navigates a hierarchy; when it lists options, highlight briefly and then add an image such as a checkmark.
- Keep item text succinct to minimize truncation and wrapping, and list titles only if people can open an item to see its content in a detail view.
- When text must be clipped, consider a middle ellipsis, which preserves both the beginning and the end of the content.
- Use descriptive column headings with title-style capitalization and no ending punctuation; if a single-column table has no heading, add a label or header for context.
- On macOS, let people click a column heading to sort - clicking an already sorted heading re-sorts in the opposite direction - let them resize columns, and consider alternating row colors in wide multicolumn tables.
- On iOS, iPadOS, and visionOS, use an info button only to reveal more about a row's content, use a disclosure indicator to drill into a row's subviews, and avoid adding an index to a table whose rows end in controls like disclosure indicators.

**Avoid:** Putting an index on the trailing side of a table that already has trailing controls, so people trigger one when aiming for the other.

**On web or other platforms:** Use a semantic `<table>` or `<ul>` with sticky headings, `aria-selected` on rows, `aria-sort` on sortable `<th>` buttons, and middle-truncated text for narrow columns.

## Lockups

**Use when:** people need to focus and act on one item within a row of visually rich, interactive units.

- Build each lockup from a content view, a header above it, and a footer below it, and expand and contract all three together as the lockup gains focus.
- Allow adequate space between lockups so a focused lockup can grow without overlapping or displacing its neighbors.
- Use consistent lockup sizes within a row or group so all widths and heights match.
- Choose among the four types as your content needs: cards for ratings and reviews, caption buttons for an image or text with a title and optional subtitle, monograms for people, and posters for an image with an optional title and subtitle.
- Prefer images over initials in a monogram, because an image of a person creates a more intimate connection than text.
- Tilt caption buttons with the swipe motion: up and down when aligned vertically, left and right when aligned horizontally, and both ways in a grid.
- Hide a poster's optional title and subtitle until the poster comes into focus, and size any poster appropriately for its content.

**Avoid:** Spacing lockups so tightly that a focused one overlaps or displaces its neighbors.

**On web or other platforms:** Make each card a single focusable unit wrapping media, title, and caption that scales slightly and lifts on hover or focus, with gap reserved for the scale.

## Outline views

**Use when:** people need to browse hierarchical data while reading supplementary attribute columns and sorting by them.

- Expose the data hierarchy in the first column only, and let other columns display attributes that apply to that hierarchical data.
- Use a table instead of an outline view for data that is not hierarchical.
- Give every multi-column outline view descriptive column headings - nouns or short noun phrases in title-style capitalization, with no trailing colon - and add a label or other context if a single-column view has no heading.
- Let people click a column heading to sort ascending, then descending on a second click; sorting the primary column sorts at each hierarchy level, and secondary columns can sort behind the scenes.
- Let people resize columns so data wider than a column stays reachable.
- Make expanding and collapsing easy: clicking a disclosure triangle expands only that container, while Option-clicking it expands all of its subfolders.
- Retain people's expansion choices and restore them the next time the view appears.
- Consider a centered ellipsis for truncated cell text and a search field in the toolbar for lengthy outline views.

**Avoid:** Presenting non-hierarchical data in an outline view instead of a table.

**On web or other platforms:** Build a treegrid with a single indenting name column, chevrons carrying `aria-expanded`, persisted open state, sortable sticky headers, and draggable column widths.

## Split views

**Use when:** people need to see several levels of hierarchy or several panes of supplementary content at once and move between them.

- Persistently highlight the current selection in each pane that leads to the detail view so the relationship between panes stays clear.
- Consider letting people drag and drop content between panes, since a split view puts multiple levels of hierarchy within reach.
- Prefer a split view in a regular, not compact, environment: multiple panes need horizontal space and become illegible and hard to use when wrapped or truncated.
- On iPadOS, account for narrow, compact, and intermediate window widths, and keep navigation between panes logical at every width.
- Set reasonable minimum and maximum pane sizes so the divider never becomes too small to see and use.
- Prefer the thin divider style, which measures one point in width and leaves maximum room for content.
- Consider letting people hide a pane, and provide multiple ways to reveal it again, such as a toolbar button, a menu command, and a keyboard shortcut.
- On tvOS, keep panes balanced with a third of the screen for the primary pane and two-thirds for the secondary (or half and half), and show a single title above the whole split view.

**Avoid:** Letting a pane shrink until the divider seems to disappear.

**On web or other platforms:** Use a CSS grid shell of sidebar, content, and inspector sized with `minmax()`, a 1px draggable divider, and a toggle that collapses the sidebar to an icon rail.

## Tab views

**Use when:** people need to switch among a few closely related, mutually exclusive areas of content shown in the same place.

- Use a tab view for closely related areas of content, because the appearance of tabs is a strong visual indication of enclosure.
- Keep each pane fully self-contained so controls within a pane affect content only in that pane.
- Label every tab with a noun or short noun phrase describing the pane's contents, in title-style capitalization; a verb may make sense in some contexts.
- Avoid a pop-up button for switching tabs: a tab takes one click or tap instead of two and shows all choices onscreen at once, though it is a reasonable alternative when there are too many panes.
- Avoid providing more than six tabs, which overwhelm people and create layout issues; with six or more, consider another interface, such as presenting each as a view option in a pop-up button menu.
- Place the tabbed control on the top edge of the content area, and inset the tab view by leaving a margin of window-body area on all sides.
- Hide the tabbed control when the app switches panes programmatically, and let the content area be borderless, bezeled, or bordered with a line.

**Avoid:** More than six tabs in one tab view.

**On web or other platforms:** Use an ARIA `tablist` with `tab` and `tabpanel` roles, roving tabindex, at most six tabs, and hidden panels so each pane keeps its own state.
