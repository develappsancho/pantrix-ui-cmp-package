Türkçesi: [RELEASE_NOTES.tr.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/1.0.0/RELEASE_NOTES.tr.md)

Pantrix UI 1.0.0, released on 2026-12-23. It is built from the commit `3a3cef7b1eec`, with Kotlin 2.5.0 and Compose Multiplatform 1.13.0.

1.0.0 is Pantrix UI's first stable version: 108 components for Android, iOS, the desktop and the web, built on Compose Foundation with no Material in them. From here on an app that compiles with one version of 1.x compiles with every later one as it is ([CONTRIBUTING.md](./CONTRIBUTING.md#compatibility)). So what was still to change in the API changes here, all at once: the words of a language pack, the charts' stacking, direction and names, one order of parameters in every chart, one badge for tabs and navigation, and what was deprecated or hidden goes. Each is marked **Breaking** below with what takes its place, and an app coming from 0.4.0 changes only the calls named there. It adds which labels a navigation bar or rail writes, a rail's footer and alignment, slots on a tab, a graph that moves with two fingers and the order a chart's labels are written in; the arrow keys walk the navigation, and dense charts draw several times faster.

## Packages

| Package | Changed since v0.4.0 | Public API | JVM jar |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 41 files, 7 commits | 1,895 declarations: 266 added, 3 changed, 227 removed | 946.9 KB, 20.3 KB more |
| `com.pantrixui:components` | 465 files, 8 commits | 4,844 declarations: 106 added, 37 changed, 113 removed | 8.7 MB, 243.7 KB more |
| `com.pantrixui:detekt-rules` | 13 files, 3 commits | not tracked | 102.6 KB, 4.9 KB more |
| `com.pantrixui:mcp` | 11 files, 2 commits | not tracked | 6.7 MB, 67.1 KB more |
| `com.pantrixui:annotations` | none | 13 declarations, none changed | 3.8 KB, unchanged |
| `com.pantrixui:material3` | 1 file, 1 commit | 21 declarations, none changed | 22.8 KB, unchanged |
| `com.pantrixui:testing` | none | 91 declarations, none changed | 50.0 KB, unchanged |

A module of the JVM alone keeps no ABI dump, so its public API is not counted.

## Getting the packages

The packages are on GitHub Packages, in the repository they are distributed from, <https://github.com/develappsancho/pantrix-ui-cmp-package>. GitHub asks for a token to read them even there: a classic personal access token that may read packages (`read:packages`), given as the Gradle properties `GitHubPackagesUsername` and `GitHubPackagesPassword`, in `~/.gradle/gradle.properties`. A project's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/develappsancho/pantrix-ui-cmp-package")
            credentials(PasswordCredentials::class)
        }
        google()
        mavenCentral()
    }
}
```

Built from the library's own repository, `./gradlew clean publishToMavenLocal` puts them in the local Maven repository instead, and a project names it in place of GitHub Packages:

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenLocal()
        google()
        mavenCentral()
    }
}
```

And a module's dependency:

```kotlin
dependencies {
    implementation("com.pantrixui:components:1.0.0")
}
```

## For coding assistants

The library's documents for coding assistants, written from its sources, come with each release in its version: the MCP server that answers from them, the skill `pantrix-ui` and `llms.txt`.

| What | How it is given |
| :--- | :--- |
| The MCP server, `mcp-1.0.0-all.jar`, attached to this release and in `~/.m2/repository/com/pantrixui/mcp/1.0.0/` after a local publish; it runs on JDK 17 or newer | `claude mcp add pantrix-ui -- java -jar <path>/mcp-1.0.0-all.jar`, or the same command in a client's `mcpServers` |
| The MCP server that Pantrix UI's site serves at <https://pantrixui.com/mcp>, of the release the site is built with | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp`, or `"type": "http"` and its `"url"` in a client's `mcpServers` |
| The skill `pantrix-ui`, `pantrix-ui-skill-1.0.0.zip`, attached to this release | Unzipped into `.claude/skills/` in an app's repository, where the team gets it through git |
| Claude Code's plugin `pantrix-ui`, which brings the skill and the server on the site | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, then `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` and the documents it leads to, beside the web demo | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>, for an assistant that reads neither skills nor MCP |

## Foundation

`com.pantrixui:foundation`

### Added

