# Choosing a component

Pick by intent, not by habit. Find the intent, then read that component's entry in the category file.

## Intent to component

| The person needs to... | Use | Rules in |
|---|---|---|
| Look at a picture or an image sequence | Image views | content.md |
| Read or edit a block of long text | Text views | content.md |
| See embedded web content | Web views | content.md |
| Compare data or see a trend | Charts | content.md |
| Read text that is not editable | Labels | layout-and-organization.md |
| See related information grouped visually | Boxes | layout-and-organization.md |
| Browse many items in a visual, flexible grid | Collections | layout-and-organization.md |
| Move through a deep hierarchy side by side | Column views | layout-and-organization.md |
| Reveal or hide detail in place | Disclosure controls | layout-and-organization.md |
| Scan rows and columns of data | Lists and tables | layout-and-organization.md |
| Move through a scrolling tree of nested items | Outline views | layout-and-organization.md |
| Treat several views as one interactive unit | Lockups | layout-and-organization.md |
| Work in adjacent panes at once | Split views | layout-and-organization.md |
| Switch between fixed panes in one area | Tab views | layout-and-organization.md |
| Start an immediate action | Buttons | menus-and-actions.md |
| Act on one item without cluttering the screen | Context menus | menus-and-actions.md |
| Reach app commands from the Dock | Dock menus | menus-and-actions.md |
| Change selected content (copy, look up, translate) | Edit menus | menus-and-actions.md |
| Jump to app actions from the Home Screen | Home Screen quick actions | menus-and-actions.md |
| Pick from a list of commands | Menus | menus-and-actions.md |
| Attach controls to a visionOS window | Ornaments | menus-and-actions.md |
| Choose one value and see the current one | Pop-up buttons | menus-and-actions.md |
| See a set of actions tied to a button | Pull-down buttons | menus-and-actions.md |
| Reach global commands | The menu bar | menus-and-actions.md |
| Reach frequent commands in one bar | Toolbars | menus-and-actions.md |
| Share or act on the current context | Activity views | menus-and-actions.md |
| See where a file lives | Path controls | navigation-and-search.md |
| Find content by typing a term | Search fields | navigation-and-search.md |
| Move between top-level areas of the app | Sidebars, Tab bars | navigation-and-search.md |
| Turn typed text into selectable tokens | Token fields | navigation-and-search.md |
| Choose among actions for one task | Action sheets | presentation.md |
| Learn something critical that needs a response | Alerts | presentation.md |
| See position in a flat list of pages | Page controls | presentation.md |
| Keep auxiliary controls floating beside a window | Panels | presentation.md |
| See transient details anchored to a control | Popovers | presentation.md |
| View content larger than its frame | Scroll views | presentation.md |
| Finish a scoped task without losing context | Sheets | presentation.md |
| Host content in a resizable container | Windows | presentation.md |
| Pick a color | Color wells | selection-and-input.md |
| Type a value or choose one from a menu | Combo boxes | selection-and-input.md |
| Enter a PIN or a short numeric code | Digit entry views | selection-and-input.md |
| Choose or drop in an image | Image wells | selection-and-input.md |
| Choose from one or more lists of values | Pickers | selection-and-input.md |
| Switch between two to five views of the same content | Segmented controls | selection-and-input.md |
| Adjust a value along a range | Sliders | selection-and-input.md |
| Nudge a value up or down | Steppers | selection-and-input.md |
| Enter a short piece of text | Text fields | selection-and-input.md |
| Turn a setting on or off | Toggles | selection-and-input.md |
| Type on a touch device | Virtual keyboards | selection-and-input.md |
| See progress toward daily goals | Activity rings | status.md |
| See one value inside a range | Gauges | status.md |
| Know the app is working, not frozen | Progress indicators | status.md |
| Rate something | Rating indicators | status.md |
| Reach key app functions from Siri or Shortcuts | App Shortcuts | system-experiences.md |
| See timely info on the watch face | Complications | system-experiences.md |
| Reach a feature from Control Center or the Lock Screen | Controls | system-experiences.md |
| Track an ongoing activity at a glance | Live Activities | system-experiences.md |
| Get timely information outside the app | Notifications | system-experiences.md |
| See a Siri result or confirmation | Snippets | system-experiences.md |
| See device state (time, battery, carrier) | Status bars | system-experiences.md |
| Showcase content on the Apple TV Home Screen | Top Shelf | system-experiences.md |
| Choose the primary watchOS view | Watch faces | system-experiences.md |
| See essential info from the app elsewhere | Widgets | system-experiences.md |

## Choices that are easy to get wrong

**Alert, action sheet, or sheet**
- Alert: something is wrong or needs a decision now. Minimal text, one or two buttons, no dismissal by tapping outside.
- Action sheet: the person started an action and must choose how to proceed, usually including a destructive option.
- Sheet: a self-contained task with several steps. Always has an explicit way out, and only one at a time.

**Popover, sheet, or panel**
- Popover: one focused, transient control anchored to the thing that opened it. Put no more than a few controls in it.
- Sheet: a task big enough to need its own flow.
- Panel: macOS only, auxiliary and non-blocking, stays available while the main window keeps working.

**Tab bar, sidebar, or tab view**
- Tab bar: two to five top-level destinations, always visible, never a place to put actions.
- Sidebar: many destinations or a hierarchy, best on iPad and Mac where width allows.
- Tab view: fixed panes of the same content in one area, not top-level destinations.

**Menu, context menu, pop-up button, or pull-down button**
- Menu: a list of commands opened deliberately.
- Context menu: shortcuts to a specific item's most useful actions; never the only route to a feature.
- Pop-up button: picks one value from a fixed set and shows the current choice.
- Pull-down button: performs one of several actions related to the button; the button label stays the same.

**Toggle, segmented control, or picker**
- Toggle: one setting, on or off, applied immediately.
- Segmented control: two to five mutually exclusive views of the same content, all visible.
- Picker: more values than fit, or values that need a wheel or list.

**Determinate or indeterminate progress**
- Determinate: you can estimate remaining work. Show a bar or a ring, not a spinner.
- Indeterminate: you cannot estimate. Show a spinner only, never a fake percentage.

**Notification, Live Activity, or widget**
- Notification: new, timely information the person did not ask to keep watching.
- Live Activity: something already in progress that changes and ends.
- Widget: at-a-glance information that stays current without opening the app.

**Button or toolbar item**
- Button: in the content flow, for the action the view is about.
- Toolbar item: frequent, contextual commands that belong to the screen, not the content.

## Rules that decide the layout before you pick

1. One primary action per screen. Everything else is secondary or tertiary.
2. Never put more than five top-level destinations in a tab bar, and never nest tab bars.
3. Do not use a modal to fix a navigation problem. If people need to go back and forth, use navigation.
4. Do not use a menu for something people do constantly. Promote it to a button or a toolbar item.
5. Do not build a custom control when a system component already does the job. Custom is for when the system component genuinely cannot express the task.
