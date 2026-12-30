# İkon boyutları

İkon boyutu ölçeği: ikonlar bu beş adımda çizilir, bir ekranın kendi çizdikleri de bileşenlerin kendileri de. Bileşenler ikonlarını stillerindeki bir adımla (`IconSizeRole`) ister; tema ölçeği değiştirince hepsi onu izler.

## Özellikler

- **Adımlar.** `xs` 12, `sm` 14, `md` 16, `lg` 20, `xl` 24dp. `PantrixTheme.iconSizes` en yakın temanın ölçeğidir; boyutu verilmeyen bir ikon `xl`'dedir.
- **Yoğunluk.** Yoğunluk ölçeği değiştirmez: ikon, yazı gibi, bir kontrolün söylediğinin parçasıdır; daha sıkı bir düzen isteyen daha küçük ikon istememiştir.
- **Adım ya da sabit.** Bir stilin ikonu bir adımdır (`IconSizeRole.Medium`) ya da ölçeğin dışında sabit bir boyuttur (`IconSizeSpec.Fixed(28.dp)`); `toDp()` onu en yakın temanın ölçeğinde okur.
- **Kendi ölçeğin.** `PantrixTheme(iconSizes = PantrixIconSizes(…))` adımların bir kısmını ya da hepsini değiştirir; verilmeyen adım varsayılanındadır. `rememberPantrixIconSizes()` kütüphanenin kendi ölçeğidir.

## Örnekler

### Beş adım

Ölçeğin beş adımı, temanın verdiği gibi: her ikon bir adımın boyutundadır. Boyutu verilmeyen bir ikon en büyük adımdadır, `xl`.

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

### Kendi ölçeğin

Aynı bileşenler iki ölçekle. Hiçbirine boyut verilmedi: ikon kendi stilinin adımında (`xl`), etiket `sm`'de, küçük ikon düğmesi `lg`'de çizilir. Soldaki kütüphanenin kendi ölçeğindedir (`rememberPantrixIconSizes()`); sağdaki tema üç adımı büyütür, `PantrixIconSizes(sm = 16.dp, lg = 24.dp, xl = 28.dp)`, ve bileşenler başka bir şey yapmadan büyür.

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
        ScaledParts(title = "Kütüphanenin ölçeği", tagKey = "library_scale")
    }
    PantrixTheme(iconSizes = PantrixIconSizes(sm = 16.dp, lg = 24.dp, xl = 28.dp)) {
        ScaledParts(title = "Kendi ölçeğin", tagKey = "own_scale")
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
                PantrixTag(text = "Yeni", icon = PantrixIcons.Star)
                PantrixIconButton(
                    imageVector = PantrixIcons.Star,
                    contentDescription = "Yıldızla",
                    onClick = {},
                    size = ButtonSize.Small,
                    tagKey = tagKey
                )
            }
        }
    }
}
```

### Adım ya da sabit

Bir stilin ikonu bir adımdır ya da sabit bir boyuttur. İlk etiketin stili ikonunu `md` adımında ister, ikincisi ölçeğin dışında 18dp'de; ekranın kendi ikonu `IconSizeRole.Large.toDp()` ile temanın `lg`'sini okur. Stilin vermediği boyut `IconSizeSpec.Unspecified`'dır: `takeOrElse` onun yerine bir başkasını koyar.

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
        PantrixTag(text = "Adım", icon = PantrixIcons.Star)
    }
    val fixed = TagStyle(medium = TagSizeStyle(iconSize = IconSizeSpec.Fixed(18.dp)))
    ProvidePantrixStyles(pantrixStyles(TagStyle.override(all = fixed))) {
        PantrixTag(text = "Sabit", icon = PantrixIcons.Star)
    }
    PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null, size = IconSizeRole.Large.toDp())
    val asked = IconSizeSpec.Unspecified.takeOrElse { IconSizeRole.Small }
    PantrixIcon(imageVector = PantrixIcons.Star, contentDescription = null, size = asked.toDp())
}
```

## API

### PantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.PantrixIconSizes`, `com.pantrixui:foundation` içinden

```kotlin
data class PantrixIconSizes(
    val xs: Dp = 12.dp,
    val sm: Dp = 14.dp,
    val md: Dp = 16.dp,
    val lg: Dp = 20.dp,
    val xl: Dp = 24.dp
)
```

İkon boyutu ölçeği: ikonların çizildiği boyutlar; bir ekranın kendi çizdikleri de, ondan bir adımı bir `IconSizeRole` ile isteyen bileşenlerin kendileri de. Arayüz yoğunluğu onu ölçeklemez: ikon, etiketinin yazısı gibi, bir kontrolün söylediğinin parçasıdır ve daha sıkı bir düzen isteyen daha küçük ikon istememiştir.

Parametreler:

- `xs: Dp`: Varsayılan olarak 12dp: bir altyazının yanındaki, bir etiketteki ya da bir rozetteki ikon.
- `sm: Dp`: Varsayılan olarak 14dp: küçük bir yazının yanındaki, küçük bir kontroldeki ikon.
- `md: Dp`: Varsayılan olarak 16dp: gövde yazısının yanındaki, bir alandaki, bir menüdeki ya da bir listedeki ikon.
- `lg: Dp`: Varsayılan olarak 20dp: platformun boyutundaki bir kontroldeki, bir sekmedeki ya da bir gezinme öğesindeki ikon.
- `xl: Dp`: Varsayılan olarak 24dp, en büyük adım: tek başına duran, büyük bir kontroldeki ikon.

### rememberPantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.rememberPantrixIconSizes`, `com.pantrixui:foundation` içinden

```kotlin
@Composable
fun rememberPantrixIconSizes(): PantrixIconSizes
```

Pantrix'in ikon boyutu ölçeği.

### LocalPantrixIconSizes

`import com.pantrixui.foundation.token.iconsize.LocalPantrixIconSizes`, `com.pantrixui:foundation` içinden

```kotlin
val LocalPantrixIconSizes: ProvidableCompositionLocal<PantrixIconSizes>
```

`PantrixTheme`'in sağladığı, geçerli ikon boyutu ölçeği: `PantrixTheme.iconSizes`'ın okuduğu. Bir temanın dışında Pantrix'in kendisi.

### IconSizeSpec

`import com.pantrixui.foundation.token.iconsize.IconSizeSpec`, `com.pantrixui:foundation` içinden

```kotlin
sealed interface IconSizeSpec
```

Bir bileşen stilinin bir ikonu istediği boyut: temanın ikon boyutu ölçeğinin bir adımı ya da sabit bir boyut.

Platform preset'leri bir `IconSizeRole` kullanır, çünkü bir preset her temaya hizmet eder ve her adımın ne kadar büyük olduğuna tema karar verir. Ölçeğin dışındaki bir boyut, bir boş durumun büyük ikonu gibi, `Fixed`'dır.

Üyeleri:

- `fun resolve(sizes: PantrixIconSizes): Dp`: Temanın ölçeği olan `sizes` üzerindeki somut boyut.

  `sizes`: adımın okunduğu ikon boyutu ölçeği.

#### IconSizeSpec.Fixed

```kotlin
class Fixed(public val size: Dp) : IconSizeSpec
```

Temanın ölçeğini izlemeyen bir boyut.

Parametreler:

- `size: Dp`: Her temada aynı olan boyut.

#### IconSizeSpec.Unspecified

```kotlin
data object Unspecified : IconSizeSpec
```

Boyut yok. Üzerine yazan bir stilde alanı alttaki stile bırakır. Preset'ler onu hiç kullanmaz; tek başına çözüldüğünde `Dp.Unspecified` verir.

### IconSizeRole

`import com.pantrixui.foundation.token.iconsize.IconSizeRole`, `com.pantrixui:foundation` içinden

```kotlin
enum class IconSizeRole : IconSizeSpec
```

Temanın ikon boyutu ölçeği olan `PantrixIconSizes`'ın bir adımı.

Bir bileşen preset'i somut bir boyut yerine adımı tutar; böylece tek bir preset her temaya hizmet eder: ikonlarını daha büyük çizen bir uygulama temaya daha büyük bir ölçek verir ve her bileşenin ikonları onu izler.

Değerleri:

- `ExtraSmall`: Ölçeğin en küçük adımı, `xs`: Pantrix'in kendi ölçeğinde 12dp.
- `Small`: Ölçeğin `sm`'si: Pantrix'in kendi ölçeğinde 14dp.
- `Medium`: Ölçeğin `md`'si: Pantrix'in kendi ölçeğinde 16dp.
- `Large`: Ölçeğin `lg`'si: Pantrix'in kendi ölçeğinde 20dp.
- `ExtraLarge`: Ölçeğin en büyük adımı, `xl`: Pantrix'in kendi ölçeğinde 24dp.

### IconSizeSpec.takeOrElse

`import com.pantrixui.foundation.token.iconsize.takeOrElse`, `com.pantrixui:foundation` içinden

```kotlin
inline fun IconSizeSpec.takeOrElse(block: () -> IconSizeSpec): IconSizeSpec
```

Bu boyut ya da bu `IconSizeSpec.Unspecified` olduğunda `block`'unki.

Parametreler:

- `block: () -> IconSizeSpec`: bunun yerine alınacak boyut.

### IconSizeSpec.toDp

`import com.pantrixui.foundation.token.iconsize.toDp`, `com.pantrixui:foundation` içinden

```kotlin
@Composable
fun IconSizeSpec.toDp(): Dp
```

Geçerli temanın ölçeğindeki bu boyut.
