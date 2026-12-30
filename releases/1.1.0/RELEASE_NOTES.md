Türkçesi: [RELEASE_NOTES.tr.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/1.1.0/RELEASE_NOTES.tr.md)

Pantrix UI 1.1.0, released on 2026-12-30. It is built from the commit `af43e98b24e7`, with Kotlin 2.5.0 and Compose Multiplatform 1.13.0.

1.1.0 adds what apps built on 1.0.0 asked for. A row of a list is a switch or a checkbox as a whole, the platform's share sheet takes files, a data table's rows stand in groups under headings, and a shortcut can be the character that is typed. The sankey chart, stacked bars, the status tracker, the list and its detail, the navigation rail, the sidebar, the sheet and the filled text field have finer settings. Half a date keeps its form from being sent, a screen reader presses each series of a chart, and a modal on Android keeps the text size of the page it opened from. An app on 1.0.0 compiles with it as it is, but for a `when` over `HapticType` with no `else`, which has a new value to name.

## Packages

| Package | Changed since v1.0.0 | Public API | JVM jar |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 42 files, 2 commits | 1,902 declarations: 7 added, 2 changed | 956.0 KB, 9.1 KB more |
| `com.pantrixui:components` | 174 files, 9 commits | 4,889 declarations: 44 added, 17 changed | 8.8 MB, 95.7 KB more |
| `com.pantrixui:detekt-rules` | 2 files, 3 commits | not tracked | 103.0 KB, 0.4 KB more |
| `com.pantrixui:mcp` | 1 file, 1 commit | not tracked | 6.8 MB, 89.1 KB more |
| `com.pantrixui:annotations` | none | 13 declarations, none changed | 3.8 KB, unchanged |
| `com.pantrixui:material3` | none | 21 declarations, none changed | 22.8 KB, unchanged |
| `com.pantrixui:testing` | 12 files, 1 commit | 102 declarations: 11 added, 1 changed | 54.5 KB, 4.5 KB more |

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
    implementation("com.pantrixui:components:1.1.0")
}
```

## For coding assistants

The library's documents for coding assistants, written from its sources, come with each release in its version: the MCP server that answers from them, the skill `pantrix-ui` and `llms.txt`.

| What | How it is given |
| :--- | :--- |
| The MCP server, `mcp-1.1.0-all.jar`, attached to this release and in `~/.m2/repository/com/pantrixui/mcp/1.1.0/` after a local publish; it runs on JDK 17 or newer | `claude mcp add pantrix-ui -- java -jar <path>/mcp-1.1.0-all.jar`, or the same command in a client's `mcpServers` |
| The MCP server that Pantrix UI's site serves at <https://pantrixui.com/mcp>, of the release the site is built with | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp`, or `"type": "http"` and its `"url"` in a client's `mcpServers` |
| The skill `pantrix-ui`, `pantrix-ui-skill-1.1.0.zip`, attached to this release | Unzipped into `.claude/skills/` in an app's repository, where the team gets it through git |
| Claude Code's plugin `pantrix-ui`, which brings the skill and the server on the site | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, then `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` and the documents it leads to, beside the web demo | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>, for an assistant that reads neither skills nor MCP |

## Foundation

`com.pantrixui:foundation`

### Added