- `ShapeRole.ExtraLarge`, the step of a component's shape that `PantrixShapes.xl` had no name for.
- `PantrixStrings.minusSign`, what a pack writes before a quantity below nought: `-` unless given.
- `PantrixIcons.Home`, `Bell` and `Grid`; nine icons drawn filled for the destination an app is at, `HomeFilled`, `BellFilled`, `GridFilled`, `InboxFilled`, `StarFilled`, `FolderFilled`, `PersonFilled`, `CalendarFilled` and `SettingsFilled`; and `PantrixIcons.all`, the whole set in a list.
- `PantrixOpacity`, the shares of a colour the components lay over and under themselves, `Hover`, `Press`, `LineOnFill` and three more, for a control of an app's own.
- `ComponentTokenOverrides` takes what a brand turns on or off, `flags`, and the times it sets, `millis`: `"switch.thumbAlwaysLight"`, `"tooltip.pointerRestMillis"`.
- `PantrixTimePoint.parseDateMath` reads a moment written with no offset from UTC, and a day alone, on the clock its `offsetAt` tells: the device's unless given.
- `PantrixStrings` has `named`, `valueRange` and `sentenceSeparator`, the words a chart joins what it tells a screen reader with.

### Changed

- **Breaking:** a pack of `PantrixStrings` is made from another by the words that change alone, `PantrixStrings.English.copy { close = "Schließen" }`, in place of `copy(close = "Schließen")`, and its constructor is no longer public. Words are read as they were, `PantrixTheme.strings.close`, and a word added in a later version breaks no pack.

### Fixed

- `PantrixStrings.Arabic` writes a quantity below nought with the mark that keeps its minus before the digits where the words around it run the other way, as Unicode's data of the language has it.
- Android's reduced motion, high contrast text and colour correction are followed as the user turns them on or off while the app runs; they were read once.
- `PantrixColors.contentColorFor` answers `textInverse` for `onSurface` used as a fill, so that a surface filled with it writes in a colour that reads there.
- The diagnostics no longer report a control as a small touch target while its window has no size, as a browser's tab opened behind another has none.
- In a browser a typeface's file is read once, however many weights are drawn from it, and its weights come together: an app that does not wait for its typeface is laid out again once, not several times.

### Public API

Changed in `com.pantrixui:foundation`, so code built against the version before is built again, and a call may change:

- `ComponentTokenOverrides(…)`
- `PantrixStrings.copy(…)`
- `PantrixTimePoint.Companion.parseDateMath(…)`

Removed from `com.pantrixui:foundation`, which breaks a call that used them:

- `constructor(String, String, String, String, … 226 parameters) in PantrixStrings`
- `final fun component1(): String in PantrixStrings`
- `final fun component10(): String in PantrixStrings`
- `final fun component100(): String in PantrixStrings`
- `final fun component101(): List<String> in PantrixStrings`
- `final fun component102(): List<String> in PantrixStrings`
- `final fun component103(): List<String> in PantrixStrings`
- `final fun component104(): String in PantrixStrings`
- `final fun component105(): String in PantrixStrings`
- `final fun component106(): String in PantrixStrings`
- `final fun component107(): String in PantrixStrings`
- `final fun component108(): String in PantrixStrings`
- `final fun component109(): String in PantrixStrings`
- `final fun component11(): String in PantrixStrings`
- `final fun component110(): String in PantrixStrings`
- `final fun component111(): String in PantrixStrings`
- `final fun component112(): String in PantrixStrings`
- `final fun component113(): String in PantrixStrings`
- `final fun component114(): String in PantrixStrings`
- `final fun component115(): String in PantrixStrings`
- `final fun component116(): String in PantrixStrings`
- `final fun component117(): String in PantrixStrings`
- `final fun component118(): PantrixTimeWords in PantrixStrings`
- `final fun component119(): String in PantrixStrings`
- `final fun component12(): String in PantrixStrings`
- `final fun component120(): String in PantrixStrings`
- `final fun component121(): String in PantrixStrings`
- `final fun component122(): String in PantrixStrings`
- `final fun component123(): String in PantrixStrings`
- `final fun component124(): String in PantrixStrings`
- `final fun component125(): String in PantrixStrings`
- `final fun component126(): String in PantrixStrings`
- `final fun component127(): String in PantrixStrings`
- `final fun component128(): String in PantrixStrings`
- `final fun component129(): String in PantrixStrings`
- `final fun component13(): String in PantrixStrings`
- `final fun component130(): String in PantrixStrings`
- `final fun component131(): String in PantrixStrings`
- `final fun component132(): String in PantrixStrings`
- `final fun component133(): String in PantrixStrings`
- `final fun component134(): String in PantrixStrings`
- `final fun component135(): String in PantrixStrings`
- `final fun component136(): String in PantrixStrings`
- `final fun component137(): String in PantrixStrings`
- `final fun component138(): String in PantrixStrings`
- `final fun component139(): String in PantrixStrings`
- `final fun component14(): String in PantrixStrings`
- `final fun component140(): String in PantrixStrings`
- `final fun component141(): String in PantrixStrings`
- `final fun component142(): String in PantrixStrings`
- and 177 more

