# Changelog

Türkçesi: [CHANGELOG.tr.md](./CHANGELOG.tr.md)

What changed in Pantrix UI, for someone who uses the library.

- **Format:** this file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versions follow
  [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
- **Breaking changes:** within 1.x an app that compiles with one version compiles with every later one as it is, as
  [CONTRIBUTING.md](./CONTRIBUTING.md#compatibility) promises. Before 1.0.0 a minor version could break the API. A
  change that does is marked **Breaking**.
- **What gets a line:** [CONTRIBUTING.md](./CONTRIBUTING.md#the-changelog) says which changes get one, and how it is
  written.

## [1.1.0] - 2026-12-30

1.1.0 adds what apps built on 1.0.0 asked for. A row of a list is a switch or a checkbox as a whole, the platform's
share sheet takes files, a data table's rows stand in groups under headings, and a shortcut can be the character that is
typed. The sankey chart, stacked bars, the status tracker, the list and its detail, the navigation rail, the sidebar,
the sheet and the filled text field have finer settings. Half a date keeps its form from being sent, a screen reader
presses each series of a chart, and a modal on Android keeps the text size of the page it opened from. An app on 1.0.0
compiles with it as it is, but for a `when` over `HapticType` with no `else`, which has a new value to name.

### Added

#### Foundation

`com.pantrixui:foundation`

- `ShareSheet.share` sends files, a picture among them, with a text beside them, and `ShareSheet.takesFiles` says whether
  the sheet does. On Android the library's own provider lends them, `<the app's id>.com.pantrixui.shared`, which the
  manifest of `foundation` adds to the app. `TestShareSheet` keeps them in `sharedFiles`.
- `PantrixShortcut('?')` is a shortcut by the character that is typed, whichever key has it: `PantrixKeycaps` draws it on
  a cap, and `Modifier.onShortcut` runs it where no field types it.
- `HapticType.KeyPress`, for a key of a keyboard the app draws: Android's keyboard tap, and iOS's selection. An app's own
  `when` over `HapticType` with no `else` has to name it.
- `PantrixStrings.spaceKey`, what the space bar is called on a keycap, and the `strings` of `PantrixShortcut.keysOn` and
  `writtenOn` for it: a Turkish page says "Boşluk".

#### Components

`com.pantrixui:components`

- `LocalPantrixBarUpright` tells what is given to a `PantrixTopBar` as its navigation icon and its actions that it
  stands in the system's vertical bar, the iPhone Duo's narrow column, where a button's words are cut.
- `PantrixSankeyChart` takes `labels`: what each node counts for, after its name, as the `format` of its
  `ChartDataLabels` writes it, such as a share of the whole. Where the two have no room the name is cut short and the
  value kept.
- `SankeyLink.color`, a flow's own colour, for its band and its row in a tooltip, in place of that of the node it
  leaves.
- `PantrixDataTable` takes `rowGroup`, the `DataTableGroup` a row is in: a heading with the group's name and its count
  stands over each run of its rows, across the columns, in the table and in the list a narrow one becomes. `groupHeader`
  draws what the heading holds in place of the two, and `DataTableStyle.groupMinHeight` makes it lower or taller than a
  row.
- `PantrixListItem` takes `supportingLeading`: a tag, a small icon or a dot before its supporting text, in the middle of
  the text's first line. Where the two have no room the text is cut.
- `NavigationRailStyle.indicatorHoldsLabel`, with which the pill of a `PantrixNavigationRail` goes round the icon and the
  label of the current destination, and `indicatorShape` for the pill's shape.
- `FilledTextFieldStyle` has `textWeight` and `placeholderWeight` for the weights of the typed text and of the placeholder,
  and `keepsLabelRaised`, with which the label stays small over an empty field and the placeholder stands under it.
  `FilledTextFieldColors.outline` is an outline at rest.
- `SheetStyle` has `horizontalPadding`, how far the title and the cross stand from a sheet's sides, and
  `closeButtonShape`, with which a side sheet's cross stands in an outlined button. `SheetColors` has `closeContainer`
  and `closeBorder` for that button.
- `PantrixListItem` takes `checked` and `onCheckedChange`: a row that is a switch or a checkbox as a whole
  (`ListItemControl`), turned by a press anywhere on it, one control to a screen reader and in line with the rows that
  lead on. `controlPosition` puts the control at the row's end or its start.
- `StatusBlock.fraction` fills a block of a `PantrixStatusTracker` in part, and `highlighted` draws a line under a range
  of its blocks.
- `ChartStyle.stackGap` parts the parts of a stack of bars.
- `ListDetailScaffoldStyle.besideFrom` is the width class the list and the detail stand side by side from, as
  `SupportingPaneScaffoldStyle` has it: `Medium` for a tablet held upright.
- `SidebarStyle.headerDivider` leaves out the line under a `PantrixSidebar`'s header.

### Changed

#### Foundation

`com.pantrixui:foundation`

- Pantrix Symbols has the arrows a `PantrixShortcut` is written in on Apple's systems too, `← ↑ → ↓ ↩ ↖ ↘`: in a browser a
  brand whose own typeface has none drew boxes for them, and an emoji for Enter.

#### Components

`com.pantrixui:components`

- `PantrixElasticDatePicker`'s `timeWindowButtons` go under the field where beside it they would leave the range no room
  for its words, as in a phone.
- `PantrixTwoPane` tells what each pane holds the pane's room as its window: `PantrixTheme.window` and
  `PantrixTheme.layout` answered for the whole window in a narrow pane too, as they never did in the scaffolds of panes.
- A `PantrixListDetailScaffold` on a foldable that lies flat, with its fold upright in the room, shows the list and the
  detail side by side from their least widths on, `minListWidth` and `minDetailWidth`: beside a rail such a screen left it
  one pane.
- A `PantrixCheckbox`, a `PantrixRadioButton` and a `PantrixSwitchButton` that are only read, with no `onClick` or
  `onCheckedChange`, reserve no touch target: one in a card that is pressed itself stands where the card puts it. One
  that is disabled keeps its target.

#### Tooling

`com.pantrixui:detekt-rules`

- detekt's `UntaggedControl` reports a `PantrixCard` and a `PantrixTag` that are given an `onClick` and no `tagKey`.
- detekt's `UntaggedControl` reports a `PantrixListItem` that is given an `onCheckedChange` and no `tagKey`.

### Fixed

#### Foundation

`com.pantrixui:foundation`

- The phrases of `PantrixStrings.timeWords` count in the `digits` of their pack: an Arabic pack given the digits 0 to 9
  wrote "15 days ago" with Arabic's own.

#### Components

`com.pantrixui:components`

- In the iPhone Duo's column the line around a `PantrixTopBar`'s buttons is behind them: it crossed the badge on a
  button's corner.
- A `scrollable` row of `PantrixTabs` that gets narrower, in a window made smaller or on a device that is folded or
  turned, keeps its selected tab in sight: it was left past the row's edge.
- A `PantrixDataTable` column with `fitsContent` has room for its header whether the rows are in its order or not, and
  for its place in an order of several columns: a browser on a dense screen cut such a header short, as every
  platform did one whose `sortedHeaderTextStyle` is the narrower.
- A date or a time that is typed and makes no value, half of it or one past the first or the last, keeps its form from
  being submitted where the field is not required too: the form went out without it, though the field showed its error.
  A field that is not enabled keeps none, since nobody can put it right.
- A `PantrixTextArea` or a `PantrixFilledTextArea` that is not enabled keeps no form from being submitted with a text
  past its `maxLength`, since nobody can shorten it.
- `FormState.reset` empties a date or a time field of digits that make no value: they stayed in it.
- The arrows that turn a calendar's month, and its title, are as tall in a calendar narrower than seven days as in a wide
  one, 48dp on Android: they got lower with the days, under a finger's touch target.
- A screen reader presses each series of a place in a `PantrixChart` and in the round charts, the others by their names
  as actions of the place, and with `ChartTooltip(shared = false)` the place it points at is that series': only the first
  could be pressed.
- The frame round the `selectedCell` of a `PantrixDataTable` shown as a list goes no further than the room between two of
  a record's lines: it crossed the words above it.
- A line of a `PantrixCodeEditor` with a mark of its own is written in the one colour that reads on its band on iOS, on the
  desktop and on the web too: its parts kept their own.
- The legend of a `PantrixMeterGroup` stands where its `ChartLegendAlignment` says along the bar, in the middle unless
  told: it always stood at the start.
- What a component tells a screen reader in several parts is parted by its language's own mark, `listSeparator`, in the
  time fields, `PantrixElasticDatePicker`, a navigation destination with a badge, `PantrixDataTable`, `PantrixDiffView`,
  the trees, `PantrixJsonView` and `PantrixGraph`: Arabic was given a Latin comma.
- The body of a `PantrixDialog`, a `PantrixSheet` and a `PantrixPopover` shows the whole focus ring of its first control
  and its last: the scroll cut the side of the ring at its edge.
- On Android what a `PantrixDialog`, a `PantrixSheet` or another modal holds is drawn by the `LocalDensity` it was opened
  in: a font scale of the app's own was forgotten there.
- The search field's example in `PantrixTextField`'s KDoc compiles.

#### Tooling

`com.pantrixui:detekt-rules`

- detekt's `UntaggedControl` takes a control whose `modifier` sets its tag with `Modifier.pantrixTestTag`, as it takes
  one tagged with Compose's `testTag`: it reported the library's own.

## [1.0.0] - 2026-12-23

1.0.0 is Pantrix UI's first stable version: 108 components for Android, iOS, the desktop and the web, built on Compose
Foundation with no Material in them. From here on an app that compiles with one version of 1.x compiles with every
later one as it is ([CONTRIBUTING.md](./CONTRIBUTING.md#compatibility)). So what was still to change in the API changes
here, all at once: the words of a language pack, the charts' stacking, direction and names, one order of parameters in
every chart, one badge for tabs and navigation, and what was deprecated or hidden goes. Each is marked **Breaking**
below with what takes its place, and an app coming from 0.4.0 changes only the calls named there.
It adds which labels a navigation bar or rail writes, a rail's footer and alignment, slots on a tab, a graph that moves
with two fingers and the order a chart's labels are written in; the arrow keys walk the navigation, and dense charts
draw several times faster.

### Added

#### Foundation

`com.pantrixui:foundation`

- `ShapeRole.ExtraLarge`, the step of a component's shape that `PantrixShapes.xl` had no name for.
- `PantrixStrings.minusSign`, what a pack writes before a quantity below nought: `-` unless given.
- `PantrixIcons.Home`, `Bell` and `Grid`; nine icons drawn filled for the destination an app is at, `HomeFilled`,
  `BellFilled`, `GridFilled`, `InboxFilled`, `StarFilled`, `FolderFilled`, `PersonFilled`, `CalendarFilled` and
  `SettingsFilled`; and `PantrixIcons.all`, the whole set in a list.
- `PantrixOpacity`, the shares of a colour the components lay over and under themselves, `Hover`, `Press`,
  `LineOnFill` and three more, for a control of an app's own.
- `ComponentTokenOverrides` takes what a brand turns on or off, `flags`, and the times it sets, `millis`:
  `"switch.thumbAlwaysLight"`, `"tooltip.pointerRestMillis"`.
- `PantrixTimePoint.parseDateMath` reads a moment written with no offset from UTC, and a day alone, on the clock its
  `offsetAt` tells: the device's unless given.
- `PantrixStrings` has `named`, `valueRange` and `sentenceSeparator`, the words a chart joins what it tells a screen
  reader with.

#### Components

`com.pantrixui:components`

- `NavigationLabels`, which destinations of a `PantrixNavigationBar` or a `PantrixNavigationRail` write their label:
  every one, the one the app is at alone, or none.
- `PantrixNavigationRail` takes a `footer` at its bottom, and an `alignment` that puts its destinations at the top,
  in the middle or at the bottom of the room between the header and the footer.
- The arrow keys take the focus from one destination to the next in a `PantrixNavigationBar`, a
  `PantrixNavigationRail` and a `PantrixSidebar`, and in what a section of its rail opens, without choosing it.
- `TabItem` takes a `leading` and a `trailing` slot, as `SegmentOption` does: a word or a `PantrixTag` beside a tab's
  label.
- `expandedTitleStyle` of `PantrixTopBar`, the type the large title of a collapsing bar is set in.
- `PantrixText` on one line is cut in its middle and at its start on every platform where its `overflow` is
  `TextOverflow.MiddleEllipsis` or `TextOverflow.StartEllipsis`: Compose does it on Android alone.
- `pantrixTextLinkStyles`, `PantrixLink`'s look for a link inside a text of an app's own.
- `content` of `PopoverColors`, `DialogColors` and `SheetColors`, the colour what they hold is written in.
- `passesPresses` of `PantrixPopover`: a press outside it closes it and is what it lands on's too, so that one press
  goes from one popover to the next.
- `panning` of `PantrixGraph`: with `GraphPanning.TwoFingers` one finger on a graph scrolls the page it stands in,
  and two move the graph.
- A tooltip names the button that copies in a `PantrixCodeBlock` and a `PantrixJsonView`.
- Where there is a pointer, a scroll bar stands under the names a `PantrixDataTable`'s list is ordered by, while they
  do not fit.
- `ChartDataLabels` takes a `priority`: which values have their labels first where a chart has no room for all of
  them, in order, the largest or the latest (`ChartDataLabelPriority`).
- The place the arrow keys go to in a chart is said to a screen reader, and a chart that is looked at closer says
  which part of it is in view.

#### Tooling

`com.pantrixui:detekt-rules`

- `UntaggedControl` also reports a chart given an `onSelect` and no `tagKey`: `PantrixChart` and the charts of its
  family, `PantrixPieChart` to `PantrixGanttChart`, and `PantrixStatusTracker`. A chart given no `onSelect` is let be.
- `DrawnPastTheFile`, off unless it is turned on: it reports what a chart draws that its SVG and PDF would not hold,
  such as a layer, an image or a radial gradient.

### Changed

#### Foundation

`com.pantrixui:foundation`

- **Breaking:** a pack of `PantrixStrings` is made from another by the words that change alone,
  `PantrixStrings.English.copy { close = "Schließen" }`, in place of `copy(close = "Schließen")`, and its constructor
  is no longer public. Words are read as they were, `PantrixTheme.strings.close`, and a word added in a later version
  breaks no pack.

#### Components

`com.pantrixui:components`

- **Breaking:** `PantrixBarChart` and `PantrixAreaChart` are stacked by `stacking` alone: `ChartStacking.Normal` in
  place of `stacked = true`, `ChartStacking.Percent` for shares, and `null`, unless told, for none.
- **Breaking:** `PantrixBarChart`, `PantrixRangeChart` and `PantrixWaterfallChart` take the `orientation` that
  `PantrixChart` takes, `ChartOrientation.Horizontal` in place of `horizontal = true`. `PantrixFunnelChart` takes
  Compose's, `Orientation.Horizontal`.
- **Breaking:** `ItemBadge` is the badge of a `TabItem`, a `NavigationItem` and a `SidebarItem`, in place of
  `TabBadge` and `NavigationBadge`, with the same fields.
- **Breaking:** `PantrixScatterChart` is told of its bubbles by `sizes`, a `BubbleSizes` with a `title`, a `format`
  and a `max`, in place of the `ChartAxis` of `sizeAxis`.
- **Breaking:** `SankeyAlign.Start` and `SankeyAlign.End` are the names of `Left` and `Right`, which a language read
  from the right turned round.
- **Breaking:** what several charts take has a name of its own and not one chart's: `RadialGrid` for `RadarGrid`,
  `ChartColorScale` and `ChartColorBand` for `HeatmapScale` and `HeatmapBand`, in `chart.common`, and
  `ChartDecimationAlgorithm` for `DecimationAlgorithm`.
- **Breaking:** every chart takes its parameters in one order, and the two trees their `trailing` and `rowAction`
  before their `style`. A call that names its arguments is as it was; one that gives them by position to
  `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart`, `PantrixPolarChart`, `PantrixHeatmap`,
  `PantrixTreemap`, `PantrixFunnelChart`, `PantrixSankeyChart`, `PantrixGanttChart`, `PantrixGauge`,
  `PantrixMeterGroup`, `PantrixStatusTracker` or `PantrixSparkline` names them.
- **Breaking:** `title` comes after `modifier` in `PantrixDialog` and `PantrixSheet`, as an optional parameter does.
- **Breaking:** `PantrixNavigationBar` takes `labels`, `NavigationLabels.Always` or `NavigationLabels.Never`, in
  place of `showLabels`.
- **Breaking:** `PantrixProgressCircle` and `ProgressCircleStyle` are in
  `com.pantrixui.components.elements.progresscircle`, beside the spinner; only the import changes.
- **Breaking:** the tooltips of a `PantrixSidebar`'s rail are tagged inside the sidebar's own tag, as its rows are:
  `Sidebar_<tagKey>.Tooltip_<item's key>` in place of `Tooltip_<item's key>`, which two rails with one item shared.
- `PantrixPopover`, `PantrixMenu` and the lists of the selects and of the date and time fields ask to close once what
  they stand beside has been scrolled out of view, where a press outside closes them too.
- A text given no style in a `PantrixCard`, a `PantrixDialog` or a `PantrixPopover` is set in the theme's `body`, in
  place of its `label`, and the lines of a `PantrixCardSkeleton` are as tall. A text is made as it was by a style of
  its own, or for all of a card by `ProvidePantrixTextStyle(PantrixTheme.typography.label)`. A popover's title, as
  large as that, is in the semi-bold weight.
- The cards of a `PantrixGraph` are fitted over its own zoom buttons and can be moved out from under them, and by
  touch the buttons stand closer together.
- The words of a `PantrixElasticDatePicker` follow the clock while its screen is open, "~ 15 minutes ago", and an
  end's panel opens on the side of the field that has room for its calendar, so that it does not change sides from
  tab to tab.
- What stands in a `PantrixCard` filled with a colour no role has is written in `textPrimary`, and a line in it is
  drawn as the card's own edge is.
- A top-level row of a `PantrixSidebar` without an icon stands on the rail as the first letter of its label, in place of
  a chevron.
- `annotation` in the colours of a code block, a code editor and a diff is the theme's `textSecondary` unless given, in
  place of its danger role, which marks an error on the same lines.
- `SheetStyle.margin`, the strip of scrim a tap closes a sheet by, is no longer made smaller by a denser theme: it
  stays as large as the platform's touch target.
- `PantrixSkeletonText` asks for one line at least, and throws an `IllegalArgumentException` for none: it drew nothing
  and still said that something loads.
- A `PantrixSankeyChart` stands each node level with what it is tied to, and a flow that goes past a column passes
  beside the column's nodes, not behind them.
- A chart of tens of thousands of places draws its lines, areas, bands, bars and candles several times faster, and the
  fill under a line keeps its colours while a zoomed chart is moved along.

### Removed

#### Components

`com.pantrixui:components`

- **Breaking:** the text fields on a value that took a `visualTransformation`, deprecated since 0.3.0: a text shown
  another way than it is held takes a `TextFieldState` and an `outputTransformation`, and a password a
  `PantrixSecureTextField`.
- **Breaking:** `DefaultThickness` and `DefaultStartIndent` of the dividers: a divider is `1.dp` thick with no indent
  unless told.
- **Breaking:** the hidden constructors and functions kept for code compiled against an earlier version. An app
  compiles as it did; a library built on Pantrix is compiled again, as for every version.

### Fixed

#### Foundation

`com.pantrixui:foundation`

- `PantrixStrings.Arabic` writes a quantity below nought with the mark that keeps its minus before the digits where the
  words around it run the other way, as Unicode's data of the language has it.
- Android's reduced motion, high contrast text and colour correction are followed as the user turns them on or off
  while the app runs; they were read once.
- `PantrixColors.contentColorFor` answers `textInverse` for `onSurface` used as a fill, so that a surface filled with
  it writes in a colour that reads there.
- The diagnostics no longer report a control as a small touch target while its window has no size, as a browser's tab
  opened behind another has none.
- In a browser a typeface's file is read once, however many weights are drawn from it, and its weights come together:
  an app that does not wait for its typeface is laid out again once, not several times.

#### Components

`com.pantrixui:components`

- A badge on the icon of a `PantrixIconButton`, and on a `PantrixSidebar`'s row on the rail, is drawn whole: the
  button's shape cut off the part that reached past it. A count too long for the rail stands nearer the icon's start
  rather than over the rail's edge.
- `PantrixTimePicker` with nothing chosen starts at the first hour and the first minute it takes: with a `minTime` of
  nine it opened on five hours before it, none of which can be chosen. The picker of a time field opens there too where
  the hour it is now cannot be chosen.
- The boxes of a `PantrixElasticDatePicker`'s amounts are written in the language's own digits, as the rest of it is,
  whichever digits are typed: in Arabic they opened with Western ones.
- A form's submit brings its first field in error into view on Android where the app is used by touch and the field
  takes no focus there, as a `PantrixSelect` and a `PantrixCheckbox` take none.
- Enter runs the `keyboardActions` of `PantrixTextField`, `PantrixFilledTextField` and their auto-resizing kinds on a
  value where the field is of one line and `keyboardOptions` names no action.
- A `PantrixTextArea` named by its `contentDescription` keeps TalkBack's steps by the line and by the page.
- On Android a `PantrixSelect` opened by the keyboard starts at its chosen option rather than at its first, and a
  `PantrixTimePicker` in a popover at its hour.
- An arrow key held down or pressed fast scrolls a `PantrixDataTable` and a `PantrixCodeBlock` as far as it was
  pressed for.
- `PantrixSheet` leaves by the edge and at the size it was last shown at, where its `edge`, `halfOpen` or `fullScreen`
  changes as it closes.
- `PantrixSidebar` reports the press of a rail's section to the theme's analytics as `expand` and `collapse`, as it
  does in the column.
- The line between the buttons of an attached `PantrixButtonGroup` with no edge is a share of what is written on
  their fill, rather than the border colour of the theme's grounds.
- In a calendar that takes no choice the two ends of a range are told from the days between them.
- `PantrixImage` puts the caller's `modifier` around its own tag and description, as every component does.
- `PantrixCodeEditor` brings the whole of the caret's line over the foot of the screen.
- The signs `PantrixKeycaps` writes on Apple's systems are all of one weight, in the system's own face: `⇧` was thin on
  iOS and in a browser. The caps of a shortcut are equally tall.
- The findings of a `PantrixDiagnosticsInspector` keep their room at the sides of their sheet, and its button stands
  clear of the system's vertical bar on the iPhone Duo's outer screen.
- A text field of one line stays whole in view, with its label and its help, as the keyboard comes up: the caret's
  line alone was kept over it.
- On Android a tab in `PantrixCodeBlock`, `PantrixCodeEditor` and `PantrixDiffView` is as wide as four spaces, as on
  the other platforms, and is copied as a tab.
- A mouse connected to a phone or a tablet drags the end of a `PantrixDataTable`'s header and has the scroll bars and
  the buttons of a `PantrixCarousel`; and, on Android, a connected keyboard scrolls the rows of a table, a code block
  and a diff, and a screen reader is told the keys of a `PantrixCodeEditor`.
- A `PantrixDivider` in a card on the theme's `background` is the theme's `divider`, as on its `surface`.
- On a fill of its own a searchable `PantrixSelect` shows the words of its empty search field fainter than its options.
- The focus ring of a button in a text field given a container of its own is drawn in the field's text colour.
- A second copy from the button of a `PantrixCodeBlock`, a `PantrixJsonView` or a `PantrixDiffView`, while it still
  says that it copied, is said to a screen reader again.
- A horizontal chart of numbers or of moments gives the column beside it the width of what is written there.
- A `PantrixSelect` asked for its width by its options counts an option's `leading` as an icon.
- The arrow keys of `PantrixTreeView` and `PantrixLazyTreeView` each take a step however fast they come: one pressed
  before the focus had followed the one before it went on from the row it had left.
- A `PantrixCarousel` that turns by itself goes on after a click on one of its buttons, once the mouse has gone: only
  the focus of a keyboard holds it.
- A value too long for a chart's tooltip is cut, and the name of its series stays beside it.
- On the outer screen of the iPhone Duo the `actions` and the `trailing` of a `PantrixPageScaffold` stand one above
  another in the system's vertical bar, and what it has no height for is in the page's menu: in a row they ran past the
  side of the screen.
- VoiceOver is given every value of a record that is one button in the list of a narrow `PantrixDataTable`, where its
  columns are plain text: Compose for iOS reads a button's first five texts alone.
- `PantrixDiffView` compares two long texts a little between two of the page's frames in a browser, where it held the
  page until the comparison was made.
- What a chart, a date field, a calendar, a drop zone, a multi-select and a diff tell a screen reader is joined with
  the language's own marks: Arabic lists with its own comma.
- The words outside a `PantrixPieChart` go to their new places with its slices as the values change, and do not jump
  there.
- A screen reader has no stop at the points of a `PantrixScatterChart` and the tasks of a `PantrixGanttChart` that are
  out of view.
- On the desktop and in a browser, a mouse's press on a row of `PantrixTreeView` and `PantrixLazyTreeView`, a day of a
  calendar and a button of `PantrixToolbar` gives it the focus, and the arrows go on from it: only the part Tab stops
  at took the focus before.
- After a press, the arrows and the other keys that walk a control show the focus ring where they go, in
  `PantrixTreeView`, `PantrixJsonView`, `PantrixToolbar`, `PantrixTabs`, `PantrixRadioGroup`, `PantrixSegmentButton`,
  the calendars and the clock, and the bars, the rail and the sidebar of the navigation: only Tab brought it back.
- A line chart's value labels are written on the side of the point that their own line does not run through, and not
  at all where it runs through both and another point stands close by.
- The names of a `PantrixGanttChart` too low for its rows are left out where they would stand on one another, the
  groups' names kept first.
- The names of a sankey's last two columns share the room between them in a narrow chart, instead of being written
  over each other.
- `PantrixFileDrop` is no longer reported by the diagnostics as hard to read while a file is dragged over it: its
  action, which is not seen then, was measured.

## [0.4.0] - 2026-12-22

0.4.0 gives the theme an icon size scale and a shadow scale, which every component's icons and shadows are steps of,
and gives the components the slots, sizes and style fields a product's screens ask for: leading and trailing slots on
chips, segments, menu rows, select options and commands, sizes for list items and tags, an icon button style of its
own, a required or optional field's word with a prefix and a suffix, a pinned chart tooltip, a step funnel with its
losses, place labels on a chart's axis, heatmap bands, grouped select options and command groups. It breaks code
where a style held a size that a size family now holds: `ListItemStyle`, `TagStyle` and every icon size, given as an
`IconSizeSpec`; where `PantrixIconButton` takes an `IconButtonStyle`; where a call gives `PantrixTheme`'s or
`ChartTooltip`'s content by position; and where a tab's or a destination's badge count is read, now a `Long`. An app's
Android modules compile against Android 37.2.

### Added

#### Foundation

`com.pantrixui:foundation`

- `PantrixStrings.optional` is the word for a field that may stay empty, in each built-in pack: `Optional`,
  `İsteğe bağlı` and `اختياري`.
- `PantrixTheme.iconSizes` is an icon size scale, `PantrixIconSizes`, from `xs` 12dp to `xl` 24dp, which
  `PantrixTheme` takes as `iconSizes` and the density does not scale, as it does not scale type. A style asks for a
  step of it with an `IconSizeRole`, or for a size off it with `IconSizeSpec.Fixed`, and `IconSizeSpec.toDp()` reads
  one on the theme in effect; `ComponentTokenOverrides.iconSize` reads a brand's.
- `PantrixTheme.shadows` is a shadow scale, `PantrixShadows`, from `xs` to `xl`, drawn as a page draws its shadows:
  each a `PantrixShadow` of `ShadowLayer`s with an offset, a blur, a spread and a colour, which `PantrixTheme` takes as
  `shadows`. A style asks for a step of it with a `ShadowRole`, or for a shadow of its own with `ShadowSpec.Fixed`, and
  `Modifier.pantrixShadow` draws one under any element.
- `PantrixStrings.compact` and `PantrixStrings.percent` take `minFractionDigits`, as `decimal` does: the noughts that
  end a fraction are kept down to it, `319.0K` and `5.0%`, as a column of figures that all show a digit writes them.
- `LocalPantrixGround` and `ProvidePantrixGround` let an app's own fill tell what stands on it what it is: the contrast
  check reads a translucent fill over that ground, a tile of white at a sixth over a brand's blue, where it could not
  read it before.

#### Components

`com.pantrixui:components`

- `PantrixListItem` takes `headlineMaxLines`: a title cut at one line stands as tall as the rows beside it.
- `CheckboxStyle.checkStrokeWidth` draws the tick and the dash at a width of their own, a box of a thin edge with a
  bolder tick; `labelRole`, `labelWeight` and `supportingRole` set the type of the words beside the box.
- `ChipStyle.reservesTouchTarget` set to false lays a chip out at its own size, a press in the target around it still
  reaching it, so that rows of chips stand as close as a design draws them.
- `NavigationIndicator.Underline` marks a bar's current destination with a short line under its label, as wide and as
  thick as `NavigationBarStyle.underlineWidth` and `underlineThickness` say.
- `DialogStyle.iconContainerSize` and `iconShape` stand a dialog's icon on a tile of `DialogColors.iconContainer`, and
  `headerAlignment` sets the icon, the title and the message at the start.
- `PantrixMenuItem` takes a `leading` and a `trailing` slot: a workspace's mark before a row's label, a count after it.
- A menu's rows can stand inside its panel in corners of their own, as a design draws them: `MenuStyle.horizontalPadding`
  is the room at the panel's sides and `itemShape` a row's corners, which its fill and its focus ring take.
  `MenuColors.selectedContainer` fills the chosen row and `selectedContent` writes it, what the theme pairs with the
  fill unless given; `MenuStyle.checksSelected` set to false leaves out the check where the fill tells the choice.
  `MenuStyle.labelRole` and `labelWeight` set the rows' type, and `PantrixMenuItem(textStyle)` one row's, its colour
  writing a quieter action under the choices.

- `PageScaffoldStyle.headingActionsAlignment` sets where the actions after a heading in the page's content stand
  against its lines: `Alignment.Bottom` lines them up with the line under the title. Unset, they stay in the middle.
- `TextFieldStyle.textWeight` sets the weight of the typed text, and of what a select's or a picker's box shows; the
  placeholder keeps its role's own.
- `SidebarStyle.columnMarker` has the column mark the row the app is at with the rail's bar on its edge too. Unset, it
  does not.
- `IconButtonStyle` is `PantrixIconButton`'s own geometry, how large the button and its icon are at each `ButtonSize`,
  apart from `ButtonStyle`: a theme can size its icon buttons and its text buttons each their own way.
- `PantrixTag` comes in four sizes, `TagSize.ExtraSmall`, `Small`, `Medium` and `Large`, each with its height, its
  room, its icon, its dot and its words' type in a `TagSizeStyle`: a state in capitals or a role beside a name, a row's
  tag, and one that stands alone over a pane. A tag is `Medium` unless told, and looks as it did.
- Components' styles give a shadow drawn as a page's, in place of their elevation: `CardStyle.shadow`, with
  `CardStyle.hairline` for an elevated card edged as an outlined one is; `ButtonStyle.solidShadow`, drawn in a solid
  button's own fill, and `outlineShadow`; `SegmentButtonStyle.pillShadow`; and `MenuStyle.shadow`, `DialogStyle.shadow`
  and `SheetStyle.shadow`. `PantrixSurface` takes a `shadow`.
- `SegmentButtonStyle.borderWidth` draws an edge inside the track, in `SegmentButtonColors.border`;
  `SegmentButtonStyle.segmentGap` stands the segments apart; and `labelRole` and `labelWeight` set the labels' type.
- `ProvideSkeletonColors` and `ProvideTextFieldColors` give every skeleton and every field inside them colours where
  they are given none, the ones a component draws for itself among them. `TextFieldColors.errorLabel` is the label's
  colour in a field whose text is wrong, the error's unless given, and `TextFieldStyle.supportingRole` and
  `errorWeight` set the type of the help and of an error's message under the box. `AlertColors.title` writes an
  alert's title in a colour of its own.
- A style gives its words a step of the type scale and a weight: `ButtonSizeStyle.labelRole` and `labelWeight` set
  each button size's label, `TagSizeStyle.textRole` and `textWeight` each tag size's words, and
  `EmptyStateStyle.titleRole`, `titleWeight`, `descriptionRole` and `descriptionWeight` an empty state's, so that a
  brand whose buttons, tags or titles are bold sets them once in its theme.
- `AvatarColors.border` draws an edge around an avatar, over its picture, `AvatarStyle.borderWidth` wide, and
  `AvatarStyle.initialsWeight` sets its initials in a weight of their own.
- `EmptyStateStyle.iconShape` puts an empty state's icon on a tile, a step of the shape scale or a shape of its own, in
  place of its circle.
- `PantrixDivider`, `PantrixHorizontalDivider` and `PantrixVerticalDivider` take a `dash`, a `DividerDash` of a dash
  and a gap, which breaks the line into dashes from its start, as a dashed rule sets a form's actions apart.
- `PantrixDataTable` draws a row of `rowQuiet` as faint as a closed one, and it still opens; a `DataTableColumn`'s
  `span` spreads a row's cell over the columns after it, as a table's `colspan` does; `DataTableStyle.edgePadding`
  leaves room at the table's sides apart from between its cells, its header's fill and its lines still running to
  them, and `DataTableStyle.rowDash` dashes the lines between its rows. Code built against the column's constructor
  without `span` keeps working.
- `PantrixTopBar` takes something of the app's own in its title's place, a logo or a search, in an overload whose
  `title` is a slot.
- `SupportingPaneScaffoldStyle.side` puts the supporting pane at the main content's start, `SupportingPaneSide.Start`,
  its side sheet coming from there too, and `besideFrom` keeps it beside from a narrower width class, as a tablet's
  Medium window. A scaffold's side sheet can lie along the start edge.

- `PantrixAlert` takes an `actionPlacement`: `AlertActionPlacement.End` puts its action beside the text at the
  alert's end, in the middle of its height, so that an alert of a line or two in a wide window is no taller than its
  text; `AlertActionPlacement.Under`, the default, keeps it under the message. `AlertStyle.iconSize` draws its icon,
  and its text's first line, at a step of the icon size scale, so that a small type takes a small icon.
- `PantrixListItem` takes a `size`, a `ListItemSize` of four steps: `ExtraSmall` for a menu's rows, `Small` for a
  pane's actions, `Medium`, the platform's own row and the default, and `Large` for a row that leads with a larger mark
  or reads a figure. Each step's least heights are a `ListItemSizeStyle` of the style's, each platform's own.
- `PantrixChoiceChip` is a chip of a row in which one is chosen: heard as a radio button, chosen once and not again,
  filled with no tick, with an icon or a `leading` slot before its label, a mark of a colour of its own, and a
  `trailing` slot after it, a count. `ChipColors.selectedBorder` outlines a chosen chip. `ChipStyle.labelRole`,
  `labelWeight` and `countRole` set every chip's label and a count in a type of the brand's.
- `PantrixButton` takes `inline`: words in a line, as low as its label and with no room at its sides, that reserve no
  touch target in the layout and are still reached by a finger from the room around.
- `PantrixTextField`, `PantrixSecureTextField` and `PantrixTextArea` take `optional`, which writes the theme's word
  for a field that may stay empty at the label's end, `PantrixStrings.optional`, heard after the label.
  `TextFieldStyle.labelRole`, `labelWeight` and `labelGap` set the label's type, its weight and the room under it.
- `PantrixPageScaffold` and `PantrixLazyPageScaffold` take an `overline`, which stands over the title where the title
  is a heading in the content, as far from it as the subtitle under it, and leads the content where the title is in
  the bar: the way back to where a page was opened, as a breadcrumb over a form's title.
- `PantrixPageScaffold` and `PantrixLazyPageScaffold` take a `heading`, which stands in the place of the title and the
  subtitle where the title is a heading in the content: a page's own heading, as a project's mark before its name, its
  status beside it and lines of its details under it. The `title` still names the page, for a screen reader, the
  window and the event.
- `PageScaffoldColors.head`, given as the scaffolds' `colors`, is the ground of what stands still at the top of a page
  with no bar, from its edge to its edge: the heading and the header over content that scrolls itself, and a sticky
  header. A page whose head is on the cards' surface stands it apart from the ground under it.
- `PantrixTextField` takes a `prefix` and a `suffix`: words in the box before the text and after it, in the
  placeholder's colour and not part of the text, as an address's start, `pantrix.app/w/`, or a number's unit,
  `events`. A screen reader hears them with the text; a field of several lines shows neither.
- `ChipStyle.borderDash` breaks a chip's edge into dashes, a `DividerDash` as a divider's: a chip that offers to add
  something, "+ Add rule" after the rules it adds to, is set apart so.
- `PantrixRadioButton` takes a `labelStyle`, as `PantrixSwitchButton` does: the type its label is set in, the theme's
  `label` unless given, as a model's name in the code's type. The ring stands on the label's first line at any size,
  and a colour in the type is the label's while the radio button is enabled.
- `PageScaffoldStyle.maxContentWidth` sets how wide a page of `PageWidth.Content` or `PageWidth.Centered` runs at most,
  in place of the theme's content width: a form's column narrower than the theme's pages, its heading with it, and a
  list page's rows too. The page's margins stay around it where the room is narrower.
- `BreadcrumbStyle.separator` chooses the mark between a trail's pages, `BreadcrumbSeparator.Chevron`, an arrow and
  still the theme's, or `BreadcrumbSeparator.Slash`, a slash in the trail's type as a path is written. Code built
  against the style's constructor without it keeps working.
- `PantrixDataTable` marks its sorts as a report draws them, where its style and its colours ask: `DataTableStyle`'s
  `sortMark` puts a mark of both ways on every header that sorts (`DataTableSortMark.Always`) and its
  `sortArrowPlace` the arrow after the name in an end column too (`DataTableSortArrowPlace.AfterName`);
  `DataTableColors.sortedHeaderContent` and the table's `sortedHeaderTextStyle` write the sorting header's name and
  arrow in a colour and a type of their own.
- `PantrixDataTable` takes a `rowFill`, a fill of the app's own a row lies on in place of the stripe, and
  `DataTableStyle.expanderChevron` points the chevron that opens a row along it, turning down as the row opens
  (`DataTableChevron.Along`).
- `TagStyle.borderDash` breaks a tag's edge into dashes, a `DividerDash` as a chip's: a tag that marks what stands in
  for the real thing, an emulator or a draft, is set apart so.
- `ElasticDatePickerStyle.fillsWidth` set to false makes the elastic date picker's field as wide as what it shows,
  the quick menu's button and the range's name or its ends, in place of the width it is given: a pill among a filter
  bar's others.
- `DataTableColumn.fitsContent`, and `DataTableColumn.text`'s, makes a column as wide as its header, with its order's
  arrow, and its widest cell, in place of a width or a share: a column of counts or dates no wider than its words in
  each language, which leaves the rest to the columns that share. The copies it measures the cells in are
  never seen: their tags are not counted, an open menu in a cell opens once, and nothing in them is reported.
- `TabBadge.maxCount`, the largest count a tab's badge writes out, as `PantrixBadge`'s: a tab whose count runs into
  the hundreds, given `999`, reads `186` in place of `99+`. Code built against the badge's constructor without it keeps
  working.
- `NavigationBadge.maxCount` does the same for a destination of a navigation bar or a navigation rail: given `999`, its
  badge reads `142` in place of `99+`. Code built against the badge's constructor without it keeps working.
- `PantrixDataTable` takes a `rowAccent`, a mark in a tone's role colour down a row's start edge, before its boxes and
  at a record's start in the list: a crashed session among the others, without painting the whole row as `rowTone`
  does. `DataTableStyle`'s `accentWidth`, `accentInset` and `accentCorner` set how wide it is, how far it stands from
  the row's top and foot, and how round its corners away from the edge are: 3dp, the row's whole height and square
  unless given.
- The filter `PantrixChip(label, selected, onSelectedChange)` takes a `leading` and a `trailing` slot: what stands
  before its label, in place of the tick on and off alike, and what follows it, in the icon's colour, as an event
  list's type filters draw a type's dot and its count, `● Custom 3.28M`, as `PantrixChoiceChip`'s slots do. The chip
  stays one checkbox; without a leading slot the tick shows as before.
- `ChartAxis.placeLabel` writes each place of a chart's axis as a `ChartPlaceLabel`: its name, a smaller
  `secondLine` under it, and a `color` and a `weight` of its own, as a daily chart writes each day's number over its
  weekday and the weekend's days in their bars' colour. A name of two lines is one place to the axis' spacing, goes
  onto one line where names are turned, and is said whole in the tooltip and to a screen reader.
- `PantrixMenu` takes a `titleTrailing` slot: what stands at the end of its title's line, in the title's type and
  colour, as a domain menu writes `5 domains` after `DOMAIN`. It is drawn only with a `title`, on the panel's line and
  on the sheet's title line alike, and a screen reader hears it after the title.
- `SegmentOption` takes a `leading` and a `trailing` slot: what stands before its label in place of its icon, and what
  follows it, in the label's colour of the segment's state and its type, as a board counts inside a segment,
  `Endpoints 214`, or dots each status group in its own colour. The segment is still named by its label. Code built
  against the option's constructor without them keeps working.
- `PantrixBadge(compact)`, `TabBadge.compact` and `NavigationBadge.compact` write a badge's count short, by the
  thousand, in the theme's language, as a card writes its figure: `884.4K` in English, `884,4 B` in Turkish; below a
  thousand it is written whole, and `maxCount` does not cut it. `PantrixBadge(count: Long?)` draws a count past what an
  Int holds, as a log's entries.
- `PantrixFunnelChart` draws a product's step funnel: `FunnelShape.Steps` stands its bars on the chart's edge, `loss`
  (`FunnelLoss`) puts what each stage lost against the one before it over or around its bar, in the danger role's soft
  fill with its count where it fits, at the box's top over a standing bar, written by `FunnelLoss.format` in its
  `countColor` and `countWeight`, and `stageHead` and `stageFoot` put the caller's own at a stage's two ends, outside
  the plot, as a step's reach over its column and its number and name under it. A standing bar is rounded at its free
  end alone, square where its loss stands on it and the loss's box rounded in its place, and the bars stand on a line
  of the axis' colour.
- The removable `PantrixChip(label, onClick)` takes a `leading` and a `trailing` slot, as the filter chip does: a
  quieter word before its label, `where device_brand = Samsung`, and a count after it, before the remove button.
- `SelectOption.group` lists a `PantrixSelect`'s or a `PantrixMultiSelect`'s options in groups, each under its name with
  how many of it the list shows, and both selects take a `footer`, a note under their options. `SelectOption` takes a
  `supportingText` under its label and a `leading` mark of its own in its icon's place. Both selects take `empty`, what
  their list says where it has no rows, given what is searched, `loading`, rows of placeholders while the options are
  read, and `sheetTitle`, their sheet's title apart from the label; `PantrixSelect` takes `trailing`, a note at its
  box's end after the choice. An option's mark stands on its label's line. `SelectStyle.minListWidth` makes the list
  wider than a narrow box, and `groupRole` and `groupWeight` set a group head's type. Code built against the option's constructor without a group keeps working.
- `ButtonStyle.borderDash` draws the edge of a button that has one in dashes, as `ChipStyle.borderDash` does a chip's:
  a full-width "Add step" under the steps it adds to.
- `ChartTooltip(pin = true)` holds a chart's tooltip open where a place is pressed, with a close at its head, until the
  reader closes it or presses another place, in every chart that takes a tooltip; a place the screen sets as
  `ChartState.selection` is held the same way.
- `PantrixCommandPalette` takes `groups` (`CommandGroup`: a heading's `count`, a group's `loading` placeholders and its
  `note`, after its `noteLeading` mark, listed without commands while something else is listed), a `footer`, an
  `empty` place of the app's own given what is typed, and `presentation`
  (`CommandPalettePresentation`): over the whole window on a phone, with the theme's `PantrixStrings.cancel` beside its
  field. `PantrixCommand` takes a `leading` mark, a `trailing` end and a `monospace` label; code built against its
  constructor without them keeps working.
- `TabsStyle.indicatorWidth` (`TabIndicatorWidth.Content`) underlines what a tab holds alone, and `labelRole`,
  `labelWeight` and `selectedLabelWeight` set the labels' type and weights; `gap` stands the tabs apart.
- `PantrixTextField`, `PantrixSecureTextField` and `PantrixTextArea` take `required`: the theme's
  `PantrixStrings.required` stands at the label's end in the place of `Optional`.
- `PopoverStyle.padding` and `PopoverStyle.shadow` set a popover's room inside its edge and its shadow, as a menu's and
  a sheet's style do.
- `TextFieldStyle.countPlacement` (`FieldCountPlacement.Label`) writes a field's count at its label's end, and
  `labelPlacement` (`FieldLabelPlacement.Start`) with `labelWidth` puts the label in a column at the field's start, in
  every field drawn as `PantrixTextField` is.
- `PantrixRadioButton(supportingTextStyle)` writes its help in a colour of its own while it is enabled and not in error.
- `PantrixMenuItem(closes = false)` keeps its menu open, as a row that opens a part of the menu in its place.
- `PantrixTag(leading)` leads with a mark of the app's own, and `PantrixTag(dot, pulse)` and `PantrixBadge(pulse)` draw
  a live dot, a ring that grows out of it and fades, which stands still where the system asks for less motion.
- `SidebarItem.badge` puts a `NavigationBadge` on a sidebar's row: at its end in the column, on its icon on a rail.
  Code built against the item's constructor without it keeps working.
- `HeatmapScale.bands` (`HeatmapBand`) cuts a heatmap's or a treemap's scale into named bands of a colour each, written
  by the legend, and `PantrixHeatmap(plainColumns)` leaves columns unshaded, their figures written and left out of the
  scale. Code built against the scale's constructor without bands keeps working.

### Changed

- **Breaking:** Pantrix UI is compiled against Android 37.2, and an app that depends on it compiles its Android
  modules against Android 37.2 (`compileSdk { version = release(37) { minorApiLevel = 2 } }`): the libraries' Android
  archives ask for it, and a build against 37.1 stops at `checkAarMetadata`.

#### Foundation

`com.pantrixui:foundation`

- **Breaking:** `PantrixTheme` takes `iconSizes` right before its `content`: a call that gives every argument by
  position names the content.

#### Components

`com.pantrixui:components`

- **Breaking:** `ListItemStyle` holds a `ListItemSizeStyle` for each `ListItemSize`, `extraSmall`, `small`, `medium`
  and `large`, in place of its own `oneLineHeight`, `twoLineHeight` and `threeLineHeight`: a style that set them sets
  them on `medium`, and a brand's `listItem.oneLineHeight` and the two others are
  `listItem.size.medium.oneLineHeight` and the like.
- **Breaking:** every component's icon is a step of the theme's icon size scale: a style's icon size is an
  `IconSizeSpec` rather than a `Dp` (`ButtonSizeStyle.iconSize`, `IconStyle.size`, `TagSizeStyle.iconSize`,
  `ListItemStyle.chevronSize`, `DataTableStyle.sortIconSize` and the rest), and a theme given a larger scale draws
  every component's icons larger. A preset's size off the scale moved to the nearest step: 18dp to 16dp in the chips,
  the selects, the segments, the sidebar and the text fields of the desktop and the web, in the segments of iOS and in
  the data table's sort arrow on Android and iOS; 22dp to 24dp in iOS's accordions, tabs, menus and command palette and
  on the desktop's and the web's sidebar rail; 13dp to 14dp in iOS's tags. Sizes past the largest step, a large
  button's, a file drop's and an empty state's, stay fixed.
- **Breaking:** `TagStyle` holds a `TagSizeStyle` for each `TagSize`, `extraSmall`, `small`, `medium` and `large`,
  beside its `shape` and its `borderWidth`: a tag's height, room, icon and dot are given for a size,
  `TagStyle(medium = TagSizeStyle(height = 28.dp))`, rather than for every tag, and a brand's tokens are
  `tag.size.<size>.height` and the like. `PantrixTag`'s `textStyle` goes over its size's type, the fields it sets
  taking the place of the size's, rather than in place of the footnote.
- **Breaking:** `PantrixIconButton`'s `style` is an `IconButtonStyle` rather than a `ButtonStyle`. An icon button among
  text buttons, in a button group, a toolbar, a page's actions or a status bar, still takes their `ButtonStyle`'s
  sizes, so that it is as tall as they are.
- `PantrixSelect`'s box shows the chosen option's icon, or its `leading` mark, before what it writes.
- **Breaking:** `ChartTooltip` takes `pin` right before its `content`: a call that gives `content` as its fourth
  argument by position names it. Code built against the constructor without `pin` keeps working.
- **Breaking:** `TabBadge.count` and `NavigationBadge.count` are a `Long?`, as a log's counts pass what an Int holds. A
  badge made with an `Int` count is made as before, by a constructor that takes one; code that reads the count reads a
  `Long`, and a `count` given as a bare `null`, to these and to `PantrixBadge`, is left out instead.

#### Material 3

`com.pantrixui:material3`

- The bridge is built on Material 3 1.13.0 rather than 1.9.0, and brings it to an app that depends on it.

### Fixed

#### Foundation

`com.pantrixui:foundation`

- `BoxWithPantrixWindow` draws what its caller last gave it whenever that caller is composed again, even while
  nothing measures the box again: a `PantrixSidebar` given its `PantrixScaffold`'s insets went on marking the row it
  was first told once the window had narrowed past the start edge and widened again.

#### Components

`com.pantrixui:components`

- A field of `FormState.field` takes its rules at each composition: the message it shows follows the words a screen
  builds from the theme's language, where it kept the first composition's after the language changed.
- The line under a `PantrixPageScaffold`'s or a `PantrixLazyPageScaffold`'s heading in the content takes the colour
  of its `subtitleStyle` where that sets one, and stays the theme's `textSecondary` where it does not: the style's
  colour was dropped before.
- A `PantrixLink` is a node of its own wherever it stands: in a `PantrixAlert`'s action, which reads what it holds as
  one, a test finds it by its tag and a screen reader hears it as a link, where it was part of the alert's words.
- The button that shows a `PantrixSecureTextField`'s text, and a text field's clear button, keep the touch target's
  width and their own height: the target reaches over and under the box, and a field of a style lower than the touch
  target is as tall as its style says, where the button made it as tall as the target.
- A chart with its legend above or under its plot says, asked how tall it is before it is laid out, the height it
  is laid out at, the legend's at the chart's width with its gap: `PantrixChart`, `PantrixLineChart`,
  `PantrixBarChart`, `PantrixAreaChart`, `PantrixRangeChart`, `PantrixWaterfallChart`, `PantrixCandlestickChart`,
  `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart` and `PantrixPolarChart`, and `PantrixHeatmap` and
  `PantrixTreemap` with their scale of colours there. It said its plot's height alone, so that a row as tall as its
  tallest child (`Modifier.height(IntrinsicSize.Max)`) squeezed it, and cut off what stood under it in a card.

## [0.3.0] - 2026-12-03

0.3.0 moves Pantrix UI to Kotlin 2.5.0 and Compose Multiplatform 1.13.0. An app that takes it builds with Kotlin
2.5.0 or newer and compiles its Android modules against Android 37.1, as Compose 1.13.0 asks; that is the one break.
The `String` overloads of the text fields that take a `visualTransformation` are deprecated with Compose's
`VisualTransformation`, and a call that gives none keeps working as it is. Charts export again where Compose 1.13
stopped a drawing with an arc, keep what the keys pointed at under a mouse that stands still, and a JSON view on the
JS build shows the line its caller selects.
On iOS a checkbox, a switch and a multi-select's option are told to assistive technologies as a toggle with its
value, as Compose 1.13 tells them, and no longer as selected: an app's UI test there reads their value.

### Changed

- **Breaking:** Pantrix UI is built with Kotlin 2.5.0 and Compose Multiplatform 1.13.0, and brings Compose 1.13.0 to
  an app that depends on it: the app builds with Kotlin 2.5.0 or newer, and its Android modules compile against
  Android 37.1 (`compileSdk { version = release(37) { minorApiLevel = 1 } }`), which Compose 1.13.0 asks for.

#### Components

`com.pantrixui:components`

- On iOS `PantrixCheckbox`, `PantrixSwitchButton` and the options of `PantrixMultiSelect` are told to assistive
  technologies as a toggle, with their state as their value, as Compose Multiplatform 1.13 tells every toggle: a
  checkbox or a switch has the words of its state (`PantrixStrings.on` and `off`) and an option `1` or `0`, and none
  of them is selected any longer. An app's UI test on iOS that looked for a checked one as selected, in Maestro or
  XCUITest, reads its value instead.

### Deprecated

#### Components

`com.pantrixui:components`

- The `String` overloads of `PantrixTextField`, `PantrixFilledTextField`, `PantrixAutoResizeTextField` and
  `PantrixFilledAutoResizeTextField` that take a `visualTransformation`, since Compose 1.13 deprecates
  `VisualTransformation`: the text is shown through the `TextFieldState` overload's `outputTransformation`, and a
  password is `PantrixSecureTextField`'s. A call that gives no `visualTransformation` takes a new `String` overload
  without it, as it is, and code built against an earlier version keeps working.

### Fixed

#### Components

`com.pantrixui:components`

- A chart's export makes its file again on the desktop, iOS and the web with Compose Multiplatform 1.13: a pie, a
  gauge, a rounded bar or any other arc had stopped it with an `IllegalArgumentException`.
- `PantrixJsonView` shows the line its `selectedPath` names on the JS build with Compose Multiplatform 1.13 too, when
  that path changes after a line was pressed: the line had stayed as it was until something else about it changed.
- A chart keeps what the keys, a press or another chart sharing its `ChartState` went to while a mouse stands still
  over it: the mouse no longer takes it back each time the chart lays itself out again, on Android and, with Compose
  Multiplatform 1.13, on the desktop, iOS and the web.

## [0.2.3] - 2026-11-29

0.2.3 lets a command palette list what only the app can find. What is typed in `PantrixCommandPalette` is the app's
to read, as `query`, and the commands its own search finds, on its server say, are listed whatever is typed with
`PantrixCommand.alwaysListed`. While that search has not answered, `searching` puts a spinner in the field and an
empty list says that it is being searched; the highlight stays where it was moved as the answer comes in. A call of
`PantrixCommandPalette` is as it was, and code built against 0.2.2 that calls it is built again: the two new
parameters stand before `tagKey`. Code built against 0.2.2's `PantrixCommand` keeps working.

### Added

#### Components

`com.pantrixui:components`

- `PantrixCommandPalette`'s `query`, what is typed in its field, hoisted: an app reads it to search for commands of
  its own as it changes, such as on its server. The palette still empties it as it closes.
- `PantrixCommandPalette`'s `searching`: while the app's search has not answered, a spinner stands at the field's end
  and a list with nothing in it says that it is being searched, not that nothing matches.
- `PantrixCommand.alwaysListed`, for a command the app found itself: it is listed whatever is typed, first in its
  group and in the order it was given. Code built against 0.2.2's constructor keeps working.

#### Foundation

`com.pantrixui:foundation`

- `PantrixStrings.searching`, what a list that is being searched says while the search the app asked for has not
  answered, in English, Turkish and Arabic.

### Changed

#### Components

`com.pantrixui:components`

- `PantrixCommandPalette` keeps the highlight on the command it was moved to while its commands change under the same
  text, as when an app's search answers; typing still starts it again at the first command.

## [0.2.2] - 2026-11-28

0.2.2 lets a comparison say what is wrong on its lines. `PantrixDiffView` draws a `CodeMark` on either side of a
line, as `PantrixCodeBlock` draws one: its bar, and under the line its message, what said so and its actions; a
marked line never folds away. The documents for coding assistants no longer give counts that fall behind as the
library grows. Code built against 0.2.1 keeps working: what is new stands beside what was there.

### Added

#### Components

`com.pantrixui:components`

- `DiffLine.beforeMark` and `DiffLine.afterMark`, what is said about each side of a line of `PantrixDiffView`, as
  a `CodeMark`: the bar down the side's start, the message, what said so and the mark's actions as buttons under
  the line, and on an unchanged line the mark's band. A marked line is never folded away. `DiffLine.copy` marks the
  lines `diffLines` gives; code built against 0.2.1's constructor keeps working.

### Fixed

#### Tooling

`com.pantrixui:mcp`

- The guide for coding assistants and the testing guide, in the MCP server's documents and in `llms-full.txt`, no
  longer give counts that fall behind as the library grows: they said 24 guides, 118 pages of the demo and a
  `llms-full.txt` of 4.7 MB, where 0.2.1 has 29 guides, 126 pages and 5.2 MB.

## [0.2.1] - 2026-11-11

0.2.1 fixes two things found after 0.2.0. A mouse that drags the scroll thumb of a long list far puts the list
straight there: a document of fifty thousand lines in `PantrixCodeEditor` stalled at every step of such a drag, as
did any long list behind Pantrix's scroll bar. And the documents for coding assistants carry the whole code of the
code editor's examples, seven of which stopped at the first line of a helper written as a raw string. The public API
is unchanged.

### Fixed

#### Components

`com.pantrixui:components`

- A mouse that drags the scroll bar's thumb of a long list farther than a screen puts the list straight there, in
  `PantrixCodeEditor`, `PantrixCodeBlock`, `PantrixJsonView`, `PantrixLazyTreeView`, `PantrixDiffView`,
  `PantrixDataTable` and a `LazyColumn` given `Modifier.pantrixScrollBar`: the list was scrolled by pixels and built
  every row it passed, and the drag of a document of fifty thousand lines stalled for most of a second a step.

#### Tooling

`com.pantrixui:mcp`

- The MCP server's documents, and `llms-full.txt` and `pantrix-ui.json` beside the web demo, carry the whole code of
  an example whose helper is a raw string closed in the first column: seven examples of `PantrixCodeEditor` stopped
  at the helper's first line, `private val TASKS = """`, and did not compile.

## [0.2.0] - 2026-11-11

0.2.0 adds eight components for an app that works on documents and code: `PantrixCodeEditor`, `PantrixLazyTreeView`,
`PantrixKeycaps`, `PantrixGraph`, `PantrixToolbar`, `PantrixStatusBar`, `PantrixDiffView` and `PantrixEmptyState`, 108
in all. Around them come a share sheet, the clipboard's text and a paste a node hears, a theme for previews, a
language's folding for a search and its lists, tabs that close and tabs not yet saved, a chosen cell in
`PantrixDataTable`, and a page in the middle at the content's width. Two changes break a call: `tagKey` is the last
parameter of every component, and a `DataTableColumn` given every argument by position names its last one. On iOS a
table's semantics tree is about a third smaller, and a list's page keeps the focus above its bottom bar.

### Added

#### Components

`com.pantrixui:components`

- `CodeTokenKind.Property` and `CodeTokenKind.Tag`, for the name of a member or a setting (a key of a JSON object, an
  attribute of an XML element) and the name of an element of a markup, with `CodeBlockColors.property` and
  `CodeBlockColors.tag` to colour them. `PantrixCodeBlock` draws a property in its type's colour and a tag in its
  keyword's until they are given colours of their own: the languages that have the one seldom have the other.
- `PantrixCodeEditor`, the 101st component: code to be written and changed, of any length, kept a line at a time in
  a `CodeEditorState` (`rememberCodeEditorState`, changed by the app with `replace`, `setText` and `edit`), coloured by
  the app's own `CodeHighlighter`, its lines numbered. It has an editor's keys: Tab and Shift+Tab on the selection's
  lines, a line feed that keeps the indent, an undo a word at a time, moving, copying and deleting lines, comments and
  the matching bracket; brackets and quotes closed as they are typed, by the language's `CodeSyntax`; marks on lines,
  which keep their band under the caret, and on stretches of the text (`CodeRangeMark`), underlined or highlighted
  (`CodeRangeStyle`) over the band of the caret's line, which is drawn only while the editor has the focus; lines brought onto the screen without moving the caret (`CodeEditorState.revealLines`); long
  lines that go on under themselves, a row at a time, rather than scrolling sideways (`softWrap`); a find and replace
  bar, and the same on the state (`CodeSearch`, `findNext`, `findAll`, `replaceNext`, `replaceAll`, `CodeFind`); a
  row of keys over a phone's keyboard (`CodeKey`); and `CodeEditorStyle` and `CodeEditorColors`. A tab is as wide as
  four spaces on the desktop, on iOS and on the web; in a browser the editor's keys are its own; Android's keyboard is
  asked for no suggestions of words; and Ctrl+/ is also the key that types "/" on the keyboard's layout, Ctrl+Shift+7
  on a Turkish or a German one.
- `CodeMark.bar`, `CodeMark.showBar` and `CodeMark.gutter`, in `PantrixCodeBlock` and `PantrixCodeEditor`: the tone
  of a marked line's bar where it is not the band's, as for the change a comparison shows, or no bar at all, the band
  alone, and a sign before the line's number, such as `+`, `−` and `~` for the lines a comparison added, took out and
  changed. The constructor and the `copy` as they were stay for code compiled against them.
- `PantrixTwoPane`'s `onFirstSizeChange`, which puts a handle in the gap between the panes: a finger, a pointer, the
  arrow keys and a screen reader make the first pane larger and smaller by it, beside the second or above it, and it
  reports the size in the kind `firstSize` is given in. Where a fold divides the room there is no handle.
- `PaneHandleColors`, the colours of the bar of the handle between two panes, at rest, under the pointer and in a
  drag, and in the focus, given to `PantrixTwoPane`, `PantrixListDetailScaffold` and `PantrixSupportingPaneScaffold`
  as their `handleColors`; a colour left out stays the theme's.
- `DataTableColumn`'s `subtitle`, and `DataTableColumn.text`'s: a second, smaller line under a column's header in
  the table, what kind of values it holds, which a screen reader reads after the header. The constructor and the
  function as they were stay for the code built against them.
- `PantrixJsonView`'s `selectedPath`, `onSelect` and `state`, in both overloads: a line where a value starts is
  selected by a press and by Enter, as a tree's row is chosen, while its chevron and Space fold it; the selected line
  is filled from side to side (`JsonViewColors.selectedContainer` and `selectedContent`), and Tab comes to it; and
  `JsonViewState` (`rememberJsonViewState`) brings the line of a path into view the shorter way with `scrollToPath`,
  opening the way to it. `JsonViewColors`' constructor and `copy` as they were stay for code compiled against them.
- `PantrixGraph`, the 104th component: nodes and the links between them on a ground that is dragged, wheeled and
  zoomed (`GraphState`, `rememberGraphState`: `zoomIn`, `zoomOut`, `zoomTo`, `fit` and `bringIntoView`), laid out by
  the graph as a tree, or in layers where a node has two parents, the way `GraphDirection` goes; a link that closes a
  circle is drawn backwards. Each card is the app's content (`GraphNodeScope`) in a frame the graph draws, composed
  only while in view where its `GraphNode` has a size; the app holds the chosen card and the open ones, and
  `expandedToLevel` opens them to a depth. The arrows walk the cards the way the graph goes, and a screen reader hears
  each card's place and level. With `GraphFoldButton`, `PantrixGraphZoom`, `GraphLink`, `GraphGround`,
  `GraphLinkShape`, `GraphStyle` and `GraphColors`.
- `PantrixKeycaps`, the 103rd component: the keys of a `PantrixShortcut`, each on a cap of its own, in the order and
  by the names of the system the app runs on, read once by a screen reader as the system writes the shortcut and
  standing on the line of the words beside them; in two sizes (`KeycapsSize`), with `KeycapsStyle`,
  `KeycapSizeStyle` and `KeycapsColors`.
- `PantrixLazyTreeView`, the 102nd component: a tree of many rows that scrolls in a room of its own and composes only
  the rows in view, with the rows, the choosing, the loading and the filter of `PantrixTreeView`. Its
  `TreeViewState` (`rememberTreeViewState`) holds where the rows are scrolled to, and `scrollToKey` brings a shown row
  into view by the shorter way, asked for before the tree is laid out too: it waits for the layout, and a row in view
  then stays where it is. The keys scroll to the row they reach, and Tab comes to a row in view.
- `TreeNode.styledLabel`, which draws a node's label in styles of its own, the colours of a document's syntax, under
  what a filter marks, and in the row's own colour on the chosen row and on one that cannot be chosen, its other
  styles kept and a stretch on a fill of its own in its own colour; `TreeViewStyle.labelRole`, the type the labels are set in, such as the code's; and the
  `trailing` of `PantrixTreeView` and `PantrixLazyTreeView`, which draws something at each row's end for its node.
- `TreeRowAction` and the `rowAction` of `PantrixTreeView` and `PantrixLazyTreeView`: what a row does besides being
  chosen, a value's link opened, drawn as an icon button at the row's end, its icon where what ends the other rows
  ends, and pressed in the platform's touch target around it. A press on it runs it without choosing the row, Shift+Enter runs it on the row that has the focus, and a screen reader is offered it among the row's actions.

- `PantrixFileDrop`'s `actionLabel` and `dragOverLabel`: the zone's own words for the line under its label, the other
  way in, and for what it says while something is dragged over it, where the theme's are not the app's, as for a zone
  that takes one file. Neither given, the zone says what it said before.

- `PantrixToolbar`, the 105th component: a row of what a screen or a pane can do, of `ToolbarItem`s (`Button`,
  `IconButton`, `Menu` and `Divider`) at its `start` and its `end`. Where it has no room, its items give way one at a
  time, the lowest `priority` first: a button with an icon is drawn as its icon, and then folds into its own "…" menu
  before the next gives up anything, where each is a row by the same tag, over the `menuItems` the menu always holds (`ToolbarMenuItem`); a folded
  `Menu` opens its rows in the menu's place. The bar is one stop of Tab, walked by the arrows, Home and End; with
  `ToolbarStyle` and `ToolbarColors`.
- `PantrixStatusBar`, the 106th component: the short bar at the foot of a window or a pane that says how things stand,
  in `text`, `button` and the app's own `item` at its `start` and its `end` (`StatusBarScope`). It is 28dp under a
  pointer and 32dp on a phone and a tablet, and its 24dp buttons are pressed past it up to the platform's touch target
  rather than made taller, the "…" button drawn wide enough on touch to reach it too; what has no room folds into its
  "…" menu by `priority`; words given `live` are said when they change. With `StatusBarStyle` and `StatusBarColors`.
- `PantrixDiffView`, the 107th component: two texts compared a line at a time (`diffLines`, Myers' shortest edit),
  side by side or in one column by the view's width (`DiffLayout`): a line taken out on the danger role's soft fill
  with a −, one put in on the success role's with a +, and of a line written otherwise the changed words on a stronger
  share, the lines most alike standing across from each other; unchanged runs past `context` lines fold into a row a
  press opens; long lines go on under themselves, or both columns scroll sideways together; optional titles with how
  many lines changed. `DiffViewState` (`rememberDiffViewState`) holds the `changes` (`DiffChange`), brings one into
  view with `scrollToChange` and bars the one shown, which Alt and the arrows move. A comparison of the app's own is
  given as `DiffLine`s; long texts are compared away from the main thread; `ignoreWhitespace` compares lines without
  their spaces. With `DiffViewStyle` and `DiffViewColors`, and `PantrixStrings`' words for what a screen reader is
  told of it.

- `PantrixEmptyState`, the 108th component: what a place shows while it has nothing to show, a list before its first
  item, a search that found nothing, a pane that waits for a document: an `icon` in a circle of the neutral fill, a
  `title`, a `description` in the callout's type and the app's own `action` under them, in the middle of the width it
  is given and no wider than 360dp of words; the title and the description are read as one. With `EmptyStateStyle`
  and `EmptyStateColors`.
- `PantrixLazyTreeView(source)` and `TreeSource`, for a tree too large to be given as a list: the tree asks how many
  children each open branch has and for a node only as its row is about to be shown, so that a branch of a hundred
  thousand children costs what the rows on the screen do; `TreeSource.indexOf` finds a key it has not shown, for an
  open branch and `scrollToKey`. It chooses its rows one at a time or not at all, and has no filter.
- `TreeNode.childCount`, how many children a branch whose children are still to come will have: a screen reader is
  told it of the closed row.
- `PantrixDataTable(selectedCell)` and `DataTableCell`: one chosen cell, by its row's key and its column's, framed in the
  theme's primary colour as tall as its row, and in the list the record's line of that column, which has the cell's tag
  `Cell_<row>/<column>`; a screen reader is told that it is the chosen one, and reads it on its own where its row is
  one button.
- `PageTitlePlacement.Content`: the page's title is a heading in its content at every width and the page has no bar,
  for a page inside a shell that draws its own; `PantrixPageScaffold(titleStyle, subtitleStyle)` and the same on
  `PantrixLazyPageScaffold` set that heading's type, a start screen's large title; `PageScaffoldStyle.headingGap` and
  `subtitleMaxWidth`, the room between that heading's title and its line and how wide the line runs; and
  `PageWidth.Centered`, a page of the content's width in the middle of the page with its heading.
- `TabItem.onClose` and `PantrixTabs(trailing)`: a tab that closes by a cross at its end, by Delete and by a screen
  reader's action, and a button right after the last tab, a "+" that opens a new one; `TabItem.unsaved`, a dot in the
  cross's place that turns into the cross under a pointer and with the focus, told to a screen reader as unsaved.
- `TabsStyle.dividerWidth`: how thick the hairline under the row is, nought for none.
- `PantrixMenu(title)`, a line over the rows in the panel and the sheet's title in a narrow window, which a screen
  reader hears as the menu's name; and `PantrixMenuItem(trailingText, trailingTextStyle)`, a word or two at a row's
  end that is written on touch too.
- `PantrixTag(onClick, trailingIcon)`: a tag that says how something stands and opens what changes it, a button with a
  chevron at its end, which keeps its own height in a tight row and is pressed around it as far as the platform's
  touch target.
- `CodeMark.actions` and `CodeMarkAction`: one or two buttons under the message a code editor shows, which Ctrl+. or
  Cmd+. takes the focus to, the note staying while a mouse or the focus is in it; and `CodeMark.description`, what a
  screen reader is told of a marked line or stretch where nothing on the screen says it, in a code editor and a code
  block.
- `CodeRangeStyle.Current`: a highlighted stretch with a frame in its tone's colour, the one of several the app is at.
- `contentDescription` on `PantrixSegmentButton`, the group's name, and on `ToolbarItem.Button` and `ToolbarItem.Menu`,
  what a screen reader calls the button in the bar and in the "…" menu; `ToolbarItem.Button.selected`, the button of
  the view in effect, drawn in the soft button's fill, told as selected and checked in the "…" menu.

#### Foundation

`com.pantrixui:foundation`

- `PantrixIcons.Image`, a picture in a frame, and `PantrixIcons.ExternalLink`, a link that opens outside the app,
  which never mirrors in a right-to-left layout.
- `PantrixStrings` has the code editor's words in English, Turkish and Arabic: its find bar's (`replace`,
  `replaceAll`, `matchCase`, `wholeWord`, `regularExpression`, `previousMatch`, `nextMatch`, `matchPosition`,
  `matchCount`, `invalidRegularExpression`), its row of keys' (`indent`, `undo`, `redo`, `caretLeft`, `caretRight`,
  `caretUp`, `caretDown`) and its name's (`codeEditor`, `codeEditorKeys`).
- `Modifier.keepFromBrowser(shortcuts)`, which keeps the browser from acting on the keys a node answers itself while
  the focus is on it or inside it: on the web, Cmd+F pressed in a text field opens the app's own find, and not the
  browser's find bar as well. It does nothing on the other platforms.
- `PantrixStrings.paneSize`, the name a keyboard and a screen reader know the handle between two panes by, in
  English, Turkish and Arabic.
- `PantrixCheck.GraphCycle`, which the diagnostics report where a graph's links run in a circle, and
  `Modifier.checkGraphCycles`, which tells them of an app's own graph's links that close one.
- `PantrixIcons.FitScreen`, four corners round a frame, for showing all of something at once, which never mirrors;
  and `PantrixStrings.fitToView`, its button's name, and `PantrixStrings.itemPosition`, where an item stands among
  those beside it as a screen reader says it, in English, Turkish and Arabic.
- `PantrixClipboard.readText()`, which reads the plain text on the clipboard, or gives `null` where it holds none or
  may not be read, and `ClipboardTraits.readable`, which says whether there is a clipboard to read from: a browser
  gives one only to a page in a secure context that has `navigator.clipboard.read`, and a headless JVM has none.
- `Modifier.onPaste`, which hears the reader's paste, Cmd+V or Ctrl+V, while the focus is on its node or inside it
  and no text field there takes it. On the web it hears the browser's own paste, which hands the text over without
  asking the reader, and a paste from the browser's menus too, with no key: the innermost node the focus is in has
  it, or the outermost one under a window's root that holds the focus itself; on iOS it leaves the key to UIKit while
  one of its text inputs has the focus.
- `PantrixPreviewTheme`, the theme a preview draws a screen in: on the platform, in the dark or the light, in the
  window and at the moment it is given, whatever the machine, with the app's own theme inside it keeping them, so that
  a preview in `commonMain` shows a state as a screenshot test of it in `PantrixTestTheme` does.

- `PantrixIcons.ChevronUp`, `Code`, `Settings`, `Sun`, `Moon`, `Clipboard`, `History`, `Delete` and `Share`, for an
  app's own screens: a search's previous match, what is written in a language, its settings, a light and a dark
  appearance, a paste, what was opened before, throwing away and sending elsewhere. None mirrors in a right-to-left
  layout.

- `Modifier.checkTouchTarget(min, beyond)`, which tells the diagnostics the room a control is pressed in where its
  press reaches past what it draws, and reports a `PantrixCheck.SmallTouchTarget` where that is less than the target;
  and `PantrixStrings.statusBar`, what a screen reader calls a status bar, in English, Turkish and Arabic.

- `PantrixTheme.isDark`, whether the nearest theme is dark, for an app's theme that chooses its own colours by it.
- `PantrixLocale.fold(text)` and `PantrixLocale.contains(text, part)`: a text in this language's small letters, the
  dotted and the dotless I as Turkish and Azerbaijani have them, as long as the text, and a search by them.
- `PantrixStrings.fullDate(day, month, year)`, a date with its month's name and no day of the week
  (`fullDateTemplate`), and `PantrixStrings.list(items, conjunction)`, names joined in a sentence by the language's
  "and" or, with `ListConjunction.Or`, its "or" (`listPairTemplate`, `listSeparator`, `listEndTemplate`,
  `listOrPairTemplate`, `listOrEndTemplate`), and `PantrixStrings.listWithMore(items, more)`, the names that are not
  said counted at the end (`othersTemplate`), in English, Turkish and Arabic; `PantrixStrings.unsaved`, what a screen
  reader hears of an unsaved tab.
- `ShareSheet`, `rememberShareSheet()`, `LocalShareSheet` and `ShareResult`: the platform's sheet for sending a text or
  a link to another app, Android's chooser, iOS's `UIActivityViewController` and a browser's `navigator.share`, or
  null on the desktop and in a browser without one.

#### Testing

`com.pantrixui:testing`

- `TestClipboard.putText(text)`, which puts a text on the test's clipboard as another app's copy would, for the
  screen to read with `readText()` or, away from the web, to paste with Cmd+V or Ctrl+V.
- `SemanticsNodeInteraction.performPaste(text, clipboard, system)`, which pastes a text on a node by the paste key, so
  that `Modifier.onPaste` hears it on every platform: on the web it also sends the page the browser's paste.

- `TestShareSheet` and `SharedText`: a share sheet of the test's own, which keeps every text it is given and answers
  what the test says; `PantrixTestTheme` gives the screen one, so that no system sheet opens.

#### Tooling

`com.pantrixui:mcp`

- The MCP server says which build it is: its version as `initialize` gives it carries the commit it was built from
  and when its jar was written (`0.1.2-SNAPSHOT+7f42363d.20261110T1231Z`), and `get_changelog` starts by saying so.
  While the jar it was started from is newer on disk, every answer ends with a note that a new session is answered by
  the newer one: an assistant keeps the server it started for the whole of a session.

### Changed

#### Components

`com.pantrixui:components`

- `PantrixCommandPalette` draws its commands' shortcuts with `PantrixKeycaps`: each cap is filled in the theme's
  `background`, a little wider and a little further from the next.
- **Breaking:** `DataTableColumn(…)` and `DataTableColumn.text(…)` called with every argument by position now name
  their last one, `cell` or `text`: `subtitle` stands before it. A call that gives it as a trailing lambda or by name
  is as it was, and so is code built against the library before.
- **Breaking:** `tagKey` is the last parameter of every component, and of `TabItem`, `PantrixCommand` and
  `AccordionSection`, followed only by the content lambda a component draws: what stood after it now stands right
  before it, such as `interactionSource`, `controlPosition`, the styles of a component's texts (`textStyle`,
  `labelStyle`, `headlineStyle`…), `presentation`, the charts' `export` and the settings they took with it,
  `PantrixMenuItem`'s `selected` and `supportingText`, the settings of `PantrixElasticDatePicker` from `autoRefresh`
  on, `TabItem.badge`, `PantrixCommand.supportingText` and `AccordionSection.trailing`. A call that names them is as it
  was; one that gives `tagKey` by position names it, and code built against the library before is built again.
- A screen reader reads each cell of a `PantrixDataTable`, and each line of a record in the list a narrow table
  becomes, as one node: a line's column name with its value, and what a cell holds to press on its own. A table's
  semantics tree is about a third smaller, which iOS walks whole at every change while it is read; a test finds a tag
  given to something inside a cell with `useUnmergedTree = true`.

#### Foundation

`com.pantrixui:foundation`

- On the web, `Modifier.onShortcut` keeps its shortcut from the browser while it is enabled and the focus is inside
  its node: a shortcut pressed in a text field no longer does what the browser does with the key as well.

### Fixed

#### Components

`com.pantrixui:components`

- A row of `PantrixLazyPageScaffold` that takes the focus is shown above a bar along the bottom: the content is given
  the list's room, `LazyPageScope.contentPadding`, which each row says with `Modifier.scrollPadding`. The room stood
  outside the list's own scroll, and the focus went behind the bar. The content's receiver is a `LazyPageScope`, a
  `LazyListScope`: a call is as it was, and code built for iOS or the web against the library before is built again.
- The handle of a resizable `PantrixListDetailScaffold`, `PantrixSupportingPaneScaffold` and `PantrixTwoPane` leaves a
  touch on its strip to the pane under it, where the strip is wider than the gap: on a phone a tap at a pane's edge
  beside the handle reaches the pane, where the handle took it, and a drag along the split still moves the handle,
  over a pane that scrolls the same way too.
- `PantrixTextField`, `PantrixFilledTextField`, `PantrixAutoResizeTextField`, `PantrixFilledAutoResizeTextField`,
  `PantrixSecureTextField` and `PantrixFilledSecureTextField` of a `TextFieldState` give a field of one line
  `ImeAction.Done` where it has an `onKeyboardAction` and names no action, as their overloads bound to a form do:
  the default action never reached the handler, and Enter called nothing.
- `PantrixBreadcrumb` is cut at its own end where its row gives it less than its marks between two pages, as a row's
  weighted child can be: it no longer draws over what stands beside it.
- `PantrixCodeBlock` lays a tab out as wide as four spaces on the desktop, on iOS and on the web, where it was as wide
  as one: code indented with tabs no longer stands flat against the side. Android lays a tab out at its own stops, as
  before.

- `PantrixCommandPalette`'s search field is named to a screen reader by the words it shows while empty, the theme's
  "Search commands" or the palette's `placeholder`, where it had no name and the diagnostics reported it as
  `MissingName`.

#### Foundation

`com.pantrixui:foundation`

- `systemPantrixLocale()` on iOS gives the language the iPhone prefers first, and its region setting: an app whose
  bundle declares no languages, as one whose words are in Kotlin, was given its development language there, English
  on a Turkish iPhone.
- The diagnostics report a blank name (`PantrixCheck.MissingName`, and `Modifier.checkName`) once it has stayed blank
  for a second and a half, as a tag two nodes carry: a name that comes a moment late, as an app's own words read from
  its resources do in a browser, is no longer reported while they load.

#### Testing

`com.pantrixui:testing`

- `PantrixTestTheme` given a `window` stands over the whole room the test draws in: a `PantrixDialog` or a
  `PantrixSheet` drawn alone in it, over a screen of no size, is drawn whole and its buttons can be pressed, where it
  was measured as nothing.

## [0.1.1] - 2026-11-02

0.1.1 fixes what was found after 0.1.0: the iOS klibs no longer bind UIKit's classes, one of which kept the shared iOS
code from being commonized with Xcode 27.2; on the web the page's `<html lang>` says the language of the app's
outermost theme; and the klibs name their source files relative to the repository's root, where they carried the
paths of the machine that built them into an app. The public API is unchanged. A new part of the web compatibility
guide says why Safari 27.2 leaves a Wasm build of Compose blank, and how a page's loader gives WebKit the JavaScript
build instead.

### Fixed

#### Foundation

`com.pantrixui:foundation`

- The iOS klibs hold no classes of UIKit's, such as `UIHinge`, in `com.pantrixui.foundation.adaptive.uikit`: that
  package binds the library's own reading of the fold and the vertical bar alone. It bound each class of UIKit that
  Kotlin/Native's bindings lack as well, and with Xcode 27.2 one of them named a type they lack, so the shared iOS code
  could not be commonized.
- On the web the outermost `PantrixTheme` writes its `locale`'s language into the page's `<html lang>`, and follows it
  as the app changes its language: a screen reader read the page in the language the page was opened in, and the
  browser offered to translate from it. A theme inside it changes nothing, and the page's own `lang` comes back once
  the theme leaves.

### Security

- The library's klibs, which an app's build for the web and for iOS reads, name each source file relative to the
  repository's root: they held the full path it had on the machine that built them, with that user's name and folders,
  and an app built for the web carried those paths in its Wasm. `foundation`, `components`, `annotations`, `testing`
  and `material3`.

## [0.1.0] - 2026-11-01

0.1.0, Pantrix UI's first version after six previews. Before it, the faults a user of the previews would meet were
looked through and fixed: a link nothing can open, a refresh that fails and an edge of no width no longer reach the
app; a coloured bar's tabs and buttons read on it; searches compare letters as the theme's language writes them; and
a pointer over a control shows what a click would press. Two names change before anything is built on them:
`DividerAlign`'s values, and what `PantrixTooltip`'s `modifier` is applied to. Its packages are still on GitHub
Packages alone, which asks for a token; Maven Central comes later.

### Changed

#### Components

`com.pantrixui:components`

- **Breaking:** `DividerAlign`'s values are `Start`, `Center` and `End`, as the library's other enums are written: they
  were `START`, `CENTER` and `END`.
- **Breaking:** `PantrixTooltip`'s `modifier` is applied to the control's place, so that an alignment or a weight
  places the control and the label goes with it: it used to be applied to the label.
- A control a press can choose lays a faint cover of its own colour on itself while a pointer is over it, as a menu's
  rows and a calendar's days did, so that a mouse shows what a click would press: `PantrixButton`, `PantrixIconButton`,
  `PantrixChip`, `PantrixSegmentButton`, `PantrixTabs`, a `PantrixCard` with an `onClick`, `PantrixCheckbox`,
  `PantrixRadioButton`, `PantrixSwitchButton`, `PantrixPagination`, the navigation bar's and rail's destinations, a
  chart's legend, a snackbar's buttons, and the buttons inside the text, date, time and secure fields and the elastic
  date picker.
- `PantrixSelect`, `PantrixMultiSelect` and `PantrixJsonView` compare letters as the theme's language writes them
  small: in Turkish "i" finds "İzmir" and not "Isparta", and "ı" finds "Isparta". `jsonViewSearchPaths` takes the
  `language` to search in.
- `PantrixTimePicker`'s column of hours starts at `minTime`'s hour by a clock of 24 hours where `maxTime` comes before
  `minTime`, so that a night's hours stand together: 22, 23, 00 and on.

### Fixed

#### Foundation

`com.pantrixui:foundation`

- `Modifier.focusRing` given a width of nothing draws no ring: Compose drew it a hairline wide.

#### Components

`com.pantrixui:components`

- `PantrixLink(url)` lets go of an address nothing on the device can open, as Compose does for a text's links: it used
  to stop the app.
- `PantrixElasticDatePicker`'s Refresh button stops spinning where its `onRefresh` throws: the error used to stop the
  app.
- An edge, a ring or a line whose style gives it no width is not drawn: `PantrixChip`, `PantrixAlert`, `PantrixTag`,
  `PantrixFileItem`, `PantrixFileDrop`, `PantrixTextField`, `PantrixFilledTextField`, `PantrixRadioButton`,
  `PantrixCheckbox`, `PantrixSidebar`'s guide, `PantrixButtonGroup`'s divider and a select's marked row drew one a
  hairline wide.
- On a fill that says what is written on it, a top bar of the brand's colour, `PantrixTabs`' selected tab and its line,
  `ButtonVariant.Outline` and `ButtonVariant.Text` buttons and an icon button with no fill of its own are written as
  the fill says, and so is a focus ring there: they were drawn in the theme's `primary`, which could hardly be told
  from the fill.

## [0.1.0-alpha06] - 2026-11-01

The sixth preview of 0.1.0, for coding assistants and the tools built on them: the MCP server searches in Turkish
too, puts first what holds the most of a query's words, and gives the answers of eight of its tools as data.

### Added

#### Tooling

`com.pantrixui:mcp`

- The MCP server's tools search in Turkish too, and take a `language`, `en` or `tr`, that picks the language their
  answer gives the components, the pages, the guides, the examples, the declarations and the icons in: `search_components` finds
  `PantrixSnackbarHost` by "bildirim", and `PantrixDatePicker` by "tarih seçici" or "tarih secici".
- Eight of the MCP server's tools, `search_components`, `get_component_metadata`, `search_api`, `get_api`,
  `search_icons`, `search_documentation`, `list_examples` and `get_example`, give their answer as data too, in the
  call's structured content, whose shape their output schema says: for a program that builds a page of its own from it.
- The documents for coding assistants have the library as data in Turkish, `tr/pantrix-ui.json`, and the modules' API
  in Turkish, `tr/api/<module>.md`, with every component's description and keywords and every icon's description in
  Turkish.

### Changed

#### Tooling

`com.pantrixui:mcp`

- The MCP server's searches put first what holds the most of a query's words and a keyword the query names:
  "a comment box with several lines" brings `PantrixTextArea` first, where `PantrixLineChart` used to come first.

### Fixed

#### Tooling

`com.pantrixui:mcp`

- `search_icons` says once that an icon is mirrored in a language read from right to left: it used to say it twice.

## [0.1.0-alpha05] - 2026-10-31

The fifth preview of 0.1.0: overlays that open on iOS right after a foldable has been opened or closed, a guide
to a web app that opens in every browser, and the web demo with a JavaScript build for a browser that cannot run Wasm.

### Fixed

#### Components

`com.pantrixui:components`

- `PantrixModal`, `PantrixDialog`, `PantrixSheet` and `PantrixCommandPalette` opened on iOS right after the window has
  changed size, as a foldable's does when it is opened or closed, fill the window and draw their scrim: they used to
  stop the app with "Size(2147483647 x 2147483647) is out of range".

## [0.1.0-alpha04] - 2026-10-31

The fourth preview of 0.1.0: fallback fonts on the web, so that a browser fetches no font from Google for the
marks of a Mac's keys, and the Claude Code plugin with the MCP server at Pantrix UI's own site.

### Added

#### Foundation

`com.pantrixui:foundation`

- **Fallback fonts:** `PantrixTypeface(fonts, fallbacks)` gives the fonts a browser draws a character in that none of
  the typeface's has. They are read with the typeface and `areTypefacesLoaded` waits for them, so that Compose for Web
  fetches no Noto font from Google's servers for such a character: every visitor's browser asked Google for it, an
  offline page left it blank, and a content security policy had to let Google in.
- **Pantrix Symbols:** `PantrixTypeface.Default` falls back on Pantrix Symbols, 3 KB cut from Noto's fonts, for the
  marks a `PantrixShortcut` is written in on Apple's systems (`⌘ ⇧ ⌥ ⌫ ⌦ ⇥ ⇞ ⇟ ⎋`), which a browser fetched from
  Google until now. Its licence, the SIL Open Font License 1.1, travels with it in the library's resources.

### Changed

#### Tooling

`com.pantrixui:mcp`

- The package repository's Claude Code plugin `pantrix-ui` brings the MCP server too, at the address Pantrix UI's site
  serves it at, `https://pantrixui.com/mcp`: an assistant that installs it needs neither Java nor the jar.

### Fixed

#### Tooling

`com.pantrixui:mcp`

- The MCP server's jar leaves when its input ends, also when it ends right after the last message, as
  `printf … | java -jar` sends it: it used to keep running.

## [0.1.0-alpha03] - 2026-10-30

The third preview of 0.1.0, for coding assistants: the MCP server over HTTP, for a site that serves it, and the
server's jar, the skill and `llms.txt` with each release.

### Added

#### Tooling

`com.pantrixui:mcp`

- `PantrixMcp.http()` gives the MCP server over Streamable HTTP, bound to no web framework, for a site that serves it
  at an address of its own: an assistant is then given the address, and needs neither Java nor the jar.
- Each release carries the MCP server's jar and the skill `pantrix-ui` as files of their own, the web demo's pages
  serve `llms.txt` and the documents it leads to, and the package repository is a Claude Code plugin marketplace whose
  plugin `pantrix-ui` brings the skill.

### Changed

#### Tooling

`com.pantrixui:mcp`

- `com.pantrixui:mcp` gives a build that depends on it MCP's Kotlin SDK too, since `PantrixMcp.server()` returns the
  SDK's `Server`.

## [0.1.0-alpha02] - 2026-10-30

The second preview of 0.1.0, with one change: a page takes the whole width of a wide window by default.

### Changed

#### Components

`com.pantrixui:components`

- `PantrixPageScaffold` and `PantrixLazyPageScaffold` take the page's whole width by default (`width = PageWidth.Full`),
  so a wide window no longer leaves the room past 1040dp empty; `PageWidth.Content` keeps a page that is read to the
  theme's content width.

## [0.1.0-alpha01] - 2026-10-29

The first preview of 0.1.0, the library's first version: an alpha, whose API may still change before 0.1.0. It is
built with Kotlin 2.4.21 and Compose Multiplatform 1.12.2.

Its targets:

- Android, API 30 and newer;
- iOS: devices, and the simulator on Apple silicon;
- the JVM;
- JS and Wasm.

It carries the following, each module under the name it is published as.

### Added

#### Foundation

`com.pantrixui:foundation`

- **Theme:** `PantrixTheme`, a brand's look in one `DesignPreset`, themes nested inside each other, a preset's
  colours for the dark the app's reader chose (`rememberPantrixColors(preset, darkTheme)`), and the system's bars,
  keyboard and controls on Android and iOS following the theme rather than the system's dark mode
  (`followSystemBars`).
- **Tokens:**
  - colour roles, the palette and content colour;
  - the type scale, typefaces, a typeface for code (`rememberPantrixTypography(typeface, codeTypeface)`) and a gate
    that waits for fonts on the web, given them one by one or as a list;
  - spacing, shapes, elevation, density, and component styles per platform;
  - motion that follows the system's reduced motion.
- **Accessibility:** focus rings, touch targets, modal layers, keeping a focused field clear of bars, and each
  platform's conventions.
- **Adaptive layout:**
  - window size classes, breakpoints, page margins, layout columns and a maximum content width;
  - foldable postures on Android and iOS, and overlays that keep to one side of a fold;
  - the vertical bar iOS shows on a foldable iPhone's cover screen.
- **Localisation:** Turkish, English and Arabic strings, right-to-left layout, the day a week starts on, numbers in
  each language's digits, and alphabetical order by language.
- **Platform services:** haptics, the clipboard, picking, dropping and saving files (`FileSaver`), keyboard shortcuts,
  putting the keyboard away with a tap outside a field (`Modifier.clearFocusOnTap`), resize pointers, system settings,
  the window's title after the screen shown, and dates and times without a date library.
- **For tests and products:** automation tags (`TestScope`, `pantrixTestTagOf` for the tag a test looks for, and
  `Modifier.pantrixAutomationRoot` for the tags in a window of the app's own to reach Android's automation), a screen's
  clock, file picker and file saver that a test or a preview gives (`LocalPantrixClock`, `LocalFilePicker`,
  `LocalFileSaver`), and UI events for analytics, which carry each component's tag even in a build that keeps its tags
  out of the semantics tree (`TestTagPolicy.Off`).
- **Diagnostics:** checks a running screen is put to while its theme is given `diagnostics`: one tag on two nodes,
  colours that do not read, a squeezed touch target, a blank name, a language without strings of its own and a
  shadowed shortcut. Their findings go to the log or are kept for a test, and `contrastRatio` measures two colours as
  WCAG 2.2 does.

#### Components

`com.pantrixui:components`

100 components, each named `Pantrix…`:

- **Elements:**
  - text, icons and images;
  - buttons, icon buttons, button groups, segment buttons whose labels may be set in a type of their own, links,
    underlined always or under a pointer (`LinkUnderline`), and chips;
  - badges, avatars, dividers, skeletons and spinners;
  - checkboxes, radio buttons and radio groups, and switches, whose label may be set in a type of its own, each
    with its control before its label or at the end of the row (`ControlPosition`);
  - a file drop zone and its file rows;
  - a scroll bar for a screen's own content: a column that scrolls with it (`Modifier.pantrixVerticalScroll`) and a
    lazy list (`Modifier.pantrixScrollBar`).
- **Inputs:** text fields, filled and secure, whose boxes of several lines show how far their text is scrolled, fields
  that grow with their text, and text areas, outlined and filled, with a handle that resizes them, a limit their text
  may pass (`TextLimit`) and a submit on Ctrl or Cmd and Enter.
- **Date and time:** a date picker, a time picker, masked date and time fields, and an elastic date picker for ranges.
- **Containers:** a surface, a card whose body fills the height it is given, its actions at the foot, an accordion, an
  alert whose message may hold code and links, in a type of its own where an app gives one, with an edge in a colour of
  its own and its room across apart from its room up and down, tabs, a top bar with its back button, a scaffold, a page
  inside it with its bar or heading, its actions laid out by the room and a list's form, and a screen outside it with a
  showcase beside its form, the form alone in a narrow room, with the adaptive list-detail, supporting-pane, tabletop
  and two-pane layouts.
- **Navigation:** a breadcrumb, which may sit as low as a line of text, a navigation bar, a navigation rail and a
  sidebar whose groups may carry a title, its rows and titles set in a type of their own, with a scroll bar where its
  rows do not fit.
- **Overlays:** a modal layer of the app's own (`PantrixModal`), a dialog, a sheet along the bottom, the end or the
  start edge, a popover, a menu with a check on the row chosen and a second line under a row's label in a type of its
  own, a tooltip, a snackbar, a select, a multi-select, a command palette whose commands may carry a second line, and
  an inspector that shows over an app what its theme's diagnostics have found.
- **Data:** list rows with a title, the lines over and under it, what leads and ends them, a chevron and a line under
  them (`PantrixListItem`), a data table, a tree view, a carousel, a code block with tabs at its header's start, its own
  type and a height a row can ask of it before its lines are built, a JSON view, tags in a type of their own where an
  app gives one, and pagination with its page jump and page size.
- **Charts:**
  - line, area, range, bar, waterfall and candlestick charts, and a chart that combines their series;
  - pie and polar charts, a gauge, a progress circle, a meter group, a status tracker and a sparkline;
  - scatter and radar charts, a heatmap and a treemap;
  - funnel, Sankey and Gantt charts.

  They come with zoom, a navigator and export to PNG, SVG and PDF.
- **Forms:** `FormState` and its fields, with their rules, their errors and the submission. The text fields, the
  text areas, the checkbox, the radio group, the switch, the selects and the date and time fields bind to a field
  directly.

#### Annotations

`com.pantrixui:annotations`

- `@PantrixComponent` and `@PantrixExample`, which describe each component for tooling: its name, group, description
  and keywords, and its short examples. `@PantrixComponentPart` marks a part of a component.

#### Material 3

`com.pantrixui:material3`

- A bridge between Pantrix's theme and Material 3's, both ways: `PantrixThemeFromMaterial` gives Pantrix's components
  inside a Material theme its colours, type and shapes, and the system's bars its dark unless it is told
  `followSystemBars = false`, and `MaterialThemeFromPantrix` gives Material's components inside a Pantrix theme
  Pantrix's. `toPantrixColors`, `toColorScheme`, `toPantrixTypography`, `toMaterialTypography`, `toPantrixShapes`
  and `toMaterialShapes` convert one theme's values to the other's, and `PantrixContentFromMaterial` and
  `MaterialContentFromPantrix` carry one system's content colour and text style to the other's components on a mixed
  screen. It is built against Material 3 1.9.0, and an app's newer Material 3 is the one it gets.

#### Testing

`com.pantrixui:testing`

- For an app's tests on every target: finding a component by its tag (`onPantrixNode`, `hasPantrixTag`, `pantrixTags`),
  a theme of fixed defaults (`PantrixTestTheme`, `onEachPlatform`), doubles of the clipboard, the file picker and the
  file saver, analytics, haptics and the clock, and assertions of the diagnostics' findings, names, touch targets,
  shortcuts and text. On Android it brings the activity a Compose test starts.

#### Tooling

`com.pantrixui:detekt-rules`, `com.pantrixui:mcp`

- detekt rules for an app built on the library: layout that follows the reading direction (`FixedSideLayout`),
  pictures that say what they show (`ImageWithoutDescription`) and controls with a `tagKey` (`UntaggedControl`), on
  by default. The library's own conventions come as further rules an app can turn on.
- `com.pantrixui:mcp`, for coding assistants: the library's documents, written from its sources (`llms.txt`,
  `llms-full.txt`, a page for each page of the demo, each module's API, the guides for apps, and `pantrix-ui.json` with
  its schema), the demo's pages, the guides and the changelog in Turkish too, the skill `pantrix-ui`, and an MCP server
  that answers from them with twelve tools, nine resources and three prompts. Its jar with the classifier `all` runs the
  server by itself and carries the licences of what it bundles.
