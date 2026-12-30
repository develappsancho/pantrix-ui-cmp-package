# Tag

A short label on a piece of data: a status, a category, a version. A tag is read; something that is removed or chosen is a chip, and a count or a dot on another element is a badge.

- `PantrixTag` (`com.pantrixui.components.data.tag`, `com.pantrixui:components`): A short label on a piece of data, a status, a category or a version, in a role's colour: read, never pressed. Keywords: label, status, pill, lozenge, category, version.

## Features

- **Six tones.** `tone` draws the tag in one of the theme's roles: `Primary`, `Info`, `Success`, `Warning`, `Danger` and the default `Neutral`. When the brand's colour changes, every tag changes with it.
- **Three variants.** `Soft` is the role's pale fill and the default; `Solid` is the role's full colour, for the state a row is about; `Outline` has no fill, and its edge and its words are in the role's full colour. The theme picks that colour to read on its grounds in both of its modes.
- **Icon and dot.** `icon` stands before the words, in their colour. `dot` puts a small disc in the role's full colour before the words: the state a row is in. Where an icon is given, no dot is drawn.
- **Words, not colour.** The words carry the meaning: a red "Overdue" says the same to someone who cannot see red. A screen reader hears the tag as one thing, its words; `contentDescription` takes their place.
- **Not pressed by itself.** A tag takes no focus, has no touch target and is lower than a chip on every platform: it stands inside a row without taking it over. Given an `onClick` it is a button: a status that opens its menu.
- **Four sizes.** `size` picks the tag's height, padding, icon, dot and type: `Medium` is a row's or a cell's tag and the default; `ExtraSmall` and `Small` stand beside a name, a count or a role, and `Large` stands alone over a pane. Each size's measures and type are in `TagStyle`.
- **Type.** The words are one line, set in their size's type, the theme's `footnote` in `Medium`, and are cut with "…" where the room ends. A `textStyle` given goes over it: the fields it sets take the place of the size's. A larger type makes the tag taller; their colour is always the tag's.
- **On a fill.** `Soft` and `Solid` bring their own grounds and are drawn in their role's colours everywhere. On a fill that is not the theme's ground, an `Outline`'s edge and words are in what is written there.
- **Colours of its own.** `colors` takes the place of the tone's colours: those given are used, the rest stay the tone's. A role's fill given brings the colour the theme pairs with it.
- **Platform.** A `Medium` tag is 24dp tall on Android, 22 on iOS, on desktop and on the web. On iOS its ends are round, as iOS's own labels are; on the other platforms its corners are only a little round, which tells it from a chip.

## Usage

### The state of a row

```kotlin
PantrixTag(text = stringResource(Res.string.overdue), tone = TagTone.Danger, dot = true, tagKey = "state")
```

### Topics beside a title

```kotlin
FlowRow(horizontalArrangement = Arrangement.spacedBy(8.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
    PantrixText(text = article.title)
    article.topics.forEach { PantrixTag(text = it.name, variant = TagVariant.Outline) }
}
```

## Examples

### Tones and variants

One variant to a row, six tones in each: `Soft`, `Solid` and `Outline`. Each tag's words say what its tone means; the colour only backs them up.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.foundation.theme.PantrixTheme

Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    TagVariant.entries.forEach { variant ->
        FlowRow(
            horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
            verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
        ) {
            TONE_WORDS.forEach { (tone, words) ->
                PantrixTag(text = words, tone = tone, variant = variant, tagKey = "${variant.name}_${tone.name}")
            }
        }
    }
}

