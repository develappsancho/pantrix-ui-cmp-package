# Command Palette

Every command of the app in one place, found by its name and run from the keyboard: the panel Cmd+K or Ctrl+K opens. In this demo too, Cmd+K (on a Mac) or Ctrl+K opens, on every page, a palette that lists all the pages.

- `PantrixCommandPalette` (`com.pantrixui.components.overlay.commandpalette`, `com.pantrixui:components`): Every command of the app in a modal panel at the top of the window, found by name as it is typed and run from the keyboard, with their groups and their shortcuts. Keywords: command menu, spotlight, launcher, cmd+k, ctrl+k, quick open.

## Features

- **A modal panel.** As a dialog is: a scrim behind it, the focus inside; back, Esc and a click on the scrim ask to close. Whether it is shown is the screen's state (`visible`, `onDismissRequest`); the palette does not close itself. `onRun` is where the palette is closed before the command does its work.
- **It stands at the top.** At the top of the window, in the middle: as you type, the list under it shrinks and grows, and the field stays where it is. On a phone it is as wide as the margins leave, and ends above the keyboard.
- **Commands.** A `PantrixCommand`'s `key` is the same in every language; `label` gives the name read, `group` the heading it stands under, `icon` the icon before it, `shortcut` the shortcut at its end, `keywords` other words that find it, and `supportingText` the second line under the label.
- **Search.** Each word typed is looked for in the label, the group, the keywords or the second line; capitals and small letters are compared as the theme's language has them (in Turkish İ with i, I with ı). The groups keep their order; inside each group, those matched from the start, and from the start of a word, come first; the letters found are set in bold.
- **Keyboard.** The field keeps the focus; the down and up arrows go between the commands that can be run and stop at the ends, Page Down and Page Up skip a page, and the mouse highlights the row it passes over. Enter, the keyboard's action and a press on the row run the command. Each time it opens the field is empty and the highlight is on the first command that can be run.
- **A row's ends.** `leading` puts a mark of its own in the icon's place, `trailing` a tag or a short value after the label; `monospace` sets the label in the code's type.
- **The groups' words.** `groups` (`CommandGroup`) puts a count at a group's heading's end (`count`), placeholders under it (`loading`) and a note under its commands (`note`). A group that is loading and has no commands yet shows too.
- **Footer and empty place.** `footer` puts the app's own parts under the list, and `empty` in the list's place where nothing matches.
- **On a phone.** `presentation = CommandPalettePresentation.FullScreen` spreads the palette over the whole window and puts the theme's "Cancel" button beside its field; `Adaptive` does so in a narrow window.
- **Disabled.** A command with `enabled = false` is listed, written faintly; the arrows pass it by and it is not run.
- **Shortcuts.** A `PantrixShortcut` holds a key and what is pressed with it; `command` is Command on Apple's systems and Control elsewhere. It is written at the row's end as the system writes it: ⇧⌘K or Ctrl+Shift+K. `Modifier.onShortcut` binds one shortcut and `Modifier.commandShortcuts` every command's in the list; `Modifier.shortcutRoot` on the window's root makes the shortcuts heard while nothing has the focus too.
- **Screen reader.** As it opens, the palette is announced by the theme's name for a list of commands. The highlighted row is selected, the groups are headings, the shortcut is read as the row's state; as you type, how many commands are left is said.
- **Platform.** The panel is a dialog's, the rows the platform's list rows: 48dp on Android, 44pt on iOS, 36dp on desktop and the web. On desktop and the web the panel stands a little lower from the top.

## Usage

### Opened with Cmd+K or Ctrl+K

```kotlin
var open by rememberSaveable { mutableStateOf(false) }
Box(Modifier.shortcutRoot().onShortcut(PantrixShortcut(Key.K, command = true)) { open = true }) {
    PantrixCommandPalette(
        visible = open,
        onDismissRequest = { open = false },
        commands = commands,
        onRun = { command ->
            open = false
            run(command.key)
        },
        tagKey = "commands"
    )
}
```

### Commands a server finds as it is typed

```kotlin
val query = rememberTextFieldState()
var found by remember { mutableStateOf(emptyList<PantrixCommand>()) }
var searching by remember { mutableStateOf(false) }
LaunchedEffect(query) {
    snapshotFlow { query.text.toString() }.collectLatest { text ->
        searching = text.isNotBlank()
        if (searching) delay(200)
        found = if (text.isBlank()) emptyList() else server.search(text).map { issue ->
            PantrixCommand(key = "issue:" + issue.id, label = issue.title, group = "Issues", alwaysListed = true)
        }
        searching = false
    }
}
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = pages + found,
    onRun = { command ->
        open = false
        run(command.key)
    },
    query = query,
    searching = searching,
    tagKey = "commands"
)
```

### Commands with groups, shortcuts and keywords

```kotlin
val commands = listOf(
    PantrixCommand(
        key = "rename",
        label = stringResource(Res.string.rename),
        group = stringResource(Res.string.file),
        shortcut = PantrixShortcut(Key.R, command = true)
    ),
    PantrixCommand(
        key = "delete",
        label = stringResource(Res.string.delete),
        group = stringResource(Res.string.file),
        enabled = selection.isNotEmpty()
    ),
    PantrixCommand(
        key = "appearance",
        label = stringResource(Res.string.appearance),
        group = stringResource(Res.string.view),
        keywords = listOf("theme", "dark")
    )
)
```

