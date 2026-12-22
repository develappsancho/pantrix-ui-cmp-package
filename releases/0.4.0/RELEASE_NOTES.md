Türkçesi: [RELEASE_NOTES.tr.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.4.0/RELEASE_NOTES.tr.md)

Pantrix UI 0.4.0, released on 2026-12-22. It is built from the commit `59c25b16397c`, with Kotlin 2.5.0 and Compose Multiplatform 1.13.0.

0.4.0 gives the theme an icon size scale and a shadow scale, which every component's icons and shadows are steps of, and gives the components the slots, sizes and style fields a product's screens ask for: leading and trailing slots on chips, segments, menu rows, select options and commands, sizes for list items and tags, an icon button style of its own, a required or optional field's word with a prefix and a suffix, a pinned chart tooltip, a step funnel with its losses, place labels on a chart's axis, heatmap bands, grouped select options and command groups. It breaks code where a style held a size that a size family now holds: `ListItemStyle`, `TagStyle` and every icon size, given as an `IconSizeSpec`; where `PantrixIconButton` takes an `IconButtonStyle`; where a call gives `PantrixTheme`'s or `ChartTooltip`'s content by position; and where a tab's or a destination's badge count is read, now a `Long`. An app's Android modules compile against Android 37.2.

## Packages

| Package | Changed since v0.3.0 | Public API | JVM jar |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 22 files, 9 commits | 1,856 declarations: 142 added, 5 changed | 926.6 KB, 38.6 KB more |
| `com.pantrixui:components` | 389 files, 34 commits | 4,853 declarations: 351 added, 77 changed, 8 removed | 8.5 MB, 354.4 KB more |
| `com.pantrixui:material3` | none | 21 declarations, none changed | 22.8 KB, 0.0 KB more |
| `com.pantrixui:mcp` | none | not tracked | 6.6 MB, 352.6 KB more |
| `com.pantrixui:detekt-rules` | none | not tracked | 97.6 KB, unchanged |
| `com.pantrixui:annotations` | none | 13 declarations, none changed | 3.8 KB, unchanged |
| `com.pantrixui:testing` | none | 91 declarations, none changed | 50.0 KB, 0.0 KB more |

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
    implementation("com.pantrixui:components:0.4.0")
}
```

## For coding assistants

The library's documents for coding assistants, written from its sources, come with each release in its version: the MCP server that answers from them, the skill `pantrix-ui` and `llms.txt`.

| What | How it is given |
| :--- | :--- |
| The MCP server, `mcp-0.4.0-all.jar`, attached to this release and in `~/.m2/repository/com/pantrixui/mcp/0.4.0/` after a local publish; it runs on JDK 17 or newer | `claude mcp add pantrix-ui -- java -jar <path>/mcp-0.4.0-all.jar`, or the same command in a client's `mcpServers` |
| The MCP server that Pantrix UI's site serves at <https://pantrixui.com/mcp>, of the release the site is built with | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp`, or `"type": "http"` and its `"url"` in a client's `mcpServers` |
| The skill `pantrix-ui`, `pantrix-ui-skill-0.4.0.zip`, attached to this release | Unzipped into `.claude/skills/` in an app's repository, where the team gets it through git |
| Claude Code's plugin `pantrix-ui`, which brings the skill and the server on the site | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, then `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` and the documents it leads to, beside the web demo | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>, for an assistant that reads neither skills nor MCP |

## Every package

### Changed

- **Breaking:** Pantrix UI is compiled against Android 37.2, and an app that depends on it compiles its Android modules against Android 37.2 (`compileSdk { version = release(37) { minorApiLevel = 2 } }`): the libraries' Android archives ask for it, and a build against 37.1 stops at `checkAarMetadata`.

## Foundation

`com.pantrixui:foundation`

### Added

- `PantrixStrings.optional` is the word for a field that may stay empty, in each built-in pack: `Optional`, `İsteğe bağlı` and `اختياري`.
- `PantrixTheme.iconSizes` is an icon size scale, `PantrixIconSizes`, from `xs` 12dp to `xl` 24dp, which `PantrixTheme` takes as `iconSizes` and the density does not scale, as it does not scale type. A style asks for a step of it with an `IconSizeRole`, or for a size off it with `IconSizeSpec.Fixed`, and `IconSizeSpec.toDp()` reads one on the theme in effect; `ComponentTokenOverrides.iconSize` reads a brand's.
- `PantrixTheme.shadows` is a shadow scale, `PantrixShadows`, from `xs` to `xl`, drawn as a page draws its shadows: each a `PantrixShadow` of `ShadowLayer`s with an offset, a blur, a spread and a colour, which `PantrixTheme` takes as `shadows`. A style asks for a step of it with a `ShadowRole`, or for a shadow of its own with `ShadowSpec.Fixed`, and `Modifier.pantrixShadow` draws one under any element.
- `PantrixStrings.compact` and `PantrixStrings.percent` take `minFractionDigits`, as `decimal` does: the noughts that end a fraction are kept down to it, `319.0K` and `5.0%`, as a column of figures that all show a digit writes them.
- `LocalPantrixGround` and `ProvidePantrixGround` let an app's own fill tell what stands on it what it is: the contrast check reads a translucent fill over that ground, a tile of white at a sixth over a brand's blue, where it could not read it before.

