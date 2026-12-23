# Chip

Çip küçük bir eylemdir, açılıp kapanan bir süzgeçtir, ya da kullanıcının eklediği ve geri çıkarabildiği bir öğedir: bir alıcı, bir etiket, uygulanmış bir süzgeç.

İki `PantrixChip` vardır. `onClick` alan bir eylemdir ya da yalnızca bir değeri gösterir, ve bir çıkarma düğmesi taşıyabilir. `selected` ve `onSelectedChange` alan bir süzgeçtir: açıktır ya da kapalıdır. `PantrixChoiceChip` ise birinin seçildiği bir sıranın çipidir.

- `PantrixChip` (`com.pantrixui.components.elements.chip`, `com.pantrixui:components`): Küçük bir eylem, açık ya da kapalı bir süzgeç, ya da kaldırma düğmeli bir öğe; her platformun kendi ölçüleriyle. Anahtar sözcükler: çip, hap, süzgeç, filtre, kaldırılabilir etiket, seçim çipi.

## Özellikler

- **Eylem.** `onClick` verilen çip bir düğmedir ve adı etiketidir. `leadingIcon` etiketin önüne bir ikon koyar.
- **Süzgeç.** Açık süzgeç dolgulu çizilir ve ikonun yerinde bir onay işareti taşır: açık olduğunu yalnızca renk söylemez. Ekran okuyucu seçili ya da değil bir onay kutusu duyar. Çip kendiliğinden değişmez: `selected` ne diyorsa odur.
- **Süzgecin kendi yuvaları.** Süzgeç etiketinin önüne `leading`, ardına `trailing` ile ne konursa onu gösterir: bir türün renginde bir nokta, o türden kaç tane olduğu. Önündeki, açık da kapalı da, onay işaretinin yerinde durur: hangi tür olduğunu o, açık olduğunu dolgu ve kenar söyler. İkisi de ikonun renginde çizilir; çip tek bir hedef kalır ve ekran okuyucu yuvalarda yazanı etiketle birlikte duyar.
- **Tek seçim.** `PantrixChoiceChip` bir sıradan birini seçtirir: seçileni dolgulu çizilir, onay işareti taşımaz ve ekran okuyucu onu bir radyo düğmesi olarak duyar. Etiketin önüne bir ikon ya da `leading` ile kendi renginde bir işaret, ardına `trailing` ile bir sayı alır; `ChipColors.selectedBorder` seçilene bir kenar verir.
- **Çıkarma düğmesi.** `onRemove` çipin sonuna bir çarpı koyar: kendi başına bir hedeftir ve ekran okuyucu onu etiketle birlikte okur, "Ayşe Yılmaz öğesini kaldır". Çip kendini kaldırmaz; bunu `onRemove` yapar.
- **Yalnızca gösteren çip.** `onClick = null` verilen çip bir değeri gösterir, `onSelectedChange = null` verilen süzgeç salt okunurdur: basış ve odak almazlar, ama ekran okuyucuya adlarını yine söylerler.
- **Uzun etiket.** Yerine sığmayan etiket üç noktayla biter; ikon ve çarpı bütün kalır.
- **Devre dışı.** `enabled = false` çipi ve çarpısını basılamaz yapar; çip temanın devre dışı renkleriyle çizilir.
- **Renkler ve stil.** `colors` yalnızca verdiği renkleri, `style` yalnızca verdiği ölçüleri değiştirir.
- **Platform.** Android'de 32dp yüksekliğindedir ve köşeleri orta yuvarlaktır; iOS'ta 32dp'lik, masaüstünde ve web'de 30dp'lik bir haptır. Çevresinde platformun dokunma hedefi kadar yer ayrılır.
- **Otomasyon.** `tagKey` verilen çip `Chip_<tagKey>`, çarpısı `ChipRemove_<tagKey>` etiketini taşır. Bir basış `Chip` olayı olarak bildirilir ve olay etiketin metnini hiçbir zaman taşımaz.

## Kullanım

### A filter

```kotlin
var inStock by rememberSaveable { mutableStateOf(false) }
PantrixChip(
    label = stringResource(Res.string.in_stock),
    selected = inStock,
    onSelectedChange = { inStock = it },
    tagKey = "in_stock"
)
```

### Removable recipients

```kotlin
FlowRow(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    recipients.forEach { recipient ->
        PantrixChip(
            label = recipient.name,
            onClick = null,
            onRemove = { onRemoveRecipient(recipient) },
            tagKey = "recipient_" + recipient.id
        )
    }
}
```

### An action with an icon

```kotlin
PantrixChip(
    label = stringResource(Res.string.add_to_calendar),
    onClick = onAddToCalendar,
    leadingIcon = PantrixIcons.Calendar,
    tagKey = "add_to_calendar"
)
```

### Filters of kinds that each have a colour, with a mark and a count

```kotlin
FlowRow(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    types.forEach { type ->
        PantrixChip(
            label = type.name,
            selected = type.key in shown,
            onSelectedChange = { on -> onShownChange(if (on) shown + type.key else shown - type.key) },
            leading = { Box(Modifier.size(6.dp).background(type.color, CircleShape)) },
            trailing = { PantrixText(type.count) },
            tagKey = "type_" + type.key
        )
    }
}
```

### A filter that is on in colours of its own

```kotlin
val success = PantrixTheme.colors.success
PantrixChip(
    label = stringResource(Res.string.in_stock),
    selected = inStock,
    onSelectedChange = { inStock = it },
    colors = ChipColors(selectedContainer = success.container, selectedContent = success.onContainer),
    tagKey = "in_stock"
)
```

