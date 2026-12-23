# Page Scaffold

A screen inside an app's shell: its name and what it can do at its top, and under them what it shows. The shell is built once with a `PantrixScaffold`, its navigation along the bottom of a narrow window and down the side of a wide one; this frames each of its screens. The pages on this page stand inside a bordered surface, so that their edges show. The card's window picker shows the same page narrow and wide.

- `PantrixPageScaffold` (`com.pantrixui.components.container.page`, `com.pantrixui:components`): A screen inside the app's shell: its title and actions at the top, a header, and its content kept clear of the bars and the keyboard, as wide as reads well. Keywords: screen, page layout, page header, app bar, toolbar, screen frame.

## Features

- **Bar.** The page draws its own `PantrixTopBar`, the scaffold none: as the page changes, the title goes with it. The bar holds `title`, `subtitle`, a back button where `onBack` is given, and the actions. The bar's title starts where the content does, at the page's margin. When the content scrolls under the bar, a line is drawn along the bar's bottom edge.
- **The title in a wide page.** With `titlePlacement = PageTitlePlacement.Adaptive` there is no bar from Expanded on: the title is written large at the top of the content, the subtitle under it, and the actions beside it are buttons with their labels. In a narrower page they are in the bar. With `PageTitlePlacement.Content` the title is in the content at every width and the page has no bar at all: a page of a shell that draws its own bar.
- **Large title.** With `largeTitle` the title is written large under the bar, and goes up into the bar as the content scrolls; the same on every platform.
- **Over the title.** `overline` stands over the title, as far from it as the subtitle: the trail back to where the page was opened, what the page belongs to. With the title in the bar it leads the content, over the `header`.
- **The page's own heading.** `heading` stands in the place of the title and the subtitle while the title is in the content: a project's mark before its name, its status beside it, lines of its details under it. The `overline` stays over it, the back button before it, the actions after it. `title` still names the page, for a screen reader, the window and the event; the heading makes its own name the page's heading with `TextRole.Heading`. While the title is in the bar, the bar writes `title` and `heading` is not drawn.
- **The head's ground.** `colors`' `head` is the ground, from edge to edge, of what stands still at the top of a page with no bar: the heading and the `header` over content that scrolls itself (`PageScroll.None`), and the sticky header. The page's ground where it is not given.
- **Under the title.** `header` stands under the title and scrolls with the content: a description, a notice. `stickyHeader` stays under the bar: tabs, a search, filters. The line is under it then.
- **Actions.** `actions` are laid out by the room: buttons with their labels in a wide page, the primary one filled; icons in a Compact one, their names in a tooltip and for a screen reader. What has no room, and in a Compact page what has no icon, is in the "…" menu, in the order given. `onAction` is told the key of the one pressed. `trailing` stands after them all the time: the app's own buttons.
- **Scroll.** With `PageScroll.Page` the title, `header` and the content scroll together. With `PageScroll.None` the content fills the room under the bar and scrolls itself, and takes the room it is to keep with `contentPadding`. A list's page is `PantrixLazyPageScaffold`: its title and `header` are the list's first rows, and its rows read the list's room from `contentPadding` (`LazyPageScope`).
- **Width.** By default (`PageWidth.Full`) the page takes its whole width, in a wide window too: cards, a table, a dashboard. `PageWidth.Content` keeps a page that is read to the theme's content width, in line with the title.
- **Room and keyboard.** The page reads the room of the `PantrixScaffold` around it itself (`LocalPantrixScaffoldPadding`) and hands none of it on: a page inside a page does not leave the same room again. The page ends above the keyboard; a field that takes the focus is not left behind a bottom bar.
- **The window's title.** The page names the tab on the web, the window on the desktop, after itself (`PantrixWindowTitle`); the app adds its own name with `LocalPantrixWindowTitleFormat`. A page inside a page, as the examples on this page are, leaves the title to the outer one.
- **Screen reader, event and tags.** The title is the page's heading and the pane's name. A page given a `tagKey` reports a `show` event each time it opens, with its tag, not its title; what is put inside it is in `TestScope(tagKey)`.

## Usage

### A page of the app's admin

```kotlin
PantrixPageScaffold(
    title = stringResource(Res.string.orders),
    subtitle = stringResource(Res.string.orders_open, openCount),
    actions = listOf(
        PageAction(key = "new", label = stringResource(Res.string.new_order), icon = PantrixIcons.Plus, primary = true),
        PageAction(key = "export", label = stringResource(Res.string.export), icon = PantrixIcons.Download)
    ),
    onAction = { key -> if (key == "new") onNewOrder() else onExport() },
    titlePlacement = PageTitlePlacement.Adaptive,
    tagKey = "orders"
) {
    OrdersSummary(orders)
}
```

### Tabs that stay under the bar, and a table that scrolls itself

```kotlin
PantrixPageScaffold(
    title = stringResource(Res.string.products),
    onBack = onBack,
    stickyHeader = { ProductTabs(tab, onTabChange = { tab = it }) },
    scroll = PageScroll.None,
    tagKey = "products"
) {
    ProductsTable(products, contentPadding = contentPadding)
}
```

### A form opened from a list, with the way back over its title

```kotlin
PantrixPageScaffold(
    title = stringResource(Res.string.new_order),
    titlePlacement = PageTitlePlacement.Content,
    width = PageWidth.Centered,
    overline = {
        PantrixBreadcrumb(
            items = listOf(
                BreadcrumbItem(key = "orders", label = stringResource(Res.string.orders)),
                BreadcrumbItem(key = "new", label = stringResource(Res.string.new_order))
            ),
            onSelect = { onBack() },
            style = BreadcrumbStyle(minHeight = 20.dp, separator = BreadcrumbSeparator.Slash),
            tagKey = "trail"
        )
    },
    tagKey = "new_order"
) {
    OrderForm(form)
}
```