## Examples

### Groups, shortcuts and keywords

A file editor's commands, with their groups. A button opens it; typing narrows the list, the arrows walk it, and Enter runs the highlighted command and closes the palette. "Delete" cannot be run now: it is listed, but the arrows pass it by. "Appearance settings" is found by "theme" or "dark" too: those are its keywords. Two commands have a second line under their label that says what they do (`supportingText`); the search reads it too: type "address".

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.input.key.Key
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.theme.PantrixTheme

var open by rememberSaveable { mutableStateOf(false) }
var ran by rememberSaveable { mutableStateOf<String?>(null) }
Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    PantrixButton(text = "Open the command palette", onClick = { open = true }, tagKey = "open_editor")
    PantrixText(
        text = "Last run: ${ran ?: "none"}",
        color = PantrixTheme.colors.textSecondary,
        tagKey = "ran_editor"
    )
}
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = EDITOR_COMMANDS,
    onRun = { command ->
        open = false
        ran = command.label
    },
    tagKey = "editor"
)

private val EDITOR_COMMANDS = listOf(
    PantrixCommand(
        key = "new",
        label = "New file",
        group = "File",
        icon = PantrixIcons.Plus,
        shortcut = PantrixShortcut(Key.N, command = true)
    ),
    PantrixCommand(
        key = "open",
        label = "Open file",
        group = "File",
        icon = PantrixIcons.Folder,
        shortcut = PantrixShortcut(Key.O, command = true)
    ),
    PantrixCommand(
        key = "rename",
        label = "Rename",
        group = "File",
        shortcut = PantrixShortcut(Key.R, command = true, shift = true)
    ),
    PantrixCommand(key = "delete", label = "Delete", group = "File", enabled = false),
    PantrixCommand(
        key = "copy",
        label = "Copy the link",
        group = "File",
        icon = PantrixIcons.Copy,
        keywords = listOf("link", "share"),
        supportingText = "An address for those who can see the file"
    ),
    PantrixCommand(
        key = "zoom_in",
        label = "Zoom in",
        group = "View",
        icon = PantrixIcons.ZoomIn,
        shortcut = PantrixShortcut(Key.Equals, command = true)
    ),
    PantrixCommand(
        key = "zoom_out",
        label = "Zoom out",
        group = "View",
        icon = PantrixIcons.ZoomOut,
        shortcut = PantrixShortcut(Key.Minus, command = true)
    ),
    PantrixCommand(
        key = "appearance",
        label = "Appearance settings",
        group = "View",
        icon = PantrixIcons.Eye,
        keywords = listOf("theme", "dark", "light"),
        supportingText = "Theme, text size, line spacing"
    ),
    PantrixCommand(
        key = "search",
        label = "Search the files",
        icon = PantrixIcons.Search,
        shortcut = PantrixShortcut(Key.F, command = true, shift = true)
    )
)
```

### The commands' own shortcuts

The commands' own shortcuts: one list is what the palette shows and what the keyboard runs. While typing in the field, ⌘B or Ctrl+B runs "Bold" and ⌘I or Ctrl+I "Italic"; the letter is not typed in the field. They are heard while the focus is inside this card: for the whole window they belong on its root.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.key.Key
import com.pantrixui.components.elements.button.ButtonVariant
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.inputs.textfield.PantrixTextField
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.components.overlay.commandpalette.commandShortcuts
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.theme.PantrixTheme

var open by rememberSaveable { mutableStateOf(false) }
var ran by rememberSaveable { mutableStateOf<String?>(null) }
val note = rememberTextFieldState()
val run = { command: PantrixCommand -> ran = command.label }
Column(
    modifier = Modifier.fillMaxWidth().commandShortcuts(TEXT_COMMANDS, onRun = run),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)
) {
    PantrixTextField(
        state = note,
        modifier = Modifier.fillMaxWidth(),
        label = "Note",
        placeholder = "Type here, then ⌘B or Ctrl+B",
        tagKey = "note"
    )
    PantrixButton(
        text = "Formatting commands",
        onClick = { open = true },
        variant = ButtonVariant.Outline,
        tagKey = "open_text"
    )
    PantrixText(
        text = "Last run: ${ran ?: "none"}",
        color = PantrixTheme.colors.textSecondary,
        tagKey = "ran_text"
    )
}
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = TEXT_COMMANDS,
    onRun = { command ->
        open = false
        run(command)
    },
    tagKey = "text"
)

private val TEXT_COMMANDS = listOf(
    PantrixCommand(
        key = "bold",
        label = "Bold",
        group = "Format",
        shortcut = PantrixShortcut(Key.B, command = true)
    ),
    PantrixCommand(
        key = "italic",
        label = "Italic",
        group = "Format",
        shortcut = PantrixShortcut(Key.I, command = true)
    ),
    PantrixCommand(
        key = "clear",
        label = "Clear the formatting",
        group = "Format",
        shortcut = PantrixShortcut(Key.Backslash, command = true)
    )
)
```

### Commands a server finds

What the palette cannot find, the app searches for: what is typed is in `query`, which the app reads and asks its server about. The server here is a stand-in that answers in half a second. While the answer is awaited, a spinner stands at the field's end and the empty list says that it is being searched (`searching`). The issues the server finds are `alwaysListed`: the palette does not narrow them by what is typed, and lists them first in their group, in the order they came. Type "4211" or "key"; the pages are narrowed as always.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.runtime.snapshotFlow
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.collectLatest
import kotlin.time.Duration.Companion.milliseconds

