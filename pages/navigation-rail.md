# Navigation Rail

The app's top-level destinations down the start edge of a wide window, one under another: the navigation bar's place on a tablet, an open foldable and a desktop window. The rail takes a bar's destinations and its colours: a screen that shows the bar in a narrow window and the rail in a wide one gives both the same list.

Here the rails stand inside the page, in a bordered frame of a set height. On a real screen the rail is the side bar of a `PantrixScaffold`: it is as tall as the window, and its fill runs behind the system bars.

- `PantrixNavigationRail` (`com.pantrixui.components.navigation.navigationrail`, `com.pantrixui:components`): The app's top-level destinations down the start edge of a wide window, one of them marked as where the app is, under an optional header: a navigation bar's destinations, stood on their side. Keywords: side navigation, rail, vertical navigation, tablet navigation, nav rail.

## Features

- **The same destinations as a bar.** `items` is a list of `NavigationItem`: the icon, the label, the badge, another icon while selected and a destination that cannot be pressed are as in a bar. A rail takes three to seven destinations.
- **The state is the screen's.** `selected` is the key of the current destination, and `onSelect` reports that of the one that is pressed; a press on the current destination is reported too. With `selected` null, no destination is marked.
- **Header.** `header` stands over the destinations, in the middle of the rail: a button that opens the menu, or the screen's main action.
- **Footer.** `footer` stands at the rail's bottom: what is no destination of the app's, its settings or the person who is signed in.
- **Alignment.** `alignment` says whether the destinations stand at the top, in the middle or at the bottom of the room between the header and the footer.
- **Labels.** `labels = NavigationLabels.Selected` writes the name of the destination the app is at alone, `Never` none.
- **Keyboard.** Every destination is a stop of Tab's; the up and the down arrow take the focus from one to the next and choose nothing.
- **Destinations that scroll.** Where the destinations are taller than the rail they scroll inside it; the header and the footer stay.
- **Height.** The rail is as tall as the room it is given, and that room has to have an end: a scaffold's side bar has one; inside a page that scrolls it takes a box of a set height.
- **A pill, or colour alone.** The current destination is marked by the pill behind its icon; by its colour alone where the `indicator` field of `NavigationRailStyle` is `NavigationIndicator.None`.
- **The same on every platform.** 80dp wide, with a hairline along its end edge; the destinations are 56dp tall and 4dp apart. `style` changes the sizes, `labelStyle` the label's type.
- **Colours.** `NavigationColors` is the same class as the bar's: one set of colours paints both components.
- **System bars.** `insets` is the room the rail keeps clear at its top, its bottom and its start edge: the fill runs behind that room, and the destinations stay out of it.
- **Screen reader and right to left.** A destination is read as a tab: its name, what its badge says, and whether it is selected. In languages read from right to left the rail is at the right edge, and its line moves to its left edge.

## Usage

### A rail in a wide window and a bar in a narrow one, from one list

```kotlin
PantrixScaffold(
    navigation = { placement, insets ->
        when (placement) {
            ScaffoldNavigationPlacement.Start ->
                PantrixNavigationRail(items = destinations, selected = where, onSelect = onNavigate, insets = insets)
            ScaffoldNavigationPlacement.Bottom ->
                PantrixNavigationBar(items = destinations, selected = where, onSelect = onNavigate, insets = insets)
            ScaffoldNavigationPlacement.VerticalBar -> PantrixNavigationBar(
                items = destinations,
                selected = where,
                onSelect = onNavigate,
                orientation = NavigationBarOrientation.Vertical
            )
        }
    }
) { padding ->
    Destination(where, Modifier.padding(padding))
}
```

### A menu button over the destinations

```kotlin
PantrixNavigationRail(
    items = destinations,
    selected = where,
    onSelect = onNavigate,
    header = {
        PantrixIconButton(
            imageVector = PantrixIcons.Menu,
            contentDescription = stringResource(Res.string.open_menu),
            onClick = onOpenMenu,
            tagKey = "menu"
        )
    },
    tagKey = "main"
)
```