private val TONE_WORDS = listOf(
    TagTone.Primary to "Featured",
    TagTone.Info to "Info",
    TagTone.Success to "Paid",
    TagTone.Warning to "Expiring",
    TagTone.Danger to "Overdue",
    TagTone.Neutral to "Draft"
)
```

### Icon and dot

The icon stands before the words, in their colour, and says nothing to a screen reader. The dot is in the role's full colour and tells a state: online, outage, offline. Where both are given, the icon is drawn.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    FlowRow(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
    ) {
        PantrixTag(text = "Verified", tone = TagTone.Success, icon = PantrixIcons.Check)
        PantrixTag(text = "Beta", tone = TagTone.Info, icon = PantrixIcons.Info)
        PantrixTag(text = "Low stock", tone = TagTone.Warning, icon = PantrixIcons.Warning)
        PantrixTag(text = "Featured", tone = TagTone.Primary, variant = TagVariant.Solid, icon = PantrixIcons.Star)
    }
    FlowRow(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
    ) {
        PantrixTag(text = "Online", tone = TagTone.Success, dot = true, tagKey = "online")
        PantrixTag(text = "Outage", tone = TagTone.Danger, variant = TagVariant.Solid, dot = true)
        PantrixTag(text = "Offline", dot = true)
        PantrixTag(text = "Active", tone = TagTone.Success, variant = TagVariant.Outline, dot = true)
    }
}
```

### Sizes

Four sizes: a state in capitals beside a name is `ExtraSmall`, a role or a count `Small`, a row's tag `Medium`, and one that stands alone over a pane `Large`. Each size brings its own height, icon, dot and type: the theme's `caption` in the small ones, its `footnote` in `Medium` and its `label` in `Large`.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagSize
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    itemVerticalAlignment = Alignment.CenterVertically
) {
    PantrixTag(text = "INACTIVE", size = TagSize.ExtraSmall)
    PantrixTag(text = "Owner", tone = TagTone.Primary, size = TagSize.Small)
    PantrixTag(text = "Paid", tone = TagTone.Success, dot = true)
    PantrixTag(text = "Published", tone = TagTone.Success, icon = PantrixIcons.Check, size = TagSize.Large)
}
```

### The state of a row

A tag's own place is at the end of a row: an invoice's state. The row does not shrink to the tag; the tag stands inside it without taking it over, and is not pressed. Where a press on the row does something, the row does it.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    INVOICES.forEach { invoice ->
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md),
            verticalAlignment = Alignment.CenterVertically
        ) {
            PantrixText(text = invoice.number, modifier = Modifier.weight(1f), maxLines = 1)
            PantrixText(text = invoice.amount, color = PantrixTheme.colors.textSecondary, maxLines = 1)
            PantrixTag(
                text = invoice.state.words,
                tone = invoice.state.tone,
                dot = true,
                tagKey = "state_${invoice.key}"
            )
        }
    }
}

private val INVOICES = listOf(
    Invoice("1042", "Invoice #1042", "940 ₺", InvoiceState.Paid),
    Invoice("1043", "Invoice #1043", "860 ₺", InvoiceState.Due),
    Invoice("1044", "Invoice #1044", "325 ₺", InvoiceState.Overdue),
    Invoice("1045", "Invoice #1045", "410 ₺", InvoiceState.Draft)
)

private enum class InvoiceState(val words: String, val tone: TagTone) {
    Paid("Paid", TagTone.Success),
    Due("Due soon", TagTone.Warning),
    Overdue("Overdue", TagTone.Danger),
    Draft("Draft", TagTone.Neutral)
}

private class Invoice(val key: String, val number: String, val amount: String, val state: InvoiceState)
```

### Beside a title

An article's topics, beside its title: tags with no fill, which do not shout on a page in colour. The tags that do not fit go to the next line; `FlowRow` does that, not the tag. The last tag has little room, and its words are cut with "…".

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.widthIn
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)) {
    FlowRow(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        itemVerticalAlignment = Alignment.CenterVertically
    ) {
        PantrixText(text = "Theming in Compose Multiplatform", style = PantrixTheme.typography.title)
        TOPICS.forEach { topic -> PantrixTag(text = topic, variant = TagVariant.Outline) }
    }
    PantrixTag(
        text = "Three changes are waiting for review",
        modifier = Modifier.widthIn(max = NARROW_WIDTH.dp),
        tone = TagTone.Warning,
        tagKey = "narrow"
    )
}

private val TOPICS = listOf("Kotlin", "Design", "Accessibility")