### Changed

- **Breaking:** `PantrixTheme` takes `iconSizes` right before its `content`: a call that gives every argument by position names the content.

### Fixed

- `BoxWithPantrixWindow` draws what its caller last gave it whenever that caller is composed again, even while nothing measures the box again: a `PantrixSidebar` given its `PantrixScaffold`'s insets went on marking the row it was first told once the window had narrowed past the start edge and widened again.

### Public API

Changed in `com.pantrixui:foundation`, so code built against the version before is built again, and a call may change:

- `PantrixStrings(…)`
- `PantrixStrings.compact(…)`
- `PantrixStrings.copy(…)`
- `PantrixStrings.percent(…)`
- `PantrixTheme(…)`

<details>
<summary>142 declarations added to `com.pantrixui:foundation`</summary>

- `abstract fun resolve(PantrixIconSizes): Dp in IconSizeSpec`
- `abstract fun resolve(PantrixShadows): PantrixShadow in ShadowSpec`
- `constructor(Array<out ShadowLayer>...) in PantrixShadow`
- `constructor(Color, Dp, Dp, Dp, Dp) in ShadowLayer`
- `constructor(Dp) in IconSizeSpec.Fixed`
- `constructor(Dp, Dp, Dp, Dp, Dp) in PantrixIconSizes`
- `constructor(List<ShadowLayer>) in PantrixShadow`
- `constructor(PantrixShadow) in ShadowSpec.Fixed`
- `constructor(PantrixShadow, PantrixShadow, PantrixShadow, PantrixShadow, PantrixShadow) in PantrixShadows`
- `enum entry ExtraLarge in IconSizeRole`
- `enum entry ExtraLarge in ShadowRole`
- `enum entry ExtraSmall in IconSizeRole`
- `enum entry ExtraSmall in ShadowRole`
- `enum entry Large in IconSizeRole`
- `enum entry Large in ShadowRole`
- `enum entry Medium in IconSizeRole`
- `enum entry Medium in ShadowRole`
- `enum entry None in ShadowRole`
- `enum entry Small in IconSizeRole`
- `enum entry Small in ShadowRole`
- `final class Fixed : IconSizeSpec in IconSizeSpec`
- `final class Fixed : ShadowSpec in ShadowSpec`
- `final class PantrixIconSizes`
- `final class PantrixShadow`
- `final class PantrixShadows`
- `final class ShadowLayer`
- `final enum class IconSizeRole : IconSizeSpec, Enum<IconSizeRole>`
- `final enum class ShadowRole : ShadowSpec, Enum<ShadowRole>`
- `final fun (IconSizeSpec).toDp(): Dp`
- `final fun (Modifier).pantrixShadow(PantrixShadow, Shape): Modifier`
- `final fun (ShadowSpec).toShadow(): PantrixShadow`
- `final fun ProvidePantrixGround(Color, Function2<Composer, Int, Unit>)`
- `final fun com_pantrixui_foundation_token_iconsize_IconSizeSpec_Fixed$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_iconsize_IconSizeSpec_Unspecified$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_iconsize_PantrixIconSizes$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_PantrixShadow$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_PantrixShadows$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowLayer$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowSpec_Fixed$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowSpec_Unspecified$stableprop_getter(): Int`
- `final fun component1(): Color in ShadowLayer`
- `final fun component1(): Dp in PantrixIconSizes`
- `final fun component1(): List<ShadowLayer> in PantrixShadow`
- `final fun component1(): PantrixShadow in PantrixShadows`
- `final fun component2(): Dp in PantrixIconSizes`
- `final fun component2(): Dp in ShadowLayer`
- `final fun component2(): PantrixShadow in PantrixShadows`
- `final fun component225(): String in PantrixStrings`
- `final fun component226(): String in PantrixStrings`
- `final fun component3(): Dp in PantrixIconSizes`
- and 92 more

</details>

## Components

`com.pantrixui:components`

### Added

