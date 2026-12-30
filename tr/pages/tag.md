# Tag

Bir verinin üstündeki kısa bir etiket: bir durum, bir kategori, bir sürüm. Etiket okunur; kaldırılan ya da seçilen şey bir chip'tir, başka bir öğenin üstündeki sayı ya da nokta bir rozettir.

- `PantrixTag` (`com.pantrixui.components.data.tag`, `com.pantrixui:components`): Bir veri parçasının üstünde kısa bir etiket, bir durum, bir kategori ya da bir sürüm, bir rolün renginde: okunur, hiç basılmaz. Anahtar sözcükler: etiket, durum, hap, kategori, sürüm, durum etiketi.

## Özellikler

- **Altı ton.** `tone` etiketi temanın bir rolüyle çizer: `Primary`, `Info`, `Success`, `Warning`, `Danger` ve varsayılan `Neutral`. Marka rengi değişince bütün etiketler onunla değişir.
- **Üç biçim.** `Soft` rolün soluk dolgusudur ve varsayılandır; `Solid` rolün dolu rengidir, bir satırın asıl durumu için; `Outline` dolgusuzdur, kenarı ve yazısı rolün dolu rengindedir. Tema o rengi iki modunda da zeminlerinde okunacak biçimde seçer.
- **İkon ve nokta.** `icon` yazının önünde, yazının renginde durur. `dot` yazının önüne rolün dolu renginde küçük bir daire koyar: bir satırın içinde bulunduğu durum. İkon verildiyse nokta çizilmez.
- **Sözler, renk değil.** Anlamı yazı taşır: kırmızı bir "Gecikmiş", kırmızıyı göremeyen birine de aynı şeyi söyler. Ekran okuyucu etiketi tek bir şey olarak, sözleriyle duyar; `contentDescription` onların yerine geçer.
- **Kendiliğinden basılmaz.** Etiket odak almaz, dokunma hedefi yoktur ve her platformda bir chip'ten alçaktır: bir satırın içinde satırı ele geçirmeden durur. `onClick` verilen etiket bir düğmedir: menüsünü açan bir durum gibi.
- **Dört boyut.** `size` etiketin yüksekliğini, iç boşluğunu, ikonunu, noktasını ve yazısını seçer: `Medium` bir satırın ya da hücrenin etiketidir ve varsayılandır; `ExtraSmall` ve `Small` bir adın, sayının ya da rolün yanında, `Large` bir panelin üstünde tek başına durur. Her boyutun ölçüleri ve yazısı `TagStyle`'dadır.
- **Yazı.** Sözler tek satırdır, boyutunun yazısıyla, `Medium`'da temanın `footnote`'uyla yazılır ve yer bittiği yerde "…" ile kesilir. `textStyle` verilirse onun üstüne gelir: verdiği alanlar boyutun yazısının yerine geçer. Yazı büyüyünce etiket de uzar; rengi her zaman etiketinkidir.
- **Dolgunun üstünde.** `Soft` ve `Solid` kendi zeminlerini getirir, her yerde rolün renkleriyle çizilir. Temanın zemini olmayan bir dolgunun üstünde `Outline`'ın kenarı ve yazısı orada yazılan renktedir.
- **Kendi renkleri.** `colors` tonun renklerinin yerine geçer: verilen kullanılır, verilmeyen tonun kalır. Bir rolün dolgusu verilince temanın onunla eşlediği renk de gelir.
- **Platform.** `Medium` bir etiket Android'de 24dp, iOS'ta, masaüstünde ve web'de 22 yüksekliğindedir. iOS'ta uçları yuvarlaktır, iOS'un kendi etiketleri gibi; öteki platformlarda köşeleri az yuvarlaktır ve onu chip'ten ayırır.

## Kullanım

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

## Örnekler

### Tonlar ve biçimler