private const val NARROW_WIDTH = 160
```

### On a fill

On a fill that is not the theme's ground, here the primary role's full colour: `Soft` and `Solid` bring their own grounds and are drawn in their role's colours. The `Outline`, with no fill, is written in what is written there, white here: the role's own colour may not read on that fill.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.foundation.theme.PantrixTheme

PantrixSurface(color = PantrixTheme.colors.primary.color) {
    FlowRow(
        modifier = Modifier.padding(PantrixTheme.spacing.md),
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
    ) {
        PantrixTag(text = "New", tone = TagTone.Success)
        PantrixTag(text = "Limited", tone = TagTone.Warning, variant = TagVariant.Solid)
        PantrixTag(text = "Version 2.4", variant = TagVariant.Outline, tagKey = "outline_on_fill")
        PantrixTag(text = "Live", variant = TagVariant.Outline, dot = true)
    }
}
```

### Colours of its own and a description of its own

`colors` gives a colour none of the theme's roles has: here the app's own violet. The colours not given stay the tone's. The last tag has a `contentDescription`: a screen reader says "Payment status: overdue" in place of "Overdue".

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagColors
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.foundation.theme.PantrixTheme

val own = ownColors()
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    PantrixTag(
        text = "Campaign",
        colors = TagColors(container = own.container, content = own.onContainer, dot = own.color),
        dot = true,
        tagKey = "own"
    )
    PantrixTag(
        text = "Campaign",
        variant = TagVariant.Outline,
        colors = TagColors(content = own.onContainer, border = own.color)
    )
    PantrixTag(
        text = "Overdue",
        tone = TagTone.Danger,
        contentDescription = "Payment status: overdue",
        tagKey = "described"
    )
}
```

What the code calls of the demo app itself, which an app writes for itself:

- `ownColors`: The "app's own colour" of the examples: a purple that is in none of the theme's roles. It is there to show what changes when a component is given `colors`; given one of the theme's roles, nobody could tell whether the colour came from the component's tone or from the parameter.

### A status that opens a menu

A status that is pressed: `onClick` makes the tag a button, and `trailingIcon` puts a chevron at its end. Here it opens a menu that changes the status. The tag stays small, and the place it is pressed in is the platform's touch target; it has a ring with the focus, and a screen reader reads it as a button, with its status.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.overlay.menu.PantrixMenu
import com.pantrixui.components.overlay.menu.PantrixMenuItem
import com.pantrixui.foundation.icons.PantrixIcons

var open by rememberSaveable { mutableStateOf(false) }
var status by rememberSaveable { mutableStateOf(TagTone.Warning) }
val words = mapOf(TagTone.Success to "Published", TagTone.Warning to "Draft", TagTone.Danger to "Removed")
PantrixMenu(
    visible = open,
    onDismissRequest = { open = false },
    anchor = {
        PantrixTag(
            text = words.getValue(status),
            tone = status,
            dot = true,
            trailingIcon = PantrixIcons.ChevronDown,
            onClick = { open = true },
            tagKey = "status"
        )
    },
    title = "Status",
    tagKey = "status"
) {
    words.forEach { (tone, word) ->
        PantrixMenuItem(text = word, onClick = { status = tone }, selected = tone == status, tagKey = tone.name)
    }
}
```

### In its own style

In its own style: `TagStyle` gives a tag's corners, and each of its sizes' height, padding, dot and type. Here the `Medium` tags are pill-shaped, 32dp high, with a 10dp dot, and set in the theme's `label`, in bold; every field not given is the platform's preset. A theme gives the same style to all its tags with `TagStyle.override`.

`borderDash` breaks the tag's edge into dashes: a tag that marks what stands in for the real thing, an emulator or a draft, is set apart so.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagSizeStyle
import com.pantrixui.components.data.tag.TagStyle
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.data.tag.TagVariant
import com.pantrixui.components.elements.divider.DividerDash
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.shape.ShapeRole
import com.pantrixui.foundation.token.typography.TypeRole