- `PantrixListItem` takes `headlineMaxLines`: a title cut at one line stands as tall as the rows beside it.
- `CheckboxStyle.checkStrokeWidth` draws the tick and the dash at a width of their own, a box of a thin edge with a bolder tick; `labelRole`, `labelWeight` and `supportingRole` set the type of the words beside the box.
- `ChipStyle.reservesTouchTarget` set to false lays a chip out at its own size, a press in the target around it still reaching it, so that rows of chips stand as close as a design draws them.
- `NavigationIndicator.Underline` marks a bar's current destination with a short line under its label, as wide and as thick as `NavigationBarStyle.underlineWidth` and `underlineThickness` say.
- `DialogStyle.iconContainerSize` and `iconShape` stand a dialog's icon on a tile of `DialogColors.iconContainer`, and `headerAlignment` sets the icon, the title and the message at the start.
- `PantrixMenuItem` takes a `leading` and a `trailing` slot: a workspace's mark before a row's label, a count after it.
- A menu's rows can stand inside its panel in corners of their own, as a design draws them: `MenuStyle.horizontalPadding` is the room at the panel's sides and `itemShape` a row's corners, which its fill and its focus ring take. `MenuColors.selectedContainer` fills the chosen row and `selectedContent` writes it, what the theme pairs with the fill unless given; `MenuStyle.checksSelected` set to false leaves out the check where the fill tells the choice. `MenuStyle.labelRole` and `labelWeight` set the rows' type, and `PantrixMenuItem(textStyle)` one row's, its colour writing a quieter action under the choices.

- `PageScaffoldStyle.headingActionsAlignment` sets where the actions after a heading in the page's content stand against its lines: `Alignment.Bottom` lines them up with the line under the title. Unset, they stay in the middle.
- `TextFieldStyle.textWeight` sets the weight of the typed text, and of what a select's or a picker's box shows; the placeholder keeps its role's own.
- `SidebarStyle.columnMarker` has the column mark the row the app is at with the rail's bar on its edge too. Unset, it does not.
- `IconButtonStyle` is `PantrixIconButton`'s own geometry, how large the button and its icon are at each `ButtonSize`, apart from `ButtonStyle`: a theme can size its icon buttons and its text buttons each their own way.
- `PantrixTag` comes in four sizes, `TagSize.ExtraSmall`, `Small`, `Medium` and `Large`, each with its height, its room, its icon, its dot and its words' type in a `TagSizeStyle`: a state in capitals or a role beside a name, a row's tag, and one that stands alone over a pane. A tag is `Medium` unless told, and looks as it did.
- Components' styles give a shadow drawn as a page's, in place of their elevation: `CardStyle.shadow`, with `CardStyle.hairline` for an elevated card edged as an outlined one is; `ButtonStyle.solidShadow`, drawn in a solid button's own fill, and `outlineShadow`; `SegmentButtonStyle.pillShadow`; and `MenuStyle.shadow`, `DialogStyle.shadow` and `SheetStyle.shadow`. `PantrixSurface` takes a `shadow`.
- `SegmentButtonStyle.borderWidth` draws an edge inside the track, in `SegmentButtonColors.border`; `SegmentButtonStyle.segmentGap` stands the segments apart; and `labelRole` and `labelWeight` set the labels' type.
- `ProvideSkeletonColors` and `ProvideTextFieldColors` give every skeleton and every field inside them colours where they are given none, the ones a component draws for itself among them. `TextFieldColors.errorLabel` is the label's colour in a field whose text is wrong, the error's unless given, and `TextFieldStyle.supportingRole` and `errorWeight` set the type of the help and of an error's message under the box. `AlertColors.title` writes an alert's title in a colour of its own.
- A style gives its words a step of the type scale and a weight: `ButtonSizeStyle.labelRole` and `labelWeight` set each button size's label, `TagSizeStyle.textRole` and `textWeight` each tag size's words, and `EmptyStateStyle.titleRole`, `titleWeight`, `descriptionRole` and `descriptionWeight` an empty state's, so that a brand whose buttons, tags or titles are bold sets them once in its theme.
- `AvatarColors.border` draws an edge around an avatar, over its picture, `AvatarStyle.borderWidth` wide, and `AvatarStyle.initialsWeight` sets its initials in a weight of their own.
- `EmptyStateStyle.iconShape` puts an empty state's icon on a tile, a step of the shape scale or a shape of its own, in place of its circle.
- `PantrixDivider`, `PantrixHorizontalDivider` and `PantrixVerticalDivider` take a `dash`, a `DividerDash` of a dash and a gap, which breaks the line into dashes from its start, as a dashed rule sets a form's actions apart.
- `PantrixDataTable` draws a row of `rowQuiet` as faint as a closed one, and it still opens; a `DataTableColumn`'s `span` spreads a row's cell over the columns after it, as a table's `colspan` does; `DataTableStyle.edgePadding` leaves room at the table's sides apart from between its cells, its header's fill and its lines still running to them, and `DataTableStyle.rowDash` dashes the lines between its rows. Code built against the column's constructor without `span` keeps working.
- `PantrixTopBar` takes something of the app's own in its title's place, a logo or a search, in an overload whose `title` is a slot.
- `SupportingPaneScaffoldStyle.side` puts the supporting pane at the main content's start, `SupportingPaneSide.Start`, its side sheet coming from there too, and `besideFrom` keeps it beside from a narrower width class, as a tablet's Medium window. A scaffold's side sheet can lie along the start edge.