var open by rememberSaveable { mutableStateOf(false) }
var ran by rememberSaveable { mutableStateOf<String?>(null) }
val query = rememberTextFieldState()
var found by remember { mutableStateOf(emptyList<PantrixCommand>()) }
var searching by remember { mutableStateOf(false) }
LaunchedEffect(query) {
    snapshotFlow { query.text.toString() }.collectLatest { text ->
        searching = text.isNotBlank()
        found = if (searching) searchIssues(text) else emptyList()
        searching = false
    }
}
Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    PantrixButton(text = "Search the issues", onClick = { open = true }, tagKey = "open_issues")
    PantrixText(
        text = "Last opened: ${ran ?: "none"}",
        color = PantrixTheme.colors.textSecondary,
        tagKey = "ran_issues"
    )
}
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = PLACES + found,
    onRun = { command ->
        open = false
        ran = command.label
    },
    placeholder = "An issue's number or a word of it",
    query = query,
    searching = searching,
    tagKey = "issues"
)

private suspend fun searchIssues(text: String): List<PantrixCommand> {
    delay(SERVER_ANSWERS_IN)
    val asked = text.trim().removePrefix("#").lowercase()
    return ISSUES.filter { (number, title) -> number.startsWith(asked) || asked in title.lowercase() }
        .map { (number, title) ->
            PantrixCommand(
                key = "issue_$number",
                label = title,
                group = "Issues",
                icon = PantrixIcons.Warning,
                supportingText = "#$number",
                alwaysListed = true
            )
        }
}

private val PLACES = listOf(
    PantrixCommand(key = "home", label = "Home", icon = PantrixIcons.Inbox),
    PantrixCommand(key = "profile", label = "Profile", icon = PantrixIcons.Person),
    PantrixCommand(key = "favourites", label = "Favourites", icon = PantrixIcons.Star),
    PantrixCommand(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar)
)

private val SERVER_ANSWERS_IN = 500.milliseconds

private val ISSUES = listOf(
    "4211" to "An API key left in the code",
    "4212" to "A token written to the log",
    "4307" to "A file read on the main thread",
    "4318" to "A stream that is never closed"
)
```

### Words of its own and colours of its own

The palette's own words and colours: the field's placeholder and what is written when nothing matches are the caller's, and the highlighted row is in the app's own violet. Type "zzz" to see the words for an empty list.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.button.ButtonVariant
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.overlay.commandpalette.CommandPaletteColors
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.foundation.icons.PantrixIcons

var open by rememberSaveable { mutableStateOf(false) }
val own = ownColors()
PantrixButton(text = "Go somewhere", onClick = { open = true }, variant = ButtonVariant.Outline, tagKey = "open_go")
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = PLACES,
    onRun = { open = false },
    placeholder = "Type the name of a page…",
    emptyText = "No page has that name",
    colors = CommandPaletteColors(highlightedContainer = own.container, highlightedContent = own.onContainer),
    tagKey = "go"
)

private val PLACES = listOf(
    PantrixCommand(key = "home", label = "Home", icon = PantrixIcons.Inbox),
    PantrixCommand(key = "profile", label = "Profile", icon = PantrixIcons.Person),
    PantrixCommand(key = "favourites", label = "Favourites", icon = PantrixIcons.Star),
    PantrixCommand(key = "calendar", label = "Calendar", icon = PantrixIcons.Calendar)
)
```

What the code calls of the demo app itself, which an app writes for itself:

- `ownColors`: The "app's own colour" of the examples: a purple that is in none of the theme's roles. It is there to show what changes when a component is given `colors`; given one of the theme's roles, nobody could tell whether the colour came from the component's tone or from the parameter.

### In its own style

In its own style: `CommandPaletteStyle` changes the palette's width, its corners and its rows. Here the palette is at most 420dp wide, its corners are medium round and its rows 40dp high; every field not given is the platform's preset.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.overlay.commandpalette.CommandPaletteStyle
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.token.shape.ShapeRole

var open by rememberSaveable { mutableStateOf(false) }
PantrixButton(text = "Open the narrow palette", onClick = { open = true }, tagKey = "open_narrow")
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = EDITOR_COMMANDS,
    onRun = { open = false },
    style = CommandPaletteStyle(maxWidth = 420.dp, shape = ShapeRole.Medium, itemHeight = 40.dp, iconGap = 12.dp),
    tagKey = "narrow"
)

