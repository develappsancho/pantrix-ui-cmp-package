# Icon sizes

The icon size scale: icons are drawn at these five steps, the ones a screen draws itself and the components' own. The components ask for their icons with a step in their styles (`IconSizeRole`); when the theme changes the scale, they all follow it.

## Features

- **Steps.** `xs` 12, `sm` 14, `md` 16, `lg` 20, `xl` 24dp. `PantrixTheme.iconSizes` is the nearest theme's scale; an icon given no size is at `xl`.
- **Density.** The density does not change the scale: an icon, like type, is part of what a control says; somebody who asked for a tighter layout has not asked for smaller icons.
- **A step or a fixed size.** A style's icon is a step (`IconSizeRole.Medium`) or a fixed size off the scale (`IconSizeSpec.Fixed(28.dp)`); `toDp()` reads it on the nearest theme's scale.
- **Your own scale.** `PantrixTheme(iconSizes = PantrixIconSizes(…))` changes some of the steps or all of them; a step that is not given stays at its default. `rememberPantrixIconSizes()` is the library's own scale.

## Examples

### Five steps

The scale's five steps, as the theme gives them: each icon is a step's size. An icon given no size is at the largest step, `xl`.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.width
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.icon.PantrixIcon
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.iconsize.PantrixIconSizes
import kotlin.math.roundToInt

val sizes = PantrixTheme.iconSizes
Column(verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    iconSteps(sizes).forEach { (name, size) ->
        Row(
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)
        ) {
            PantrixText(
                text = "$name · ${size.written()}",
                modifier = Modifier.width(88.dp),
                style = PantrixTheme.typography.footnote
            )
            PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null, size = size)
        }
    }
}

private fun iconSteps(sizes: PantrixIconSizes): List<Pair<String, Dp>> = listOf(
    "xs" to sizes.xs,
    "sm" to sizes.sm,
    "md" to sizes.md,
    "lg" to sizes.lg,
    "xl" to sizes.xl
)

private fun Dp.written(): String {
    val tenths = (value * 10).roundToInt()
    return if (tenths % 10 == 0) "${tenths / 10}dp" else "${tenths / 10}.${tenths % 10}dp"
}
```

### Your own scale

The same components on two scales. None of them is given a size: the icon is drawn at its style's step (`xl`), the tag at `sm`, the small icon button at `lg`. The one on the left is on the library's own scale (`rememberPantrixIconSizes()`); the theme on the right makes three steps larger, `PantrixIconSizes(sm = 16.dp, lg = 24.dp, xl = 28.dp)`, and the components grow without doing anything else.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.surface.PantrixSurface
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.elements.button.ButtonSize
import com.pantrixui.components.elements.icon.PantrixIcon
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.iconsize.PantrixIconSizes
import com.pantrixui.foundation.token.iconsize.rememberPantrixIconSizes

FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.lg),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.lg)
) {
    PantrixTheme(iconSizes = rememberPantrixIconSizes()) {
        ScaledParts(title = "The library's scale", tagKey = "library_scale")
    }
    PantrixTheme(iconSizes = PantrixIconSizes(sm = 16.dp, lg = 24.dp, xl = 28.dp)) {
        ScaledParts(title = "Your own scale", tagKey = "own_scale")
    }
}

@Composable
private fun ScaledParts(
    title: String,
    tagKey: String
) {
    PantrixSurface(modifier = Modifier.width(220.dp), border = PantrixTheme.colors.divider) {
        Column(
            modifier = Modifier.padding(PantrixTheme.spacing.lg),
            verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
        ) {
            PantrixText(text = title, style = PantrixTheme.typography.title)
            Row(
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)
            ) {
                PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null)
                PantrixTag(text = "New", icon = PantrixIcons.Star)
                PantrixIconButton(
                    imageVector = PantrixIcons.Star,
                    contentDescription = "Star",
                    onClick = {},
                    size = ButtonSize.Small,
                    tagKey = tagKey
                )
            }
        }
    }
}
```

### A step or a fixed size

A style's icon is a step or a fixed size. The first tag's style asks for its icon at the `md` step, the second at 18dp, off the scale; the screen's own icon reads the theme's `lg` with `IconSizeRole.Large.toDp()`. A size the style does not give is `IconSizeSpec.Unspecified`: `takeOrElse` puts another in its place.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.ui.Alignment
import androidx.compose.ui.unit.dp
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagSizeStyle
import com.pantrixui.components.data.tag.TagStyle
import com.pantrixui.components.elements.icon.PantrixIcon
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.iconsize.IconSizeRole
import com.pantrixui.foundation.token.iconsize.IconSizeSpec
import com.pantrixui.foundation.token.iconsize.takeOrElse
import com.pantrixui.foundation.token.iconsize.toDp
import com.pantrixui.foundation.token.style.ProvidePantrixStyles
import com.pantrixui.foundation.token.style.pantrixStyles