- `PantrixAlert` takes an `actionPlacement`: `AlertActionPlacement.End` puts its action beside the text at the alert's end, in the middle of its height, so that an alert of a line or two in a wide window is no taller than its text; `AlertActionPlacement.Under`, the default, keeps it under the message. `AlertStyle.iconSize` draws its icon, and its text's first line, at a step of the icon size scale, so that a small type takes a small icon.
- `PantrixListItem` takes a `size`, a `ListItemSize` of four steps: `ExtraSmall` for a menu's rows, `Small` for a pane's actions, `Medium`, the platform's own row and the default, and `Large` for a row that leads with a larger mark or reads a figure. Each step's least heights are a `ListItemSizeStyle` of the style's, each platform's own.
- `PantrixChoiceChip` is a chip of a row in which one is chosen: heard as a radio button, chosen once and not again, filled with no tick, with an icon or a `leading` slot before its label, a mark of a colour of its own, and a `trailing` slot after it, a count. `ChipColors.selectedBorder` outlines a chosen chip. `ChipStyle.labelRole`, `labelWeight` and `countRole` set every chip's label and a count in a type of the brand's.
- `PantrixButton` takes `inline`: words in a line, as low as its label and with no room at its sides, that reserve no touch target in the layout and are still reached by a finger from the room around.
- `PantrixTextField`, `PantrixSecureTextField` and `PantrixTextArea` take `optional`, which writes the theme's word for a field that may stay empty at the label's end, `PantrixStrings.optional`, heard after the label. `TextFieldStyle.labelRole`, `labelWeight` and `labelGap` set the label's type, its weight and the room under it.
- `PantrixPageScaffold` and `PantrixLazyPageScaffold` take an `overline`, which stands over the title where the title is a heading in the content, as far from it as the subtitle under it, and leads the content where the title is in the bar: the way back to where a page was opened, as a breadcrumb over a form's title.
- `PantrixPageScaffold` and `PantrixLazyPageScaffold` take a `heading`, which stands in the place of the title and the subtitle where the title is a heading in the content: a page's own heading, as a project's mark before its name, its status beside it and lines of its details under it. The `title` still names the page, for a screen reader, the window and the event.
- `PageScaffoldColors.head`, given as the scaffolds' `colors`, is the ground of what stands still at the top of a page with no bar, from its edge to its edge: the heading and the header over content that scrolls itself, and a sticky header. A page whose head is on the cards' surface stands it apart from the ground under it.
- `PantrixTextField` takes a `prefix` and a `suffix`: words in the box before the text and after it, in the placeholder's colour and not part of the text, as an address's start, `pantrix.app/w/`, or a number's unit, `events`. A screen reader hears them with the text; a field of several lines shows neither.
- `ChipStyle.borderDash` breaks a chip's edge into dashes, a `DividerDash` as a divider's: a chip that offers to add something, "+ Add rule" after the rules it adds to, is set apart so.
- `PantrixRadioButton` takes a `labelStyle`, as `PantrixSwitchButton` does: the type its label is set in, the theme's `label` unless given, as a model's name in the code's type. The ring stands on the label's first line at any size, and a colour in the type is the label's while the radio button is enabled.
- `PageScaffoldStyle.maxContentWidth` sets how wide a page of `PageWidth.Content` or `PageWidth.Centered` runs at most, in place of the theme's content width: a form's column narrower than the theme's pages, its heading with it, and a list page's rows too. The page's margins stay around it where the room is narrower.
- `BreadcrumbStyle.separator` chooses the mark between a trail's pages, `BreadcrumbSeparator.Chevron`, an arrow and still the theme's, or `BreadcrumbSeparator.Slash`, a slash in the trail's type as a path is written. Code built against the style's constructor without it keeps working.
- `PantrixDataTable` marks its sorts as a report draws them, where its style and its colours ask: `DataTableStyle`'s `sortMark` puts a mark of both ways on every header that sorts (`DataTableSortMark.Always`) and its `sortArrowPlace` the arrow after the name in an end column too (`DataTableSortArrowPlace.AfterName`); `DataTableColors.sortedHeaderContent` and the table's `sortedHeaderTextStyle` write the sorting header's name and arrow in a colour and a type of their own.
- `PantrixDataTable` takes a `rowFill`, a fill of the app's own a row lies on in place of the stripe, and `DataTableStyle.expanderChevron` points the chevron that opens a row along it, turning down as the row opens (`DataTableChevron.Along`).
- `TagStyle.borderDash` breaks a tag's edge into dashes, a `DividerDash` as a chip's: a tag that marks what stands in for the real thing, an emulator or a draft, is set apart so.
- `ElasticDatePickerStyle.fillsWidth` set to false makes the elastic date picker's field as wide as what it shows, the quick menu's button and the range's name or its ends, in place of the width it is given: a pill among a filter bar's others.
- `DataTableColumn.fitsContent`, and `DataTableColumn.text`'s, makes a column as wide as its header, with its order's arrow, and its widest cell, in place of a width or a share: a column of counts or dates no wider than its words in each language, which leaves the rest to the columns that share. The copies it measures the cells in are never seen: their tags are not counted, an open menu in a cell opens once, and nothing in them is reported.
- `TabBadge.maxCount`, the largest count a tab's badge writes out, as `PantrixBadge`'s: a tab whose count runs into the hundreds, given `999`, reads `186` in place of `99+`. Code built against the badge's constructor without it keeps working.
- `NavigationBadge.maxCount` does the same for a destination of a navigation bar or a navigation rail: given `999`, its badge reads `142` in place of `99+`. Code built against the badge's constructor without it keeps working.
- `PantrixDataTable` takes a `rowAccent`, a mark in a tone's role colour down a row's start edge, before its boxes and at a record's start in the list: a crashed session among the others, without painting the whole row as `rowTone` does. `DataTableStyle`'s `accentWidth`, `accentInset` and `accentCorner` set how wide it is, how far it stands from the row's top and foot, and how round its corners away from the edge are: 3dp, the row's whole height and square unless given.
- The filter `PantrixChip(label, selected, onSelectedChange)` takes a `leading` and a `trailing` slot: what stands before its label, in place of the tick on and off alike, and what follows it, in the icon's colour, as an event list's type filters draw a type's dot and its count, `● Custom 3.28M`, as `PantrixChoiceChip`'s slots do. The chip stays one checkbox; without a leading slot the tick shows as before.
- `ChartAxis.placeLabel` writes each place of a chart's axis as a `ChartPlaceLabel`: its name, a smaller `secondLine` under it, and a `color` and a `weight` of its own, as a daily chart writes each day's number over its weekday and the weekend's days in their bars' colour. A name of two lines is one place to the axis' spacing, goes onto one line where names are turned, and is said whole in the tooltip and to a screen reader.
- `PantrixMenu` takes a `titleTrailing` slot: what stands at the end of its title's line, in the title's type and colour, as a domain menu writes `5 domains` after `DOMAIN`. It is drawn only with a `title`, on the panel's line and on the sheet's title line alike, and a screen reader hears it after the title.
- `SegmentOption` takes a `leading` and a `trailing` slot: what stands before its label in place of its icon, and what follows it, in the label's colour of the segment's state and its type, as a board counts inside a segment, `Endpoints 214`, or dots each status group in its own colour. The segment is still named by its label. Code built against the option's constructor without them keeps working.
- `PantrixBadge(compact)`, `TabBadge.compact` and `NavigationBadge.compact` write a badge's count short, by the thousand, in the theme's language, as a card writes its figure: `884.4K` in English, `884,4 B` in Turkish; below a thousand it is written whole, and `maxCount` does not cut it. `PantrixBadge(count: Long?)` draws a count past what an Int holds, as a log's entries.
- `PantrixFunnelChart` draws a product's step funnel: `FunnelShape.Steps` stands its bars on the chart's edge, `loss` (`FunnelLoss`) puts what each stage lost against the one before it over or around its bar, in the danger role's soft fill with its count where it fits, at the box's top over a standing bar, written by `FunnelLoss.format` in its `countColor` and `countWeight`, and `stageHead` and `stageFoot` put the caller's own at a stage's two ends, outside the plot, as a step's reach over its column and its number and name under it. A standing bar is rounded at its free end alone, square where its loss stands on it and the loss's box rounded in its place, and the bars stand on a line of the axis' colour.
- The removable `PantrixChip(label, onClick)` takes a `leading` and a `trailing` slot, as the filter chip does: a quieter word before its label, `where device_brand = Samsung`, and a count after it, before the remove button.
- `SelectOption.group` lists a `PantrixSelect`'s or a `PantrixMultiSelect`'s options in groups, each under its name with how many of it the list shows, and both selects take a `footer`, a note under their options. `SelectOption` takes a `supportingText` under its label and a `leading` mark of its own in its icon's place. Both selects take `empty`, what their list says where it has no rows, given what is searched, `loading`, rows of placeholders while the options are read, and `sheetTitle`, their sheet's title apart from the label; `PantrixSelect` takes `trailing`, a note at its box's end after the choice. An option's mark stands on its label's line. `SelectStyle.minListWidth` makes the list wider than a narrow box, and `groupRole` and `groupWeight` set a group head's type. Code built against the option's constructor without a group keeps working.
- `ButtonStyle.borderDash` draws the edge of a button that has one in dashes, as `ChipStyle.borderDash` does a chip's: a full-width "Add step" under the steps it adds to.
- `ChartTooltip(pin = true)` holds a chart's tooltip open where a place is pressed, with a close at its head, until the reader closes it or presses another place, in every chart that takes a tooltip; a place the screen sets as `ChartState.selection` is held the same way.
- `PantrixCommandPalette` takes `groups` (`CommandGroup`: a heading's `count`, a group's `loading` placeholders and its `note`, after its `noteLeading` mark, listed without commands while something else is listed), a `footer`, an `empty` place of the app's own given what is typed, and `presentation` (`CommandPalettePresentation`): over the whole window on a phone, with the theme's `PantrixStrings.cancel` beside its field. `PantrixCommand` takes a `leading` mark, a `trailing` end and a `monospace` label; code built against its constructor without them keeps working.
- `TabsStyle.indicatorWidth` (`TabIndicatorWidth.Content`) underlines what a tab holds alone, and `labelRole`, `labelWeight` and `selectedLabelWeight` set the labels' type and weights; `gap` stands the tabs apart.
- `PantrixTextField`, `PantrixSecureTextField` and `PantrixTextArea` take `required`: the theme's `PantrixStrings.required` stands at the label's end in the place of `Optional`.
- `PopoverStyle.padding` and `PopoverStyle.shadow` set a popover's room inside its edge and its shadow, as a menu's and a sheet's style do.
- `TextFieldStyle.countPlacement` (`FieldCountPlacement.Label`) writes a field's count at its label's end, and `labelPlacement` (`FieldLabelPlacement.Start`) with `labelWidth` puts the label in a column at the field's start, in every field drawn as `PantrixTextField` is.
- `PantrixRadioButton(supportingTextStyle)` writes its help in a colour of its own while it is enabled and not in error.
- `PantrixMenuItem(closes = false)` keeps its menu open, as a row that opens a part of the menu in its place.
- `PantrixTag(leading)` leads with a mark of the app's own, and `PantrixTag(dot, pulse)` and `PantrixBadge(pulse)` draw a live dot, a ring that grows out of it and fades, which stands still where the system asks for less motion.
- `SidebarItem.badge` puts a `NavigationBadge` on a sidebar's row: at its end in the column, on its icon on a rail. Code built against the item's constructor without it keeps working.
- `HeatmapScale.bands` (`HeatmapBand`) cuts a heatmap's or a treemap's scale into named bands of a colour each, written by the legend, and `PantrixHeatmap(plainColumns)` leaves columns unshaded, their figures written and left out of the scale. Code built against the scale's constructor without bands keeps working.