<details>
<summary>266 declarations added to `com.pantrixui:foundation`</summary>

- `enum entry ExtraLarge in ShapeRole`
- `final class Words in PantrixStrings`
- `final fun com_pantrixui_foundation_l10n_PantrixStrings_Words$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_opacity_PantrixOpacity$stableprop_getter(): Int`
- `final fun flag(String): Boolean? in ComponentTokenOverrides`
- `final fun millis(String): Int? in ComponentTokenOverrides`
- `final fun named(String, String): String in PantrixStrings`
- `final fun valueRange(String, String): String in PantrixStrings`
- `final object PantrixOpacity`
- `final val Bell in PantrixIcons`
- `final val BellFilled in PantrixIcons`
- `final val CalendarFilled in PantrixIcons`
- `final val DisabledOnFill in PantrixOpacity`
- `final val FolderFilled in PantrixIcons`
- `final val Grid in PantrixIcons`
- `final val GridFilled in PantrixIcons`
- `final val Home in PantrixIcons`
- `final val HomeFilled in PantrixIcons`
- `final val Hover in PantrixOpacity`
- `final val InboxFilled in PantrixIcons`
- `final val LineOnFill in PantrixOpacity`
- `final val PersonFilled in PantrixIcons`
- `final val Press in PantrixOpacity`
- `final val QuietOnFill in PantrixOpacity`
- `final val SettingsFilled in PantrixIcons`
- `final val StarFilled in PantrixIcons`
- `final val SwitchOff in PantrixOpacity`
- `final val all in PantrixIcons`
- `final val com_pantrixui_foundation_l10n_PantrixStrings_Words$stableprop`
- `final val com_pantrixui_foundation_token_opacity_PantrixOpacity$stableprop`
- `final val flags in ComponentTokenOverrides`
- `final val millis in ComponentTokenOverrides`
- `final val minusSign in PantrixStrings`
- `final val namedTemplate in PantrixStrings`
- `final val sentenceSeparator in PantrixStrings`
- `final val valueRangeTemplate in PantrixStrings`
- `final var absoluteTime in PantrixStrings.Words`
- `final var am in PantrixStrings.Words`
- `final var apply in PantrixStrings.Words`
- `final var autoRefresh in PantrixStrings.Words`
- `final var back in PantrixStrings.Words`
- `final var billionsTemplate in PantrixStrings.Words`
- `final var breadcrumb in PantrixStrings.Words`
- `final var bytesTemplate in PantrixStrings.Words`
- `final var cancel in PantrixStrings.Words`
- `final var caretDown in PantrixStrings.Words`
- `final var caretLeft in PantrixStrings.Words`
- `final var caretRight in PantrixStrings.Words`
- `final var caretUp in PantrixStrings.Words`
- `final var characterCountTemplate in PantrixStrings.Words`
- and 216 more

</details>

## Components

`com.pantrixui:components`

### Added