Her satırda bir biçim, her biçimde altı ton: `Soft`, `Solid` ve `Outline`. Her etiketin sözü, tonun ne anlattığını söyler; renk onu yalnızca destekler.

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
    TagTone.Primary to "Öne çıkan",
    TagTone.Info to "Bilgi",
    TagTone.Success to "Ödendi",
    TagTone.Warning to "Süresi doluyor",
    TagTone.Danger to "Gecikmiş",
    TagTone.Neutral to "Taslak"
)
```

### İkon ve nokta

İkon yazının önünde, yazının renginde durur ve ekran okuyucuya bir şey söylemez. Nokta rolün dolu rengindedir ve bir durumu söyler: çevrimiçi, kesinti, çevrimdışı. İkisi birden verildiğinde ikon çizilir.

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
        PantrixTag(text = "Doğrulandı", tone = TagTone.Success, icon = PantrixIcons.Check)
        PantrixTag(text = "Beta", tone = TagTone.Info, icon = PantrixIcons.Info)
        PantrixTag(text = "Az stok", tone = TagTone.Warning, icon = PantrixIcons.Warning)
        PantrixTag(text = "Öne çıkan", tone = TagTone.Primary, variant = TagVariant.Solid, icon = PantrixIcons.Star)
    }
    FlowRow(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
    ) {
        PantrixTag(text = "Çevrimiçi", tone = TagTone.Success, dot = true, tagKey = "online")
        PantrixTag(text = "Kesinti", tone = TagTone.Danger, variant = TagVariant.Solid, dot = true)
        PantrixTag(text = "Çevrimdışı", dot = true)
        PantrixTag(text = "Aktif", tone = TagTone.Success, variant = TagVariant.Outline, dot = true)
    }
}
```

### Boyutlar

Dört boyut: bir adın yanındaki büyük harfli durum `ExtraSmall`, bir rol ya da sayı `Small`, bir satırın etiketi `Medium`, bir panelin üstünde tek başına duran `Large`. Her boyut kendi yüksekliğini, ikonunu, noktasını ve yazısını getirir: küçüklerde temanın `caption`'ı, `Medium`'da `footnote`'u, `Large`'da `label`'ı.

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
    PantrixTag(text = "PASİF", size = TagSize.ExtraSmall)
    PantrixTag(text = "Sahip", tone = TagTone.Primary, size = TagSize.Small)
    PantrixTag(text = "Ödendi", tone = TagTone.Success, dot = true)
    PantrixTag(text = "Yayında", tone = TagTone.Success, icon = PantrixIcons.Check, size = TagSize.Large)
}
```

### Bir satırın durumu

Etiketin asıl yeri bir satırın sonu: faturanın durumu. Satır etiket kadar alçalmaz; etiket satırın içinde, satırı ele geçirmeden durur ve ona basılmaz. Satıra basmak bir şey yapacaksa onu satır yapar.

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
    Invoice("1042", "Fatura #1042", "940 ₺", InvoiceState.Paid),
    Invoice("1043", "Fatura #1043", "860 ₺", InvoiceState.Due),
    Invoice("1044", "Fatura #1044", "325 ₺", InvoiceState.Overdue),
    Invoice("1045", "Fatura #1045", "410 ₺", InvoiceState.Draft)
)

private enum class InvoiceState(val words: String, val tone: TagTone) {
    Paid("Ödendi", TagTone.Success),
    Due("Vadesi yakın", TagTone.Warning),
    Overdue("Gecikmiş", TagTone.Danger),
    Draft("Taslak", TagTone.Neutral)
}

private class Invoice(val key: String, val number: String, val amount: String, val state: InvoiceState)
```

### Bir başlığın yanında

Bir yazının konuları, başlığının yanında: dolgusuz etiketler, renkli bir sayfada göze batmaz. Sığmayan etiketler alt satıra geçer; bunu `FlowRow` yapar, etiket değil. En alttaki etiketin yeri dardır ve sözü "…" ile kesilir.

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
        PantrixText(text = "Compose Multiplatform'da tema", style = PantrixTheme.typography.title)
        TOPICS.forEach { topic -> PantrixTag(text = topic, variant = TagVariant.Outline) }
    }
    PantrixTag(
        text = "Onay bekleyen üç değişiklik var",
        modifier = Modifier.widthIn(max = NARROW_WIDTH.dp),
        tone = TagTone.Warning,
        tagKey = "narrow"
    )
}

private val TOPICS = listOf("Kotlin", "Tasarım", "Erişilebilirlik")

private const val NARROW_WIDTH = 160
```

### Bir dolgunun üstünde

Temanın zemini olmayan bir dolgunun üstünde, burada birincil rolün dolu renginde: `Soft` ve `Solid` kendi zeminlerini getirir, rolün renkleriyle çizilir. Dolgusuz `Outline` ise orada yazılan renkte, burada beyazdır: rolün kendi rengi o dolgunun üstünde okunmayabilir.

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
        PantrixTag(text = "Yeni", tone = TagTone.Success)
        PantrixTag(text = "Sınırlı", tone = TagTone.Warning, variant = TagVariant.Solid)
        PantrixTag(text = "Sürüm 2.4", variant = TagVariant.Outline, tagKey = "outline_on_fill")
        PantrixTag(text = "Canlı", variant = TagVariant.Outline, dot = true)
    }
}
```