### Changed

- **Breaking:** `ListItemStyle` holds a `ListItemSizeStyle` for each `ListItemSize`, `extraSmall`, `small`, `medium` and `large`, in place of its own `oneLineHeight`, `twoLineHeight` and `threeLineHeight`: a style that set them sets them on `medium`, and a brand's `listItem.oneLineHeight` and the two others are `listItem.size.medium.oneLineHeight` and the like.
- **Breaking:** every component's icon is a step of the theme's icon size scale: a style's icon size is an `IconSizeSpec` rather than a `Dp` (`ButtonSizeStyle.iconSize`, `IconStyle.size`, `TagSizeStyle.iconSize`, `ListItemStyle.chevronSize`, `DataTableStyle.sortIconSize` and the rest), and a theme given a larger scale draws every component's icons larger. A preset's size off the scale moved to the nearest step: 18dp to 16dp in the chips, the selects, the segments, the sidebar and the text fields of the desktop and the web, in the segments of iOS and in the data table's sort arrow on Android and iOS; 22dp to 24dp in iOS's accordions, tabs, menus and command palette and on the desktop's and the web's sidebar rail; 13dp to 14dp in iOS's tags. Sizes past the largest step, a large button's, a file drop's and an empty state's, stay fixed.
- **Breaking:** `TagStyle` holds a `TagSizeStyle` for each `TagSize`, `extraSmall`, `small`, `medium` and `large`, beside its `shape` and its `borderWidth`: a tag's height, room, icon and dot are given for a size, `TagStyle(medium = TagSizeStyle(height = 28.dp))`, rather than for every tag, and a brand's tokens are `tag.size.<size>.height` and the like. `PantrixTag`'s `textStyle` goes over its size's type, the fields it sets taking the place of the size's, rather than in place of the footnote.
- **Breaking:** `PantrixIconButton`'s `style` is an `IconButtonStyle` rather than a `ButtonStyle`. An icon button among text buttons, in a button group, a toolbar, a page's actions or a status bar, still takes their `ButtonStyle`'s sizes, so that it is as tall as they are.
- `PantrixSelect`'s box shows the chosen option's icon, or its `leading` mark, before what it writes.
- **Breaking:** `ChartTooltip` takes `pin` right before its `content`: a call that gives `content` as its fourth argument by position names it. Code built against the constructor without `pin` keeps working.
- **Breaking:** `TabBadge.count` and `NavigationBadge.count` are a `Long?`, as a log's counts pass what an Int holds. A badge made with an `Int` count is made as before, by a constructor that takes one; code that reads the count reads a `Long`, and a `count` given as a bare `null`, to these and to `PantrixBadge`, is left out instead.