- `NavigationLabels`, which destinations of a `PantrixNavigationBar` or a `PantrixNavigationRail` write their label: every one, the one the app is at alone, or none.
- `PantrixNavigationRail` takes a `footer` at its bottom, and an `alignment` that puts its destinations at the top, in the middle or at the bottom of the room between the header and the footer.
- The arrow keys take the focus from one destination to the next in a `PantrixNavigationBar`, a `PantrixNavigationRail` and a `PantrixSidebar`, and in what a section of its rail opens, without choosing it.
- `TabItem` takes a `leading` and a `trailing` slot, as `SegmentOption` does: a word or a `PantrixTag` beside a tab's label.
- `expandedTitleStyle` of `PantrixTopBar`, the type the large title of a collapsing bar is set in.
- `PantrixText` on one line is cut in its middle and at its start on every platform where its `overflow` is `TextOverflow.MiddleEllipsis` or `TextOverflow.StartEllipsis`: Compose does it on Android alone.
- `pantrixTextLinkStyles`, `PantrixLink`'s look for a link inside a text of an app's own.
- `content` of `PopoverColors`, `DialogColors` and `SheetColors`, the colour what they hold is written in.
- `passesPresses` of `PantrixPopover`: a press outside it closes it and is what it lands on's too, so that one press goes from one popover to the next.
- `panning` of `PantrixGraph`: with `GraphPanning.TwoFingers` one finger on a graph scrolls the page it stands in, and two move the graph.
- A tooltip names the button that copies in a `PantrixCodeBlock` and a `PantrixJsonView`.
- Where there is a pointer, a scroll bar stands under the names a `PantrixDataTable`'s list is ordered by, while they do not fit.
- `ChartDataLabels` takes a `priority`: which values have their labels first where a chart has no room for all of them, in order, the largest or the latest (`ChartDataLabelPriority`).
- The place the arrow keys go to in a chart is said to a screen reader, and a chart that is looked at closer says which part of it is in view.

### Changed

- **Breaking:** `PantrixBarChart` and `PantrixAreaChart` are stacked by `stacking` alone: `ChartStacking.Normal` in place of `stacked = true`, `ChartStacking.Percent` for shares, and `null`, unless told, for none.
- **Breaking:** `PantrixBarChart`, `PantrixRangeChart` and `PantrixWaterfallChart` take the `orientation` that `PantrixChart` takes, `ChartOrientation.Horizontal` in place of `horizontal = true`. `PantrixFunnelChart` takes Compose's, `Orientation.Horizontal`.
- **Breaking:** `ItemBadge` is the badge of a `TabItem`, a `NavigationItem` and a `SidebarItem`, in place of `TabBadge` and `NavigationBadge`, with the same fields.
- **Breaking:** `PantrixScatterChart` is told of its bubbles by `sizes`, a `BubbleSizes` with a `title`, a `format` and a `max`, in place of the `ChartAxis` of `sizeAxis`.
- **Breaking:** `SankeyAlign.Start` and `SankeyAlign.End` are the names of `Left` and `Right`, which a language read from the right turned round.
- **Breaking:** what several charts take has a name of its own and not one chart's: `RadialGrid` for `RadarGrid`, `ChartColorScale` and `ChartColorBand` for `HeatmapScale` and `HeatmapBand`, in `chart.common`, and `ChartDecimationAlgorithm` for `DecimationAlgorithm`.
- **Breaking:** every chart takes its parameters in one order, and the two trees their `trailing` and `rowAction` before their `style`. A call that names its arguments is as it was; one that gives them by position to `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart`, `PantrixPolarChart`, `PantrixHeatmap`, `PantrixTreemap`, `PantrixFunnelChart`, `PantrixSankeyChart`, `PantrixGanttChart`, `PantrixGauge`, `PantrixMeterGroup`, `PantrixStatusTracker` or `PantrixSparkline` names them.
- **Breaking:** `title` comes after `modifier` in `PantrixDialog` and `PantrixSheet`, as an optional parameter does.
- **Breaking:** `PantrixNavigationBar` takes `labels`, `NavigationLabels.Always` or `NavigationLabels.Never`, in place of `showLabels`.
- **Breaking:** `PantrixProgressCircle` and `ProgressCircleStyle` are in `com.pantrixui.components.elements.progresscircle`, beside the spinner; only the import changes.
- **Breaking:** the tooltips of a `PantrixSidebar`'s rail are tagged inside the sidebar's own tag, as its rows are: `Sidebar_<tagKey>.Tooltip_<item's key>` in place of `Tooltip_<item's key>`, which two rails with one item shared.
- `PantrixPopover`, `PantrixMenu` and the lists of the selects and of the date and time fields ask to close once what they stand beside has been scrolled out of view, where a press outside closes them too.
- A text given no style in a `PantrixCard`, a `PantrixDialog` or a `PantrixPopover` is set in the theme's `body`, in place of its `label`, and the lines of a `PantrixCardSkeleton` are as tall. A text is made as it was by a style of its own, or for all of a card by `ProvidePantrixTextStyle(PantrixTheme.typography.label)`. A popover's title, as large as that, is in the semi-bold weight.
- The cards of a `PantrixGraph` are fitted over its own zoom buttons and can be moved out from under them, and by touch the buttons stand closer together.
- The words of a `PantrixElasticDatePicker` follow the clock while its screen is open, "~ 15 minutes ago", and an end's panel opens on the side of the field that has room for its calendar, so that it does not change sides from tab to tab.
- What stands in a `PantrixCard` filled with a colour no role has is written in `textPrimary`, and a line in it is drawn as the card's own edge is.
- A top-level row of a `PantrixSidebar` without an icon stands on the rail as the first letter of its label, in place of a chevron.
- `annotation` in the colours of a code block, a code editor and a diff is the theme's `textSecondary` unless given, in place of its danger role, which marks an error on the same lines.
- `SheetStyle.margin`, the strip of scrim a tap closes a sheet by, is no longer made smaller by a denser theme: it stays as large as the platform's touch target.
- `PantrixSkeletonText` asks for one line at least, and throws an `IllegalArgumentException` for none: it drew nothing and still said that something loads.
- A `PantrixSankeyChart` stands each node level with what it is tied to, and a flow that goes past a column passes beside the column's nodes, not behind them.
- A chart of tens of thousands of places draws its lines, areas, bands, bars and candles several times faster, and the fill under a line keeps its colours while a zoomed chart is moved along.