## Örnekler

### Eylem çipi

İlk biçim: `onClick` alan çip basılınca bir iş yapan bir düğmedir ve adı etiketidir. En az yazılan hâli ilk çiptir: bir etiket ve bir `onClick`. İkincisinde `leadingIcon` etiketin önünde durur. Üçüncüsü `enabled = false` ile devre dışıdır: soluk çizilir ve basış almaz.

Bir çipe bas: altındaki satır en son hangisine basıldığını söyler.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var last by rememberSaveable { mutableStateOf<String?>(null) }
FlowRow(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    PantrixChip(label = "Paylaş", onClick = { last = "Paylaş" }, tagKey = "share")
    PantrixChip(
        label = "Takvime ekle",
        onClick = { last = "Takvime ekle" },
        leadingIcon = PantrixIcons.Calendar,
        tagKey = "calendar"
    )
    PantrixChip(label = "Arşivle", onClick = { last = "Arşivle" }, enabled = false, tagKey = "archive")
}
PantrixText(
    text = last?.let { "Son eylem: $it" } ?: "Henüz bir eyleme basılmadı",
    style = PantrixTheme.typography.footnote,
    color = PantrixTheme.colors.textSecondary,
    tagKey = "last_action"
)
```

### Seçilebilir çip: süzgeçler

İkinci biçim: `selected` ve `onSelectedChange` alan çip açılıp kapanan bir süzgeçtir. Çip kendiliğinden bir şey değiştirmez: `onSelectedChange` kullanıcının istediği değeri bildirir, açık süzgeçlerin anahtarlarını burada ekranın durumu saklar.

Açık olan dolgulu çizilir ve başında bir onay işareti taşır; açık olduğu yalnızca renkten anlaşılmaz. Simgesi olan süzgeçte, "Favoriler"de, işaret simgenin yerini alır ve çipin genişliği değişmez. Süzgeçler yana kayan bir satırdadır; altındaki satır kaçının açık olduğunu söyler.

```kotlin
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.rememberScrollState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var on by rememberSaveable { mutableStateOf(listOf("stock")) }
Row(
    modifier = Modifier.horizontalScroll(rememberScrollState()),
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    FILTERS.forEach { filter ->
        PantrixChip(
            label = filter.label,
            selected = filter.key in on,
            onSelectedChange = { selected -> on = if (selected) on + filter.key else on - filter.key },
            leadingIcon = filter.icon,
            tagKey = "filter_${filter.key}"
        )
    }
}
PantrixText(
    text = if (on.isEmpty()) "Süzgeç yok" else "${on.size} süzgeç açık",
    style = PantrixTheme.typography.footnote,
    color = PantrixTheme.colors.textSecondary,
    tagKey = "filters_on"
)

private class ChipFilter(
    val key: String,
    val label: String,
    val icon: ImageVector? = null
)

private val FILTERS = listOf(
    ChipFilter("stock", "Stokta"),
    ChipFilter("sale", "İndirimde"),
    ChipFilter("starred", "Favoriler", PantrixIcons.Star),
    ChipFilter("shipping", "Ücretsiz kargo"),
    ChipFilter("new", "Yeni gelenler"),
    ChipFilter("pickup", "Mağazadan teslim")
)
```

### Noktalı ve sayılı süzgeçler: kendi yuvaları

Bir olay listesinin tür süzgeçleri: her tür etiketinin önünde kendi renginde bir nokta (`leading`), ardında kaç olayı olduğu (`trailing`) ile durur. Süzgeçtir, tek seçim değil: birkaç tür birden açılır, açık olana yeniden basmak onu kapatır. Nokta açık çipte de onay işaretinin yerinde kalır; açık olduğunu dolgu söyler. Sayı etiketle birlikte okunur, nokta okunmaz.

Altındaki satır kaç türün açık olduğunu söyler.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var on by rememberSaveable { mutableStateOf(listOf("custom", "screen")) }
val colors = PantrixTheme.colors
val types = listOf(
    Triple("custom", "Özel", colors.primary.color),
    Triple("screen", "Ekran", colors.success.color),
    Triple("network", "Ağ", colors.info.color),
    Triple("crash", "Çökme", colors.danger.color)
)
val counts = mapOf("custom" to "3,28 Mn", "screen" to "912 B", "network" to "1,4 Mn", "crash" to "86")
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    types.forEach { (key, label, dot) ->
        PantrixChip(
            label = label,
            selected = key in on,
            onSelectedChange = { selected -> on = if (selected) on + key else on - key },
            leading = { Box(Modifier.size(6.dp).background(dot, CircleShape)) },
            trailing = { PantrixText(counts.getValue(key)) },
            tagKey = "type_$key"
        )
    }
}
PantrixText(
    text = if (on.isEmpty()) "Tür seçili değil" else "${on.size} tür açık",
    style = PantrixTheme.typography.footnote,
    color = PantrixTheme.colors.textSecondary,
    tagKey = "types_on"
)
```

### Tek seçim

Bir sıradan birini seçtiren çipler: bir listenin durum süzgeci ya da bir sayfanın gün aralığı gibi. Seçilen dolgulu ve kenarlı çizilir, onay işareti taşımaz: birden çok onay işareti birden çok seçim varmış gibi söylerdi. Ekran okuyucu her birini bir radyo düğmesi olarak duyar; sıra `Modifier.selectableGroup()` ile tek bir grup olur. Seçili çipe yeniden basmak bir şey değiştirmez.