### Fixed

- A field of `FormState.field` takes its rules at each composition: the message it shows follows the words a screen builds from the theme's language, where it kept the first composition's after the language changed.
- The line under a `PantrixPageScaffold`'s or a `PantrixLazyPageScaffold`'s heading in the content takes the colour of its `subtitleStyle` where that sets one, and stays the theme's `textSecondary` where it does not: the style's colour was dropped before.
- A `PantrixLink` is a node of its own wherever it stands: in a `PantrixAlert`'s action, which reads what it holds as one, a test finds it by its tag and a screen reader hears it as a link, where it was part of the alert's words.
- The button that shows a `PantrixSecureTextField`'s text, and a text field's clear button, keep the touch target's width and their own height: the target reaches over and under the box, and a field of a style lower than the touch target is as tall as its style says, where the button made it as tall as the target.
- A chart with its legend above or under its plot says, asked how tall it is before it is laid out, the height it is laid out at, the legend's at the chart's width with its gap: `PantrixChart`, `PantrixLineChart`, `PantrixBarChart`, `PantrixAreaChart`, `PantrixRangeChart`, `PantrixWaterfallChart`, `PantrixCandlestickChart`, `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart` and `PantrixPolarChart`, and `PantrixHeatmap` and `PantrixTreemap` with their scale of colours there. It said its plot's height alone, so that a row as tall as its tallest child (`Modifier.height(IntrinsicSize.Max)`) squeezed it, and cut off what stood under it in a card.