### Removed

- **Breaking:** the text fields on a value that took a `visualTransformation`, deprecated since 0.3.0: a text shown another way than it is held takes a `TextFieldState` and an `outputTransformation`, and a password a `PantrixSecureTextField`.
- **Breaking:** `DefaultThickness` and `DefaultStartIndent` of the dividers: a divider is `1.dp` thick with no indent unless told.
- **Breaking:** the hidden constructors and functions kept for code compiled against an earlier version. An app compiles as it did; a library built on Pantrix is compiled again, as for every version.

### Fixed

- A badge on the icon of a `PantrixIconButton`, and on a `PantrixSidebar`'s row on the rail, is drawn whole: the button's shape cut off the part that reached past it. A count too long for the rail stands nearer the icon's start rather than over the rail's edge.
- `PantrixTimePicker` with nothing chosen starts at the first hour and the first minute it takes: with a `minTime` of nine it opened on five hours before it, none of which can be chosen. The picker of a time field opens there too where the hour it is now cannot be chosen.
- The boxes of a `PantrixElasticDatePicker`'s amounts are written in the language's own digits, as the rest of it is, whichever digits are typed: in Arabic they opened with Western ones.
- A form's submit brings its first field in error into view on Android where the app is used by touch and the field takes no focus there, as a `PantrixSelect` and a `PantrixCheckbox` take none.
- Enter runs the `keyboardActions` of `PantrixTextField`, `PantrixFilledTextField` and their auto-resizing kinds on a value where the field is of one line and `keyboardOptions` names no action.
- A `PantrixTextArea` named by its `contentDescription` keeps TalkBack's steps by the line and by the page.
- On Android a `PantrixSelect` opened by the keyboard starts at its chosen option rather than at its first, and a `PantrixTimePicker` in a popover at its hour.
- An arrow key held down or pressed fast scrolls a `PantrixDataTable` and a `PantrixCodeBlock` as far as it was pressed for.
- `PantrixSheet` leaves by the edge and at the size it was last shown at, where its `edge`, `halfOpen` or `fullScreen` changes as it closes.
- `PantrixSidebar` reports the press of a rail's section to the theme's analytics as `expand` and `collapse`, as it does in the column.
- The line between the buttons of an attached `PantrixButtonGroup` with no edge is a share of what is written on their fill, rather than the border colour of the theme's grounds.
- In a calendar that takes no choice the two ends of a range are told from the days between them.
- `PantrixImage` puts the caller's `modifier` around its own tag and description, as every component does.
- `PantrixCodeEditor` brings the whole of the caret's line over the foot of the screen.
- The signs `PantrixKeycaps` writes on Apple's systems are all of one weight, in the system's own face: `⇧` was thin on iOS and in a browser. The caps of a shortcut are equally tall.
- The findings of a `PantrixDiagnosticsInspector` keep their room at the sides of their sheet, and its button stands clear of the system's vertical bar on the iPhone Duo's outer screen.
- A text field of one line stays whole in view, with its label and its help, as the keyboard comes up: the caret's line alone was kept over it.
- On Android a tab in `PantrixCodeBlock`, `PantrixCodeEditor` and `PantrixDiffView` is as wide as four spaces, as on the other platforms, and is copied as a tab.
- A mouse connected to a phone or a tablet drags the end of a `PantrixDataTable`'s header and has the scroll bars and the buttons of a `PantrixCarousel`; and, on Android, a connected keyboard scrolls the rows of a table, a code block and a diff, and a screen reader is told the keys of a `PantrixCodeEditor`.
- A `PantrixDivider` in a card on the theme's `background` is the theme's `divider`, as on its `surface`.
- On a fill of its own a searchable `PantrixSelect` shows the words of its empty search field fainter than its options.
- The focus ring of a button in a text field given a container of its own is drawn in the field's text colour.
- A second copy from the button of a `PantrixCodeBlock`, a `PantrixJsonView` or a `PantrixDiffView`, while it still says that it copied, is said to a screen reader again.
- A horizontal chart of numbers or of moments gives the column beside it the width of what is written there.
- A `PantrixSelect` asked for its width by its options counts an option's `leading` as an icon.
- The arrow keys of `PantrixTreeView` and `PantrixLazyTreeView` each take a step however fast they come: one pressed before the focus had followed the one before it went on from the row it had left.
- A `PantrixCarousel` that turns by itself goes on after a click on one of its buttons, once the mouse has gone: only the focus of a keyboard holds it.
- A value too long for a chart's tooltip is cut, and the name of its series stays beside it.
- On the outer screen of the iPhone Duo the `actions` and the `trailing` of a `PantrixPageScaffold` stand one above another in the system's vertical bar, and what it has no height for is in the page's menu: in a row they ran past the side of the screen.
- VoiceOver is given every value of a record that is one button in the list of a narrow `PantrixDataTable`, where its columns are plain text: Compose for iOS reads a button's first five texts alone.
- `PantrixDiffView` compares two long texts a little between two of the page's frames in a browser, where it held the page until the comparison was made.
- What a chart, a date field, a calendar, a drop zone, a multi-select and a diff tell a screen reader is joined with the language's own marks: Arabic lists with its own comma.
- The words outside a `PantrixPieChart` go to their new places with its slices as the values change, and do not jump there.
- A screen reader has no stop at the points of a `PantrixScatterChart` and the tasks of a `PantrixGanttChart` that are out of view.
- On the desktop and in a browser, a mouse's press on a row of `PantrixTreeView` and `PantrixLazyTreeView`, a day of a calendar and a button of `PantrixToolbar` gives it the focus, and the arrows go on from it: only the part Tab stops at took the focus before.
- After a press, the arrows and the other keys that walk a control show the focus ring where they go, in `PantrixTreeView`, `PantrixJsonView`, `PantrixToolbar`, `PantrixTabs`, `PantrixRadioGroup`, `PantrixSegmentButton`, the calendars and the clock, and the bars, the rail and the sidebar of the navigation: only Tab brought it back.
- A line chart's value labels are written on the side of the point that their own line does not run through, and not at all where it runs through both and another point stands close by.
- The names of a `PantrixGanttChart` too low for its rows are left out where they would stand on one another, the groups' names kept first.
- The names of a sankey's last two columns share the room between them in a narrow chart, instead of being written over each other.
- `PantrixFileDrop` is no longer reported by the diagnostics as hard to read while a file is dragged over it: its action, which is not seen then, was measured.