İlk sıradakiler etiketin önüne kendi renginde bir nokta (`leading`), ardına kaç tane olduklarını (`trailing`) yazar. Altındaki satır hangisinin seçili olduğunu söyler.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.selection.selectableGroup
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.chip.ChipColors
import com.pantrixui.components.elements.chip.PantrixChoiceChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var chosen by rememberSaveable { mutableStateOf("all") }
val success = PantrixTheme.colors.success.color
val choices = listOf(
    Triple("all", "Hepsi", PantrixTheme.colors.textSecondary),
    Triple("active", "Etkin", success),
    Triple("paused", "Durdurulmuş", PantrixTheme.colors.warning.color)
)
val counts = mapOf("all" to "12", "active" to "9", "paused" to "3")
Row(
    modifier = Modifier.selectableGroup().horizontalScroll(rememberScrollState()),
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    choices.forEach { (key, label, dot) ->
        PantrixChoiceChip(
            label = label,
            selected = chosen == key,
            onSelect = { chosen = key },
            leading = { Box(Modifier.size(6.dp).background(dot, CircleShape)) },
            trailing = { PantrixText(counts.getValue(key)) },
            colors = ChipColors(selectedBorder = PantrixTheme.colors.primary.color),
            tagKey = "choice_$key"
        )
    }
}
PantrixText(
    text = "Seçili: ${choices.first { it.first == chosen }.second}",
    style = PantrixTheme.typography.footnote,
    color = PantrixTheme.colors.textSecondary,
    tagKey = "choice_shown"
)
```

### Çıkarılabilen çipler: alıcılar

`onRemove` çipin sonuna bir çarpı koyar. Çarpı kendi başına bir düğmedir: ekran okuyucu "Ayşe Yılmaz öğesini kaldır" der, yani bir satır çarpı birbirinden ayırt edilir. Çip kendini kaldırmaz; alıcıyı listeden çıkaran buradaki koddur.

Çipin kendisine basmak alıcıyı açar, çarpıya basmak açmaz. Alıcılar satıra sığmayınca alt satıra geçer. "Geri getir" hepsini geri koyar.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import com.pantrixui.components.elements.button.ButtonSize
import com.pantrixui.components.elements.button.ButtonVariant
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

var kept by rememberSaveable { mutableStateOf(PEOPLE.map { it.key }) }
var opened by rememberSaveable { mutableStateOf<String?>(null) }
FlowRow(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    PEOPLE.filter { it.key in kept }.forEach { person ->
        PantrixChip(
            label = person.name,
            onClick = { opened = person.name },
            leadingIcon = PantrixIcons.Person,
            onRemove = {
                kept = kept - person.key
                if (opened == person.name) opened = null
            },
            tagKey = "recipient_${person.key}"
        )
    }
}
Row(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalAlignment = Alignment.CenterVertically
) {
    PantrixText(
        text = opened?.let { "Açılan: $it" } ?: "${kept.size} alıcı",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "recipients"
    )
    PantrixButton(
        text = "Geri getir",
        onClick = { kept = PEOPLE.map { it.key } },
        variant = ButtonVariant.Text,
        size = ButtonSize.Small,
        enabled = kept.size < PEOPLE.size,
        tagKey = "restore"
    )
}

private class ChipRecipient(
    val key: String,
    val name: String
)

private val PEOPLE = listOf(
    ChipRecipient("ayse", "Ayşe Yılmaz"),
    ChipRecipient("ibrahim", "İbrahim Öztürk"),
    ChipRecipient("ilker", "İlker Kaya"),
    ChipRecipient("selin", "Selin Çağlar")
)
```

### Önünde sessiz bir sözcük: süzgeç koşulları

Bir adımın süzgeçleri: her biri önünde sessiz bir sözcükle yazılan bir koşul, `koşul device_brand = Samsung`. Çıkarılabilen çipin `leading` yuvası ikonun yerine, ikondan büyük olabilen bir sözcük alır; `trailing` etiketin arkasına, çarpıdan önce bir sayı koyar. İkisi de ikonun sessiz rengini ve bir sayının yazısını alır. Ekran okuyucu sözcükleri etiketle birlikte okur, çarpıyı ayrıca.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var conditions by rememberSaveable {
    mutableStateOf(listOf("device_brand = Samsung", "os_version ≥ 14", "country = TR"))
}
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    conditions.forEachIndexed { place, condition ->
        PantrixChip(
            label = condition,
            onClick = null,
            onRemove = { conditions = conditions - condition },
            leading = { PantrixText(text = if (place == 0) "koşul" else "ve") },
            trailing = if (place == 0) ({ PantrixText(text = "12.480") }) else null,
            tagKey = "condition_$place"
        )
    }
}
```

### Yalnızca gösteren çipler

Basılamayan iki çip. "Yalnızca üyeler" bir süzgeçtir ve `onSelectedChange = null` verildi: salt okunurdur, basış ve odak almaz, ama adını ve açık olduğunu ekran okuyucuya yine söyler. "Taslak" `onClick = null` ile yalnızca bir değeri gösterir: ekran okuyucu için tek bir öğedir.

İkisi de devre dışı değildir: kendi renkleriyle çizilirler, yalnızca basılacak bir şeyleri yoktur.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.foundation.theme.PantrixTheme

Row(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    PantrixChip(label = "Yalnızca üyeler", selected = true, onSelectedChange = null, tagKey = "locked")
    PantrixChip(label = "Taslak", onClick = null, tagKey = "draft")
}
```

### Uzun etiket ve geniş çip