val style = TagStyle(
    shape = ShapeRole.Full,
    medium = TagSizeStyle(
        height = 32.dp,
        horizontalPadding = 14.dp,
        dotSize = 10.dp,
        textRole = TypeRole.Label,
        textWeight = FontWeight.Bold
    )
)
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    PantrixTag(
        text = "Online",
        tone = TagTone.Success,
        dot = true,
        style = style,
        tagKey = "online_pill"
    )
    PantrixTag(
        text = "Under maintenance",
        tone = TagTone.Warning,
        dot = true,
        style = style,
        tagKey = "maintenance_pill"
    )
    PantrixTag(
        text = "Emulator",
        variant = TagVariant.Outline,
        style = TagStyle(borderDash = DividerDash(dash = 3.dp)),
        tagKey = "emulator_dashed"
    )
}
```

### A mark of its own and a live dot

The tag's own mark (`leading`): a workspace's initials on a small tile. The dot of a live state pulses (`pulse`): a ring that grows out of the dot and fades. Where the system asks for less motion the dot stands still.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.unit.dp
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.components.elements.avatar.PantrixAvatar
import com.pantrixui.foundation.theme.PantrixTheme

Row(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    PantrixTag(
        text = "Pantrix Shop",
        leading = { PantrixAvatar(initials = "PS", size = 16.dp, contentDescription = null) },
        tagKey = "workspace"
    )
    PantrixTag(text = "Live", tone = TagTone.Success, dot = true, pulse = true, tagKey = "live")
}
```

## API

### PantrixTag

`import com.pantrixui.components.data.tag.PantrixTag`, from `com.pantrixui:components`

```kotlin
@Composable
fun PantrixTag(
    text: String,
    modifier: Modifier = Modifier,
    tone: TagTone = TagTone.Neutral,
    variant: TagVariant = TagVariant.Soft,
    icon: ImageVector? = null,
    dot: Boolean = false,
    contentDescription: String? = null,
    style: TagStyle? = null,
    colors: TagColors? = null,
    textStyle: TextStyle = TextStyle.Default,
    trailingIcon: ImageVector? = null,
    onClick: (() -> Unit)? = null,
    size: TagSize = TagSize.Medium,
    leading: (@Composable () -> Unit)? = null,
    pulse: Boolean = false,
    tagKey: String? = null
)
```

A short label on a piece of data: a status, a category, a version.

A tag is read. Something that is removed or chosen is a chip, and a count or a dot on another element is a badge. Pressed by nothing, a tag takes no focus, has no touch target and is lower than a chip on every platform: it stands inside a row without taking it over. Given `onClick`, a tag that says how something stands also opens what changes it, a menu of the choices, with a chevron as its `trailingIcon`: it is a button then, a stop for the keys, and its press is reported as a `Tag` event. It keeps its own size in the layout, so that a tight row keeps its height, and a press around it is its press too, as far as the platform's touch target.

The words carry the meaning, not the colour: "Overdue" in the danger tone says the same to someone who cannot see that it is red. A tag whose words are a colour's name has nothing to say.

A tag comes in four `size`s: `TagSize.Medium` in a row or a cell, `TagSize.ExtraSmall` and `TagSize.Small` beside a name, a count or a role, and `TagSize.Large` alone over a pane. Each size has its height, its room, its icon and its dot, and the type its words are set in, in `TagStyle`.

The words are one line, set in their size's type, the theme's footnote at `TagSize.Medium`, with `textStyle` over it, and are cut where the room ends. A larger type makes the tag taller. An `icon` or a `dot` stands before them, at the start of the line, which is the right in a right-to-left layout, and so does a `leading` mark of the app's own. A screen reader hears the tag as one thing, its words, or `contentDescription` in their place.

```kotlin
PantrixTag(text = stringResource(Res.string.overdue), tone = TagTone.Danger, dot = true, tagKey = "state")
```

Parameters:

- `text: String`: what the tag says: a word or two.
- `modifier: Modifier`: the tag's modifier.
- `tone: TagTone`: the colour role the tag is drawn in.
- `variant: TagVariant`: how much of the role the tag wears.
- `icon: ImageVector?`: drawn before the words, in their colour. It says nothing to a screen reader.
- `dot: Boolean`: whether a small disc in the role's full colour stands before the words, where there is no `icon`: a status a row is in.
- `contentDescription: String?`: what a screen reader says for the tag in place of its words, or null for the words.
- `style: TagStyle?`: this call's own style: over every enclosing one and under the density. Only the fields it sets change, on every platform.
- `colors: TagColors?`: this tag's own colours, in place of its tone's: the ones it sets, with the tone's for the rest.
- `textStyle: TextStyle`: the type the words are set in, over their size's: the fields it sets take the place of the size's `TagSizeStyle.textRole` and `TagSizeStyle.textWeight`, as a type of the app's own in capitals does. Their colour is the tag's.
- `trailingIcon: ImageVector?`: drawn after the words, in their colour: the chevron of a tag that opens a menu. It says nothing to a screen reader.
- `onClick: (() -> Unit)?`: called when the tag is pressed, which makes it a button; null for a tag that is only read.
- `size: TagSize`: how large the tag is: its height, its room, its icon and dot, and its words' type.
- `leading: (@Composable () -> Unit)?`: what stands before the words in place of `icon` and `dot`: a mark of the app's own, as a workspace's initials or logo on a small tile. It is given the words' colour as its content colour, and is laid out as it is, at its own size: the tag grows to hold it. It says nothing to a screen reader unless it says something of its own.
- `pulse: Boolean`: whether a ring grows out of the `dot` and fades, again and again: the mark of something live, as a stream that is being received. The ring takes no room. It is not drawn where the system asks for less motion, nor without a dot.
- `tagKey: String?`: the tag's automation key: it is `Tag_<tagKey>`, and is tagged only when given one.

### TagTone

`import com.pantrixui.components.data.tag.TagTone`, from `com.pantrixui:components`

```kotlin
enum class TagTone
```

What a tag means: one of the theme's colour roles, so a brand changes every tag at once.

The tone chooses the role, and `TagVariant` how much of it the tag wears. A tone says nothing by itself: a screen reader hears the tag's words and not its colour, so what the colour means has to be in the words.

Entries:

- `Primary`: The brand's colour: the tag that matters most in a row of them.
- `Info`: Something worth knowing that is neither good nor bad: a type, a channel.
- `Success`: Something that worked or is well: paid, in stock, passing.
- `Warning`: Something to look at before it becomes a problem: expiring, low stock.
- `Danger`: Something that failed or cannot be undone: overdue, rejected.
- `Neutral`: A category with no judgement in it: a topic, a version. The default.

### TagVariant

`import com.pantrixui.components.data.tag.TagVariant`, from `com.pantrixui:components`

```kotlin
enum class TagVariant
```

How much of the page a tag takes: its weight, not its meaning.

Entries:

- `Soft`: The role's pale fill, written in the colour the theme pairs with it. The default: read without shouting.
- `Solid`: The role's full colour, written in its pair: for the one state a row is about.
- `Outline`: No fill, and an edge and the words in the role's full colour: for a page that has colour in it already. On a fill that is not the theme's ground, the edge and the words are what is written there.

### TagSize

`import com.pantrixui.components.data.tag.TagSize`, from `com.pantrixui:components`

```kotlin
enum class TagSize
```

How large a `PantrixTag` is: its height, the room around its words, its icon and dot, and its words' type.

`Medium` is a tag in a list's row or a table's cell. `ExtraSmall` and `Small` stand beside a name, a count or a role in a line of their own, and `Large` stands alone, over a pane or beside a page's title.

Entries:

- `ExtraSmall`: The smallest tag: a state set in capitals beside a name.
- `Small`: A small tag: a role or a count beside a name.
- `Medium`: The tag of a row or a cell: what a tag is unless told.
- `Large`: A large tag, which stands alone over a pane or beside a page's title.

### TagStyle

`import com.pantrixui.components.data.tag.TagStyle`, from `com.pantrixui:components`

```kotlin
class TagStyle(
    public val shape: ShapeSpec = ShapeSpec.Unspecified,
    public val borderWidth: Dp = Dp.Unspecified,
    public val extraSmall: TagSizeStyle = TagSizeStyle(),
    public val small: TagSizeStyle = TagSizeStyle(),
    public val medium: TagSizeStyle = TagSizeStyle(),
    public val large: TagSizeStyle = TagSizeStyle(),
    public val borderDash: DividerDash? = null
) : PantrixStyle<TagStyle>
```

`PantrixTag`'s geometry: its corners, its edge, and a height, room, icon, dot and type for each `TagSize`.

A tag is lower than a chip on every platform, as a chip is pressed and a tag is read: a `TagSize.Medium` tag is 24dp on Android and 22 on iOS, on desktop and on the web. Its corners part it from a chip too, except on iOS, whose own labels are round at the ends as its chips are.