### Public API

Changed in `com.pantrixui:components`, so code built against the version before is built again, and a call may change:

- `ChartDataLabels(…)`
- `ChartDecimation(…)`
- `DialogColors(…)`
- `DialogColors.copy(…)`
- `NavigationItem(…)`
- `PantrixAreaChart(…)`
- `PantrixBarChart(…)`
- `PantrixDialog(…)`
- `PantrixFunnelChart(…)`
- `PantrixGanttChart(…)`
- `PantrixGauge(…)`
- `PantrixGraph(…)`
- `PantrixHeatmap(…)`
- `PantrixLazyTreeView(…)`
- `PantrixMeterGroup(…)`
- `PantrixNavigationBar(…)`
- `PantrixNavigationRail(…)`
- `PantrixPieChart(…)`
- `PantrixPolarChart(…)`
- `PantrixPopover(…)`
- `PantrixRadarChart(…)`
- `PantrixRangeChart(…)`
- `PantrixSankeyChart(…)`
- `PantrixScatterChart(…)`
- `PantrixSheet(…)`
- `PantrixSparkline(…)`
- `PantrixStatusTracker(…)`
- `PantrixTopBar(…)`
- `PantrixTreeView(…)`
- `PantrixTreemap(…)`
- `PantrixWaterfallChart(…)`
- `PopoverColors(…)`
- `PopoverColors.copy(…)`
- `SheetColors(…)`
- `SheetColors.copy(…)`
- `SidebarItem(…)`
- `TabItem(…)`