### Public API

Changed in `com.pantrixui:components`, so code built against the version before is built again, and a call may change:

- `AccordionStyle(…)`
- `AlertColors(…)`
- `AlertColors.copy(…)`
- `AvatarColors(…)`
- `AvatarColors.copy(…)`
- `AvatarStyle(…)`
- `ButtonSizeStyle(…)`
- `ButtonStyle(…)`
- `CardStyle(…)`
- `ChartAxis(…)`
- `ChartStyle(…)`
- `CheckboxStyle(…)`
- `ChipColors(…)`
- `ChipColors.copy(…)`
- `ChipStyle(…)`
- `CodeBlockStyle(…)`
- `CodeEditorStyle(…)`
- `CommandPaletteStyle(…)`
- `DataTableColors(…)`
- `DataTableColors.copy(…)`
- `DataTableStyle(…)`
- `DialogColors(…)`
- `DialogColors.copy(…)`
- `DialogStyle(…)`
- `DiffViewStyle(…)`
- `ElasticDatePickerStyle(…)`
- `EmptyStateStyle(…)`
- `FileDropStyle(…)`
- `FileItemStyle(…)`
- `FilledTextFieldStyle(…)`
- `IconStyle(…)`
- `JsonViewStyle(…)`
- `ListItemStyle(…)`
- `MenuColors(…)`
- `MenuColors.copy(…)`
- `MenuStyle(…)`
- `NavigationBarStyle(…)`
- `NavigationRailStyle(…)`
- `PageScaffoldStyle(…)`
- `PantrixBadge(…)`
- `PantrixButton(…)`
- `PantrixChip(…)`
- `PantrixCommandPalette(…)`
- `PantrixDataTable(…)`
- `PantrixDivider(…)`
- `PantrixFunnelChart(…)`
- `PantrixHeatmap(…)`
- `PantrixHorizontalDivider(…)`
- `PantrixIconButton(…)`
- `PantrixLazyPageScaffold(…)`
- and 27 more