private val EDITOR_COMMANDS = listOf(
    PantrixCommand(
        key = "new",
        label = "New file",
        group = "File",
        icon = PantrixIcons.Plus,
        shortcut = PantrixShortcut(Key.N, command = true)
    ),
    PantrixCommand(
        key = "open",
        label = "Open file",
        group = "File",
        icon = PantrixIcons.Folder,
        shortcut = PantrixShortcut(Key.O, command = true)
    ),
    PantrixCommand(
        key = "rename",
        label = "Rename",
        group = "File",
        shortcut = PantrixShortcut(Key.R, command = true, shift = true)
    ),
    PantrixCommand(key = "delete", label = "Delete", group = "File", enabled = false),
    PantrixCommand(
        key = "copy",
        label = "Copy the link",
        group = "File",
        icon = PantrixIcons.Copy,
        keywords = listOf("link", "share"),
        supportingText = "An address for those who can see the file"
    ),
    PantrixCommand(
        key = "zoom_in",
        label = "Zoom in",
        group = "View",
        icon = PantrixIcons.ZoomIn,
        shortcut = PantrixShortcut(Key.Equals, command = true)
    ),
    PantrixCommand(
        key = "zoom_out",
        label = "Zoom out",
        group = "View",
        icon = PantrixIcons.ZoomOut,
        shortcut = PantrixShortcut(Key.Minus, command = true)
    ),
    PantrixCommand(
        key = "appearance",
        label = "Appearance settings",
        group = "View",
        icon = PantrixIcons.Eye,
        keywords = listOf("theme", "dark", "light"),
        supportingText = "Theme, text size, line spacing"
    ),
    PantrixCommand(
        key = "search",
        label = "Search the files",
        icon = PantrixIcons.Search,
        shortcut = PantrixShortcut(Key.F, command = true, shift = true)
    )
)
```

### A console's palette

A console's palette. Rows have parts of their own at their end (`trailing`): a funnel's tag, a setting's value; a request's method stands before its label (`leading`), and an id is set in the code's type (`monospace`).

Groups take words of their own with `CommandGroup`: while "Crashes" is still searched, placeholders stand under its heading (`loading`), its heading's end says how many match (`count`), and a note with an icon stands under "Actions" (`note`, `noteLeading`), even with no commands while something else is listed. Under the list, what the keys do is written (`footer`). Where nothing matches, the app's own empty place shows, with a button that clears the search (`empty`): type "zzz".

In a narrow window the palette fills the screen, with the theme's "Cancel" button beside its field (`CommandPalettePresentation.Adaptive`).

```kotlin
import androidx.compose.foundation.text.input.clearText
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.unit.dp
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagSize
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.elements.button.ButtonVariant
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.icon.PantrixIcon
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.overlay.commandpalette.CommandGroup
import com.pantrixui.components.overlay.commandpalette.CommandPalettePresentation
import com.pantrixui.components.overlay.commandpalette.PantrixCommand
import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import kotlinx.coroutines.delay

var open by rememberSaveable { mutableStateOf(false) }
val query = rememberTextFieldState()
// Crashes are searched on the server: once the typing stops it takes a moment, and ends.
var searching by remember { mutableStateOf(false) }
LaunchedEffect(query.text.toString()) {
    searching = query.text.isNotEmpty()
    delay(SEARCH_MILLIS)
    searching = false
}
PantrixButton(text = "Search the console", onClick = { open = true }, tagKey = "open_console")
PantrixCommandPalette(
    visible = open,
    onDismissRequest = { open = false },
    commands = CONSOLE_COMMANDS,
    onRun = { open = false },
    query = query,
    groups = listOf(
        CommandGroup(name = "Crashes", loading = searching, count = "searching"),
        CommandGroup(name = "Funnels", count = "1 match"),
        CommandGroup(
            name = "Actions",
            note = "Viewers cannot change projects.",
            noteLeading = { PantrixIcon(imageVector = PantrixIcons.Info, contentDescription = null, size = 14.dp) }
        )
    ),
    footer = { PantrixText(text = "↑ ↓ to move · ↵ to open · esc to close") },
    empty = { typed ->
        PantrixText(text = "Nothing for “$typed”", style = PantrixTheme.typography.label)
        PantrixText(text = "Try another word, or clear the search.")
        PantrixButton(
            text = "Clear search",
            onClick = { query.clearText() },
            variant = ButtonVariant.Outline,
            tagKey = "clear_search"
        )
    },
    presentation = CommandPalettePresentation.Adaptive,
    tagKey = "console"
)

private const val SEARCH_MILLIS = 600L