### Kendi renkleri ve kendi açıklaması

`colors`, temanın hiçbir rolünde olmayan bir renk verir: burada uygulamanın kendi moru. Verilmeyen renkler tonun kalır. Son etiketin `contentDescription`'ı vardır: ekran okuyucu "Gecikmiş" yerine "Ödeme durumu: gecikmiş" der.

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
        text = "Kampanya",
        colors = TagColors(container = own.container, content = own.onContainer, dot = own.color),
        dot = true,
        tagKey = "own"
    )
    PantrixTag(
        text = "Kampanya",
        variant = TagVariant.Outline,
        colors = TagColors(content = own.onContainer, border = own.color)
    )
    PantrixTag(
        text = "Gecikmiş",
        tone = TagTone.Danger,
        contentDescription = "Ödeme durumu: gecikmiş",
        tagKey = "described"
    )
}
```

Kodun demo uygulamasının kendisinden çağırdıkları; bir uygulama bunları kendisi yazar:

- `ownColors`: Örneklerde "uygulamanın kendi rengi": temanın hiçbir rolünde olmayan bir mor. Bir bileşene `colors` verildiğinde neyin değiştiğini göstermek içindir; temanın bir rolü verilseydi, renk bileşenin tonundan mı yoksa parametreden mi geldi, anlaşılmazdı.

### Menü açan bir durum

Basılan bir durum: `onClick` etiketi bir düğme yapar, `trailingIcon` sonuna bir ok koyar. Burada durumu değiştiren bir menüyü açar. Etiket küçük kalır, basılan yeri platformun dokunma hedefi kadardır; odakta bir halkası olur ve ekran okuyucu onu bir düğme olarak, durumu ile okur.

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
val words = mapOf(TagTone.Success to "Yayında", TagTone.Warning to "Taslak", TagTone.Danger to "Kaldırıldı")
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
    title = "Durum",
    tagKey = "status"
) {
    words.forEach { (tone, word) ->
        PantrixMenuItem(text = word, onClick = { status = tone }, selected = tone == status, tagKey = tone.name)
    }
}
```

### Kendi stiliyle

Kendi stiliyle: `TagStyle` etiketin köşesini, her boyutunun da yüksekliğini, iç boşluğunu, noktasını ve yazısını verir. Burada `Medium` etiketler hap biçiminde, 32dp yüksekliğinde, 10dp'lik noktalı ve temanın `label`'ıyla, kalın yazılır; verilmeyen her alan platformun ön ayarıdır. Bir tema aynı stili `TagStyle.override` ile bütün etiketlerine verir.

`borderDash` etiketin kenarını kesiklere böler: gerçeğinin yerine duran bir şeyi, bir emülatörü ya da bir taslağı işaretleyen etiket böyle ayrılır.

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
        text = "Çevrimiçi",
        tone = TagTone.Success,
        dot = true,
        style = style,
        tagKey = "online_pill"
    )
    PantrixTag(
        text = "Bakımda",
        tone = TagTone.Warning,
        dot = true,
        style = style,
        tagKey = "maintenance_pill"
    )
    PantrixTag(
        text = "Emülatör",
        variant = TagVariant.Outline,
        style = TagStyle(borderDash = DividerDash(dash = 3.dp)),
        tagKey = "emulator_dashed"
    )
}
```

### Kendi işareti ve canlı nokta

Etiketin kendi işareti (`leading`): bir çalışma alanının baş harfleri küçük bir karonun üstünde. Canlı bir durumun noktası atar (`pulse`): noktadan büyüyüp solan bir halka. Sistem daha az hareket isterse nokta durur.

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
    PantrixTag(text = "Canlı", tone = TagTone.Success, dot = true, pulse = true, tagKey = "live")
}
```

## API

### PantrixTag

`import com.pantrixui.components.data.tag.PantrixTag`, `com.pantrixui:components` içinden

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

Bir verinin üstündeki kısa bir etiket: bir durum, bir kategori, bir sürüm.