Row(
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.md)
) {
    val step = TagStyle(medium = TagSizeStyle(iconSize = IconSizeRole.Medium))
    ProvidePantrixStyles(pantrixStyles(TagStyle.override(all = step))) {
        PantrixTag(text = "Step", icon = PantrixIcons.Star)
    }
    val fixed = TagStyle(medium = TagSizeStyle(iconSize = IconSizeSpec.Fixed(18.dp)))
    ProvidePantrixStyles(pantrixStyles(TagStyle.override(all = fixed))) {
        PantrixTag(text = "Fixed", icon = PantrixIcons.Star)
    }
    PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null, size = IconSizeRole.Large.toDp())
    val asked = IconSizeSpec.Unspecified.takeOrElse { IconSizeRole.Small }
    PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null, size = asked.toDp())
}
```

## API

### PantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.PantrixIconSizes`, from `com.pantrixui:foundation`

```kotlin
data class PantrixIconSizes(
    val xs: Dp = 12.dp,
    val sm: Dp = 14.dp,
    val md: Dp = 16.dp,
    val lg: Dp = 20.dp,
    val xl: Dp = 24.dp
)
```

The icon size scale: the sizes icons are drawn at, the ones a screen draws itself and the components' own, which ask for a step of it with an `IconSizeRole`. The interface density does not scale it: an icon is part of what a control says, as its label's type is, and somebody who asked for a tighter layout has not asked for smaller icons.

Parameters:

- `xs: Dp`: 12dp by default: an icon beside a caption, in a tag or a badge.
- `sm: Dp`: 14dp by default: an icon beside small text, in a small control.
- `md: Dp`: 16dp by default: an icon beside body text, in a field, a menu or a list.
- `lg: Dp`: 20dp by default: an icon in a control of the platform's size, a tab or a navigation item.
- `xl: Dp`: 24dp by default, the largest step: an icon that stands on its own, in a large control.

### rememberPantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.rememberPantrixIconSizes`, from `com.pantrixui:foundation`

```kotlin
@Composable
fun rememberPantrixIconSizes(): PantrixIconSizes
```

Pantrix's icon size scale.

### LocalPantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.LocalPantrixIconSizes`, from `com.pantrixui:foundation`

```kotlin
val LocalPantrixIconSizes: ProvidableCompositionLocal<PantrixIconSizes>
```

The icon size scale in effect, which `PantrixTheme` provides: what `PantrixTheme.iconSizes` reads. Outside a theme, Pantrix's own.

### IconSizeSpec

`import com.pantrixui.foundation.token.iconsize.IconSizeSpec`, from `com.pantrixui:foundation`

```kotlin
sealed interface IconSizeSpec
```

The size a component style asks for an icon at: a step of the theme's icon size scale, or a fixed size.

Platform presets use an `IconSizeRole`, because a preset serves every theme and the theme decides how large each step is. A size off the scale, such as the large icon of an empty state, is `Fixed`.

Members:

- `fun resolve(sizes: PantrixIconSizes): Dp`: The concrete size on `sizes`, the theme's scale.

  `sizes`: the icon size scale the step is read from.

#### IconSizeSpec.Fixed

```kotlin
class Fixed(public val size: Dp) : IconSizeSpec
```

A size that does not follow the theme's scale.

Parameters:

- `size: Dp`: The size, the same in every theme.

#### IconSizeSpec.Unspecified

```kotlin
data object Unspecified : IconSizeSpec
```

No size. In a style used as an override it leaves the field to the style underneath. Presets never use it; resolved on its own it gives `Dp.Unspecified`.

### IconSizeRole

`import com.pantrixui.foundation.token.iconsize.IconSizeRole`, from `com.pantrixui:foundation`

```kotlin
enum class IconSizeRole : IconSizeSpec
```

A step of `PantrixIconSizes`, the theme's icon size scale.

A component preset stores the step rather than a concrete size, so one preset serves every theme: an app that draws its icons larger gives the theme a larger scale, and every component's icons follow it.

Entries:

- `ExtraSmall`: The scale's smallest step, `xs`: 12dp on Pantrix's own scale.
- `Small`: The scale's `sm`: 14dp on Pantrix's own scale.
- `Medium`: The scale's `md`: 16dp on Pantrix's own scale.
- `Large`: The scale's `lg`: 20dp on Pantrix's own scale.
- `ExtraLarge`: The scale's largest step, `xl`: 24dp on Pantrix's own scale.

### IconSizeSpec.takeOrElse

`import com.pantrixui.foundation.token.iconsize.takeOrElse`, from `com.pantrixui:foundation`

```kotlin
inline fun IconSizeSpec.takeOrElse(block: () -> IconSizeSpec): IconSizeSpec
```

This size, or `block`'s when this one is `IconSizeSpec.Unspecified`.

Parameters:

- `block: () -> IconSizeSpec`: the size to take in this one's place.

### IconSizeSpec.toDp

`import com.pantrixui.foundation.token.iconsize.toDp`, from `com.pantrixui:foundation`

```kotlin
@Composable
fun IconSizeSpec.toDp(): Dp
```

This size on the scale of the theme in effect.