- `ShareSheet.share` sends files, a picture among them, with a text beside them, and `ShareSheet.takesFiles` says whether the sheet does. On Android the library's own provider lends them, `<the app's id>.com.pantrixui.shared`, which the manifest of `foundation` adds to the app. `TestShareSheet` keeps them in `sharedFiles`.
- `PantrixShortcut('?')` is a shortcut by the character that is typed, whichever key has it: `PantrixKeycaps` draws it on a cap, and `Modifier.onShortcut` runs it where no field types it.
- `HapticType.KeyPress`, for a key of a keyboard the app draws: Android's keyboard tap, and iOS's selection. An app's own `when` over `HapticType` with no `else` has to name it.
- `PantrixStrings.spaceKey`, what the space bar is called on a keycap, and the `strings` of `PantrixShortcut.keysOn` and `writtenOn` for it: a Turkish page says "Boşluk".

### Changed

- Pantrix Symbols has the arrows a `PantrixShortcut` is written in on Apple's systems too, `← ↑ → ↓ ↩ ↖ ↘`: in a browser a brand whose own typeface has none drew boxes for them, and an emoji for Enter.

### Fixed

- The phrases of `PantrixStrings.timeWords` count in the `digits` of their pack: an Arabic pack given the digits 0 to 9 wrote "15 days ago" with Arabic's own.

### Public API

Changed in `com.pantrixui:foundation`, so code built against the version before is built again, and a call may change:

- `PantrixShortcut.keysOn(…)`
- `PantrixShortcut.writtenOn(…)`

<details>
<summary>7 declarations added to `com.pantrixui:foundation`</summary>

- `constructor(Char) in PantrixShortcut`
- `enum entry KeyPress in HapticType`
- `final val spaceKey in PantrixStrings`
- `final var character in PantrixShortcut`
- `final var spaceKey in PantrixStrings.Words`
- `open fun share(List<PantrixFile>, String?, String?, Function1<ShareResult, Unit>) in ShareSheet`
- `open val takesFiles in ShareSheet`

</details>

## Components

`com.pantrixui:components`

### Added

- `LocalPantrixBarUpright` tells what is given to a `PantrixTopBar` as its navigation icon and its actions that it stands in the system's vertical bar, the iPhone Duo's narrow column, where a button's words are cut.
- `PantrixSankeyChart` takes `labels`: what each node counts for, after its name, as the `format` of its `ChartDataLabels` writes it, such as a share of the whole. Where the two have no room the name is cut short and the value kept.
- `SankeyLink.color`, a flow's own colour, for its band and its row in a tooltip, in place of that of the node it leaves.
- `PantrixDataTable` takes `rowGroup`, the `DataTableGroup` a row is in: a heading with the group's name and its count stands over each run of its rows, across the columns, in the table and in the list a narrow one becomes. `groupHeader` draws what the heading holds in place of the two, and `DataTableStyle.groupMinHeight` makes it lower or taller than a row.
- `PantrixListItem` takes `supportingLeading`: a tag, a small icon or a dot before its supporting text, in the middle of the text's first line. Where the two have no room the text is cut.
- `NavigationRailStyle.indicatorHoldsLabel`, with which the pill of a `PantrixNavigationRail` goes round the icon and the label of the current destination, and `indicatorShape` for the pill's shape.
- `FilledTextFieldStyle` has `textWeight` and `placeholderWeight` for the weights of the typed text and of the placeholder, and `keepsLabelRaised`, with which the label stays small over an empty field and the placeholder stands under it. `FilledTextFieldColors.outline` is an outline at rest.
- `SheetStyle` has `horizontalPadding`, how far the title and the cross stand from a sheet's sides, and `closeButtonShape`, with which a side sheet's cross stands in an outlined button. `SheetColors` has `closeContainer` and `closeBorder` for that button.
- `PantrixListItem` takes `checked` and `onCheckedChange`: a row that is a switch or a checkbox as a whole (`ListItemControl`), turned by a press anywhere on it, one control to a screen reader and in line with the rows that lead on. `controlPosition` puts the control at the row's end or its start.
- `StatusBlock.fraction` fills a block of a `PantrixStatusTracker` in part, and `highlighted` draws a line under a range of its blocks.
- `ChartStyle.stackGap` parts the parts of a stack of bars.
- `ListDetailScaffoldStyle.besideFrom` is the width class the list and the detail stand side by side from, as `SupportingPaneScaffoldStyle` has it: `Medium` for a tablet held upright.
- `SidebarStyle.headerDivider` leaves out the line under a `PantrixSidebar`'s header.

### Changed

- `PantrixElasticDatePicker`'s `timeWindowButtons` go under the field where beside it they would leave the range no room for its words, as in a phone.
- `PantrixTwoPane` tells what each pane holds the pane's room as its window: `PantrixTheme.window` and `PantrixTheme.layout` answered for the whole window in a narrow pane too, as they never did in the scaffolds of panes.
- A `PantrixListDetailScaffold` on a foldable that lies flat, with its fold upright in the room, shows the list and the detail side by side from their least widths on, `minListWidth` and `minDetailWidth`: beside a rail such a screen left it one pane.
- A `PantrixCheckbox`, a `PantrixRadioButton` and a `PantrixSwitchButton` that are only read, with no `onClick` or `onCheckedChange`, reserve no touch target: one in a card that is pressed itself stands where the card puts it. One that is disabled keeps its target.

### Fixed

- In the iPhone Duo's column the line around a `PantrixTopBar`'s buttons is behind them: it crossed the badge on a button's corner.
- A `scrollable` row of `PantrixTabs` that gets narrower, in a window made smaller or on a device that is folded or turned, keeps its selected tab in sight: it was left past the row's edge.
- A `PantrixDataTable` column with `fitsContent` has room for its header whether the rows are in its order or not, and for its place in an order of several columns: a browser on a dense screen cut such a header short, as every platform did one whose `sortedHeaderTextStyle` is the narrower.
- A date or a time that is typed and makes no value, half of it or one past the first or the last, keeps its form from being submitted where the field is not required too: the form went out without it, though the field showed its error. A field that is not enabled keeps none, since nobody can put it right.
- A `PantrixTextArea` or a `PantrixFilledTextArea` that is not enabled keeps no form from being submitted with a text past its `maxLength`, since nobody can shorten it.
- `FormState.reset` empties a date or a time field of digits that make no value: they stayed in it.
- The arrows that turn a calendar's month, and its title, are as tall in a calendar narrower than seven days as in a wide one, 48dp on Android: they got lower with the days, under a finger's touch target.
- A screen reader presses each series of a place in a `PantrixChart` and in the round charts, the others by their names as actions of the place, and with `ChartTooltip(shared = false)` the place it points at is that series': only the first could be pressed.
- The frame round the `selectedCell` of a `PantrixDataTable` shown as a list goes no further than the room between two of a record's lines: it crossed the words above it.
- A line of a `PantrixCodeEditor` with a mark of its own is written in the one colour that reads on its band on iOS, on the desktop and on the web too: its parts kept their own.
- The legend of a `PantrixMeterGroup` stands where its `ChartLegendAlignment` says along the bar, in the middle unless told: it always stood at the start.
- What a component tells a screen reader in several parts is parted by its language's own mark, `listSeparator`, in the time fields, `PantrixElasticDatePicker`, a navigation destination with a badge, `PantrixDataTable`, `PantrixDiffView`, the trees, `PantrixJsonView` and `PantrixGraph`: Arabic was given a Latin comma.
- The body of a `PantrixDialog`, a `PantrixSheet` and a `PantrixPopover` shows the whole focus ring of its first control and its last: the scroll cut the side of the ring at its edge.
- On Android what a `PantrixDialog`, a `PantrixSheet` or another modal holds is drawn by the `LocalDensity` it was opened in: a font scale of the app's own was forgotten there.
- The search field's example in `PantrixTextField`'s KDoc compiles.

### Public API

Changed in `com.pantrixui:components`, so code built against the version before is built again, and a call may change:

- `ChartStyle(…)`
- `DataTableStyle(…)`
- `FilledTextFieldColors(…)`
- `FilledTextFieldColors.copy(…)`
- `FilledTextFieldStyle(…)`
- `ListDetailScaffoldStyle(…)`
- `NavigationRailStyle(…)`
- `PantrixDataTable(…)`
- `PantrixListItem(…)`
- `PantrixSankeyChart(…)`
- `PantrixStatusTracker(…)`
- `SankeyLink(…)`
- `SheetColors(…)`
- `SheetColors.copy(…)`
- `SheetStyle(…)`
- `SidebarStyle(…)`
- `StatusBlock(…)`

<details>
<summary>44 declarations added to `com.pantrixui:components`</summary>

- `constructor(String, String, Int?) in DataTableGroup`
- `enum entry Checkbox in ListItemControl`
- `enum entry Switch in ListItemControl`
- `final class DataTableGroup`
- `final enum class ListItemControl : Enum<ListItemControl>`
- `final fun com_pantrixui_components_data_datatable_DataTableGroup$stableprop_getter(): Int`
- `final fun com_pantrixui_components_data_listitem_ListItemAct_Click$stableprop_getter(): Int`
- `final fun com_pantrixui_components_data_listitem_ListItemAct_Toggle$stableprop_getter(): Int`
- `final fun component1(): String in DataTableGroup`
- `final fun component13(): Color in FilledTextFieldColors`
- `final fun component2(): String in DataTableGroup`
- `final fun component3(): Int? in DataTableGroup`
- `final fun component7(): Color in SheetColors`
- `final fun component8(): Color in SheetColors`
- `final fun copy(String, String, Int?): DataTableGroup in DataTableGroup`
- `final fun equals(Any?): Boolean in DataTableGroup`
- `final fun hashCode(): Int in DataTableGroup`
- `final fun toString(): String in DataTableGroup`
- `final fun valueOf(String): ListItemControl in ListItemControl`
- `final fun values(): Array<ListItemControl> in ListItemControl`
- `final val LocalPantrixBarUpright`
- `final val besideFrom in ListDetailScaffoldStyle`
- `final val closeBorder in SheetColors`
- `final val closeButtonShape in SheetStyle`
- `final val closeContainer in SheetColors`
- `final val color in SankeyLink`
- `final val com_pantrixui_components_data_datatable_DataTableGroup$stableprop`
- `final val com_pantrixui_components_data_listitem_ListItemAct_Click$stableprop`
- `final val com_pantrixui_components_data_listitem_ListItemAct_Toggle$stableprop`
- `final val count in DataTableGroup`
- `final val entries in ListItemControl`
- `final val fraction in StatusBlock`
- `final val groupMinHeight in DataTableStyle`
- `final val header in DataTableGroup`
- `final val headerDivider in SidebarStyle`
- `final val horizontalPadding in SheetStyle`
- `final val indicatorHoldsLabel in NavigationRailStyle`
- `final val indicatorShape in NavigationRailStyle`
- `final val keepsLabelRaised in FilledTextFieldStyle`
- `final val key in DataTableGroup`
- `final val outline in FilledTextFieldColors`
- `final val placeholderWeight in FilledTextFieldStyle`
- `final val stackGap in ChartStyle`
- `final val textWeight in FilledTextFieldStyle`

</details>

## Tooling

`com.pantrixui:detekt-rules`

### Changed

- detekt's `UntaggedControl` reports a `PantrixCard` and a `PantrixTag` that are given an `onClick` and no `tagKey`.
- detekt's `UntaggedControl` reports a `PantrixListItem` that is given an `onCheckedChange` and no `tagKey`.

### Fixed

- detekt's `UntaggedControl` takes a control whose `modifier` sets its tag with `Modifier.pantrixTestTag`, as it takes one tagged with Compose's `testTag`: it reported the library's own.

## Other packages

`com.pantrixui:mcp` has no lines in the changelog for this version.

`com.pantrixui:annotations` has no lines in the changelog for this version.

`com.pantrixui:material3` has no lines in the changelog for this version.

`com.pantrixui:testing` has no lines in the changelog for this version.

### Public API

Changed in `com.pantrixui:testing`, so code built against the version before is built again, and a call may change:

- `TestShareSheet(…)`

<details>
<summary>11 declarations added to `com.pantrixui:testing`</summary>

- `constructor(List<PantrixFile>, String?, String?) in SharedFiles`
- `final class SharedFiles`
- `final fun com_pantrixui_testing_SharedFiles$stableprop_getter(): Int`
- `final fun share(List<PantrixFile>, String?, String?, Function1<ShareResult, Unit>) in TestShareSheet`
- `final fun toString(): String in SharedFiles`
- `final val com_pantrixui_testing_SharedFiles$stableprop`
- `final val files in SharedFiles`
- `final val sharedFiles in TestShareSheet`
- `final val takesFiles in TestShareSheet`
- `final val text in SharedFiles`
- `final val title in SharedFiles`

</details>
