# Keyboard shortcuts

Keyboard shortcuts: a key and what is held with it. With Command on Apple's systems and with Ctrl on the others: `⌘S` and `Ctrl+S` are the same shortcut.

## Features

- **Shortcut.** `PantrixShortcut(Key.S, command = true)` says the key and what is held; `writtenOn(system)` gives it as that system writes it (`⌥⇧⌘K`, `Ctrl+Alt+Shift+K`), `keysOn(system)` key by key.
- **Listening.** `Modifier.onShortcut(shortcut) { … }` listens for the shortcut while the focus is on the element or inside it, before the control inside.
- **A character.** `PantrixShortcut('?')` listens for the character that is typed and not for a key: "?" is Shift and / on an English keyboard, and Shift and * on a Turkish one. It is heard after the focused control: a "?" typed in a field is the field's.
- **The focus's root.** `Modifier.shortcutRoot()` holds the focus itself while nothing in it does: a screen's shortcuts are heard without a field being pressed.
- **Keeping it from the browser.** On the web, Cmd+F pressed in a field opens the browser's find bar as well: Compose hears the key after the browser. `Modifier.keepFromBrowser(shortcuts)` keeps the keys from the browser while the focus is on the element; `onShortcut` keeps its own shortcut by itself.
- **System.** `currentOperatingSystem()` says the system; `LocalOperatingSystem` gives another system in a preview or a test.

## Examples

### A screen's shortcut

Two shortcuts: the box listens for the save shortcut and for the character "?" with `onShortcut`, and with `shortcutRoot` holds the focus itself while no field in it does. Press a shortcut: the count goes up, the help opens or closes. While typing in the field, saving is still heard, before the field; "?" is typed there. On a phone it works with a keyboard attached.

```kotlin
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.keycaps.PantrixKeycaps
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.inputs.textfield.PantrixTextField
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.keyboard.onShortcut
import com.pantrixui.foundation.keyboard.shortcutRoot
import com.pantrixui.foundation.theme.PantrixTheme

var saved by remember { mutableIntStateOf(0) }
var help by remember { mutableStateOf(false) }
Column(
    modifier = Modifier
        .widthIn(max = 400.dp)
        .border(1.dp, PantrixTheme.colors.divider, PantrixTheme.shapes.md)
        .shortcutRoot()
        .onShortcut(SAVE) { saved++ }
        .onShortcut(HELP) { help = !help }
        .padding(PantrixTheme.spacing.md),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    Row(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalAlignment = Alignment.CenterVertically
    ) {
        PantrixText(text = "Save")
        PantrixKeycaps(shortcut = SAVE, tagKey = "save")
        PantrixText(text = "Help")
        PantrixKeycaps(shortcut = HELP, tagKey = "help")
    }
    PantrixTextField(
        state = rememberTextFieldState(),
        modifier = Modifier.fillMaxWidth(),
        label = "Note",
        tagKey = "shortcut_note"
    )
    PantrixText(
        text = "Saved: $saved times",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "saved_count"
    )
    PantrixText(
        text = if (help) "Help is open" else "Help is closed",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "help_state"
    )
}

private val SAVE = PantrixShortcut(Key.S, command = true)

private val HELP = PantrixShortcut('?')
```

### On another system

The same shortcut on three systems. Each line gives another system with `LocalOperatingSystem` and writes the shortcut as that system writes it: with symbols on Apple's systems, with names on the others. The top line is this device's system (`currentOperatingSystem()`).

```kotlin
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.input.key.Key
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.platform.LocalOperatingSystem
import com.pantrixui.foundation.platform.OperatingSystem
import com.pantrixui.foundation.platform.currentOperatingSystem
import com.pantrixui.foundation.theme.PantrixTheme

PantrixText(text = "This device: ${currentOperatingSystem().name} · ${SEARCH.writtenOn(currentOperatingSystem())}")
listOf(OperatingSystem.MacOs, OperatingSystem.Windows, OperatingSystem.Linux).forEach { system ->
    CompositionLocalProvider(LocalOperatingSystem provides system) {
        val keys = SEARCH.keysOn(LocalOperatingSystem.current)
        PantrixText(
            text = "${system.name}: ${keys.joinToString(" ")}",
            style = PantrixTheme.typography.footnote,
            color = PantrixTheme.colors.textSecondary
        )
    }
}

private val SEARCH = PantrixShortcut(Key.F, command = true, shift = true)
```

### Keeping it from the browser