Removed from `com.pantrixui:components`, which breaks a call that used them:

- `final val dotSize in TagStyle`
- `final val height in TagStyle`
- `final val horizontalPadding in TagStyle`
- `final val iconPadding in TagStyle`
- `final val iconSize in TagStyle`
- `final val oneLineHeight in ListItemStyle`
- `final val threeLineHeight in ListItemStyle`
- `final val twoLineHeight in ListItemStyle`

<details>
<summary>351 declarations added to `com.pantrixui:components`</summary>

- `constructor(#A, String, ImageVector?, Boolean, Function2<Composer, Int, Unit>?, Function2<Composer, Int, Unit>?, String?) in SegmentOption`
- `constructor(#A, String, ImageVector?, Boolean, String?, String?, Function2<Composer, Int, Unit>?, String?) in SelectOption`
- `constructor(Boolean, Boolean, Function1<Double, String>?, Boolean, Function3<List<ChartPoint>, Composer, Int, Unit>?) in ChartTooltip`
- `constructor(Color) in PageScaffoldColors`
- `constructor(Color, Color, DividerDash?, Boolean, Function1<Double, String>?, Color, FontWeight?) in FunnelLoss`
- `constructor(Double, Color, String) in HeatmapBand`
- `constructor(Double?, Double?, Int, Color, Color, List<HeatmapBand>) in HeatmapScale`
- `constructor(Dp, Dp) in DividerDash`
- `constructor(Dp, Dp, Dp) in ListItemSizeStyle`
- `constructor(Dp, Dp, Dp, IconSizeSpec, Dp, TypeRole?, FontWeight?) in TagSizeStyle`
- `constructor(Dp, Dp, IconSizeSpec, Dp, LinkUnderline?, BreadcrumbSeparator?) in BreadcrumbStyle`
- `constructor(Dp, IconSizeSpec) in IconButtonSizeStyle`
- `constructor(IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle) in IconButtonStyle`
- `constructor(ShapeSpec, Dp, Dp, Dp, Dp, Dp, Dp, IconSizeSpec) in AlertStyle`
- `constructor(String, String, Dp, Float, … 15 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 16 parameters) in DataTableColumn`
- `constructor(String, String, ImageVector?, List<SidebarItem>, String?, Boolean, NavigationBadge?, String?) in SidebarItem`
- `constructor(String, String, String?, ImageVector?, … 13 parameters) in PantrixCommand`
- `constructor(String, String?, Boolean, String?, Function2<Composer, Int, Unit>?) in CommandGroup`
- `constructor(String, String?, Color, FontWeight?) in ChartPlaceLabel`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `enum entry Above in FieldLabelPlacement`
- `enum entry Adaptive in CommandPalettePresentation`
- `enum entry AfterName in DataTableSortArrowPlace`
- `enum entry Along in DataTableChevron`
- `enum entry Always in DataTableSortMark`
- `enum entry Below in FieldCountPlacement`
- `enum entry Chevron in BreadcrumbSeparator`
- `enum entry Content in TabIndicatorWidth`
- `enum entry Down in DataTableChevron`
- `enum entry End in AlertActionPlacement`
- `enum entry End in SupportingPaneSide`
- `enum entry ExtraSmall in ListItemSize`
- `enum entry ExtraSmall in TagSize`
- `enum entry FullScreen in CommandPalettePresentation`
- `enum entry Inner in DataTableSortArrowPlace`
- `enum entry Label in FieldCountPlacement`
- `enum entry Large in ListItemSize`
- `enum entry Large in TagSize`
- `enum entry Medium in ListItemSize`
- `enum entry Medium in TagSize`
- `enum entry OnHover in DataTableSortMark`
- `enum entry Panel in CommandPalettePresentation`
- `enum entry Slash in BreadcrumbSeparator`
- `enum entry Small in ListItemSize`
- `enum entry Small in TagSize`
- `enum entry Start in FieldLabelPlacement`
- and 301 more

</details>

## Material 3

`com.pantrixui:material3`

### Changed

- The bridge is built on Material 3 1.13.0 rather than 1.9.0, and brings it to an app that depends on it.

## Other packages

`com.pantrixui:mcp` has no lines in the changelog for this version.

`com.pantrixui:detekt-rules` has no lines in the changelog for this version.

`com.pantrixui:annotations` has no lines in the changelog for this version.

`com.pantrixui:testing` has no lines in the changelog for this version.