### Destinations in the middle of the rail, over the person who is signed in

```kotlin
PantrixNavigationRail(
    items = destinations,
    selected = where,
    onSelect = onNavigate,
    footer = { PantrixAvatar(contentDescription = person.name, initials = person.name) },
    alignment = Alignment.CenterVertically,
    labels = NavigationLabels.Selected,
    tagKey = "main"
)
```

## Examples

### Three destinations

At its plainest: the list of destinations (`items`), the key of the current destination (`selected`) and `onSelect`, which is told the key of the destination that is pressed. The destinations stand one under another from the top; each is as wide as the rail, so a press beside the icon is a press on the destination too.

The rail is as tall as the frame (240dp): in a place that has no height of its own, inside a page that scrolls, it has to be given one.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

val destinations = listOf(
    NavigationItem(key = "files", label = "Files", icon = PantrixIcons.Folder),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "profile", label = "Profile", icon = PantrixIcons.Person)
)
var where by rememberSaveable { mutableStateOf("files") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(240.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = destinations,
            selected = where,
            onSelect = { where = it },
            tagKey = "plain"
        )
        PantrixText(
            text = "Open destination: ${destinations.first { it.key == where }.label}",
            modifier = Modifier.padding(PantrixTheme.spacing.lg),
            color = PantrixTheme.colors.textSecondary
        )
    }
}
```

### Three destinations under a menu button

`header` stands over the destinations, in the middle of the rail: here, a button that opens the menu. Press it and the area beside the rail counts.

The destinations are a mail app's. The badge on "Inbox" counts the unread: when the destination is opened the count goes to zero and the badge goes away. A screen reader reads the badge after the destination's name: "Inbox, 3 unread".

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("starred") }
var unread by rememberSaveable { mutableIntStateOf(3) }
var menus by rememberSaveable { mutableIntStateOf(0) }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(440.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = listOf(
                NavigationItem(key = "starred", label = "Starred", icon = PantrixIcons.Star),
                NavigationItem(
                    key = "inbox",
                    label = "Inbox",
                    icon = PantrixIcons.Inbox,
                    badge = if (unread > 0) ItemBadge("$unread unread", count = unread) else null
                ),
                NavigationItem(key = "profile", label = "Profile", icon = PantrixIcons.Person)
            ),
            selected = where,
            onSelect = { key ->
                where = key
                if (key == "inbox") unread = 0
            },
            header = {
                PantrixIconButton(
                    imageVector = PantrixIcons.Menu,
                    contentDescription = "Open menu",
                    onClick = { menus++ },
                    tagKey = "rail_menu"
                )
            },
            tagKey = "mail"
        )
        PantrixText(
            text = when (where) {
                "starred" -> "Starred messages"
                "inbox" -> "Inbox: nothing left unread"
                else -> "Profile and settings"
            } + if (menus > 0) "\nTimes the menu was opened: $menus" else "",
            modifier = Modifier.padding(PantrixTheme.spacing.lg),
            color = PantrixTheme.colors.textSecondary
        )
    }
}
```

### Destinations in the middle, and a footer

`footer` stands at the rail's bottom: here the person who is signed in. `alignment` puts the destinations in the middle of the room between, or at its bottom, near the thumb of someone who holds a tablet in two hands. Change their place with the buttons above; the header and the footer stay.

With `labels = NavigationLabels.Selected` only the destination the app is at has its name written. Rest on another: its name is shown in a tooltip beside the rail.