Yerine sığmayan etiket üç noktayla biter. İkon ve çarpı yerlerini önce alır, etikete kalan verilir: uzun etiket kısalır, simgesiyle çarpısı bütün kalır. İlk çip basılamaz ama çıkarılabilir: `onClick = null` verilen çip `onRemove` verilince çarpısını yine taşır.

İkinci çip gereğinden geniştir, 220dp: simgesi ve etiketi bir düğmedeki gibi ortada, çarpısı sonda durur.

```kotlin
import androidx.compose.foundation.layout.width
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.foundation.icons.PantrixIcons

PantrixChip(
    label = "Üçüncü çeyreğin kurula gönderildiği hâliyle raporları ve bütün ekleri",
    onClick = null,
    leadingIcon = PantrixIcons.Folder,
    onRemove = {},
    tagKey = "long"
)
PantrixChip(
    label = "Kotlin",
    onClick = null,
    modifier = Modifier.width(220.dp),
    leadingIcon = PantrixIcons.Star,
    onRemove = {},
    tagKey = "wide"
)
```

### Devre dışı çipler

`enabled = false` çipi basılamaz yapar ve bunu ekran okuyucuya da söyler. Devre dışı çip temanın devre dışı renkleriyle çizilir: açık bir süzgeç devre dışı dolguyu alır; dolgusu olmayan çip dolgusuz kalır ve etiketi soluklaşır. Çarpı da çiple birlikte basılamaz olur.

Son çipe `colors` verildi, ama o da ötekiler gibi çizildi: devre dışı bir çip, bir üründe her yerde aynı görünsün diye, kendi renklerini değil temanınkileri kullanır.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.pantrixui.components.elements.chip.ChipColors
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

val own = ownColors()
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    PantrixChip(label = "Stokta", selected = true, onSelectedChange = {}, enabled = false, tagKey = "disabled_on")
    PantrixChip(
        label = "İndirimde",
        selected = false,
        onSelectedChange = {},
        enabled = false,
        tagKey = "disabled_off"
    )
    PantrixChip(
        label = "Selin Çağlar",
        onClick = {},
        leadingIcon = PantrixIcons.Person,
        onRemove = {},
        enabled = false,
        tagKey = "disabled_recipient"
    )
    PantrixChip(
        label = "Koleksiyonum",
        selected = true,
        onSelectedChange = {},
        enabled = false,
        colors = ChipColors(selectedContainer = own.color, selectedContent = own.onColor),
        tagKey = "disabled_own_colors"
    )
}
```

Kodun demo uygulamasının kendisinden çağırdıkları; bir uygulama bunları kendisi yazar:

- `ownColors`: Örneklerde "uygulamanın kendi rengi": temanın hiçbir rolünde olmayan bir mor. Bir bileşene `colors` verildiğinde neyin değiştiğini göstermek içindir; temanın bir rolü verilseydi, renk bileşenin tonundan mı yoksa parametreden mi geldi, anlaşılmazdı.

### Kendi renkleri

Renkleri dışarıdan verilen iki çip. İlki dolgulu bir eylemdir: dolgusu, etiketi ve simgesi verildi, kenarı `Color.Transparent` ile kaldırıldı. İkincisi bir süzgeçtir ve yalnızca açıkken çizildiği renkler verildi: kapalıyken temanınkilerle çizilir. Süzgece basıp kapat ve farkı gör.

`ChipColors` yalnızca verilen renkleri değiştirir; verilmeyeni temanın rolü belirler.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.graphics.Color
import com.pantrixui.components.elements.chip.ChipColors
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme

val own = ownColors()
var inCollection by rememberSaveable { mutableStateOf(true) }
Row(horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)) {
    PantrixChip(
        label = "Yeni sezon",
        onClick = {},
        leadingIcon = PantrixIcons.Star,
        colors = ChipColors(
            container = own.container,
            content = own.onContainer,
            icon = own.onContainer,
            border = Color.Transparent
        ),
        tagKey = "new_season"
    )
    PantrixChip(
        label = "Koleksiyonum",
        selected = inCollection,
        onSelectedChange = { inCollection = it },
        colors = ChipColors(selectedContainer = own.color, selectedContent = own.onColor),
        tagKey = "my_collection"
    )
}
```

Kodun demo uygulamasının kendisinden çağırdıkları; bir uygulama bunları kendisi yazar:

- `ownColors`: Örneklerde "uygulamanın kendi rengi": temanın hiçbir rolünde olmayan bir mor. Bir bileşene `colors` verildiğinde neyin değiştiğini göstermek içindir; temanın bir rolü verilseydi, renk bileşenin tonundan mı yoksa parametreden mi geldi, anlaşılmazdı.

### Şekil ve stil

`style` yalnızca bu çipin geometrisini değiştirir; verilmeyen alanlar temanın ve platformun stilinden gelir. İlk çip stilsizdir ve şekli platformunkidir: Android'de orta yuvarlak, ötekilerde tam yuvarlak. İkincisinin köşeleri `ShapeRole.Small` ile az yuvarlak, üçüncüsününki `ShapeRole.Full` ile tam yuvarlaktır. Dördüncüsü 40dp yüksekliğindedir ve etiketinin iki yanında 20dp boşluk vardır. Sonuncusunun kenarı `borderDash` ile kesiklidir: bir şey eklemeyi öneren çip, eklediği kuralların ardındaki "+ Kural ekle" gibi, ötekilerden böyle ayrılır.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.chip.ChipStyle
import com.pantrixui.components.elements.chip.PantrixChip
import com.pantrixui.components.elements.divider.DividerDash
import com.pantrixui.foundation.icons.PantrixIcons
import com.pantrixui.foundation.theme.PantrixTheme
import com.pantrixui.foundation.token.shape.ShapeRole