Removed from `com.pantrixui:components`, which breaks a call that used them:

- `constructor(#A, String, ImageVector?, Boolean, String?) in SegmentOption`
- `constructor(#A, String, ImageVector?, Boolean, String?) in SelectOption`
- `constructor(Boolean, Boolean, Function1<Double, String>?, Function3<List<ChartPoint>, Composer, Int, Unit>?) in ChartTooltip`
- `constructor(CodeTone, String?, String?) in CodeMark`
- `constructor(Color, Color, Color, Color, … 9 parameters) in JsonViewColors`
- `constructor(DiffKind, String?, String?, Int?, Int?, List<TextRange>, List<TextRange>) in DiffLine`
- `constructor(Double, Color, String) in HeatmapBand`
- `constructor(Double?, Double?, Int, Color, Color) in HeatmapScale`
- `constructor(Double?, Double?, Int, Color, Color, List<HeatmapBand>) in HeatmapScale`
- `constructor(Dp, Dp) in ProgressCircleStyle`
- `constructor(Dp, Dp, Dp, Dp, LinkUnderline?) in BreadcrumbStyle`
- `constructor(Dp, Dp, Dp, Dp, TopBarStyle?) in PageScaffoldStyle`
- `constructor(Dp, Dp, Dp, Dp, … 9 parameters) in TabsStyle`
- `constructor(ShapeSpec, Dp, Dp, Dp, Dp, Dp, Dp) in AlertStyle`
- `constructor(String, String, Dp, Float, … 13 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 14 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 15 parameters) in DataTableColumn`
- `constructor(String, String, List<TreeNode>, ImageVector?, String?, Boolean, Boolean, String?) in TreeNode`
- `constructor(String, String, String?, ImageVector?, … 10 parameters) in PantrixCommand`
- `constructor(String, String, String?, ImageVector?, … 9 parameters) in PantrixCommand`
- `constructor(String?, Int?, BadgeTone, BadgeColors?) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?) in TabBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `enum entry Circle in RadarGrid`
- `enum entry Left in SankeyAlign`
- `enum entry Lttb in DecimationAlgorithm`
- `enum entry MinMax in DecimationAlgorithm`
- `enum entry Polygon in RadarGrid`
- `enum entry Right in SankeyAlign`
- `final class HeatmapBand`
- `final class HeatmapScale`
- `final class NavigationBadge`
- `final class ProgressCircleStyle : PantrixStyle<ProgressCircleStyle>`
- `final class TabBadge`
- `final enum class DecimationAlgorithm : Enum<DecimationAlgorithm>`
- `final enum class RadarGrid : Enum<RadarGrid>`
- `final fun <#A2: Any?> text(String, String, Dp, Float, … 15 parameters): DataTableColumn<#A2> in DataTableColumn.Companion`
- `final fun <#A2: Any?> text(String, String, Dp, Float, … 16 parameters): DataTableColumn<#A2> in DataTableColumn.Companion`
- `final fun PantrixAlert(AnnotatedString, Modifier?, AlertTone?, AlertVariant?, … 13 parameters)`
- `final fun PantrixAlert(String, Modifier?, AlertTone?, AlertVariant?, … 13 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 26 parameters)`
- `final fun PantrixProgressCircle(Number, Modifier?, Number?, Color, … 10 parameters)`
- `final fun PantrixTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 30 parameters)`
- and 63 more