```kotlin
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.avatar.PantrixAvatar
import com.pantrixui.components.elements.segmentbutton.PantrixSegmentButton
import com.pantrixui.components.elements.segmentbutton.SegmentOption
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.common.NavigationLabels
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("home") }
var alignment by remember { mutableStateOf(Alignment.CenterVertically) }
PantrixSegmentButton(
    options = listOf(
        SegmentOption(value = Alignment.Top, label = "Top", tagKey = "top"),
        SegmentOption(value = Alignment.CenterVertically, label = "Middle", tagKey = "center"),
        SegmentOption(value = Alignment.Bottom, label = "Bottom", tagKey = "bottom")
    ),
    selected = alignment,
    onSelect = { alignment = it },
    tagKey = "rail_alignment"
)
PantrixSurface(modifier = Modifier.fillMaxWidth().height(440.dp), border = PantrixTheme.colors.divider) {
    PantrixNavigationRail(
        items = listOf(
            NavigationItem("home", "Home", PantrixIcons.Home, selectedIcon = PantrixIcons.HomeFilled),
            NavigationItem("alerts", "Alerts", PantrixIcons.Bell, selectedIcon = PantrixIcons.BellFilled),
            NavigationItem("files", "Files", PantrixIcons.Folder, selectedIcon = PantrixIcons.FolderFilled)
        ),
        selected = where,
        onSelect = { where = it },
        footer = { PantrixAvatar(contentDescription = "Ada Yılmaz", initials = "Ada Yılmaz") },
        alignment = alignment,
        labels = NavigationLabels.Selected,
        tagKey = "footer"
    )
}
```

### The destinations scroll in a short rail

Seven destinations in a rail of 220dp: the most a rail takes, in a place too short to show them all. The destinations scroll by themselves; the button in the header does not scroll, it stays where it is. Scroll the rail up: it goes down as far as "About".

The badge on "Starred" writes its count short with `compact = true`, by the thousand, in the theme's language: "18.4K", "18,4 B" in Turkish. The badge on "Folders" is a dot, the 128 on "Profile" becomes "99+", the badge on "Inbox" writes 142 in full with `maxCount = 999`, and "Calendar" cannot be pressed.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(220.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = SEVEN,
            selected = where,
            onSelect = { where = it },
            header = {
                PantrixIconButton(
                    imageVector = PantrixIcons.Menu,
                    contentDescription = "Open menu",
                    onClick = {},
                    tagKey = "short_menu"
                )
            },
            tagKey = "short"
        )
    }
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

### By colour alone

With `NavigationIndicator.None` no pill is drawn: the current destination's icon and label are in the theme's `primary` colour, and the others in the secondary text colour. The press and the focus ring are still drawn in the pill's room.

The frame is 440dp: the seven destinations fit at their preset sizes and the rail does not scroll.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.navigation.common.NavigationIndicator
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.NavigationRailStyle
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(440.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = SEVEN,
            selected = where,
            onSelect = { where = it },
            style = NavigationRailStyle(indicator = NavigationIndicator.None),
            tagKey = "tint"
        )
    }
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

### Style: width, gaps and the label's type

`style` changes the rail's sizes, `labelStyle` the type the labels are set in; only the fields that are given change. The first rail is the preset: 80dp wide, its destinations 56dp tall and 4dp apart. The second is 96dp wide, its destinations 64dp tall and 12dp apart, 16dp in from the top and the bottom; its labels are set in `caption`.

The second rail has no line along its end edge either: `divider = false`. In the third the pill goes round the icon and the label together (`indicatorHoldsLabel = true`), and its corners are the theme's middle ones (`indicatorShape`): the label takes the colour that reads on the pill.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.NavigationRailStyle
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.shape.ShapeRole

val destinations = SEVEN.take(4)
var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(340.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = destinations,
            selected = where,
            onSelect = { where = it },
            tagKey = "usual"
        )
        PantrixNavigationRail(
            items = destinations,
            selected = where,
            onSelect = { where = it },
            labelStyle = PantrixTheme.typography.caption,
            style = NavigationRailStyle(
                width = 96.dp,
                itemMinHeight = 64.dp,
                itemSpacing = 12.dp,
                verticalPadding = 16.dp,
                divider = false
            ),
            tagKey = "wide"
        )
        PantrixNavigationRail(
            items = destinations,
            selected = where,
            onSelect = { where = it },
            style = NavigationRailStyle(
                width = 88.dp,
                indicatorWidth = 72.dp,
                indicatorHeight = 52.dp,
                indicatorShape = ShapeRole.Medium,
                indicatorHoldsLabel = true
            ),
            tagKey = "held"
        )
    }
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