A key the field answers itself. The field listens for Cmd+F or Ctrl+F itself (`onPreviewKeyEvent`) and keeps it from the browser with `keepFromBrowser`: on the web, pressing it while typing in the field opens no find bar of the browser's, and only the count goes up. On the other platforms the key is the app's alone already.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.input.key.onPreviewKeyEvent
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.inputs.textfield.PantrixTextField
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.keyboard.keepFromBrowser
import com.pantrixui.foundation.platform.LocalOperatingSystem
import com.pantrixui.foundation.theme.PantrixTheme

var found by remember { mutableIntStateOf(0) }
val system = LocalOperatingSystem.current
Column(
    modifier = Modifier.widthIn(max = 400.dp),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    PantrixText(text = "To search, ${FIND.writtenOn(system)}")
    PantrixTextField(
        state = rememberTextFieldState(),
        modifier = Modifier
            .fillMaxWidth()
            .keepFromBrowser(listOf(FIND))
            .onPreviewKeyEvent { event -> FIND.isPressedBy(event, system).also { if (it) found++ } },
        label = "Text",
        tagKey = "browser_text"
    )
    PantrixText(
        text = "Searched: $found times",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "found_count"
    )
}

private val FIND = PantrixShortcut(Key.F, command = true)
```

## API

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

### Modifier.keepFromBrowser

`import com.pantrixui.foundation.keyboard.keepFromBrowser`, from `com.pantrixui:foundation`

```kotlin
fun Modifier.keepFromBrowser(shortcuts: List<PantrixShortcut>): Modifier
```

Keeps the browser from acting on `shortcuts` while the focus is on this node or inside it, so that a key the app answers itself does only what the app does with it: Cmd+F opens the app's own find, and not the browser's as well.

On the web Compose answers a key pressed in a text field only after the browser has had it, and keeps nothing but Tab from the browser: Cmd+F, Ctrl+H or F3 in a field would also open the browser's find bar, its history or its next match. This node tells the browser to leave such a key as it goes down; Compose still hears it. A key that types in a field, one without Cmd or Ctrl that writes a character, is left to the browser, which types it: Compose gives such a key to no shortcut in a field. Away from a field Compose keeps a key it answered from the browser itself. On the other platforms the app's keys are the app's alone, and it does nothing there.

`onShortcut` keeps its own shortcut from the browser this way. This is for the keys a node answers itself:

```kotlin
val find = PantrixShortcut(Key.F, command = true)
val system = LocalOperatingSystem.current
PantrixTextArea(
    state = text,
    modifier = Modifier
        .keepFromBrowser(listOf(find))
        .onPreviewKeyEvent { event -> find.isPressedBy(event, system).also { if (it) finding = true } },
    label = "Text"
)
```

Parameters:

- `shortcuts: List<PantrixShortcut>`: the shortcuts kept from the browser, each pressed as `PantrixShortcut.isPressedBy` says on the system the composition is typed on (`LocalOperatingSystem`).

### LocalOperatingSystem

`import com.pantrixui.foundation.platform.LocalOperatingSystem`, from `com.pantrixui:foundation`

```kotlin
val LocalOperatingSystem: ProvidableCompositionLocal<OperatingSystem>
```

The operating system a composition is typed on: `currentOperatingSystem`, unless a test or a preview provides another. It decides what the keyboard's shortcuts lead with, Command or Control, and how they are written.

### OperatingSystem

`import com.pantrixui.foundation.platform.OperatingSystem`, from `com.pantrixui:foundation`

```kotlin
enum class OperatingSystem
```

An operating system, as `currentOperatingSystem` reports it. It settles what the platform's geometry does not, such as whether a shortcut leads with Command or with Control.

Entries:

- `Android`: Android, on a phone, a tablet or a foldable.
- `Ios`: iOS and iPadOS.
- `MacOs`: macOS, where the Command key leads keyboard shortcuts.
- `Windows`: Windows, where the Control key leads keyboard shortcuts.
- `Linux`: Linux, ChromeOS, and any system not listed here.

Members:

- `isApple: Boolean`: Whether the system is one of Apple's, where the Command key leads keyboard shortcuts.

### currentOperatingSystem

`import com.pantrixui.foundation.platform.currentOperatingSystem`, from `com.pantrixui:foundation`

```kotlin
fun currentOperatingSystem(): OperatingSystem
```

The operating system the code is running on; in a browser, the one the browser runs on.

Not a theme default like `currentPlatformType`: a preview of iOS geometry on a desktop still runs on the desktop's system, and is typed on the desktop's keyboard.