## Examples

### A page of an admin

The orders page of an admin panel. `titlePlacement = PageTitlePlacement.Adaptive`: choose "Wide" in the card's picker, and the title and the actions go down to the top of the content and the bar goes; in "Narrow" they are in the bar and the actions turn into icons. "Archive" has no icon: in a narrow page it is in the "…" menu. The key of the action pressed is written in the page.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.card.PantrixCard
import com.pantrixui.components.container.page.PageAction
import com.pantrixui.components.container.page.PageTitlePlacement
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var pressed by rememberSaveable { mutableStateOf<String?>(null) }
PageExampleFrame {
    PantrixPageScaffold(
        title = "Orders",
        subtitle = "12 open",
        actions = listOf(
            PageAction(key = "new", label = "New order", icon = PantrixIcons.Plus, primary = true),
            PageAction(key = "export", label = "Export", icon = PantrixIcons.Download),
            PageAction(key = "archive", label = "Archive")
        ),
        onAction = { pressed = it },
        header = {
            PantrixText("Orders of the last 30 days", color = PantrixTheme.colors.textSecondary)
        },
        titlePlacement = PageTitlePlacement.Adaptive,
        tagKey = "orders"
    ) {
        PantrixText(pressed?.let { "Last pressed: $it" } ?: "No action pressed yet")
        repeat(5) { index ->
            PantrixCard(modifier = Modifier.fillMaxWidth().padding(top = 8.dp)) {
                PantrixText("Order #${1040 + index}", modifier = Modifier.padding(16.dp))
            }
        }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### Tabs under the bar, a list that scrolls itself

The tabs stand under the bar (`stickyHeader`), the list scrolls itself (`scroll = PageScroll.None`) and takes the room the page leaves with `contentPadding`: its last row inside the room, the margin inside the rows. Scroll the list: the line shows under the tabs. Press the back button and the subtitle counts.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageScroll
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var tab by rememberSaveable { mutableIntStateOf(0) }
var backs by rememberSaveable { mutableIntStateOf(0) }
val tabs = listOf(TabItem("All"), TabItem("On sale"), TabItem("Sold out"))
PageExampleFrame {
    PantrixPageScaffold(
        title = "Products",
        subtitle = if (backs == 0) null else "Back presses: $backs",
        onBack = { backs++ },
        stickyHeader = { PantrixTabs(tabs = tabs, selectedIndex = tab, onSelect = { tab = it }, tagKey = "stock") },
        scroll = PageScroll.None,
        tagKey = "products"
    ) {
        LazyColumn(contentPadding = contentPadding, verticalArrangement = Arrangement.spacedBy(12.dp)) {
            items(List(20) { "${tabs[tab].label}: product ${it + 1}" }) { product -> PantrixText(product) }
        }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### A large title and a list

A list's page: `PantrixLazyPageScaffold`. Its rows are composed as they come into view; `header` is the list's first row. `largeTitle = true`: the title is written large under the bar and goes up into it as the list scrolls. `trailing` puts the app's own button at the bar's end. `width = PageWidth.Content`: a list that is read stays at the theme's content width in a wide window. `contentPadding` is the room the list keeps at its edges: each row says it with `Modifier.scrollPadding`, and a row that takes the focus by the keyboard does not stay behind a bar at the bottom.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.lazy.items
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageWidth
import com.pantrixui.components.container.page.PantrixLazyPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.a11y.scrollPadding
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

PageExampleFrame {
    PantrixLazyPageScaffold(
        title = "Inbox",
        trailing = {
            PantrixIconButton(PantrixIcons.Search, contentDescription = "Search", onClick = {}, tagKey = "search")
        },
        header = { PantrixText("4 unread messages", color = PantrixTheme.colors.textSecondary) },
        largeTitle = true,
        width = PageWidth.Content,
        verticalArrangement = Arrangement.spacedBy(12.dp),
        tagKey = "inbox"
    ) {
        val shown = Modifier.scrollPadding(contentPadding)
        items(List(30) { "Message ${it + 1}" }) { message -> PantrixText(message, modifier = shown) }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### Inside a shell, with measures of its own

A page inside a shell: the `PantrixScaffold` has a bottom bar, the page reads its room itself and leaves its last row above the bar. `padding` is that even when it is not given (`LocalPantrixScaffoldPadding.current`); it is written out here. `style` changes the page's margin and the room between its sections.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageScaffoldStyle
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.scaffold.LocalPantrixScaffoldPadding
import com.pantrixui.components.container.scaffold.PantrixScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

PageExampleFrame {
    PantrixScaffold(
        bottomBar = { insets ->
            PantrixSurface(modifier = Modifier.fillMaxWidth().padding(insets).height(56.dp)) {
                PantrixText("Bottom bar", modifier = Modifier.align(Alignment.Center))
            }
        }
    ) {
        PantrixPageScaffold(
            title = "Settings",
            header = { PantrixText("A margin of 24 dp, 8 dp between the sections") },
            padding = LocalPantrixScaffoldPadding.current,
            style = PageScaffoldStyle(horizontalPadding = 24.dp, sectionGap = 8.dp),
            tagKey = "settings"
        ) {
            repeat(12) { index -> PantrixText("Setting ${index + 1}", modifier = Modifier.padding(vertical = 8.dp)) }
        }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### Inside a shell with a bar of its own

A page inside a shell that draws its own bar: the shell's bar holds the app's name and its documents' tabs, and the page has no second bar. `titlePlacement = PageTitlePlacement.Content`: the title is at the top of the content at every width, in a large type, with its action beside it as a button; the window's title, the `show` event and the escape from the keyboard stay the page's. In a wide window the title stands in the theme's display type with `titleStyle`, and the line under it in callout with `subtitleStyle`, as on a start screen. `PageWidth.Centered`: the page stands at the theme's content width, in the middle with its heading; only a Large window shows it, since the content's width is bounded from there. `PageScaffoldStyle`'s `headingGap` puts 8 dp between the title and the line under it, and `subtitleMaxWidth` keeps that line to 720 dp at the most. Switch to "Narrow" in the card's picker: the title is still in the content, in the theme's headline.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageAction
import com.pantrixui.components.container.page.PageScaffoldStyle
import com.pantrixui.components.container.page.PageTitlePlacement
import com.pantrixui.components.container.page.PageWidth
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.scaffold.PantrixScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.adaptive.WindowWidthClass
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

PageExampleFrame {
    val wide = PantrixTheme.window.widthClass != WindowWidthClass.Compact
    PantrixScaffold(
        topBar = { insets ->
            PantrixSurface(modifier = Modifier.fillMaxWidth().padding(insets).height(48.dp)) {
                PantrixText("The app's own bar", modifier = Modifier.align(Alignment.Center))
            }
        }
    ) {
        PantrixPageScaffold(
            title = "Paste anything",
            subtitle = "JSON, CSV, YAML or plain text",
            actions = listOf(
                PageAction(key = "open", label = "Open a file", icon = PantrixIcons.Folder, primary = true)
            ),
            titlePlacement = PageTitlePlacement.Content,
            titleStyle = if (wide) PantrixTheme.typography.display else null,
            subtitleStyle = if (wide) PantrixTheme.typography.callout else null,
            width = PageWidth.Centered,
            style = PageScaffoldStyle(headingGap = 8.dp, subtitleMaxWidth = 720.dp),
            tagKey = "start"
        ) {
            PantrixText("The text pasted is read here.", color = PantrixTheme.colors.textSecondary)
        }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### A form with the way back over its title

A form opened from a list: over its title stands a trail back to where it was opened (`overline`). The trail starts in line with the title and stands as far from it as the subtitle does: the room between them is `PageScaffoldStyle`'s `headingGap`. With the title in the content (`PageTitlePlacement.Content`) the trail is over the title; with the title in the bar it leads the content. What is put in `overline` is in the page's `TestScope`: the trail is tagged `new_project.Breadcrumb_trail`.

Press "Projects" in the trail: the page writes how many times it went back. Switch to "Narrow" in the card's selector: the title is still in the content, and the trail over it.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.lazy.items
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageScaffoldStyle
import com.pantrixui.components.container.page.PageTitlePlacement
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.link.LinkUnderline
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.navigation.breadcrumb.BreadcrumbItem
import com.pantrixui.components.navigation.breadcrumb.BreadcrumbSeparator
import com.pantrixui.components.navigation.breadcrumb.BreadcrumbStyle
import com.pantrixui.components.navigation.breadcrumb.PantrixBreadcrumb
import com.pantrixui.foundation.theme.PantrixTheme

var backs by rememberSaveable { mutableIntStateOf(0) }
PageExampleFrame {
    PantrixPageScaffold(
        title = "New project",
        subtitle = "A project is the data an app collects",
        titlePlacement = PageTitlePlacement.Content,
        style = PageScaffoldStyle(headingGap = 4.dp),
        overline = {
            PantrixBreadcrumb(
                items = listOf(
                    BreadcrumbItem(key = "projects", label = "Projects"),
                    BreadcrumbItem(key = "new", label = "New project")
                ),
                onSelect = { backs++ },
                textStyle = PantrixTheme.typography.footnote,
                style = BreadcrumbStyle(
                    separatorSize = 12.dp,
                    minHeight = 20.dp,
                    linkUnderline = LinkUnderline.OnHover,
                    separator = BreadcrumbSeparator.Slash
                ),
                tagKey = "trail"
            )
        },
        tagKey = "new_project"
    ) {
        PantrixText(if (backs == 0) "Not gone back yet" else "Gone back to the projects: $backs")
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### A form with a column width of its own

A form with a column width of its own: `width = PageWidth.Centered` puts the column in the middle of the page, and `PageScaffoldStyle`'s `maxContentWidth` says how wide it runs at most; here 480dp, in place of the theme's content width. The heading stands in the middle with the column. Where the room is narrower than the column, the column takes the room and the page's margins stay around it.

Switch to "Wide" in the card's picker: the card stays at 480dp and in the middle; in "Narrow" it takes the page's width.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.card.PantrixCard
import com.pantrixui.components.container.page.PageScaffoldStyle
import com.pantrixui.components.container.page.PageTitlePlacement
import com.pantrixui.components.container.page.PageWidth
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

PageExampleFrame {
    PantrixPageScaffold(
        title = "Profile",
        subtitle = "Your name and email address",
        titlePlacement = PageTitlePlacement.Content,
        width = PageWidth.Centered,
        style = PageScaffoldStyle(maxContentWidth = 480.dp),
        tagKey = "profile"
    ) {
        PantrixCard(modifier = Modifier.fillMaxWidth(), tagKey = "form") {
            PantrixText("Ada Lovelace")
            PantrixText("ada@example.com", color = PantrixTheme.colors.textSecondary)
        }
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### A page with a heading of its own

A project's page with a heading of its own (`heading`): its mark before its name, its status beside it, its app id and platform under it. The heading stands in the place of a plain title and subtitle; the action stays after it. The page's name is still its `title`, which a screen reader announces; the name in the heading is the page's heading with `TextRole.Heading`. What is put in the heading is in the page's `TestScope`: the status's tag is `project.Tag_status`. The content scrolls itself (`PageScroll.None`) and the heading stands over it; the head's ground is the cards' surface (`PageScaffoldColors`), apart from the ground under it.

Press the status's tag: the project goes between active and inactive.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.page.PageAction
import com.pantrixui.components.container.page.PageScaffoldColors
import com.pantrixui.components.container.page.PageScroll
import com.pantrixui.components.container.page.PageTitlePlacement
import com.pantrixui.components.container.page.PantrixPageScaffold
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.elements.avatar.PantrixAvatar
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.elements.text.TextRole
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var active by rememberSaveable { mutableStateOf(true) }
PageExampleFrame {
    PantrixPageScaffold(
        title = "Pantrix Pay",
        actions = listOf(PageAction(key = "key", label = "New key", icon = PantrixIcons.Plus, primary = true)),
        titlePlacement = PageTitlePlacement.Content,
        scroll = PageScroll.None,
        colors = PageScaffoldColors(head = PantrixTheme.colors.surface),
        heading = {
            Row(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
                PantrixAvatar(contentDescription = null, initials = "P", size = 40.dp)
                Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.xs)) {
                    Row(
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
                    ) {
                        PantrixText(
                            text = "Pantrix Pay",
                            style = PantrixTheme.typography.headline,
                            role = TextRole.Heading(level = 1)
                        )
                        PantrixTag(
                            text = if (active) "Active" else "Inactive",
                            tone = if (active) TagTone.Success else TagTone.Neutral,
                            dot = true,
                            onClick = { active = !active },
                            tagKey = "status"
                        )
                    }
                    PantrixText(
                        text = "io.pantrix.pay · iOS",
                        style = PantrixTheme.typography.footnote,
                        color = PantrixTheme.colors.textSecondary
                    )
                }
            }
        },
        tagKey = "project"
    ) {
        PantrixText(
            text = if (active) "The project takes data" else "The project takes no data",
            modifier = Modifier.padding(contentPadding)
        )
    }
}

@Composable
private fun PageExampleFrame(content: @Composable () -> Unit) {
    PantrixSurface(
        modifier = Modifier.fillMaxWidth().height(PAGE_EXAMPLE_HEIGHT),
        border = PantrixTheme.colors.divider
    ) {
        Box { content() }
    }
}

private val PAGE_EXAMPLE_HEIGHT = 420.dp
```

### The window's title

The window's title is given without a page too: `PantrixWindowTitle` says the screen's name, and `LocalPantrixWindowTitleFormat` how it is written as the window's. Turn the switch on: on the web the tab's title, on the desktop the window's, becomes "Reports — Admin"; turn it off and this page's comes back. Android and iOS show their user no window's title.

```kotlin
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.switchbutton.PantrixSwitchButton
import com.pantrixui.foundation.platform.LocalPantrixWindowTitleFormat
import com.pantrixui.foundation.platform.PantrixWindowTitle
import com.pantrixui.foundation.platform.PantrixWindowTitleFormat

var named by rememberSaveable { mutableStateOf(false) }
PantrixSwitchButton(
    checked = named,
    onCheckedChange = { named = it },
    label = "Name the window \"Reports\"",
    tagKey = "window_title"
)
if (named) {
    CompositionLocalProvider(LocalPantrixWindowTitleFormat provides PantrixWindowTitleFormat { "$it — Admin" }) {
        PantrixWindowTitle("Reports")
    }
}
```

## API

### PantrixPageScaffold

`import com.pantrixui.components.container.page.PantrixPageScaffold`, from `com.pantrixui:components`

```kotlin
@Composable
fun PantrixPageScaffold(
    title: String,
    modifier: Modifier = Modifier,
    subtitle: String? = null,
    onBack: (() -> Unit)? = null,
    actions: List<PageAction> = emptyList(),
    onAction: (key: String) -> Unit = {},
    trailing: (@Composable RowScope.() -> Unit)? = null,
    header: (@Composable () -> Unit)? = null,
    stickyHeader: (@Composable () -> Unit)? = null,
    titlePlacement: PageTitlePlacement = PageTitlePlacement.Bar,
    largeTitle: Boolean = false,
    width: PageWidth = PageWidth.Full,
    scroll: PageScroll = PageScroll.Page,
    padding: PaddingValues = LocalPantrixScaffoldPadding.current,
    style: PageScaffoldStyle? = null,
    titleStyle: TextStyle? = null,
    subtitleStyle: TextStyle? = null,
    overline: (@Composable () -> Unit)? = null,
    heading: (@Composable () -> Unit)? = null,
    colors: PageScaffoldColors? = null,
    tagKey: String? = null,
    content: @Composable PageScaffoldScope.() -> Unit
)
```

A screen inside an app's shell: its title and what it can do at its top, and under them what it shows, kept clear of the shell's bars, of the keyboard and of the window's edges. An app lays its shell out once with a `PantrixScaffold`, its navigation along the bottom of a narrow window and down the side of a wide one, and each of its screens with this.

- **The bar.** The page draws its own `PantrixTopBar`, the scaffold none: as one page slides over another, the title goes with its page. The bar has the page's `title` and `subtitle`, a back button where `onBack` is given, and the `actions`. Its title starts where the content does, at the page's margin. Where the content is scrolled under it the bar draws a line along its bottom edge.

- **The title in a wide page.** With `PageTitlePlacement.Adaptive`, from Expanded on, the page has no bar: its title is a heading at the top of its content, in a large type, the subtitle under it and the actions after it as buttons with their labels, and it scrolls with the content. Narrower, it is in the bar. The page goes by its own width, not the window's, as a scaffold does: a page in a part of a window lays itself out for the room it has. With `PageTitlePlacement.Content` the title is that heading at every width, and the page has no bar at all: a page inside a shell that draws its own bar.

- **A large title.** With `largeTitle`, the bar's title stands under it in a large type, and goes up into the bar as the content scrolls, on every platform.

- **Overline.** `overline` stands over the title where the title is a heading in the page's content, as far from it as the subtitle under it, the style's `headingGap`: the way back to where the page was opened, a breadcrumb, or what the page belongs to. Where the title is in the bar, it leads the content, over the header. It scrolls with the page.

- **A heading of the page's own.** `heading` stands in the place of the title and the subtitle where the title is a heading in the page's content: what a page writes about itself in more than words, such as a project's mark before its name, its status beside it and lines of its details under it. The overline stays over it, the back button before it and the actions after it. `title` still names the page, for a screen reader, the window and the event; the heading marks its own title as the page's heading, with `TextRole.Heading`. Where the title is in the bar, the bar writes `title` and the heading is not drawn.

- **A head of its own ground.** `colors`' `head` is the ground of what stands still at the top of a page with no bar, from the page's edge to its edge: the heading and the header over content that scrolls itself, with `PageScroll.None`, and a sticky header. A page's ground otherwise.

- **Header.** `header` stands under the title and over the content, and scrolls with them: a line of what the page is for, a notice. `stickyHeader` stands under the bar and stays there: tabs, a search, filters. The line of a scrolled page is then under the sticky header.

- **Actions.** `actions` are laid out by the room: in a wide page each a button with its label, the primary one filled; in a Compact one each its icon, its label in a tooltip and for a screen reader. What there is no room for, and in a Compact page what has no icon, is in a menu behind a "…" button, in the order given. `onAction` is told the key of the one pressed. `trailing` stands after them all the time: the app's own buttons, an account.

- **Scroll.** With `PageScroll.Page` the heading, its overline, the header and the content scroll together. With `PageScroll.None` the content fills the room under the bar and scrolls itself, a table or a map, and is given the room to keep as `contentPadding`; the bar's line and a large title follow its scroll. A list's page is a `PantrixLazyPageScaffold`.

- **Width.** With `PageWidth.Full`, the default, what the page shows takes the page's width, in a wide window too. With `PageWidth.Content` it is no wider than the theme's content width, `PantrixTheme.layout.maxContentWidth`, and stands at the start, under the title: a page that is read. With `PageWidth.Centered` it is as wide, in the middle of the page with its heading: a start screen. A page whose design draws a column of its own width, as a form's, gives it as the style's `maxContentWidth`, in place of the theme's.

- **Room.** The page keeps clear of what `padding` says, the enclosing `PantrixScaffold`'s by default: its bars and the window's insets, the bar's room at the top and a bar's along the bottom. At its sides it keeps the theme's page margin, which grows with the window's class, and above and below its content the style's room. What it holds is handed none of the scaffold's padding: a page inside it keeps clear of none of it again.

- **Keyboard and focus.** The page ends above the keyboard, and a field that takes the focus near the bottom is brought up into view over a bar along the bottom, not behind it. The page does not jump as the keyboard shows.

- **The window's title.** The page names the window after itself while it is shown: the browser's tab on the web, the title bar on the desktop (`PantrixWindowTitle`). An app writes its own name after it with `LocalPantrixWindowTitleFormat`. A page inside another page's content, as an example of one is, leaves the window's title to the page it stands in.

- **Screen reader.** The title is the page's heading, and the page's name as it comes into view, which TalkBack says on Android; Compose does not tell VoiceOver a pane's name.

- **Reported shown.** A page with a `tagKey` reports a `show` event to the theme's analytics each time it comes into the composition: an app counts its screens' views by it. On Android an activity built anew, as on a turn of the device, comes into the composition again. The title is never in the event.

- **Automation.** The page is tagged `PageScaffold_<tagKey>`, its bar `TopBar_<tagKey>`, an action `PageScaffold_<tagKey>.Action_<key>` and the "…" button `PageScaffold_<tagKey>.More_actions`, whose menu is `Menu_<tagKey>_actions`. What the app puts in the page, its overline, its header, its sticky header, its content and `trailing`, stands in `TestScope(tagKey)`: a button tagged `save` there is `orders.Button_save`, and an event it reports is on the screen `orders`. While one page gives way to another, and while a back gesture is held, the two pages stand together: a button both show, as one in every page's `trailing`, is tagged twice unless each page has a `tagKey` of its own.

- **Reading direction.** The page is laid out from the start: on the right where the language is read from right to left.

The page takes the room it is given, which is to be bounded both ways: a scaffold's content, or `Modifier.fillMaxSize()`.

Parameters:

- `title: String`: what the page is called: in its bar or its heading, its name for a screen reader, and the window's.
- `modifier: Modifier`: the page's modifier.
- `subtitle: String?`: a line under the title, a count or a state, or null for none.
- `onBack: (() -> Unit)?`: where the page goes back to, as its bar's back button; null where there is nowhere to go back to. The system's back, a gesture or a key, is the app's navigation's to hear.
- `actions: List<PageAction>`: what the page can do, the most used first: laid out by the room, the rest in a menu. Each has a key of its own among them.
- `onAction: (key: String) -> Unit`: told the key of the action pressed.
- `trailing: (@Composable RowScope.() -> Unit)?`: what stands after the actions all the time, in a row: the app's own buttons.
- `header: (@Composable () -> Unit)?`: what stands under the title and over the content, and scrolls with them.
- `stickyHeader: (@Composable () -> Unit)?`: what stands under the bar and stays there as the page scrolls.
- `titlePlacement: PageTitlePlacement`: whether the title is in the bar at every width, in the content of a wide page, or in the content at every width.
- `largeTitle: Boolean`: whether the bar's title stands in a large type under it, and goes up into it as the page scrolls.
- `width: PageWidth`: how wide what the page shows is: the page's, or the content width at the start or in the middle, the style's `maxContentWidth` where it sets one and the theme's otherwise.
- `scroll: PageScroll`: whether the page scrolls, or its content scrolls itself.
- `padding: PaddingValues`: what the page keeps clear of at its edges: the enclosing scaffold's padding by default.
- `style: PageScaffoldStyle?`: the page's geometry, over the theme's.
- `titleStyle: TextStyle?`: the type of the title where it is a heading in the page's content, or null for the theme's headline: a start screen's large title. The bar's title keeps the bar's type.
- `subtitleStyle: TextStyle?`: the type of the line under that heading, or null for the theme's body. The line is in the theme's secondary text unless this sets a colour of its own.
- `overline: (@Composable () -> Unit)?`: what stands over the title where it is a heading in the page's content, and leads the content where the title is in the bar: the way back to where the page was opened, as a breadcrumb.
- `heading: (@Composable () -> Unit)?`: what stands in the place of the title and the subtitle where the title is a heading in the page's content, or null for them: a heading the page draws itself. It is not drawn where the title is in the bar.
- `colors: PageScaffoldColors?`: the page's own colours, or null for the theme's: the ground of a head that stands still.
- `tagKey: String?`: the page's automation key, the same in every language: what the page and its parts are tagged by, the TestScope of what it holds, and the page its `show` event is of.
- `content: @Composable PageScaffoldScope.() -> Unit`: what the page shows, in a column; with `PageScroll.None` it is given the room to keep as `PageScaffoldScope.contentPadding`.

### PantrixLazyPageScaffold

`import com.pantrixui.components.container.page.PantrixLazyPageScaffold`, from `com.pantrixui:components`

```kotlin
@Composable
fun PantrixLazyPageScaffold(
    title: String,
    modifier: Modifier = Modifier,
    subtitle: String? = null,
    onBack: (() -> Unit)? = null,
    actions: List<PageAction> = emptyList(),
    onAction: (key: String) -> Unit = {},
    trailing: (@Composable RowScope.() -> Unit)? = null,
    header: (@Composable () -> Unit)? = null,
    stickyHeader: (@Composable () -> Unit)? = null,
    titlePlacement: PageTitlePlacement = PageTitlePlacement.Bar,
    largeTitle: Boolean = false,
    width: PageWidth = PageWidth.Full,
    state: LazyListState = rememberLazyListState(),
    verticalArrangement: Arrangement.Vertical = Arrangement.Top,
    padding: PaddingValues = LocalPantrixScaffoldPadding.current,
    style: PageScaffoldStyle? = null,
    titleStyle: TextStyle? = null,
    subtitleStyle: TextStyle? = null,
    overline: (@Composable () -> Unit)? = null,
    heading: (@Composable () -> Unit)? = null,
    colors: PageScaffoldColors? = null,
    tagKey: String? = null,
    content: LazyPageScope.() -> Unit
)
```

A `PantrixPageScaffold` whose content is a list: its rows are composed as they come into view, and its heading and its header are the list's first rows, which scroll with it. Everything else is the page's: the bar, the actions, the sticky header, the room it keeps, the keyboard, the window's title, the event and the tags. A row that takes the focus is shown above a bar along the bottom where it says the list's room, `LazyPageScope.contentPadding`, with `Modifier.scrollPadding`: the page's own rows do.

Parameters:

- `title: String`: what the page is called: in its bar or its heading, its name for a screen reader, and the window's.
- `modifier: Modifier`: the page's modifier.
- `subtitle: String?`: a line under the title, a count or a state, or null for none.
- `onBack: (() -> Unit)?`: where the page goes back to, as its bar's back button; null where there is nowhere to go back to.
- `actions: List<PageAction>`: what the page can do, the most used first: laid out by the room, the rest in a menu.
- `onAction: (key: String) -> Unit`: told the key of the action pressed.
- `trailing: (@Composable RowScope.() -> Unit)?`: what stands after the actions all the time, in a row: the app's own buttons.
- `header: (@Composable () -> Unit)?`: what stands under the title as the list's first row, and scrolls with it.
- `stickyHeader: (@Composable () -> Unit)?`: what stands under the bar and stays there as the list scrolls.
- `titlePlacement: PageTitlePlacement`: whether the title is in the bar at every width, in the content of a wide page, or in the content at every width.
- `largeTitle: Boolean`: whether the bar's title stands in a large type under it, and goes up into it as the list scrolls.
- `width: PageWidth`: how wide the rows are: the page's, or the content width, from the start or in the middle, the style's `maxContentWidth` where it sets one and the theme's otherwise. The list scrolls across the page's whole width either way.
- `state: LazyListState`: the list's scroll: kept with `rememberLazyListState`, and read for where the list is.
- `verticalArrangement: Arrangement.Vertical`: how the rows stand along the list: one under another by default.
- `padding: PaddingValues`: what the page keeps clear of at its edges: the enclosing scaffold's padding by default.
- `style: PageScaffoldStyle?`: the page's geometry, over the theme's.
- `titleStyle: TextStyle?`: the type of the title where it is a heading in the page's content, or null for the theme's headline: a start screen's large title. The bar's title keeps the bar's type.
- `subtitleStyle: TextStyle?`: the type of the line under that heading, or null for the theme's body. The line is in the theme's secondary text unless this sets a colour of its own.
- `overline: (@Composable () -> Unit)?`: what stands over the title where it is a heading in the list, and is the list's first row where the title is in the bar.
- `heading: (@Composable () -> Unit)?`: what stands in the place of the title and the subtitle where the title is a heading in the list, or null for them, as `PantrixPageScaffold`'s.
- `colors: PageScaffoldColors?`: the page's own colours, or null for the theme's, as `PantrixPageScaffold`'s.
- `tagKey: String?`: the page's automation key, as `PantrixPageScaffold`'s.
- `content: LazyPageScope.() -> Unit`: the list's rows, as a `LazyColumn`'s, given the room the list keeps at its ends: each row says it with `Modifier.scrollPadding`, read before the rows (`LazyPageScope.contentPadding`).

### PageAction

`import com.pantrixui.components.container.page.PageAction`, from `com.pantrixui:components`

```kotlin
class PageAction(
    public val key: String,
    public val label: String,
    public val icon: ImageVector? = null,
    public val primary: Boolean = false,
    public val enabled: Boolean = true,
    public val destructive: Boolean = false,
    public val tagKey: String? = null
)
```

Something a page can do, shown at its top: export, filter, a new order.

A page lays its actions out by the room it has. In a wide one each is a button with its `label`, the `primary` one filled; in a narrow one each is its `icon`, with its label as what a screen reader and a tooltip say. What has no room, and in a narrow page what has no icon, is in a menu behind a "…" button, in the order the actions are given: the first one given is the last to fold away.

Parameters:

- `key: String`: What the page's `onAction` reports when the action is pressed. It is the same in every language, and the same action has the same key wherever it is shown.
- `label: String`: What the action is called: the button's text, and its name for a screen reader.
- `icon: ImageVector?`: What stands for the action where there is room for its icon alone, and before its label in the menu; null for an action that is only ever written, and in a narrow page is in the menu.
- `primary: Boolean`: Whether this is what the page is mostly for: a filled button in a wide page. One action of a page is primary at most.
- `enabled: Boolean`: Whether the action can be pressed now. One that cannot is drawn in the disabled text's colour.
- `destructive: Boolean`: Whether the action deletes or undoes something that cannot be had back: drawn in the danger colour.
- `tagKey: String?`: The action's automation key, the same in every language, where it is to be another than `key`: the action is `Action_<tagKey>`, inside the tag of a page that has a key, as `PageScaffold_orders.Action_export`.

### PageTitlePlacement

`import com.pantrixui.components.container.page.PageTitlePlacement`, from `com.pantrixui:components`

```kotlin
enum class PageTitlePlacement
```

Where a `PantrixPageScaffold` writes its title, its subtitle and its actions.

Entries:

- `Bar`: In the page's top bar, whatever its width.
- `Adaptive`: In the top bar while the page is narrower than Expanded, and from Expanded on as a heading at the top of its content, in a large type, with no bar: the way a page of an app's admin reads on a desktop.
- `Content`: As a heading at the top of its content at every width, with no bar of the page's own: a page inside a shell that draws its own bar, of the app's name and its documents' tabs, where a second bar would stand under the first.

### PageWidth

`import com.pantrixui.components.container.page.PageWidth`, from `com.pantrixui:components`

```kotlin
enum class PageWidth
```

How wide a `PantrixPageScaffold`'s content is.

Entries:

- `Content`: At most the content width, from the start: the page style's `maxContentWidth`, or else the theme's, `PantrixTheme.layout.maxContentWidth`. A page that is read, since a line that runs across a whole wide window is not.
- `Full`: As wide as the page, the default: a page of cards, a table or a dashboard uses all the room there is.
- `Centered`: At most the content width, as `Content`, but in the middle of the page, its heading with it: a start screen, a form whose column is narrower than the theme's pages, or a page that is read in a wide window, whose one column stands where the eye is. A bar of the page's own stays across the whole page.

### PageScroll

`import com.pantrixui.components.container.page.PageScroll`, from `com.pantrixui:components`

```kotlin
enum class PageScroll
```

What scrolls in a `PantrixPageScaffold`.

Entries:

- `Page`: The page: its heading, its header and its content scroll together under the bar.
- `None`: Nothing of the page's own: the content fills the room under the bar and scrolls itself, a table, a map or a list the page does not hold, and is given the room it is to keep with `PageScaffoldScope.contentPadding`.

### PageScaffoldScope

`import com.pantrixui.components.container.page.PageScaffoldScope`, from `com.pantrixui:components`

```kotlin
interface PageScaffoldScope : ColumnScope
```

What a `PantrixPageScaffold`'s content is given: a column to lay itself out in, and the room it is to keep.

Members:

- `contentPadding: PaddingValues`: The room the content keeps clear itself: zero where the page scrolls, since the page keeps it then. With `PageScroll.None` it is the page's margins at the sides, its room above and below, and the room of a bar along the bottom, which a list scrolls its last rows clear of with its own `contentPadding`.

### LazyPageScope

`import com.pantrixui.components.container.page.LazyPageScope`, from `com.pantrixui:components`

```kotlin
interface LazyPageScope : LazyListScope
```

What a `PantrixLazyPageScaffold`'s content is given: the list to add its rows to, and the room the list keeps at its ends.

Members:

- `contentPadding: PaddingValues`: The room the list keeps at its ends: the page's margins at the sides, its room above and below, and the room of a bar along the bottom, under which the list scrolls. A list brings a row that takes the focus no further than its own edge, which is behind that bar: each row says what the list keeps with `Modifier.scrollPadding`, and is shown above the bar. A row's own scope cannot read this one's (the scopes of a list are a DSL's): it is read before the rows, `val shown = Modifier.scrollPadding(contentPadding)`, and given to each, `items(orders) { OrderRow(it, shown) }`.

### PageScaffoldStyle

`import com.pantrixui.components.container.page.PageScaffoldStyle`, from `com.pantrixui:components`

```kotlin
class PageScaffoldStyle(
    public val horizontalPadding: Dp = Dp.Unspecified,
    public val verticalPadding: Dp = Dp.Unspecified,
    public val sectionGap: Dp = Dp.Unspecified,
    public val actionGap: Dp = Dp.Unspecified,
    public val topBar: TopBarStyle? = null,
    public val headingGap: Dp = Dp.Unspecified,
    public val subtitleMaxWidth: Dp = Dp.Unspecified,
    public val headingActionsAlignment: Alignment.Vertical? = null,
    public val maxContentWidth: Dp = Dp.Unspecified
) : PantrixStyle<PageScaffoldStyle>
```

`PantrixPageScaffold`'s geometry: the room around what a page holds and between its parts.

The room at a page's sides is the theme's page margin, `PantrixTheme.layout.margin`, which grows with the window's class, unless `horizontalPadding` sets one: the bar's title starts where the content does, at that room. The rooms follow the density. A page's colours are the theme's: its background, and the bar's surface.

Parameters:

- `horizontalPadding: Dp`: The room between the page's sides and what it holds, past the scaffold's padding: unspecified, the theme's page margin, unless it is set.
- `verticalPadding: Dp`: The room above what the page holds and below it: 16dp on Android and iOS, 24dp on desktop and the web.
- `sectionGap: Dp`: The room between the page's heading, its header and its content: 16dp on Android and iOS, 24dp on desktop and the web.
- `actionGap: Dp`: The room between two of the page's actions, and between them and what stands beside them: 8dp.
- `topBar: TopBarStyle?`: The page's bar's own geometry, over the theme's. The bar's title starts at `horizontalPadding` unless this sets where.
- `headingGap: Dp`: The room between the title of a heading in the page's content and the line under it: unspecified, none.
- `subtitleMaxWidth: Dp`: How wide the line under that heading's title runs at most, so that a sentence there is read in one sweep in a wide window: unspecified, as wide as the heading.
- `headingActionsAlignment: Alignment.Vertical?`: Where the actions after that heading stand against its lines: unspecified, in their middle; `Alignment.Bottom` sets them down by the line under the title, as a design that lines a page's button up with its last line draws them.
- `maxContentWidth: Dp`: How wide what a page of `PageWidth.Content` or `PageWidth.Centered` shows runs at most: unspecified, the theme's content width, `PantrixTheme.layout.maxContentWidth`. A page whose design draws one column of its own width, as a form's narrower than the theme's pages, gives it here; the page's margins stay around it where the room is narrower.

### PageScaffoldColors

`import com.pantrixui.components.container.page.PageScaffoldColors`, from `com.pantrixui:components`

```kotlin
data class PageScaffoldColors(
    public val head: Color = Color.Unspecified
)
```

`PantrixPageScaffold`'s and `PantrixLazyPageScaffold`'s colours: what a page draws on a ground of its own. A colour left out keeps the page's.

Parameters:

- `head: Color`: The ground of what stands still at the top of a page with no bar, from the page's edge to its edge: its heading and its header over content that scrolls itself, and its sticky header. The page's own, the theme's `background`, unless set: a head on the cards' `surface` stands apart from the ground under it, as a page that heads a record with its tabs does.

### LocalPantrixScaffoldPadding

`import com.pantrixui.components.container.scaffold.LocalPantrixScaffoldPadding`, from `com.pantrixui:components`

```kotlin
val LocalPantrixScaffoldPadding: ProvidableCompositionLocal<PaddingValues>
```

The padding the enclosing `PantrixScaffold` gives its content, as its `content` is handed it: what keeps a screen clear of the bars and the insets. A screen deep inside the scaffold, a `PantrixPageScaffold` among them, reads it here rather than being handed it down. Zero outside a scaffold.

### PantrixWindowTitle

`import com.pantrixui.foundation.platform.PantrixWindowTitle`, from `com.pantrixui:foundation`

```kotlin
@Composable
fun PantrixWindowTitle(title: String)
```

Names the window after the screen shown in it, for as long as that screen is in the composition: the browser tab's title on the web, the title bar's on the desktop. An app of one window and many screens otherwise keeps the name it opened with whatever is shown: every tab of a browser says the app's name, and so does every entry of its history.

```kotlin
PantrixWindowTitle(stringResource(Res.string.orders))
```

- **How it is written.** `LocalPantrixWindowTitleFormat` writes `title` as the window's: an app gives it once, at its root, to put its own name after each screen's, `Orders · Admin`.

- **Several at once.** Two screens are in the composition together while one slides over the other, and a list and its detail side by side: the one that came in last names the window. As it leaves, the one before it names the window again, and with none left the window has its own title back, the page's `<title>` on the web and what its `Window` was given on the desktop.

- **Android and iOS.** Neither shows a window's title to its user: it does nothing there.

[Window Title Guide](https://develappsancho.github.io/pantrix-ui-cmp-package/guides/window-title.md) has the whole of it, and the same for a project without this library.

Parameters:

- `title: String`: what the screen is called, as its own title says it: `Orders`.

### PantrixWindowTitleFormat

`import com.pantrixui.foundation.platform.PantrixWindowTitleFormat`, from `com.pantrixui:foundation`

```kotlin
fun interface PantrixWindowTitleFormat
```

How a screen's title is written as its window's: `PantrixWindowTitleFormat { "$it · Admin" }` puts the app's name after it. An app gives one with `LocalPantrixWindowTitleFormat`.

Members:

- `fun format(title: String): String`: The window's title for a screen called `title`.

On the type:

- `PantrixWindowTitleFormat.Plain: PantrixWindowTitleFormat`: The screen's title as it is: what the window is called unless an app gives another format.

### LocalPantrixWindowTitleFormat

`import com.pantrixui.foundation.platform.LocalPantrixWindowTitleFormat`, from `com.pantrixui:foundation`

```kotlin
val LocalPantrixWindowTitleFormat: ProvidableCompositionLocal<PantrixWindowTitleFormat>
```

How `PantrixWindowTitle` writes a screen's title as its window's: `PantrixWindowTitleFormat.Plain` unless given.