### On a role's fill, with its header

Where `container` is one of the theme's role colours, the theme knows what reads on it: `content` was not given, and the destinations were written in the colour the theme pairs with the role's. The destination that cannot be pressed is written in a share of that colour, and the line along the edge comes from it too.

The icon and the text in the header name no colour either: on the theme's own fill they would be in their own default colours, and here they are in the colour that is written on the rail.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.elements.icon.PantrixIcon
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.navigation.common.NavigationColors
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(340.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = SEVEN.take(4),
            selected = where,
            onSelect = { where = it },
            colors = NavigationColors(container = PantrixTheme.colors.primary.color),
            header = {
                PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null)
                PantrixText(text = "Acme", style = PantrixTheme.typography.footnote)
            },
            tagKey = "role"
        )
    }
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

### In its own colours

A rail in a colour the theme does not have: the app's own purple. The fill (`container`) and the colour that reads on it (`content`) are given together; the other destinations, the one that cannot be pressed and the line along the edge come from that colour. The pill and the icon on it were given too (`selectedContainer`, `selectedContent`).

The same `NavigationColors` can be given to a `PantrixNavigationBar` too: the bar and the rail are painted with one set of colours.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.navigation.common.NavigationColors
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

val own = ownColors()
var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(440.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = SEVEN,
            selected = where,
            onSelect = { where = it },
            colors = NavigationColors(
                container = own.color,
                content = own.onColor,
                selectedContainer = own.container,
                selectedContent = own.onContainer
            ),
            tagKey = "own"
        )
    }
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

What the code calls of the demo app itself, which an app writes for itself:

- `ownColors`: The "app's own colour" of the examples: a purple that is in none of the theme's roles. It is there to show what changes when a component is given `colors`; given one of the theme's roles, nobody could tell whether the colour came from the component's tone or from the parameter.

### Behind the system bars

`insets` is the room the rail keeps clear at its top, its bottom and its start edge: the fill runs behind that room, and the header and the destinations stay out of it. On a real screen `PantrixScaffold` gives the insets to its side bar, and the rail runs behind the system bars.

There is no scaffold here: the 24dp strip at the top stands in for the system's status bar. The rail's fill goes on behind the strip, and the menu button starts under it.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.components.navigation.common.NavigationItem
import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var where by rememberSaveable { mutableStateOf("search") }
PantrixSurface(modifier = Modifier.fillMaxWidth().height(340.dp), border = PantrixTheme.colors.divider) {
    Row {
        PantrixNavigationRail(
            items = SEVEN.take(4),
            selected = where,
            onSelect = { where = it },
            header = {
                PantrixIconButton(
                    imageVector = PantrixIcons.Menu,
                    contentDescription = "Open menu",
                    onClick = {},
                    tagKey = "menu"
                )
            },
            insets = PaddingValues(top = 24.dp),
            tagKey = "insets"
        )
    }
    // A strip in the place of the system's status bar: the rail's fill goes on behind it.
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(24.dp)
            .background(PantrixTheme.colors.textSecondary.copy(alpha = 0.16f))
    )
}