<details>
<summary>106 declarations added to `com.pantrixui:components`</summary>

- `constructor(Double, Color, String) in ChartColorBand`
- `constructor(Double?, Double?, Int, Color, Color, List<ChartColorBand>) in ChartColorScale`
- `constructor(Dp, Dp) in ProgressCircleStyle`
- `constructor(String?, Function1<Double, String>?, Double?) in BubbleSizes`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in ItemBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in ItemBadge`
- `enum entry Always in NavigationLabels`
- `enum entry Circle in RadialGrid`
- `enum entry End in SankeyAlign`
- `enum entry InOrder in ChartDataLabelPriority`
- `enum entry Largest in ChartDataLabelPriority`
- `enum entry Latest in ChartDataLabelPriority`
- `enum entry Lttb in ChartDecimationAlgorithm`
- `enum entry MinMax in ChartDecimationAlgorithm`
- `enum entry Never in NavigationLabels`
- `enum entry OneFinger in GraphPanning`
- `enum entry Polygon in RadialGrid`
- `enum entry Selected in NavigationLabels`
- `enum entry Start in SankeyAlign`
- `enum entry TwoFingers in GraphPanning`
- `final class BubbleSizes`
- `final class ChartColorBand`
- `final class ChartColorScale`
- `final class ItemBadge`
- `final class ProgressCircleStyle : PantrixStyle<ProgressCircleStyle>`
- `final enum class ChartDataLabelPriority : Enum<ChartDataLabelPriority>`
- `final enum class ChartDecimationAlgorithm : Enum<ChartDecimationAlgorithm>`
- `final enum class GraphPanning : Enum<GraphPanning>`
- `final enum class NavigationLabels : Enum<NavigationLabels>`
- `final enum class RadialGrid : Enum<RadialGrid>`
- `final fun PantrixProgressCircle(Number, Modifier?, Number?, Color, … 10 parameters)`
- `final fun brandOverride(ComponentTokenOverrides): ProgressCircleStyle? in ProgressCircleStyle.Companion`
- `final fun com_pantrixui_components_chart_common_ChartColorBand$stableprop_getter(): Int`
- `final fun com_pantrixui_components_chart_common_ChartColorScale$stableprop_getter(): Int`
- `final fun com_pantrixui_components_chart_scatter_BubbleSizes$stableprop_getter(): Int`
- `final fun com_pantrixui_components_elements_badge_ItemBadge$stableprop_getter(): Int`
- `final fun com_pantrixui_components_elements_progresscircle_ProgressCircleStyle$stableprop_getter(): Int`
- `final fun component4(): Color in PopoverColors`
- `final fun component6(): Color in SheetColors`
- `final fun component7(): Color in DialogColors`
- `final fun equals(Any?): Boolean in BubbleSizes`
- `final fun equals(Any?): Boolean in ChartColorBand`
- `final fun equals(Any?): Boolean in ChartColorScale`
- `final fun equals(Any?): Boolean in ItemBadge`
- `final fun equals(Any?): Boolean in ProgressCircleStyle`
- `final fun hashCode(): Int in BubbleSizes`
- `final fun hashCode(): Int in ChartColorBand`
- `final fun hashCode(): Int in ChartColorScale`
- `final fun hashCode(): Int in ItemBadge`
- `final fun hashCode(): Int in ProgressCircleStyle`
- and 56 more

</details>

## Tooling

`com.pantrixui:detekt-rules`

### Added

- `UntaggedControl` also reports a chart given an `onSelect` and no `tagKey`: `PantrixChart` and the charts of its family, `PantrixPieChart` to `PantrixGanttChart`, and `PantrixStatusTracker`. A chart given no `onSelect` is let be.
- `DrawnPastTheFile`, off unless it is turned on: it reports what a chart draws that its SVG and PDF would not hold, such as a layer, an image or a radial gradient.

## Other packages

`com.pantrixui:mcp` has no lines in the changelog for this version.

`com.pantrixui:annotations` has no lines in the changelog for this version.

`com.pantrixui:material3` has no lines in the changelog for this version.

`com.pantrixui:testing` has no lines in the changelog for this version.