private val CONSOLE_COMMANDS = listOf(
    PantrixCommand(
        key = "checkout",
        label = "Checkout funnel",
        group = "Funnels",
        trailing = { PantrixTag(text = "FUNNEL", size = TagSize.Small) }
    ),
    PantrixCommand(
        key = "orders",
        label = "/v1/orders",
        group = "Requests",
        leading = { PantrixTag(text = "POST", tone = TagTone.Info, size = TagSize.Small) },
        monospace = true
    ),
    PantrixCommand(key = "user", label = "usr_8f2a91", group = "Users", monospace = true),
    PantrixCommand(
        key = "environment",
        label = "Environment",
        group = "Settings",
        trailing = { PantrixText(text = "Production") }
    ),
    PantrixCommand(key = "invite", label = "Invite a member", group = "Actions", enabled = false)
)
```

## API

### PantrixCommandPalette

`import com.pantrixui.components.overlay.commandpalette.PantrixCommandPalette`, from `com.pantrixui:components`

```kotlin
@Composable
fun PantrixCommandPalette(
    visible: Boolean,
    onDismissRequest: () -> Unit,
    commands: List<PantrixCommand>,
    onRun: (PantrixCommand) -> Unit,
    modifier: Modifier = Modifier,
    placeholder: String? = null,
    emptyText: String? = null,
    style: CommandPaletteStyle? = null,
    colors: CommandPaletteColors? = null,
    query: TextFieldState = rememberTextFieldState(),
    searching: Boolean = false,
    groups: List<CommandGroup> = emptyList(),
    footer: (@Composable () -> Unit)? = null,
    empty: (@Composable (query: String) -> Unit)? = null,
    presentation: CommandPalettePresentation = CommandPalettePresentation.Panel,
    tagKey: String? = null
)
```

Every command of the app, found by its name and run from the keyboard: what Cmd+K or Ctrl+K opens.

The palette is modal, as a dialog is: a scrim over the app, the focus inside, and back, Escape and a click on the scrim asking to close. Whether it is shown is the caller's: give `visible`, and act on `onDismissRequest` and on `onRun`, which is where the palette is closed before the command does its work. It stands at the top of the window, where its field stays while the list under it grows and shrinks.

**Finding.** The field takes the focus as the palette opens, on a phone too, and keeps it while the list is walked. With nothing typed every command is listed, under its group. What is typed narrows the list to the commands whose label, group or keywords hold each word of it, compared in the theme's language; inside a group those whose label starts with it come first, and the letters found are marked. What is typed is held in `query`: an app that gives it reads it, to look for more commands where the palette cannot, such as on its server, and gives them as `PantrixCommand.alwaysListed`, which are listed whatever is typed. While `searching` a spinner stands at the field's end, and a list with nothing in it says that it is being searched, not that nothing matches. The palette empties `query` each time it closes, so that it opens empty.

**Running.** One command is highlighted, at first the first that can be run. The arrows down and up move the highlight over the commands that can be run and stop at the ends, Page Down and Page Up a page at a time, and the pointer moves it to the row it passes over. Enter, the keyboard's action and a press on a row run the command. A command that is not `enabled` is listed, faint, and is not run. Typing starts the highlight again at the first command; commands that change while the same text stands, as an app's search answers, leave it where it was moved to, while that command is listed.

**Shortcuts.** A command's `PantrixCommand.shortcut` is written at its row's end as the system writes it. The palette opens by a shortcut of the app's, and the commands run by theirs, with `commandShortcuts` on the window's root.

**To a screen reader** the palette is announced by the theme's name for a list of commands. The highlighted row is selected, the groups are headings, and as what is typed narrows the list, the number of commands left is said.

```kotlin
var open by rememberSaveable { mutableStateOf(false) }
Box(Modifier.shortcutRoot().onShortcut(PantrixShortcut(Key.K, command = true)) { open = true }) {
    …
    PantrixCommandPalette(
        visible = open,
        onDismissRequest = { open = false },
        commands = commands,
        onRun = { command ->
            open = false
            run(command.key)
        },
        tagKey = "commands"
    )
}
```

Parameters:

- `visible: Boolean`: whether the palette is shown. It never hides itself.
- `onDismissRequest: () -> Unit`: called for back, Escape and a click on the scrim.
- `commands: List<PantrixCommand>`: every command, in the order they are listed under their groups. No two have one key.
- `onRun: (PantrixCommand) -> Unit`: called with the command run, by Enter, the keyboard's action or a press. Close the palette here.
- `modifier: Modifier`: the panel's modifier.
- `placeholder: String?`: what the empty field shows, or null for the theme's words for searching commands.
- `emptyText: String?`: what stands in the list's place while nothing matches, or null for the theme's words for it.
- `style: CommandPaletteStyle?`: this call's own style: over every enclosing one and under the density. Only the fields it sets change, on every platform.
- `colors: CommandPaletteColors?`: this palette's own colours, where they are not the theme's: the ones set here, with the theme's for the rest.
- `query: TextFieldState`: what is typed in the field, hoisted: an app reads it to search for commands of its own as it changes. The palette empties it as it closes; what is put in it before the palette opens is what the field opens with.
- `searching: Boolean`: whether the app is searching for commands for what is typed: a spinner stands at the field's end, and a list with nothing in it says the theme's words for a search that has not answered, to the eye and to a screen reader, in place of `emptyText`.
- `groups: List<CommandGroup>`: what the palette says of its groups besides their commands: a count at a heading's end, placeholders while a group's commands are still searched, and a note under them. A group no command names is listed while it is loading. Empty for none.
- `footer: (@Composable () -> Unit)?`: what stands under the list, past a line: the keys that move and run, "↑ ↓ to move", in the quieter colour and the footnote type. Null for nothing there.
- `empty: (@Composable (query: String) -> Unit)?`: what stands in the list's place while nothing matches and the app is not `searching`, given what is typed: an icon, a title, a line and a button that clears the search, laid out as the app has them. It is given the quieter colour and the body's type, in the middle across. `emptyText` says it where this is null.
- `presentation: CommandPalettePresentation`: how the palette is shown: a panel near the top of the window, by default; over the whole window with a button beside the field that closes it, as a phone's search; or the one in a narrow window and the other in a wider one. Chosen as the palette opens, it stays until it has closed.
- `tagKey: String?`: the palette's automation key: the panel is `CommandPalette_<tagKey>`, its field `CommandPalette_<tagKey>.TextField_query`, the field's spinner `CommandPalette_<tagKey>.Spinner_searching` and a command's row `CommandPalette_<tagKey>.Command_<key>`. What is done is reported as a `CommandPalette` event: `open`, `dismiss` with `via` (`back` or `scrim`), and `run` with the command's key and `via` (`key` or `click`). What is typed is never reported.

### PantrixCommand

`import com.pantrixui.components.overlay.commandpalette.PantrixCommand`, from `com.pantrixui:components`

```kotlin
class PantrixCommand(
    public val key: String,
    public val label: String,
    public val group: String? = null,
    public val icon: ImageVector? = null,
    public val shortcut: PantrixShortcut? = null,
    public val keywords: List<String> = emptyList(),
    public val enabled: Boolean = true,
    public val supportingText: String? = null,
    public val alwaysListed: Boolean = false,
    public val leading: (@Composable () -> Unit)? = null,
    public val trailing: (@Composable () -> Unit)? = null,
    public val monospace: Boolean = false,
    public val tagKey: String? = null
)
```

One command of a `PantrixCommandPalette`: what the user reads, where it is listed, and what else finds it.

```kotlin
PantrixCommand(
    key = "rename",
    label = stringResource(Res.string.rename),
    group = stringResource(Res.string.file),
    shortcut = PantrixShortcut(Key.R, command = true)
)
```

Parameters:

- `key: String`: the command's own key, the same in every language: what `PantrixCommandPalette`'s `onRun` and its `run` event are given, and its row's automation key unless `tagKey` is given. No two commands of a palette have one key.
- `label: String`: what the command does, as the user reads it.
- `group: String?`: the heading the command is listed under, or null for one listed under none.
- `icon: ImageVector?`: drawn before the label.
- `shortcut: PantrixShortcut?`: the keys that run the same thing, written at the row's end as the system writes them. Binding them is `Modifier.commandShortcuts`'s.
- `keywords: List<String>`: other words that find the command: what another app calls it, a word a user types for it.
- `enabled: Boolean`: whether the command can be run now. One that cannot is listed, faint, and the arrows pass it by.
- `supportingText: String?`: a second line under the label, smaller and quieter: what the command opens or where it leads. A screen reader hears it after the label, and a search finds the command by it, as by a keyword.
- `alwaysListed: Boolean`: whether the command is listed whatever is typed: one the app found itself for what is typed, such as a search of its server's, by what the palette cannot read. It comes first in its group, in the order it was given, and the letters of its label that were typed are marked.
- `leading: (@Composable () -> Unit)?`: what stands before the label in place of `icon`: a mark of the app's own, as a request's method on a tag. It is given the label's colour as its content colour, and is a picture to a screen reader unless it says something of its own.
- `trailing: (@Composable () -> Unit)?`: what stands after the label and before the shortcut: a tag of what the command opens, or a short value, as the language a setting is in. It is given the quieter colour and the footnote type, and a screen reader hears it with the row.
- `monospace: Boolean`: whether the label is set in the code's type, as an id or a path is, and not the body's.
- `tagKey: String?`: the row's automation key, where it is not `key`.

### CommandGroup

`import com.pantrixui.components.overlay.commandpalette.CommandGroup`, from `com.pantrixui:components`

```kotlin
class CommandGroup(
    public val name: String,
    public val note: String? = null,
    public val loading: Boolean = false,
    public val count: String? = null,
    public val noteLeading: (@Composable () -> Unit)? = null
)
```

What a `PantrixCommandPalette` says of one of its groups besides its commands: a count at its heading's end, whether its commands are still being searched, and a note under them.

A group is the `PantrixCommand.group` its commands name. A group given here that none of the commands listed names is listed too while it is `loading` or has a `note`, after the groups that have commands, in the order the palette is given them: a viewer's Actions, whose note says why nothing is there. It is listed only while the palette lists something else: where nothing at all matches, the palette's empty place says so.

```kotlin
PantrixCommandPalette(
    …,
    groups = listOf(
        CommandGroup(name = "Crashes", loading = searchingCrashes, count = "3 matches"),
        CommandGroup(name = "Actions", note = "Viewers cannot change projects.")
    )
)
```

Parameters:

- `name: String`: the group, as its commands' `PantrixCommand.group` names it.
- `note: String?`: a line under the group's commands, in the quieter colour and the footnote type: why something is not there, as what a viewer may not do. A screen reader hears it after them.
- `loading: Boolean`: whether the group's commands are still being searched: rows of placeholders stand under its heading, after the commands it has, and a screen reader hears that it is loading.
- `count: String?`: what the heading writes at its end, as the app words it, "3 matches": a count the palette cannot make itself, as one a server answered with.
- `noteLeading: (@Composable () -> Unit)?`: what stands before the `note`: a mark of the app's own, as a lock. It is given the note's colour as its content colour, and is a picture to a screen reader unless it says something of its own.

### CommandPalettePresentation

`import com.pantrixui.components.overlay.commandpalette.CommandPalettePresentation`, from `com.pantrixui:components`

```kotlin
enum class CommandPalettePresentation
```

How a `PantrixCommandPalette` is shown.

Entries:

- `Panel`: A panel near the top of the window, over a scrim, within the style's margins. The default.
- `FullScreen`: Over the whole window, the field at its top with a button beside it that closes the palette, in the theme's word for leaving without doing anything: as a phone's search fills its screen.
- `Adaptive`: `FullScreen` in a narrow window, the `Compact` width class, and a `Panel` in every wider one. The window is asked as the palette opens, and what it is shown as stays until it has closed.

### CommandPaletteStyle

`import com.pantrixui.components.overlay.commandpalette.CommandPaletteStyle`, from `com.pantrixui:components`

```kotlin
class CommandPaletteStyle(
    public val shape: ShapeSpec = ShapeSpec.Unspecified,
    public val maxWidth: Dp = Dp.Unspecified,
    public val maxHeight: Dp = Dp.Unspecified,
    public val elevation: Dp = Dp.Unspecified,
    public val margin: Dp = Dp.Unspecified,
    public val topSpace: Dp = Dp.Unspecified,
    public val itemHeight: Dp = Dp.Unspecified,
    public val itemHorizontalPadding: Dp = Dp.Unspecified,
    public val iconSize: IconSizeSpec = IconSizeSpec.Unspecified,
    public val iconGap: Dp = Dp.Unspecified
) : PantrixStyle<CommandPaletteStyle>
```

`PantrixCommandPalette`'s geometry: the panel, where it stands, and the rows of its list.

No platform has a command palette of its own. The panel is a dialog's, its corners and its shadow as the platform's dialog has them, and the rows are the platform's list rows: 48dp on Android, 44pt on iOS and 36dp under a pointer. A row is never lower than the platform's touch target.

The panel stands at the top of the window, where a field that is typed in stays while the list under it grows and shrinks: below the margin on a phone, and lower on a desktop and the web, by `topSpace`.

The room, the rows' height and the gaps follow the density. The panel's size, its corners, its shadow and the icons do not.

Parameters:

- `shape: ShapeSpec`: The panel's corners: a step of the brand's shape scale, or a fixed shape.
- `maxWidth: Dp`: The widest the panel grows in a wide window.
- `maxHeight: Dp`: The tallest the panel grows in a tall window. A narrower window, and the keyboard, make it less.
- `elevation: Dp`: The panel's shadow. iOS sets a panel apart by the dimming alone.
- `margin: Dp`: The least room between the panel and the window's safe area.
- `topSpace: Dp`: The room above the panel, past `margin`.
- `itemHeight: Dp`: The least height of a command's row. A larger type makes it taller.
- `itemHorizontalPadding: Dp`: The room between a row's sides and what it holds, and a heading's.
- `iconSize: IconSizeSpec`: The width and height of a command's icon.
- `iconGap: Dp`: Between a command's icon, its label and its shortcut.

### CommandPaletteColors

`import com.pantrixui.components.overlay.commandpalette.CommandPaletteColors`, from `com.pantrixui:components`

```kotlin
data class CommandPaletteColors(
    public val container: Color = Color.Unspecified,
    public val content: Color = Color.Unspecified,
    public val highlightedContainer: Color = Color.Unspecified,
    public val highlightedContent: Color = Color.Unspecified,
    public val heading: Color = Color.Unspecified,
    public val scrim: Color = Color.Unspecified
)
```

What a `PantrixCommandPalette` is painted with, in place of the theme's colours: a colour that is set is used, and one that is left out stays the theme's.

A `container` given here that is one of the theme's role colours brings the colour the theme pairs with it for what is written on the panel, unless `content` is given too, and a `highlightedContainer` brings its pair for the highlighted row, unless `highlightedContent` is given. A fill no role has does not: what reads on it is the caller's to give.

Parameters:

- `container: Color`: The panel's fill. The theme's `surface`.
- `content: Color`: A command's label and its icon, and what is typed. The theme's `textPrimary`, or the colour a role's fill given as `container` gives what stands on it.
- `highlightedContainer: Color`: The fill behind the command Enter runs. The primary role's `container`.
- `highlightedContent: Color`: That command's label, icon and shortcut: the colour that reads on `highlightedContainer`. The primary role's `onContainer`.
- `heading: Color`: A group's heading, a shortcut and what stands in the list's place when nothing matches. The theme's `textSecondary` on the theme's own grounds, and `content` on another fill.
- `scrim: Color`: The dimming laid over the app behind the palette, with its own alpha. The theme's `scrim`.

### Modifier.commandShortcuts

`import com.pantrixui.components.overlay.commandpalette.commandShortcuts`, from `com.pantrixui:components`

```kotlin
fun Modifier.commandShortcuts(
    commands: List<PantrixCommand>,
    onRun: (PantrixCommand) -> Unit
): Modifier
```

Runs each command of `commands` that has a shortcut by that shortcut, by `onRun`, while the focus is on this node or inside it: the one list of commands is what the palette shows and what the keyboard runs.

A command that is not `enabled` lets its keys through. Of two commands with one shortcut, the first one runs. Put it on a window's root with `shortcutRoot`, which holds the focus while nothing else does, so that the shortcuts are heard then too:

```kotlin
Box(Modifier.shortcutRoot().commandShortcuts(commands, onRun = { run(it.key) })) { … }
```

While a palette or another modal of Pantrix's is open, the keys are its own, and these shortcuts are not heard.

Parameters:

- `commands: List<PantrixCommand>`: the commands, as the palette is given them.
- `onRun: (PantrixCommand) -> Unit`: called with the command whose shortcut was pressed.

### PantrixShortcut

`import com.pantrixui.foundation.keyboard.PantrixShortcut`, from `com.pantrixui:foundation`

```kotlin
class PantrixShortcut(
    public val key: Key,
    public val command: Boolean = false,
    public val shift: Boolean = false,
    public val alt: Boolean = false
)
```

A key and the modifiers held with it: what runs a command from the keyboard, `⌘K` on a Mac and `Ctrl+K` elsewhere.

`command` is the key a system's shortcuts lead with: Command on Apple's systems and Control on the others, so one shortcut is written once for every platform. A shortcut is pressed when its key goes down with its modifiers held and no others: `⌘K` is not pressed by `⇧⌘K`, nor by `⌃K` on a Mac.

```kotlin
val search = PantrixShortcut(Key.K, command = true)
search.writtenOn(OperatingSystem.MacOs) // "⌘K"
search.writtenOn(OperatingSystem.Windows) // "Ctrl+K"
```

The letters, the digits, the arrows, the function keys, Enter, Escape, Tab, Space, Backspace, Delete, Home, End, the page keys and the common marks have names of their own. Another key is written by its number.

A mark that stands on another key of each keyboard is a shortcut by the `character` it types, whichever key and modifiers type it: `?` is Shift and `/` on an English keyboard, and Shift and `*` on a Turkish one.

```kotlin
val help = PantrixShortcut('?')
help.writtenOn(OperatingSystem.Windows) // "?"
```

Parameters:

- `key: Key`: the key that is pressed: `Key.Unknown` for a shortcut that is a `character`.
- `command: Boolean`: whether Command, on Apple's systems, or Control, on the others, is held.
- `shift: Boolean`: whether Shift is held.
- `alt: Boolean`: whether Option, on Apple's systems, or Alt, on the others, is held.

Another constructor:

```kotlin
constructor(character: Char)
```

The `character` typed, by whichever key of the reader's keyboard has it. It takes no modifiers: those the keyboard types it with are the keyboard's own. A letter is told from its capital.

Its parameters:

- `character: Char`

Members:

- `character: Char?`: The character that is typed, or null for a shortcut that is a `key`.
- `fun isPressedBy(event: KeyEvent, system: OperatingSystem): Boolean`: Whether `event` presses this shortcut on `system`: its key going down, with its modifiers held and no others, or its `character` being typed, with neither Command nor Control held.
- `fun keysOn(system: OperatingSystem, strings: PantrixStrings = PantrixStrings.English): List<String>`: The keys of this shortcut as `system` writes them, one to a keycap, in its order: Option, Shift, Command and the key on Apple's systems (`⌥`, `⇧`, `⌘`, `K`), Control, Alt, Shift and the key on the others.

  `strings`: the words of the reader's language, `PantrixTheme.strings`, for the one key a keyboard writes no name on: the space bar. The other names are those on the keys, in every language.
- `fun writtenOn(system: OperatingSystem, strings: PantrixStrings = PantrixStrings.English): String`: This shortcut written out on `system`: `⌥⇧⌘K` on Apple's systems, `Ctrl+Alt+Shift+K` on the others.

  `strings`: the words of the reader's language, for the space bar: see `keysOn`.

### Modifier.onShortcut

`import com.pantrixui.foundation.keyboard.onShortcut`, from `com.pantrixui:foundation`

```kotlin
fun Modifier.onShortcut(
    shortcut: PantrixShortcut,
    enabled: Boolean = true,
    onTrigger: () -> Unit
): Modifier
```

Runs `onTrigger` when `shortcut` is pressed while the focus is on this node or inside it, before the control that has the focus is given the key: a field that has the focus does not type the letter of a shortcut it ran.

A key is given only to the control that has the focus and to the nodes around it. For a shortcut of the whole window, put this on the window's root with `shortcutRoot`, which holds the focus while nothing else does: without it a shortcut is not heard until something has been focused.

```kotlin
Box(Modifier.shortcutRoot().onShortcut(PantrixShortcut(Key.K, command = true)) { palette = true }) { … }
```

Of two shortcuts one key presses, the outer one runs. The key going up after a shortcut ran is kept from the focused control too, so that a button pressed by Enter does not take it for a press of its own. While the theme's diagnostics are on, a shortcut that a node around this one hears as well is reported as `PantrixCheck.ShadowedShortcut`: it never runs here.

A shortcut that is a character, `PantrixShortcut('?')`, is heard last and not first: the control that has the focus is given the key before it, so that a field types the character and the shortcut runs where nothing types. Of two that one character presses, the inner one runs.

On the web it keeps its shortcut from the browser while it is enabled and the focus is on this node or inside it (`keepFromBrowser`): Cmd+F pressed in a field runs it, and opens no find bar of the browser's as well.

Parameters:

- `shortcut: PantrixShortcut`: the key and the modifiers that run it.
- `enabled: Boolean`: whether it runs: one that is not lets its key through.
- `onTrigger: () -> Unit`: what it runs.

### Modifier.shortcutRoot

`import com.pantrixui.foundation.keyboard.shortcutRoot`, from `com.pantrixui:foundation`

```kotlin
fun Modifier.shortcutRoot(): Modifier
```

Makes this node hold the focus while nothing inside it does, so that the shortcuts on it and around it are given the keys pressed then.

A key is given to the control that has the focus and to the nodes around that control. While nothing has the focus, at first, before anything has been focused, and after the focus has been cleared, it is given to none of them, and a shortcut on a window's root is not heard. This node takes the focus at those times, and gives it to whatever asks for it. It draws nothing, says nothing to a screen reader and is no stop for Tab: Tab from it goes into what it holds.

Put it once on a window's root, with the window's shortcuts (`onShortcut`). A modal of Pantrix's is a window of its own over this one, and the focus under it stays where it was while it is open. Where two roots stand side by side in one window, as two screens do for a moment while one gives way to the other, the one that has the focus keeps it.