FlowRow(
    horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
    itemVerticalAlignment = Alignment.CenterVertically
) {
    PantrixChip(label = "Stilsiz", onClick = {}, tagKey = "plain")
    PantrixChip(label = "Az yuvarlak", onClick = {}, style = ChipStyle(shape = ShapeRole.Small), tagKey = "rounded")
    PantrixChip(label = "Tam yuvarlak", onClick = {}, style = ChipStyle(shape = ShapeRole.Full), tagKey = "pill")
    PantrixChip(
        label = "Yüksek",
        onClick = {},
        style = ChipStyle(height = 40.dp, horizontalPadding = 20.dp),
        tagKey = "tall"
    )
    PantrixChip(
        label = "Kural ekle",
        onClick = {},
        leadingIcon = PantrixIcons.Plus,
        style = ChipStyle(borderDash = DividerDash(dash = 3.dp)),
        tagKey = "add_rule"
    )
}
```

## API

### PantrixChip

`import com.pantrixui.components.elements.chip.PantrixChip`, `com.pantrixui:components` içinden

```kotlin
@Composable
fun PantrixChip(
    label: String,
    onClick: (() -> Unit)?,
    modifier: Modifier = Modifier,
    leadingIcon: ImageVector? = null,
    onRemove: (() -> Unit)? = null,
    enabled: Boolean = true,
    style: ChipStyle? = null,
    colors: ChipColors? = null,
    interactionSource: MutableInteractionSource? = null,
    leading: (@Composable () -> Unit)? = null,
    trailing: (@Composable () -> Unit)? = null,
    tagKey: String? = null
)
```

Bir çip: küçük bir eylem, ya da kullanıcının eklediği ve geri çıkarabildiği bir öğe, örneğin bir alıcı, bir etiket ya da uygulanmış bir süzgeç.

Yüksekliği stilinin dediği kadardır, genişliği ikonunun, etiketinin ve çıkarma düğmesinin gerektirdiği kadar. Çevresinde platformun dokunma hedefi kadar yer ayrılır. Çipe verilen yere sığmayan etiket üç noktayla biter, yanındaki çıkarma düğmesi bütün kalır. Büyük bir yazı ölçeğinde çipten büyük yazılan etiket çipi yükseltir. Gereğinden geniş yapılan bir çipte ikon ve etiket bir düğmedeki gibi ortada, çıkarma düğmesi sonda durur.

`onClick` verilen çip bir düğmedir ve adı etiketidir. `onClick` olmadan yalnızca bir değeri gösterir: ekran okuyucu için tek bir öğedir, basış ve odak almaz, `onRemove` verilmişse çıkarma düğmesini korur.

`onRemove` çipin sonuna bir çıkarma düğmesi koyar: çip kadar yüksek, kendi başına bir hedeftir ve ekran okuyucu onu etiketle birlikte duyar, "Kotlin öğesini kaldır". Böylece bir satırdaki düğmeler birbirinden ayırt edilir. Çip kendini kaldırmaz: bunu geri çağrı yapar.

Bir çip etiketinin önünde ve arkasında kendine ait olanı gösterebilir: ikonun yerinde `leading`, uygulanmış bir süzgecin önündeki sessiz bir sözcük gibi, `where device_brand = Samsung`; etiketin arkasında, çıkarma düğmesinden önce `trailing`. İkisi de ikonun daha sessiz rengini, içlerindeki yazı da bir sayının yazısını alır. Ekran okuyucu yazdıklarını etiketle birlikte duyar.

Parametreler:

- `label: String`: Çipin metni ve ekran okuyucu için adı.
- `onClick: (() -> Unit)?`: Çipe basılınca çağrılır. Null verilirse çip yalnızca bir değeri gösterir.
- `modifier: Modifier`: Çipin modifier'ı. Çipin ayırdığı dokunma hedefinin dışına uygulanır.
- `leadingIcon: ImageVector?`: Etiketin önündeki ikon. Stilin ikon boyutunda çizilir.
- `onRemove: (() -> Unit)?`: Çıkarma düğmesine basılınca çağrılır. Null verilirse düğme konmaz.
- `enabled: Boolean`: Çipe ve çıkarma düğmesine basılıp basılamayacağı. Basılamayan çip devre dışı renklerle çizilir ve devre dışı olduğunu söyler.
- `style: ChipStyle?`: Bu çağrının kendi stili: çevresindeki her stili ezer, yoğunluk ona da uygulanır. Yalnızca verdiği alanlar değişir ve her platformda değişir.
- `colors: ChipColors?`: Bu çipin kendi renkleri: verdiği renkler kullanılır, gerisi temanınkilerdir. Devre dışı bir çip temanın renklerinde kalır.
- `interactionSource: MutableInteractionSource?`: Çipin dışarı taşınan etkileşimleri. Null ise çip kendi kaynağını tutar. Çıkarma düğmesinin her zaman kendi kaynağı vardır.
- `leading: (@Composable () -> Unit)?`: Etiketin önünde `leadingIcon`'un yerinde, iki yanında ikonun boşluğuyla, ikonun renginde duran: bir işaret ya da kendi genişliğinde bir sözcük. Null ikonu olduğu gibi bırakır.
- `trailing: (@Composable () -> Unit)?`: Etiketin ardından ikonun uzaklığında, çıkarma düğmesinden önce, ikonun renginde ve bir sayının yazısında gelen. Yerini etiketten önce alır; çip dar kaldığında kısalan etikettir.
- `tagKey: String?`: Çipin otomasyon anahtarı: çip `Chip_<tagKey>`, çıkarma düğmesi `ChipRemove_<tagKey>`'dir. Bir basış `Chip` olayı olarak bildirilir: `click` ya da `remove`. Olay etiketin metnini hiçbir zaman taşımaz.

### PantrixChip

`import com.pantrixui.components.elements.chip.PantrixChip`, `com.pantrixui:components` içinden

```kotlin
@Composable
fun PantrixChip(
    label: String,
    selected: Boolean,
    onSelectedChange: ((Boolean) -> Unit)?,
    modifier: Modifier = Modifier,
    leadingIcon: ImageVector? = null,
    enabled: Boolean = true,
    style: ChipStyle? = null,
    colors: ChipColors? = null,
    interactionSource: MutableInteractionSource? = null,
    leading: (@Composable () -> Unit)? = null,
    trailing: (@Composable () -> Unit)? = null,
    tagKey: String? = null
)
```

Bir süzgeç: açık ya da kapalı olan bir çip.

Seçiliyken primary rolünün container rengiyle doldurulur ve `leadingIcon` yerine bir onay işareti gösterir. Açık olduğunu yalnızca dolgu değil, onay işareti de söyler: iki rengi ayırt edemeyenler için. Ekran okuyucu seçili ya da seçili olmayan bir onay kutusu duyar. Değişiklik, bir anahtardaki gibi, dokunsal geri bildirimle hissedilir.

Bir süzgeç etiketinin önünde ve ardında kendine ait olanı gösterebilir. `leading` ikonun duracağı yerde, onay işaretinin yerinde durur, açıkken de kapalıyken de: süzgecin tuttuğu türün bir işareti, bir olay türünün renginde bir nokta gibi; açık olduğunu dolgu ve kenar söyler. `trailing` etiketin ardından gelir, o türden kaç tane olduğu gibi. İkisine de ikonun rengi, içlerindeki yazıya da bir sayının yazısı verilir. Çip tek bir hedef kalır: ekran okuyucu yuvalarda yazanı etiketle birlikte duyar, hiçbir şey söylemeyen bir işaretten söz etmez.

`onSelectedChange` olmadan süzgeç salt okunurdur: basış ve odak almaz, adını ve açık olup olmadığını yine söyler.

Parametreler:

- `label: String`: Çipin metni ve ekran okuyucu için adı.
- `selected: Boolean`: Süzgecin açık olup olmadığı.
- `onSelectedChange: ((Boolean) -> Unit)?`: Kullanıcının istediği değerle, yani `selected`'ın tersiyle çağrılır. Çip kendiliğinden bir şey değiştirmez: `selected` ne diyorsa odur. Null verilirse çip salt okunur olur.
- `modifier: Modifier`: Çipin modifier'ı. Çipin ayırdığı dokunma hedefinin dışına uygulanır.
- `leadingIcon: ImageVector?`: Etiketin önündeki ikon. Stilin ikon boyutunda çizilir. Seçili bir çip onun yerinde bir onay işareti gösterir. İkisi birden verilirse onun yerinde `leading` durur.
- `enabled: Boolean`: Çipe basılıp basılamayacağı. Basılamayan çip devre dışı renklerle çizilir ve devre dışı olduğunu söyler.
- `style: ChipStyle?`: Bu çağrının kendi stili: çevresindeki her stili ezer, yoğunluk ona da uygulanır. Yalnızca verdiği alanlar değişir ve her platformda değişir.
- `colors: ChipColors?`: Bu çipin kendi renkleri: verdiği renkler kullanılır, gerisi temanınkilerdir. Devre dışı bir çip temanın renklerinde kalır.
- `interactionSource: MutableInteractionSource?`: Çipin dışarı taşınan etkileşimleri. Null ise çip kendi kaynağını tutar.
- `leading: (@Composable () -> Unit)?`: Etiketin önünde, `leadingIcon`'un ve onay işaretinin yerinde duran, açıkken de kapalıyken de: stilin ikon boyutundan büyük olmaz, iki yanında ikonun boşluğu vardır, ikonun renginde çizilir. Null verilirse ikon ve onay işareti oldukları gibi kalır.
- `trailing: (@Composable () -> Unit)?`: Etiketin ardından ikonun uzaklığında gelen; kendi boyunda, ikonun renginde ve bir sayının yazısıyla: süzgecin tuttuğundan kaç tane olduğu. Yerini etiketten önce alır; çip darsa yer veren etikettir.
- `tagKey: String?`: Çipin otomasyon anahtarı: çip `Chip_<tagKey>`'dir. Bir değişiklik `Chip` olayı olarak bildirilir: `toggle`. Olay istenen değeri taşır, etiketin metnini hiçbir zaman taşımaz.

### PantrixChoiceChip

`import com.pantrixui.components.elements.chip.PantrixChoiceChip`, `com.pantrixui:components` içinden

```kotlin
@Composable
fun PantrixChoiceChip(
    label: String,
    selected: Boolean,
    onSelect: (() -> Unit)?,
    modifier: Modifier = Modifier,
    leadingIcon: ImageVector? = null,
    enabled: Boolean = true,
    style: ChipStyle? = null,
    colors: ChipColors? = null,
    interactionSource: MutableInteractionSource? = null,
    leading: (@Composable () -> Unit)? = null,
    trailing: (@Composable () -> Unit)? = null,
    tagKey: String? = null
)
```

Bir seçim: birinin seçildiği bir sıranın bir çipi; bir listenin süzgeçlerinin bir durum ya da bir platform, bir sayfanın gün aralığını sunduğu gibi.

Seçildiğinde ana rolün container renginde, verildiyse `ChipColors.selectedBorder`'ın verdiği kenarın içinde doldurulur ve onay işareti göstermez: açık bir süzgeç değildir, bir sıra onay işareti de birkaçının seçili olduğunu söylerdi. Ekran okuyucu seçili ya da değil bir radyo düğmesi duyar; sıra bir `selectableGroup` olduğunda o sıranın biri olarak. Seçili çipe basmak bir şey yapmaz; bir başkasına basmak onu seçer ve bir radyo düğmesininki gibi hissedilir.

Çip etiketinin önünde `leadingIcon`'u ya da çağıranın `leading`'e koyduğunu gösterir: kendi renginde bir işaret, bir platformun, bir durumun. Etiketinin ardında `trailing` çağıranın oraya koyduğunu söyler, seçimin tuttuğundan kaç tane olduğu gibi. İkisine de ikonun daha sessiz rengi, içlerindeki yazıya da bir sayının yazısı verilir. Çip tek bir hedef kalır: ekran okuyucu yuvalarda yazanı etiketle birlikte duyar, hiçbir şey söylemeyen bir işaretten söz etmez.

Bir sıranın çiplerini çağıran dizer: kayan bir `Row`'da ya da satır atlayan bir `FlowRow`'da; ekran okuyucu onları tek bir grup olarak duysun diye o sıra `Modifier.selectableGroup()` alır.

Parametreler:

- `label: String`: Çipin metni ve ekran okuyucu için adı.
- `selected: Boolean`: Çipin seçili olan olup olmadığı.
- `onSelect: (() -> Unit)?`: Çip seçili değilken basıldığında çağrılır. Çip kendiliğinden bir şey değiştirmez: `selected` ne diyorsa o zaman seçilidir. Null onu salt okunur yapar: basış ve odak almaz, ama adını ve seçili olup olmadığını yine söyler.
- `modifier: Modifier`: Çipin modifier'ı. Çipin ayırdığı dokunma hedefinin dışına uygulanır.
- `leadingIcon: ImageVector?`: Etiketin önündeki ikon. Stilin ikon boyutunda çizilir. İkisi birden verilirse onun yerinde `leading` durur.
- `enabled: Boolean`: Çipe basılıp basılamayacağı. Basılamayan çip devre dışı renklerle çizilir ve devre dışı olduğunu söyler.
- `style: ChipStyle?`: Bu çağrının kendi stili: çevresindeki her stili ezer, yoğunluk ona da uygulanır. Yalnızca verdiği alanlar değişir ve her platformda değişir.
- `colors: ChipColors?`: Bu çipin kendi renkleri: verdiği renkler kullanılır, gerisi temanınkilerdir. Devre dışı bir çip temanın renklerinde kalır.
- `interactionSource: MutableInteractionSource?`: Çipin dışarı taşınan etkileşimleri. Null ise çip kendi kaynağını tutar.
- `leading: (@Composable () -> Unit)?`: Etiketin önünde, `leadingIcon`'un yerinde duran: stilin ikon boyutundan büyük olmaz, iki yanında ikonun boşluğu vardır, ikonun renginde çizilir. Null verilirse ikon olduğu gibi kalır.
- `trailing: (@Composable () -> Unit)?`: Etiketin ardından ikonun uzaklığında gelen; kendi boyunda, ikonun renginde ve bir sayının yazısıyla: seçimin tuttuğundan kaç tane olduğu. Yerini etiketten önce alır; çip darsa yer veren etikettir.
- `tagKey: String?`: Çipin otomasyon anahtarı: çip `Chip_<tagKey>` olur. Bir seçim `Chip` olayı, `select`, olarak bildirilir; olay etiketi hiçbir zaman taşımaz.

### ChipStyle

`import com.pantrixui.components.elements.chip.ChipStyle`, `com.pantrixui:components` içinden

```kotlin
class ChipStyle(
    public val shape: ShapeSpec = ShapeSpec.Unspecified,
    public val height: Dp = Dp.Unspecified,
    public val horizontalPadding: Dp = Dp.Unspecified,
    public val iconPadding: Dp = Dp.Unspecified,
    public val iconSize: IconSizeSpec = IconSizeSpec.Unspecified,
    public val borderWidth: Dp = Dp.Unspecified,
    public val labelRole: TypeRole? = null,
    public val labelWeight: FontWeight? = null,
    public val countRole: TypeRole? = null,
    public val reservesTouchTarget: Boolean? = null,
    public val borderDash: DividerDash? = null
) : PantrixStyle<ChipStyle>
```

`PantrixChip`'in geometrisi.

İkon çipin kenarına metinden daha yakın durur: ikonu olan yanda kenara kadar olan boşluk `horizontalPadding` değil, `iconPadding`'dir. Bu Material 3'ün kuralıdır ve her platformda korunur.

Android'de ölçüler Material 3'ünkilerdir: 32dp yükseklik ve 8dp'lik köşeler, şekil ölçeğinin orta adımı. iOS'un kendi çipi yoktur. Orada çip küçük bir düğmenin yüksekliğini alır ki ikisi bir satırda hizalansın, şekli de Pantrix kontrollerindeki haptır. Masaüstü ve web, imleç için bir adım daha sıkıdır.

İkonun boyutu düğmelerinkine uyar: çipin küçük bir düğme kadar yüksek olduğu Android'de ve iOS'ta küçük düğmeninki, ikon boyutu ölçeğinin `lg`'si; masaüstünün ve web'in 30dp'lik çipinde ölçeğin `md`'si. Her platformda bu, çipe sığan en büyük boyuttur: çıkarma düğmesinin odak halkası çarpının çevresine, çipin içine çizilir ve yüksek kontrastta çarpının 6dp dışına uzanır.

Yükseklik ve iki iç boşluk yoğunlukla ölçeklenir, çünkü bunlar etiketin çevresindeki yerdir. İkonun boyutu, kenarın kalınlığı ve şekil ölçeklenmez.

Parametreler:

- `shape: ShapeSpec`: Çipin şekli: markanın şekil ölçeğinin bir adımı ya da sabit bir şekil.
- `height: Dp`: Çipin yüksekliği. Büyük bir yazı ölçeğinde bu yüksekliğe sığmayan etiket çipi yükseltir.
- `horizontalPadding: Dp`: İkonu olmayan yanda, etiketle çipin kenarı arasındaki boşluk.
- `iconPadding: Dp`: İkonla çipin kenarı arasındaki ve ikonla etiket arasındaki boşluk.
- `iconSize: IconSizeSpec`: Baştaki ikonun, seçili bir çipin onay işaretinin ve çıkarma düğmesindeki çarpının genişliği ve yüksekliği.
- `borderWidth: Dp`: Seçili olmayan bir çipin kenarının kalınlığı. Kenar çipin içine çizilir: çip kenarlıyken de kenarsızken de aynı boyuttadır.
- `labelRole: TypeRole?`: Etiketin dizildiği yazı ölçeğinin rolü: her platformda belirsiz; bu da label rolünü alır.
- `labelWeight: FontWeight?`: Etiketin ve bir sayının kalınlığı: verilmedikçe rollerinin kendisi; kontrolleri kalın olan bir tasarımın verdiği gibi.
- `countRole: TypeRole?`: Bir çipin etiketinin ardındaki yazının, bir sayının, dizildiği rol: her platformda belirsiz; bu da etiketinkini alır. Sayıyı etiketinden küçük yazan bir tasarım verir.
- `reservesTouchTarget: Boolean?`: Platformun dokunma hedefinden alçak bir çipin yerleşimde bütün hedefi kaplayıp kaplamadığı: her platformda belirsiz, bu da evet demektir. false verilirse çip kendi boyunu kaplar ve çevresindeki hedefe bir basış yine ona ulaşır, satır içi bir düğmeninki gibi: çip satırları bir tasarımın çizdiği kadar yakın, birkaç nokta arayla durur.
- `borderDash: DividerDash?`: Kenarın nasıl kesiklere bölündüğü: her platformda belirsiz, düz bir kenar. Bir şey eklemeyi öneren bir çip, eklediği kuralların ardındaki "+ Kural ekle", bir tasarım onu böyle ayırıyorsa kesikli çizilir. Bir ayırıcının kesikleri gibi, iki uzunluk da yoğunluğu izlemez.

### ChipColors

`import com.pantrixui.components.elements.chip.ChipColors`, `com.pantrixui:components` içinden

```kotlin
data class ChipColors(
    public val container: Color = Color.Unspecified,
    public val content: Color = Color.Unspecified,
    public val icon: Color = Color.Unspecified,
    public val border: Color = Color.Unspecified,
    public val selectedContainer: Color = Color.Unspecified,
    public val selectedContent: Color = Color.Unspecified,
    public val selectedBorder: Color = Color.Unspecified
)
```

Temanın renklerini almayan bir çip için `PantrixChip`'in boyandığı renkler: verilen renk kullanılır, verilmeyen temanın rolünde kalır. Bir ürün yalnızca değiştirdiği renkleri verir:

```kotlin
PantrixChip(
    label = stringResource(Res.string.in_stock),
    selected = inStock,
    onSelectedChange = { inStock = it },
    colors = ChipColors(selectedContainer = brand, selectedContent = onBrand)
)
```

Bunlar basılabilen bir çipin renkleridir. Devre dışı bir çip, burada ne verilirse verilsin, temanın devre dışı rolleriyle çizilir: devre dışı bir çip bir üründe her yerde aynı görünsün diye.

Burada verilen dolgu temanın kendi renklerinden biriyse, üstüne çizilenlerin rengi de ayrıca verilmediği sürece, temanın o dolguyla eşleştirdiği rengi getirir. Hiçbir rolde olmayan bir dolgu getirmez: üstünde okunan rengi çağıran verir.

Parametreler:

- `container: Color`: Seçili olmayan çipin dolgusu. Varsayılan olarak yoktur: çip kenarından ve etiketinden ibarettir.
- `content: Color`: Seçili olmayan çipin etiketi. Temanın `textPrimary` rengi.
- `icon: Color`: Seçili olmayan çipte etiketin önündeki ikon ve çıkarma düğmesinin çarpısı. Temanın `textSecondary` rengi.
- `border: Color`: Seçili olmayan çipin kenarı. Temanın `border` rengi.
- `selectedContainer: Color`: Açık bir süzgecin ve seçili bir seçimin dolgusu. Ana rolün `container`'ı.
- `selectedContent: Color`: Açık bir süzgecin etiketi ve onay işareti ile seçili bir seçimin etiketi: `selectedContainer` üzerinde okunan renk. Ana rolün `onContainer`'ı.
- `selectedBorder: Color`: Açık bir süzgecin ve seçili bir seçimin kenarı: varsayılan olarak yok, çünkü onu dolgu işaretler; seçili çipi kenarlı olan bir ürün bir tane verir.