Bir etiket okunur. Kaldırılan ya da seçilen bir şey bir chip, başka bir öğenin üstündeki bir sayı ya da nokta bir rozettir. Hiçbir şeyle basılmayan bir etiket odak almaz, dokunma hedefi yoktur ve her platformda bir chip'ten alçaktır: bir satırın içinde, onu ele geçirmeden durur. `onClick` verilince bir şeyin nasıl durduğunu söyleyen bir etiket onu değiştireni de açar, seçeneklerin bir menüsünü, `trailingIcon`'u olarak bir okla: o zaman bir düğmedir, tuşlar için bir duraktır, basışı da bir `Tag` olayı olarak bildirilir. Yerleşimde kendi boyunu korur, sıkışık bir satır da böylece kendi yüksekliğini korur; çevresine bir basış da, platformun dokunma hedefi kadar, onun basışıdır.

Anlamı renk değil sözler taşır: tehlike tonundaki "Gecikmiş", onun kırmızı olduğunu göremeyen birine de aynı şeyi söyler. Sözü bir rengin adı olan etiketin söyleyecek bir şeyi yoktur.

Bir etiketin dört `size`'ı vardır: bir satırda ya da hücrede `TagSize.Medium`, bir adın, bir sayının ya da bir rolün yanında `TagSize.ExtraSmall` ve `TagSize.Small`, bir panelin üstünde tek başına `TagSize.Large`. Her boyutun yüksekliği, boşluğu, ikonu, noktası ve sözlerinin yazıldığı yazı `TagStyle`'dadır.

Sözler tek satırdır, boyutlarının yazısıyla, `TagSize.Medium`'da temanın dipnotuyla, üstünde `textStyle` ile yazılır ve yer bittiği yerde kesilir. Daha büyük bir yazı etiketi uzatır. Bir `icon` ya da bir `dot` onların önünde, satırın başında durur, sağdan sola bir düzende sağda; uygulamanın kendi `leading` işareti de öyle. Ekran okuyucu etiketi tek bir şey olarak duyar: sözlerini, ya da onların yerine `contentDescription`'ı.

```kotlin
PantrixTag(text = stringResource(Res.string.overdue), tone = TagTone.Danger, dot = true, tagKey = "state")
```

Parametreler:

- `text: String`: etiketin söylediği: bir iki söz.
- `modifier: Modifier`: etiketin modifier'ı.
- `tone: TagTone`: etiketin çizildiği renk rolü.
- `variant: TagVariant`: etiketin rolün ne kadarını giydiği.
- `icon: ImageVector?`: sözlerin önüne, onların renginde çizilir. Ekran okuyucuya bir şey söylemez.
- `dot: Boolean`: `icon` olmadığında sözlerin önünde rolün dolu renginde küçük bir daire durup durmadığı: bir satırın içinde bulunduğu durum.
- `contentDescription: String?`: ekran okuyucunun etiket için sözlerinin yerine söylediği, ya da sözler için null.
- `style: TagStyle?`: bu çağrının kendi stili: çevreleyen her stilin üstünde, yoğunluğun altında. Yalnızca verdiği alanlar değişir, her platformda.
- `colors: TagColors?`: bu etiketin tonununkilerin yerine kendi renkleri: verdikleri, geri kalanlar için tonunkiler.
- `textStyle: TextStyle`: sözlerin yazıldığı yazı, boyutlarınınkinin üstünde: verdiği alanlar boyutun `TagSizeStyle.textRole`'ünün ve `TagSizeStyle.textWeight`'inin yerine geçer, uygulamanın büyük harfli kendi yazısı gibi. Renkleri etiketinkidir.
- `trailingIcon: ImageVector?`: sözlerden sonra, onların renginde çizilir: bir menü açan etiketin oku. Ekran okuyucuya bir şey söylemez.
- `onClick: (() -> Unit)?`: etikete basılınca çağrılır, bu da onu bir düğme yapar; yalnızca okunan bir etiket için null.
- `size: TagSize`: etiketin ne kadar büyük olduğu: yüksekliği, boşluğu, ikonu ve noktası, sözlerinin yazısı.
- `leading: (@Composable () -> Unit)?`: `icon` ve `dot`'un yerine sözlerin önünde duran: uygulamanın kendi işareti, küçük bir karonun üstünde bir çalışma alanının baş harfleri ya da logosu gibi. İçerik rengi olarak sözlerin rengini alır ve olduğu gibi, kendi boyunda dizilir: etiket onu tutmak için büyür. Kendisi bir şey söylemedikçe ekran okuyucuya bir şey söylemez.
- `pulse: Boolean`: `dot`'tan bir halkanın büyüyüp tekrar tekrar solup solmadığı: canlı bir şeyin işareti, alınmakta olan bir akış gibi. Halka yer kaplamaz. Sistem daha az hareket istediğinde ve nokta olmadan çizilmez.
- `tagKey: String?`: etiketin otomasyon anahtarı: etiket `Tag_<tagKey>` olur, ve yalnızca bir anahtar verildiğinde test etiketi alır.