Each size's height and room follow the density. The icon, the dot, the type, the edge and the corners do not.

Parameters:

- `shape: ShapeSpec`: The tag's corners: a step of the brand's shape scale, or a fixed shape.
- `borderWidth: Dp`: The width of the edge of `TagVariant.Outline`, and of an edge given in `TagColors`.
- `extraSmall: TagSizeStyle`: `TagSize.ExtraSmall`'s geometry and type.
- `small: TagSizeStyle`: `TagSize.Small`'s geometry and type.
- `medium: TagSizeStyle`: `TagSize.Medium`'s geometry and type.
- `large: TagSizeStyle`: `TagSize.Large`'s geometry and type.
- `borderDash: DividerDash?`: How the edge is broken into dashes: unspecified on every platform, a solid edge. A tag that marks what is not quite the real thing, a device that is an emulator, a draft, is drawn dashed where a design sets it apart so. Neither length follows the density, as a divider's dashes do not.

### TagSizeStyle

`import com.pantrixui.components.data.tag.TagSizeStyle`, from `com.pantrixui:components`

```kotlin
class TagSizeStyle(
    public val height: Dp = Dp.Unspecified,
    public val horizontalPadding: Dp = Dp.Unspecified,
    public val iconPadding: Dp = Dp.Unspecified,
    public val iconSize: IconSizeSpec = IconSizeSpec.Unspecified,
    public val dotSize: Dp = Dp.Unspecified,
    public val textRole: TypeRole? = null,
    public val textWeight: FontWeight? = null
) : PantrixStyle<TagSizeStyle>
```

One `TagSize`'s geometry and type.

The height and the room around the words follow the density. The icon, the dot and the type do not.

Parameters:

- `height: Dp`: The least height of a tag. A larger type makes it taller.
- `horizontalPadding: Dp`: The room between the tag's sides and what it holds.
- `iconPadding: Dp`: Between the icon or the dot and the words.
- `iconSize: IconSizeSpec`: The width and height of the icon: a step of the icon size scale, or a fixed size.
- `dotSize: Dp`: The width and height of the dot.
- `textRole: TypeRole?`: The step of the type scale the words are set in: `caption` at `TagSize.ExtraSmall` and `TagSize.Small`, `footnote` at `TagSize.Medium` and `label` at `TagSize.Large`, unless a brand or a theme gives another.
- `textWeight: FontWeight?`: The words' weight: their role's own unless given, as a brand whose tags are bold gives it.

### TagColors

`import com.pantrixui.components.data.tag.TagColors`, from `com.pantrixui:components`

```kotlin
data class TagColors(
    public val container: Color = Color.Unspecified,
    public val content: Color = Color.Unspecified,
    public val border: Color = Color.Unspecified,
    public val dot: Color = Color.Unspecified
)
```

What a `PantrixTag` is painted with, in place of its tone's colours: a colour that is set is used, and one that is left out stays the tone's.

```kotlin
// A campaign's own colours, which no role of the theme has.
PantrixTag(text = campaign.name, colors = TagColors(container = campaign.color, content = campaign.onColor))
```

A `container` given here that is one of the theme's role colours brings the colour the theme pairs with it for the words, the icon and the dot, unless those are given too. A fill no role has does not: what reads on it is the caller's to give.

Parameters:

- `container: Color`: The tag's fill. The role's `container` in `TagVariant.Soft`, its `color` in `TagVariant.Solid`, and none in `TagVariant.Outline`.
- `content: Color`: The words and the icon: the colour that reads on `container`. The role's `onContainer` in `TagVariant.Soft`, its `onColor` in `TagVariant.Solid`, and its `color` in `TagVariant.Outline`, which reads on the theme's grounds. An outlined tag on a fill that is not the theme's ground is written in what is written there.
- `border: Color`: The tag's edge: that of `TagVariant.Outline`, in `content`. A tag of another variant has one where it is given here.
- `dot: Color`: The dot: the role's `color`, and on the role's full colour its `onColor`. On a fill that is not the theme's ground, an outlined tag's dot is in `content`.