private val SEVEN = listOf(
    NavigationItem(
        key = "starred",
        label = "Starred",
        icon = PantrixIcons.Star,
        badge = ItemBadge(
            contentDescription = "18,400 starred messages",
            count = 18_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    NavigationItem(
        key = "folders",
        label = "Folders",
        icon = PantrixIcons.Folder,
        badge = ItemBadge(contentDescription = "New files")
    ),
    NavigationItem(key = "search", label = "Search", icon = PantrixIcons.Search),
    NavigationItem(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar, enabled = false),
    NavigationItem(
        key = "profile",
        label = "Profile",
        icon = PantrixIcons.Person,
        badge = ItemBadge(contentDescription = "128 notifications", count = 128)
    ),
    NavigationItem(
        key = "inbox",
        label = "Inbox",
        icon = PantrixIcons.Inbox,
        badge = ItemBadge(
            contentDescription = "142 unread",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    NavigationItem(key = "info", label = "About", icon = PantrixIcons.Info)
)
```

## API

### PantrixNavigationRail

`import com.pantrixui.components.navigation.navigationrail.PantrixNavigationRail`, from `com.pantrixui:components`

```kotlin
@Composable
fun PantrixNavigationRail(
    items: List<NavigationItem>,
    selected: String?,
    onSelect: (key: String) -> Unit,
    modifier: Modifier = Modifier,
    labelStyle: TextStyle = PantrixTheme.typography.footnote,
    style: NavigationRailStyle? = null,
    colors: NavigationColors? = null,
    header: (@Composable ColumnScope.() -> Unit)? = null,
    insets: PaddingValues = PaddingValues(),
    footer: (@Composable ColumnScope.() -> Unit)? = null,
    alignment: Alignment.Vertical = Alignment.Top,
    labels: NavigationLabels = NavigationLabels.Always,
    tagKey: String? = null
)
```

The app's top-level destinations down the start edge of a wide window, with the one the app is at marked: the navigation bar's place on a tablet, an open foldable or a desktop window.

It takes a bar's destinations and is told where the app is as a bar is: the key of the current destination in `selected`, and a press reported in `onSelect`, the current destination's too. A screen that shows a bar in a narrow window and a rail in a wide one gives both the one list, and the one set of colours.

The destinations stand one under another from the top, under an optional `header`: a button that opens a menu, or the screen's main action. A `footer` stands at the rail's bottom, for what is not a destination of the app's: its settings, or the person who is signed in. Where the destinations are taller than the room between the two they scroll, and the two stay; where they are not, `alignment` says where in it they stand. A destination is a tab to a screen reader, which says its label, then what its badge says, and whether it is the one selected.

Each destination is a stop of Tab's, and the up and the down arrow take the focus from one to the next without choosing it: Enter or Space does.

The rail is as tall as the room it is given, which has to have an end: a scaffold's side bar has. There it is given the scaffold's `insets`: its fill runs behind the system's bars, and what it holds stays clear of them.

Parameters:

- `items: List<NavigationItem>`: the destinations, in order: three to seven of them is what a rail is made for, though nothing counts them.
- `selected: String?`: the key of the destination the app is at, or null where it is at none of them.
- `onSelect: (key: String) -> Unit`: told the key of a destination that is pressed, the current one's too.
- `modifier: Modifier`: applied to the rail.
- `labelStyle: TextStyle`: the type the labels are set in: the theme's `footnote` unless given. Their colour is the rail's.
- `style: NavigationRailStyle?`: this call's own style: over every enclosing one and under the density. Only the fields it sets change, on every platform.
- `colors: NavigationColors?`: this call's own colours. Only the ones it sets change; the rest stay the theme's.
- `header: (@Composable ColumnScope.() -> Unit)?`: over the destinations, in the middle of the rail's width. A text or an icon in it that names no colour of its own has its own default on the theme's fill, and what is written on the rail on a fill of the caller's.
- `insets: PaddingValues`: the room the rail keeps clear at its top, its bottom and its start, with its fill behind it: what a scaffold gives its side bar.
- `footer: (@Composable ColumnScope.() -> Unit)?`: under the destinations, at the bottom of the rail and in the middle of its width. What is in it takes its colour as the `header`'s does.
- `alignment: Alignment.Vertical`: where the destinations stand in the room the header and the footer leave: at its top, or in its middle or at its bottom, nearer the hand that holds a tablet.
- `labels: NavigationLabels`: which destinations write their label under their icon: every one unless told otherwise. One that writes none is named by it for a screen reader, and shows it in a tooltip at the rail's end.
- `tagKey: String?`: a locale-independent key for automation: the rail's tag is `NavigationRail_<tagKey>`, and its destinations are named inside it, `NavigationRail_<tagKey>.Item_<destination's key>`.

### NavigationItem

`import com.pantrixui.components.navigation.common.NavigationItem`, from `com.pantrixui:components`

```kotlin
class NavigationItem(
    public val key: String,
    public val label: String,
    public val icon: ImageVector,
    public val selectedIcon: ImageVector? = null,
    public val badge: ItemBadge? = null,
    public val enabled: Boolean = true,
    public val tagKey: String? = null
)
```

One of the app's top-level destinations: an icon with its label under it. A navigation bar and a navigation rail take the same destinations, so a screen can show one list of them along the bottom of a narrow window and down the side of a wide one.

Parameters:

- `key: String`: What the bar's or the rail's `selected` holds and its `onSelect` reports. It is the same in every language, so a translated screen still knows where it is, and the same destination has the same key wherever it is shown.
- `label: String`: The visible text under the icon, and the destination's name for a screen reader.
- `icon: ImageVector`: Drawn over the label, in the colour of what the destination is. A screen reader passes over it.
- `selectedIcon: ImageVector?`: Drawn in place of `icon` while the app is at this destination, a filled form of it, or null for the same icon.
- `badge: ItemBadge?`: A count or a dot on the icon, or null for none.
- `enabled: Boolean`: Whether the destination can be pressed. One that cannot is drawn in the disabled text's colour.
- `tagKey: String?`: The destination's automation key, the same in every language, where it is to be another than `key`: the destination is `Item_<tagKey>`, inside the tag of a bar or a rail that has a key, as `NavigationBar_main.Item_inbox`.

### ItemBadge

`import com.pantrixui.components.elements.badge.ItemBadge`, from `com.pantrixui:components`

```kotlin
class ItemBadge(
    public val contentDescription: String?,
    public val count: Long? = null,
    public val tone: BadgeTone = BadgeTone.Danger,
    public val colors: BadgeColors? = null,
    public val maxCount: Int = 99,
    public val compact: Boolean = false
)
```

A badge on an item of a component that draws its items itself: a tab, a destination of a navigation bar, a rail or a sidebar. It is a count, or a dot where there is nothing to count.

Where it stands is the component's: after a tab's label, taking its room from the label where the tab is narrow, or on a destination's icon, at the corner where lines end. It is a `PantrixBadge` in every one of them, as large as that is and in its colours, on an item of any state.

A screen reader hears `contentDescription` after the item's label, as a part of the item: "Inbox, 3 unread". A number alone would say nothing of what it counts, so the badge is silent without a description, which is right only where the label says it already. It has no default for that reason: null is a decision.

```kotlin
TabItem(label = "Inbox", badge = ItemBadge(contentDescription = "3 unread", count = 3))
```

Parameters:

- `contentDescription: String?`: What a screen reader says of the badge, after the item's label, or null to say nothing.
- `count: Long?`: The number to show, or null for a dot. Above `maxCount` it reads that number and a plus, as a badge's does: `99+` unless told. A Long, as a log's entries can pass what an Int holds; the constructor that takes an Int makes the same badge. A count below zero is drawn as `0`.
- `tone: BadgeTone`: The colour role the badge is filled from.
- `colors: BadgeColors?`: The badge's own colours, in place of its tone's: the ones it sets, with the tone's for the rest.
- `maxCount: Int`: The largest number that is written out, as a `PantrixBadge`'s: an item whose count runs into the hundreds, as a queue's jobs, raises it to `999` and reads `186` where `99+` would hide how many. It has to be positive, and a `compact` badge has none. A bar's destination is narrow: a count of three digits is as wide as its icon.
- `compact: Boolean`: Whether the count is written short, by the thousand, as a card writes its figure: `884.4K` and `1.2M`, in the theme's language as `PantrixStrings.compact` writes it, `884,4 B` in Turkish. Below a thousand it is written whole, and `maxCount` does not cut it. A screen reader still hears `contentDescription`.

Another constructor:

```kotlin
constructor(
    contentDescription: String?,
    count: Int?,
    tone: BadgeTone = BadgeTone.Danger,
    colors: BadgeColors? = null,
    maxCount: Int = 99,
    compact: Boolean = false
)
```

The badge of a count that is an Int, as most are: the same badge as the one of that count as a Long.

Its parameters:

- `contentDescription: String?`: what a screen reader says of the badge, as `ItemBadge.contentDescription`.
- `count: Int?`: the number to show, or null for a dot, as `ItemBadge.count`.
- `tone: BadgeTone`: the colour role the badge is filled from.
- `colors: BadgeColors?`: the badge's own colours, in place of its tone's.
- `maxCount: Int`: the largest number that is written out, as `ItemBadge.maxCount`.
- `compact: Boolean`: whether the count is written short, by the thousand, as `ItemBadge.compact`.

### NavigationIndicator

`import com.pantrixui.components.navigation.common.NavigationIndicator`, from `com.pantrixui:components`

```kotlin
enum class NavigationIndicator
```

What marks the destination the app is at, in a navigation bar or a navigation rail.

Entries:

- `Pill`: A pill behind the destination's icon, in the primary role's container: every platform's own bar and rail.
- `None`: No shape: the destination's icon and its label are in the brand's colour, as a tab bar's are on iOS. A style that asks for it gets it; no platform's own bar or rail does.
- `Underline`: No shape behind the icon, as with `None`, and a short line under the current destination's label in the same colour, as a design that marks its tabs with a bar under them does: a bar's alone, which a rail draws as `None`.

### NavigationRailStyle

`import com.pantrixui.components.navigation.navigationrail.NavigationRailStyle`, from `com.pantrixui:components`

```kotlin
class NavigationRailStyle(
    public val width: Dp = Dp.Unspecified,
    public val indicatorWidth: Dp = Dp.Unspecified,
    public val indicatorHeight: Dp = Dp.Unspecified,
    public val iconSize: IconSizeSpec = IconSizeSpec.Unspecified,
    public val labelGap: Dp = Dp.Unspecified,
    public val itemMinHeight: Dp = Dp.Unspecified,
    public val itemSpacing: Dp = Dp.Unspecified,
    public val headerGap: Dp = Dp.Unspecified,
    public val verticalPadding: Dp = Dp.Unspecified,
    public val indicator: NavigationIndicator? = null,
    public val divider: Boolean? = null,
    public val indicatorShape: ShapeSpec = ShapeSpec.Unspecified,
    public val indicatorHoldsLabel: Boolean? = null
) : PantrixStyle<NavigationRailStyle>
```

`PantrixNavigationRail`'s geometry, and how it marks the destination the app is at.

The rail is the same on every platform, and its destinations are a navigation bar's: 80dp wide beside a hairline, with a pill of 56dp by 28dp behind the current destination's icon, an icon of the icon size scale's `lg` and 4dp over the label. The destinations stand one under another from the top, 56dp tall each and 4dp apart, under a header 8dp over them.

The pill's room takes the press and the focus ring, where a pill is drawn and where none is. With `indicatorHoldsLabel` it is the room of the icon and the label together. The width, the heights and the gaps follow the density; the pill and the icon do not.

Parameters:

- `width: Dp`: How wide the rail is, beside the insets it keeps clear.
- `indicatorWidth: Dp`: How wide the pill behind the current destination's icon is, and the room a press is drawn in.
- `indicatorHeight: Dp`: How tall that pill is.
- `iconSize: IconSizeSpec`: A destination's icon.
- `labelGap: Dp`: Between the pill's room and the label under it.
- `itemMinHeight: Dp`: The least a destination is tall. It is never lower than the platform's touch target, and grows with a larger type.
- `itemSpacing: Dp`: Between one destination and the next.
- `headerGap: Dp`: Between the header and the first destination.
- `verticalPadding: Dp`: Over the header, or the first destination, and under the last.
- `indicator: NavigationIndicator?`: What marks the current destination.
- `divider: Boolean?`: Whether a hairline runs along the rail's end edge, inside its width.
- `indicatorShape: ShapeSpec`: The pill's shape, and that of the press and the focus ring drawn in its room: fully round unless given.
- `indicatorHoldsLabel: Boolean?`: Whether the pill goes round the icon and the label under it, and not behind the icon alone. It is then `indicatorWidth` and `indicatorHeight` large at the least, and the label is written in the icon's colour, the one that reads on the pill.

### NavigationLabels

`import com.pantrixui.components.navigation.common.NavigationLabels`, from `com.pantrixui:components`

```kotlin
enum class NavigationLabels
```

Which destinations of a navigation bar or a rail write their label under their icon.

A destination that does not write its label is still named by it: a screen reader says it, and a tooltip shows it while a pointer rests on the icon, while the keyboard's focus is on it and after a long press.

Entries:

- `Always`: Every destination writes its label: what a bar along the bottom and a rail do unless told otherwise.
- `Selected`: Only the destination the app is at writes its label, which comes in as its icon moves up to make room for it. Every destination keeps the room of a label, so that none of them grows and nothing beside them moves.
- `Never`: No destination writes its label: the icons alone, as an upright bar has them unless told otherwise.

### NavigationColors

`import com.pantrixui.components.navigation.common.NavigationColors`, from `com.pantrixui:components`

```kotlin
data class NavigationColors(
    public val container: Color = Color.Unspecified,
    public val content: Color = Color.Unspecified,
    public val selectedContainer: Color = Color.Unspecified,
    public val selectedContent: Color = Color.Unspecified,
    public val selectedTint: Color = Color.Unspecified,
    public val divider: Color = Color.Unspecified
)
```

What a navigation bar or a navigation rail is painted with, where it does not take the theme's colours: a colour that is set is used, and one that is left out stays the theme's. The two take the same colours, so a screen that shows one or the other by the window's width paints both with one set.

```kotlin
// The current destination in the success role, the rest as the theme has it.
val colors = NavigationColors(selectedContainer = PantrixTheme.colors.success.container)
PantrixNavigationBar(…, colors = colors)
```

A `container` given here that is one of the theme's role colours brings the colour the theme pairs with it for the destinations, unless `content` is given too, and a `selectedContainer` brings its pair for the icon on it, unless `selectedContent` is given. A fill no role has does not: what reads on it is the caller's to give.

The current destination is marked with a pill, or by colour alone where the style says so, and each has its own colours here: `selectedContainer` and `selectedContent` are the pill and what is on it, and `selectedTint` the colour where there is no pill. Giving the one changes nothing where the other is drawn.

Parameters:

- `container: Color`: The fill, which runs behind the insets that are kept clear. The theme's `surface`.
- `content: Color`: What is written on the fill: the label of the destination the app is at, under its pill, and the icons and labels of the others. On the theme's own fill the first is the theme's `textPrimary` and the others its `textSecondary`. On a fill of the caller's, and where this is given, all of them are this colour, and where no pill marks the current destination, the others are a share of it.
- `selectedContainer: Color`: The pill behind the current destination's icon, where the style draws one. The primary role's `container`.
- `selectedContent: Color`: The current destination's icon on its pill: the colour that reads on `selectedContainer`. The primary role's `onContainer`.
- `selectedTint: Color`: The current destination's icon and its label where the style draws no pill, and colour alone marks it: a colour that reads on `container`. The primary role's `color` on the theme's own fill where no `content` is given, and `content` where it is given or on a fill of the caller's, where nothing says that the brand's colour reads.
- `divider: Color`: The hairline along a bar's top edge or a rail's end edge, where the style draws one. The theme's `divider` on the theme's own grounds. On a fill, where that line would not read, a share of `content`: the edge a subtle button has.