### TagTone

`import com.pantrixui.components.data.tag.TagTone`, `com.pantrixui:components` içinden

```kotlin
enum class TagTone
```

Bir etiketin ne anlattığı: temanın renk rollerinden biri, böylece bir marka bütün etiketleri bir kerede değiştirir.

Ton rolü seçer, `TagVariant` de etiketin ondan ne kadar giydiğini. Bir ton kendi başına bir şey söylemez: ekran okuyucu etiketin rengini değil sözlerini duyar, bu yüzden rengin anlattığı sözlerde de olmalıdır.

Değerleri:

- `Primary`: Markanın rengi: bir sıradaki etiketlerden en önemlisi.
- `Info`: Ne iyi ne kötü, bilinmeye değer bir şey: bir tür, bir kanal.
- `Success`: İşe yarayan ya da yolunda olan bir şey: ödendi, stokta, geçiyor.
- `Warning`: Sorun olmadan önce bakılacak bir şey: süresi doluyor, az stok.
- `Danger`: Başarısız olan ya da geri alınamayan bir şey: gecikmiş, reddedildi.
- `Neutral`: İçinde bir yargı olmayan bir kategori: bir konu, bir sürüm. Varsayılan.

### TagVariant

`import com.pantrixui.components.data.tag.TagVariant`, `com.pantrixui:components` içinden

```kotlin
enum class TagVariant
```

Bir etiketin sayfadan ne kadar yer kapladığı: anlamı değil, ağırlığı.

Değerleri:

- `Soft`: Rolün soluk dolgusu, temanın onunla eşlediği renkte yazılır. Varsayılan: bağırmadan okunur.
- `Solid`: Rolün dolu rengi, eşinde yazılır: bir satırın asıl durumu için.
- `Outline`: Dolgu yok; kenar ve sözler rolün dolu renginde: içinde zaten renk olan bir sayfa için. Temanın zemini olmayan bir dolgunun üstünde kenar ve sözler orada yazılan renktedir.

### TagSize

`import com.pantrixui.components.data.tag.TagSize`, `com.pantrixui:components` içinden

```kotlin
enum class TagSize
```

Bir `PantrixTag`'in ne kadar büyük olduğu: yüksekliği, sözlerinin çevresindeki boşluk, ikonu ve noktası, sözlerinin yazısı.

`Medium` bir listenin satırındaki ya da bir tablonun hücresindeki etikettir. `ExtraSmall` ve `Small` kendi satırlarında bir adın, bir sayının ya da bir rolün yanında durur; `Large` tek başına, bir panelin üstünde ya da bir sayfanın başlığının yanında durur.

Değerleri:

- `ExtraSmall`: En küçük etiket: bir adın yanında büyük harflerle yazılmış bir durum.
- `Small`: Küçük bir etiket: bir adın yanında bir rol ya da bir sayı.
- `Medium`: Bir satırın ya da hücrenin etiketi: başka söylenmedikçe bir etiket budur.
- `Large`: Bir panelin üstünde ya da bir sayfanın başlığının yanında tek başına duran büyük bir etiket.

### TagStyle

`import com.pantrixui.components.data.tag.TagStyle`, `com.pantrixui:components` içinden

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

`PantrixTag`'in geometrisi: köşeleri, kenarı ve her `TagSize` için bir yükseklik, boşluk, ikon, nokta ve yazı.

Etiket her platformda bir chip'ten alçaktır, çünkü chip'e basılır, etiket okunur: bir `TagSize.Medium` etiket Android'de 24dp; iOS'ta, masaüstünde ve web'de 22. Köşeleri de onu chip'ten ayırır; iOS dışında: orada platformun kendi etiketlerinin uçları da chip'lerininki gibi yuvarlaktır.

Her boyutun yüksekliği ve boşluğu yoğunluğa uyar. İkon, nokta, yazı, kenar ve köşeler uymaz.

Parametreler:

- `shape: ShapeSpec`: Etiketin köşeleri: markanın şekil ölçeğinden bir adım, ya da sabit bir şekil.
- `borderWidth: Dp`: `TagVariant.Outline`'ın kenarının ve `TagColors`'ta verilen bir kenarın genişliği.
- `extraSmall: TagSizeStyle`: `TagSize.ExtraSmall`'ın geometrisi ve yazısı.
- `small: TagSizeStyle`: `TagSize.Small`'ın geometrisi ve yazısı.
- `medium: TagSizeStyle`: `TagSize.Medium`'un geometrisi ve yazısı.
- `large: TagSizeStyle`: `TagSize.Large`'ın geometrisi ve yazısı.
- `borderDash: DividerDash?`: Kenarın nasıl kesiklere bölündüğü: her platformda belirtilmemiş, yani düz bir kenar. Tam olarak gerçeği olmayan bir şeyi, emülatör olan bir cihazı, bir taslağı işaretleyen etiket, bir tasarım onu böyle ayırdığında kesikli çizilir. Bir ayırıcının kesikleri gibi iki uzunluk da yoğunluğa uymaz.

### TagSizeStyle

`import com.pantrixui.components.data.tag.TagSizeStyle`, `com.pantrixui:components` içinden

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

Bir `TagSize`'ın geometrisi ve yazısı.

Yükseklik ve sözlerin çevresindeki boşluk yoğunluğa uyar. İkon, nokta ve yazı uymaz.

Parametreler:

- `height: Dp`: Bir etiketin en az yüksekliği. Daha büyük bir yazı onu uzatır.
- `horizontalPadding: Dp`: Etiketin kenarlarıyla içindekiler arasındaki boşluk.
- `iconPadding: Dp`: İkon ya da nokta ile sözler arasında.
- `iconSize: IconSizeSpec`: İkonun genişliği ve yüksekliği: ikon boyutu ölçeğinin bir adımı ya da sabit bir boyut.
- `dotSize: Dp`: Noktanın genişliği ve yüksekliği.
- `textRole: TypeRole?`: Sözlerin yazıldığı yazı ölçeğinin basamağı: bir marka ya da tema başkasını vermedikçe `TagSize.ExtraSmall`'da ve `TagSize.Small`'da `caption`, `TagSize.Medium`'da `footnote`, `TagSize.Large`'da `label`.
- `textWeight: FontWeight?`: Sözlerin kalınlığı: verilmedikçe rollerinin kendi kalınlığı; etiketleri kalın olan bir markanın verdiği gibi.

### TagColors

`import com.pantrixui.components.data.tag.TagColors`, `com.pantrixui:components` içinden

```kotlin
data class TagColors(
    public val container: Color = Color.Unspecified,
    public val content: Color = Color.Unspecified,
    public val border: Color = Color.Unspecified,
    public val dot: Color = Color.Unspecified
)
```

Bir `PantrixTag`'in tonunun renkleri yerine boyandığı renkler: verilen bir renk kullanılır, bırakılan tonunki kalır.

```kotlin
// A campaign's own colours, which no role of the theme has.
PantrixTag(text = campaign.name, colors = TagColors(container = campaign.color, content = campaign.onColor))
```

Burada verilen ve temanın rol renklerinden biri olan bir `container`, sözler, ikon ve nokta için temanın onunla eşlediği rengi getirir, onlar da verilmedikçe. Hiçbir rolün sahip olmadığı bir dolgu getirmez: onun üstünde neyin okunacağını vermek çağıranın işidir.

Parametreler:

- `container: Color`: Etiketin dolgusu. `TagVariant.Soft`'ta rolün `container`'ı, `TagVariant.Solid`'de `color`'ı, `TagVariant.Outline`'da yok.
- `content: Color`: Sözler ve ikon: `container`'ın üstünde okunan renk. `TagVariant.Soft`'ta rolün `onContainer`'ı, `TagVariant.Solid`'de `onColor`'ı, `TagVariant.Outline`'da temanın zeminlerinde okunan `color`'ı. Temanın zemini olmayan bir dolgunun üstündeki çerçeveli etiket orada yazılan renkte yazılır.
- `border: Color`: Etiketin kenarı: `TagVariant.Outline`'ınki, `content` renginde. Başka bir biçimdeki etiketin kenarı, burada verildiyse olur.
- `dot: Color`: Nokta: rolün `color`'ı, rolün dolu rengi üstünde ise onun `onColor`'ı. Temanın zemini olmayan bir dolgunun üstünde çerçeveli etiketin noktası `content` renginde.
