# Tabs

Aynı içeriğin görünümleri arasında geçen bir sekme satırı: biri seçilidir ve bir işaret, bir sonraki seçilene kayar.

Sekmeler yalnızca satırdır; seçilen görünümü uygulama, satırın altında kendisi çizer. Hangi sekmenin seçili olduğu da ekranın durumudur: satıra sırası verilir (`selectedIndex`), kullanıcının seçtiği geri bildirilir (`onSelect`). Satır kendiliğinden bir şey seçmez.

- `PantrixTabs` (`com.pantrixui.components.container.tab`, `com.pantrixui:components`): Aynı içeriğin görünümleri arasında geçiş yapan, biri seçili bir sekme satırı; ok tuşları seçimi taşır. Anahtar sözcükler: sekmeler, sekme satırı, sekmeli görünüm, sekme düzeni, sayfa sekmeleri.

## Özellikler

- **İşaret.** Seçili sekmeyi stilin `indicator`'ı işaretler: altında bir çizgi, üstünde bir çizgi, arkasında bir hap ya da yalnızca rengi. İşaret seçim değişince kayar; hareketin azaltıldığı temada yerine hemen geçer.
- **Paylaşılan ya da kayan satır.** Sekmeler satırın genişliğini paylaşır. `scrollable` ile her biri etiketi kadar geniştir ve satır yana kayar: seçili sekmede açılır, sonra seçileni ortasına getirir.
- **İkon ve rozet.** `TabItem.icon` etiketin önünde, `TabItem.badge` arkasında durur: bir sayı ya da bir nokta. Sekme dar kaldığında kısaltılan etikettir, rozet bütün kalır. Rozet 99'u aşan sayıyı "99+" diye yazar; `ItemBadge.maxCount` bu sınırı yükseltir, `ItemBadge.compact` sayıyı temanın dilinde binlerle kısaltır.
- **Devre dışı sekme.** `enabled`'ı false olan sekmeye basmak bir şey yapmaz, ok tuşları onu atlar ve hangi renk verilirse verilsin temanın devre dışı yazı rengiyle çizilir.
- **Klavye.** Satır Tab tuşu için tek bir duraktır, seçili sekmenin üstünde. Ok tuşları sonraki ve önceki sekmeyi seçer, sağdan sola düzende ters yönde; Home ve End ilkini ve sonuncuyu. Bir sekme odaktayken odak seçimle birlikte gider.
- **Ekran okuyucu.** Her sekme, seçili olup olmadığını söyleyen bir sekmedir ve hepsi tek bir gruptur. Rozetin açıklaması etiketten sonra, sekmenin parçası olarak okunur.
- **Platform.** Bir sekmenin en az yüksekliği Android'de 48dp, iOS'ta 44dp, masaüstünde ve web'de 40dp'dir; sekme hiçbir zaman platformun dokunma hedefinden alçak olmaz.
- **Renk.** Satırın kendi dolgusu yoktur: sayfanın ya da bir yüzeyin üstünde durur. `TabsColors` seçili ve seçili olmayan sekmelerin, işaretin ve alttaki ince çizginin rengini verir.
- **Kapatılan sekme.** `TabItem.onClose` verilen sekmenin sonunda bir çarpı durur; Delete tuşu ve ekran okuyucunun "Kapat" eylemi de onu kapatır. `trailing` son sekmenin hemen ardına bir düğme koyar: yeni bir sekme açan "+".
- **Otomasyon.** `tagKey` ile satır `Tabs_<tagKey>`, sekmeleri `Tabs_<tagKey>.Tab_<key>` olur. Bir seçim, sekmenin sırasıyla ve basışla mı tuşla mı yapıldığıyla bildirilir; etiketiyle hiçbir zaman.

## Kullanım

### Views of one account

```kotlin
var tab by rememberSaveable { mutableIntStateOf(0) }
Column {
    PantrixTabs(
        tabs = listOf(
            TabItem(stringResource(Res.string.overview), tagKey = "overview"),
            TabItem(stringResource(Res.string.activity), tagKey = "activity"),
            TabItem(stringResource(Res.string.settings), tagKey = "settings")
        ),
        selectedIndex = tab,
        onSelect = { tab = it },
        tagKey = "account"
    )
    when (tab) {
        0 -> AccountOverview()
        1 -> AccountActivity()
        else -> AccountSettings()
    }
}
```

### Many categories in a row that scrolls

```kotlin
PantrixTabs(
    tabs = categories.map { TabItem(it.name, icon = it.icon, tagKey = it.id) },
    selectedIndex = categories.indexOf(current),
    onSelect = { current = categories[it] },
    scrollable = true,
    tagKey = "categories"
)
```

### A count on a tab, which a screen reader hears after its label

```kotlin
PantrixTabs(
    tabs = listOf(
        TabItem(stringResource(Res.string.all), tagKey = "all"),
        TabItem(
            label = stringResource(Res.string.unread),
            tagKey = "unread",
            badge = ItemBadge(
                contentDescription = pluralStringResource(Res.plurals.unread_messages, unread, unread),
                count = unread
            )
        )
    ),
    selectedIndex = tab,
    onSelect = { tab = it },
    tagKey = "inbox"
)
```

### A pill for the selected tab, as a segmented control has

```kotlin
PantrixTabs(
    tabs = listOf(
        TabItem(stringResource(Res.string.day), tagKey = "day"),
        TabItem(stringResource(Res.string.week), tagKey = "week"),
        TabItem(stringResource(Res.string.month), tagKey = "month")
    ),
    selectedIndex = period.ordinal,
    onSelect = { period = Period.entries[it] },
    style = TabsStyle(indicator = TabIndicator.Pill),
    tagKey = "period"
)
```

### In colours of its own

```kotlin
val success = PantrixTheme.colors.success
PantrixTabs(
    tabs = views,
    selectedIndex = view,
    onSelect = { view = it },
    colors = TabsColors(selectedContent = success.color, indicator = success.color),
    tagKey = "account"
)
```

## Örnekler

### Bir profilin görünümleri

En yalın hâli: satırın genişliğini eşit paylaşan üç sekme ve altında seçilen görünüm. Seçili sekmenin sırası ekranın durumudur; `rememberSaveable` ile tutulur ve ekran dönünce kaybolmaz.

Görünümü sekmeler çizmez: altındaki metin burada, `when` ile seçilir. Varsayılan işaret seçili sekmenin altındaki çizgidir.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var tab by rememberSaveable { mutableIntStateOf(0) }
PantrixTabs(
    tabs = listOf(
        TabItem(label = "Genel", tagKey = "general"),
        TabItem(label = "Güvenlik", tagKey = "security"),
        TabItem(label = "Bildirimler", tagKey = "notifications")
    ),
    selectedIndex = tab,
    onSelect = { tab = it },
    tagKey = "profile"
)
PantrixText(
    text = when (tab) {
        0 -> "Ad, e-posta ve dil"
        1 -> "Parola ve iki adımlı doğrulama"
        else -> "Hangi bildirimlerin geleceği"
    },
    color = PantrixTheme.colors.textSecondary
)
```

### Rozetli sekmeler

`TabItem.badge` etiketin arkasına bir `ItemBadge` koyar: `count` verilirse bir sayı, verilmezse bir nokta. "Hareketler" sekmesi görülmemiş hareketlerin sayısını gösterir; sekme açılınca sayı sıfırlanır ve rozet kalkar. "Ayarlar"daki nokta bekleyen bir güncellemeyi söyler.

Ekran okuyucu rozetin `contentDescription`'ını sekmenin adından sonra okur: "Hareketler, 3 yeni hareket". Tek başına bir sayı neyi saydığını söylemez; bu yüzden açıklamanın varsayılanı yoktur, null vermek bir karardır.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var view by rememberSaveable { mutableIntStateOf(0) }
var unseen by rememberSaveable { mutableIntStateOf(3) }
PantrixTabs(
    tabs = listOf(
        TabItem(label = "Özet", tagKey = "overview"),
        TabItem(
            label = "Hareketler",
            tagKey = "activity",
            badge = if (unseen > 0) ItemBadge(contentDescription = "$unseen yeni hareket", count = unseen) else null
        ),
        TabItem(
            label = "Ayarlar",
            tagKey = "settings",
            badge = ItemBadge(contentDescription = "Güncelleme var", tone = BadgeTone.Primary)
        )
    ),
    selectedIndex = view,
    onSelect = { chosen ->
        view = chosen
        if (chosen == 1) unseen = 0
    },
    tagKey = "account"
)
PantrixText(
    text = when (view) {
        0 -> "Hesabın özeti: bakiye ve son hareketler"
        1 -> "Son otuz günün hareketleri"
        else -> "Bildirimler, dil ve gizlilik"
    },
    color = PantrixTheme.colors.textSecondary
)
```

### Seçili sekmenin işareti

Seçili sekmeyi neyin işaretlediğini stil söyler: `TabsStyle(indicator = ...)`. Dört satır aynı seçimi gösterir ve her birinin üstünde işaretinin adı yazar; birinde başka bir sekmeye bas, dördü birlikte değişir.

`Underline` her platformda varsayılandır: seçili sekmenin alt kenarında bir çizgi. `Top` aynı çizgiyi üst kenara koyar, değiştirdiği içeriğin altında duran bir satır için. `Pill` seçili sekmenin arkasına `primary` rolünün soluk dolgusunda bir hap koyar ve satırın altındaki ince çizgiyi çizmez: iOS'taki bölümlü denetimin çizimidir, burada bir grafiğin dönemini seçer. `None` işaret çizmez; seçili sekmeyi yalnızca rengi söyler.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabIndicator
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.container.tab.TabsStyle
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var period by rememberSaveable { mutableIntStateOf(1) }
val caption = PantrixTheme.typography.caption
val quiet = PantrixTheme.colors.textSecondary
PantrixText(text = "Underline", style = caption, color = quiet)
PantrixTabs(tabs = PERIODS, selectedIndex = period, onSelect = { period = it }, tagKey = "underline")
PantrixText(text = "Top", style = caption, color = quiet)
PantrixTabs(
    tabs = PERIODS,
    selectedIndex = period,
    onSelect = { period = it },
    style = TabsStyle(indicator = TabIndicator.Top),
    tagKey = "top"
)
PantrixText(text = "Pill", style = caption, color = quiet)
PantrixTabs(
    tabs = PERIODS,
    selectedIndex = period,
    onSelect = { period = it },
    style = TabsStyle(indicator = TabIndicator.Pill),
    tagKey = "period"
)
PantrixText(text = "None", style = caption, color = quiet)
PantrixTabs(
    tabs = PERIODS,
    selectedIndex = period,
    onSelect = { period = it },
    style = TabsStyle(indicator = TabIndicator.None),
    tagKey = "none"
)

private val PERIODS = listOf(
    TabItem(label = "Gün", tagKey = "day"),
    TabItem(label = "Hafta", tagKey = "week"),
    TabItem(label = "Ay", tagKey = "month")
)
```

### Yana kayan, ikonlu kategoriler

Satıra sığmayacak kadar çok kategori, her biri ikonuyla. `scrollable = true` ile her sekme etiketi kadar geniştir ve satır yana kayar. Seçilen sekme satırın ortasına gelir, böylece iki yanındaki sekmeler de görünür ve basılır.

"Gelen kutusu"ndaki sayı yazılan en büyük sayıyı aşar: "99+". "Yıldızlı"nın rozeti `maxCount = 999` ile yüzlerce iletiyi tam yazar: "142". "Günlük"ün rozeti `compact = true` ile sayıyı bir kartın rakamı gibi binlerle kısaltır, temanın dilinde: İngilizcede "884.4K", Türkçede "884,4 B". Sayı bir Long da olabilir. Son kategori devre dışıdır: basılamaz ve ok tuşları onu atlar.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.badge.BadgeTone
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.foundation.icons.PantrixIcons

var category by rememberSaveable { mutableIntStateOf(0) }
PantrixTabs(
    tabs = CATEGORIES,
    selectedIndex = category,
    onSelect = { category = it },
    scrollable = true,
    tagKey = "categories"
)

private val CATEGORIES = listOf(
    TabItem(
        label = "Gelen kutusu",
        icon = PantrixIcons.Inbox,
        tagKey = "inbox",
        badge = ItemBadge(contentDescription = "99'dan fazla okunmamış ileti", count = 128)
    ),
    TabItem(
        label = "Yıldızlı",
        icon = PantrixIcons.Star,
        tagKey = "starred",
        badge = ItemBadge(
            contentDescription = "142 yıldızlı ileti",
            count = 142,
            tone = BadgeTone.Info,
            maxCount = 999
        )
    ),
    TabItem(
        label = "Günlük",
        icon = PantrixIcons.Menu,
        tagKey = "log",
        badge = ItemBadge(
            contentDescription = "884.400 kayıt",
            count = 884_400L,
            tone = BadgeTone.Neutral,
            compact = true
        )
    ),
    TabItem(label = "Klasörler", icon = PantrixIcons.Folder, tagKey = "folders"),
    TabItem(label = "Kişiler", icon = PantrixIcons.Person, tagKey = "people"),
    TabItem(label = "Takvim", icon = PantrixIcons.Calendar, tagKey = "calendar"),
    TabItem(label = "Arama", icon = PantrixIcons.Search, tagKey = "search"),
    TabItem(label = "Arşiv", icon = PantrixIcons.Folder, enabled = false, tagKey = "archive")
)
```

### Kaydırılan sayfalarla birlikte

Seçimi kullanıcı kadar uygulama da değiştirir. Burada seçili sekme bir pager'ın sayfasıdır: sayfayı yana kaydır, işaret yeni sekmeye kayar. Bir sekmeye basıldığında sekmeler yalnızca basılanı bildirir; sayfayı çeviren `onSelect`'teki koddur.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.pager.HorizontalPager
import androidx.compose.foundation.pager.rememberPagerState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.text.PantrixText
import kotlinx.coroutines.launch

val pager = rememberPagerState { 3 }
val scope = rememberCoroutineScope()
PantrixTabs(
    tabs = listOf(
        TabItem(label = "Fotoğraflar", tagKey = "photos"),
        TabItem(label = "Videolar", tagKey = "videos"),
        TabItem(label = "Belgeler", tagKey = "documents")
    ),
    selectedIndex = pager.currentPage,
    onSelect = { scope.launch { pager.animateScrollToPage(it) } },
    tagKey = "library"
)
HorizontalPager(state = pager, modifier = Modifier.height(96.dp)) { page ->
    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        PantrixText(
            text = when (page) {
                0 -> "248 fotoğraf"
                1 -> "12 video"
                else -> "37 belge"
            }
        )
    }
}
```

### Seçili sekme olmadan

`selectedIndex` sekmelerin dışında bir sıra olduğunda hiçbir sekme seçili değildir ve işaret çizilmez: uygulama, sekmelerden hiçbirinin görünümü olmayan bir yerdedir. Düğmeye bas: seçim kalkar. Bir sekmeye bas: geri gelir.

```kotlin
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.elements.button.ButtonSize
import com.pantrixui.components.elements.button.ButtonVariant
import com.pantrixui.components.elements.button.PantrixButton
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.theme.PantrixTheme

var view by rememberSaveable { mutableIntStateOf(0) }
PantrixTabs(
    tabs = listOf(
        TabItem(label = "Akış", tagKey = "feed"),
        TabItem(label = "Keşfet", tagKey = "explore"),
        TabItem(label = "Kayıtlar", tagKey = "saved")
    ),
    selectedIndex = view,
    onSelect = { view = it },
    tagKey = "home"
)
PantrixButton(
    text = "Arama sonuçlarını aç",
    onClick = { view = -1 },
    variant = ButtonVariant.Outline,
    size = ButtonSize.Small,
    tagKey = "tabs_open_search"
)
PantrixText(
    text = if (view < 0) "Arama sonuçları açık: hiçbir sekme seçili değil" else "Bir sekmenin görünümü açık",
    color = PantrixTheme.colors.textSecondary
)
```

### Kendi renkleriyle

`colors` satıra temanın değil, verilen renkleri verir. İlk satıra seçili sekmenin ve çizginin rengi verildi; seçili olmayanlar ve alttaki ince çizgi temanın renginde kalır. "Bekleyen" sekmesinin rozeti de tonunun değil, kendisine verilen rengin dolgusuyla çizilir.

İkinci satır bir hap satırı ve yalnızca hapın dolgusu verildi. O dolgu temanın bir rolünün rengi olduğu için seçili etiketin rengini tema eşleştirir. Hiçbir rolde olmayan bir dolguda `selectedContent` de verilir.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabIndicator
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.container.tab.TabsColors
import com.pantrixui.components.container.tab.TabsStyle
import com.pantrixui.components.elements.badge.BadgeColors
import com.pantrixui.components.elements.badge.ItemBadge
import com.pantrixui.foundation.theme.PantrixTheme

val own = ownColors()
var order by rememberSaveable { mutableIntStateOf(0) }
var period by rememberSaveable { mutableIntStateOf(0) }
PantrixTabs(
    tabs = listOf(
        TabItem(
            label = "Bekleyen",
            tagKey = "pending",
            badge = ItemBadge(
                contentDescription = "2 bekleyen sipariş",
                count = 2,
                colors = BadgeColors(container = own.color, content = own.onColor)
            )
        ),
        TabItem(label = "Kargoda", tagKey = "shipped"),
        TabItem(label = "Teslim edildi", tagKey = "delivered")
    ),
    selectedIndex = order,
    onSelect = { order = it },
    colors = TabsColors(selectedContent = own.color, indicator = own.color),
    tagKey = "orders"
)
PantrixTabs(
    tabs = PERIODS,
    selectedIndex = period,
    onSelect = { period = it },
    style = TabsStyle(indicator = TabIndicator.Pill),
    colors = TabsColors(indicator = PantrixTheme.colors.success.container),
    tagKey = "success_pill"
)

private val PERIODS = listOf(
    TabItem(label = "Gün", tagKey = "day"),
    TabItem(label = "Hafta", tagKey = "week"),
    TabItem(label = "Ay", tagKey = "month")
)
```

Kodun demo uygulamasının kendisinden çağırdıkları; bir uygulama bunları kendisi yazar:

- `ownColors`: Örneklerde "uygulamanın kendi rengi": temanın hiçbir rolünde olmayan bir mor. Bir bileşene `colors` verildiğinde neyin değiştiğini göstermek içindir; temanın bir rolü verilseydi, renk bileşenin tonundan mı yoksa parametreden mi geldi, anlaşılmazdı.

### Kapatılan sekmeler ve sonlarında bir düğme

Belgelerin sekmeleri: her biri `onClose` ile kapatılır, son sekmenin ardındaki "+" (`trailing`) yeni bir belge açar ve onu seçer. Çarpı odak almaz ve ayrıca okunmaz: odaktaki sekme Delete ile, ekran okuyucuda "Kapat" eylemiyle kapanır. Tek kalan sekmenin çarpısı yoktur. Satırın altında ince çizgi yok: `TabsStyle(dividerWidth = 0.dp)`. Kaydedilmemiş bir belgenin (`unsaved`) çarpısının yerinde bir nokta durur: işaretçi üstüne gelince ya da sekme odaktayken çarpıya döner, telefonda noktaya basmak sekmeyi kapatır. "Belge 2" ve yeni açılanlar kaydedilmemiştir.

```kotlin
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.container.tab.TabsStyle
import com.pantrixui.components.elements.iconbutton.PantrixIconButton
import com.pantrixui.foundation.icons.PantrixIcons

var documents by rememberSaveable { mutableStateOf(listOf(1, 2, 3)) }
var chosen by rememberSaveable { mutableIntStateOf(0) }
var unsaved by rememberSaveable { mutableStateOf(listOf(2)) }
PantrixTabs(
    tabs = documents.map { number ->
        TabItem(
            label = "Belge $number",
            tagKey = "document_$number",
            onClose = if (documents.size > 1) {
                {
                    val at = documents.indexOf(number)
                    documents = documents - number
                    if (at < chosen || chosen > documents.lastIndex) chosen = (chosen - 1).coerceAtLeast(0)
                }
            } else {
                null
            },
            unsaved = number in unsaved
        )
    },
    selectedIndex = chosen,
    onSelect = { chosen = it },
    scrollable = true,
    style = TabsStyle(dividerWidth = 0.dp),
    trailing = {
        PantrixIconButton(
            imageVector = PantrixIcons.Plus,
            contentDescription = "Yeni belge",
            onClick = {
                val next = (documents.maxOrNull() ?: 0) + 1
                documents = documents + next
                unsaved = unsaved + next
                chosen = documents.lastIndex
            },
            tagKey = "new_document"
        )
    },
    tagKey = "documents"
)
```

### Etiket kadar alt çizgi

Alt çizgi yalnızca etiket kadar (`TabsStyle.indicatorWidth = TabIndicatorWidth.Content`): sekmenin iç boşluğu çizginin dışında kalır. Etiketler stilin yazısıyla yazılır (`labelRole`), seçili olan kalın (`selectedLabelWeight`), ötekiler yarı kalın (`labelWeight`). Sekmelerin iç boşluğu yok, aralarında `gap` kadar boşluk var: ilk etiket satırın kenarından başlar, etiketler 18dp aralıklı durur.

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabIndicatorWidth
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.container.tab.TabsStyle
import com.pantrixui.foundation.token.typography.TypeRole

var tab by rememberSaveable { mutableIntStateOf(0) }
PantrixTabs(
    tabs = listOf(TabItem("Genel bakış", tagKey = "overview"), TabItem("Geçmiş", tagKey = "history")),
    selectedIndex = tab,
    onSelect = { tab = it },
    scrollable = true,
    style = TabsStyle(
        horizontalPadding = 0.dp,
        edgePadding = 0.dp,
        minTabWidth = 0.dp,
        gap = 18.dp,
        indicatorWidth = TabIndicatorWidth.Content,
        labelRole = TypeRole.Body,
        labelWeight = FontWeight.SemiBold,
        selectedLabelWeight = FontWeight.Bold
    ),
    tagKey = "underlined"
)
```

### Etiketin yanında bir söz

Bir sekme etiketinin yanında kendi içeriğini taşıyabilir: `trailing` etiketin ardından, `leading` ikonun yerinde durur. İçindeki yazı ve ikon, kendi rengi yoksa sekmenin durumunun rengini alır. Burada bir sekmenin yeni olduğunu küçük bir `PantrixTag` söyler, ötekinin başında durumunu gösteren bir nokta var. Ekran okuyucu etiketten sonra yuvadaki sözü de okur.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.pantrixui.components.container.tab.PantrixTabs
import com.pantrixui.components.container.tab.TabItem
import com.pantrixui.components.data.tag.PantrixTag
import com.pantrixui.components.data.tag.TagTone
import com.pantrixui.foundation.theme.PantrixTheme

var tab by rememberSaveable { mutableIntStateOf(0) }
val live = PantrixTheme.colors.success.color
PantrixTabs(
    tabs = listOf(
        TabItem("Belgeler", tagKey = "docs"),
        TabItem("Sohbet", trailing = { PantrixTag(text = "Yeni", tone = TagTone.Info) }, tagKey = "chat"),
        TabItem("Yayın", leading = { Box(Modifier.size(8.dp).background(live, CircleShape)) }, tagKey = "live")
    ),
    selectedIndex = tab,
    onSelect = { tab = it },
    scrollable = true,
    tagKey = "slots"
)
```

## API

### PantrixTabs

`import com.pantrixui.components.container.tab.PantrixTabs`, `com.pantrixui:components` içinden

```kotlin
@Composable
fun PantrixTabs(
    tabs: List<TabItem>,
    selectedIndex: Int,
    onSelect: (index: Int) -> Unit,
    modifier: Modifier = Modifier,
    scrollable: Boolean = false,
    style: TabsStyle? = null,
    colors: TabsColors? = null,
    trailing: (@Composable RowScope.() -> Unit)? = null,
    tagKey: String? = null
)
```

Aynı içeriğin görünümleri arasında geçen bir sekme satırı: biri seçilidir ve bir işaret, bir sonraki seçilene kayar.

Seçili sekmeyi stilin `TabsStyle.indicator`'ı işaretler: altında bir çizgi, üstünde bir çizgi, arkasında bir hap ya da yalnızca rengi. İşaret, sekmesi neredeyse oradadır. Satırın boyutu değişince sekmesini izler, yalnızca seçim değişince kayar: hareket azaltılmışsa yerine hemen geçer.

Satır, Tab tuşu için seçili sekmenin üstünde tek bir duraktır: WAI-ARIA'nın sekme kalıbında olduğu gibi. Ok tuşları sonraki ya da önceki sekmeyi seçer, sağdan sola düzende ters yönde. Home ve End ilk ve son sekmeyi seçer. Devre dışı sekme atlanır. Bir sekme odaktayken odak seçimle birlikte gider, seçimi kim yaparsa yapsın: bir tuş, bir basış ya da uygulama, bir pager sonraki görünüme kaydırıldığında olduğu gibi. Bir sekmeye basmak onu ister ve odak, basışın odağı götürebildiği yerde, satırın tek durağına, seçili sekmeye gider. Ekran okuyucu için her sekme, seçili olup olmadığını söyleyen bir sekmedir ve hepsi tek bir gruptadır.

Bir sekme, etiketinin arkasında bir rozet taşıyabilir: bir sayı ya da bir nokta, `TabItem.badge`. Ekran okuyucu rozetin açıklamasını etiketten sonra, sekmenin parçası olarak okur.

`scrollable` ile her sekme etiketi kadar geniştir ve satır yana kayar. Satır seçili sekmede açılır ve sonra seçileni ortasına getirir: böylece iki yanındaki sekmeler de görünür ve onlara basılabilir.

Bir sekme, stilin yüksekliği ve yoğunluk ne derse desin, en az platformun dokunma hedefi kadar yüksektir. Satırın kendi dolgusu yoktur: sayfanın ya da bir yüzeyin üstünde durur, etiketleri ikisinde de okunur. Sekmeler yalnızca satırdır: `selectedIndex`'in gösterdiği görünümü uygulama, satırın altında kendisi çizer.

Parametreler:

- `tabs: List<TabItem>`: Sekmeler, sırayla.
- `selectedIndex: Int`: Seçili sekmenin sırası. `tabs`'in dışında bir sıra verilirse hiçbir sekme seçili olmaz ve işaret çizilmez.
- `onSelect: (index: Int) -> Unit`: Kullanıcının basarak ya da tuşlarla seçtiği sekmenin sırasıyla çağrılır, o sekme zaten seçili olsa da. Satır kendiliğinden bir şey seçmez: bir sekme, `selectedIndex` öyle dediğinde seçilidir.
- `modifier: Modifier`: Satırın modifier'ı. Satır kendisine verilen genişliği doldurur.
- `scrollable: Boolean`: False iken sekmeler satırın genişliğini paylaşır. True iken her biri etiketi kadar, en az da stilin `minTabWidth`'i kadar geniştir: satır yana kayar ve seçili sekmeyi ortasında tutar.
- `style: TabsStyle?`: Bu çağrının kendi stili: çevresindeki her stili ezer, yoğunluk ona da uygulanır. Yalnızca verdiği alanlar değişir ve her platformda değişir.
- `colors: TabsColors?`: Bu satırın kendi renkleri: verdikleri kullanılır, gerisi temanınkidir. Devre dışı sekme temanın renginde kalır.
- `trailing: (@Composable RowScope.() -> Unit)?`: son sekmenin hemen ardında, satırda ve onunla birlikte kayan: yeni bir sekme açan bir düğme. Hiçbir şey için null.
- `tagKey: String?`: Satırın otomasyon anahtarı: satır `Tabs_<tagKey>` olur, sekmeleri de onun içinde adlandırılır, `Tabs_<tagKey>.Tab_<key>`. Böylece aynı sekmeleri taşıyan iki satır birbirinden ayrılır. Bir seçim `Tabs` olayı olarak bildirilir: olay sekmenin sırasını ve seçimin basışla mı tuşla mı yapıldığını taşır, etiketini hiçbir zaman taşımaz.

### TabItem

`import com.pantrixui.components.container.tab.TabItem`, `com.pantrixui:components` içinden

```kotlin
class TabItem(
    public val label: String,
    public val icon: ImageVector? = null,
    public val enabled: Boolean = true,
    public val badge: ItemBadge? = null,
    public val onClose: (() -> Unit)? = null,
    public val unsaved: Boolean = false,
    public val leading: (@Composable () -> Unit)? = null,
    public val trailing: (@Composable () -> Unit)? = null,
    public val tagKey: String? = null
)
```

`PantrixTabs`'ın bir sekmesi: etiketi, önünde bir ikon ya da bir yuva, ardında bir yuva ve bir rozet, ve otomasyon için bir anahtar.

İki sekme, tuttukları eşit olunca eşittir: yuvalar, lambdaların kendileriyle karşılaştırılır ve her çizilişte yeniden kurulan bir sekme listesi onları yeniden verir. Uzun ya da sık çizilen böyle bir listeyi bir `remember` içinde tut.

Parametreler:

- `label: String`: Görünen metin ve sekmenin ekran okuyucu için adı.
- `icon: ImageVector?`: Etiketin önünde, etiketin renginde çizilir. İkon yoksa null.
- `enabled: Boolean`: Sekmenin seçilip seçilemediği. Seçilemeyen sekmeye basmak bir şey yapmaz ve ok tuşları onu atlar.
- `badge: ItemBadge?`: Etiketin arkasında bir sayı ya da bir nokta. Rozet yoksa null.
- `onClose: (() -> Unit)?`: Sekmeyi, bir belgeninki gibi, kapatmak için çağrılır: sekmenin sonunda odak almayan ve sekmeden ayrı okunmayan bir çarpı. Ekran okuyucuya sekmenin eylemleri arasında kapatmak önerilir, Delete de odaktaki sekmeyi kapatır. Kapatılamayan bir sekme için null.
- `unsaved: Boolean`: Sekmenin belgesinde kaydedilmemiş değişiklikler olup olmadığı: sekmenin sonunda, çarpısının yerinde bir nokta, bir masaüstü düzenleyicisinin gösterdiği gibi. Bir işaretçinin altında ve sekme odaktayken noktanın yerini çarpı alır; noktaya basmak, telefondaki gibi, çarpıya basmak gibi sekmeyi kapatır. Ekran okuyucu, etiketinden sonra sekmenin kaydedilmediğini duyar.
- `leading: (@Composable () -> Unit)?`: Etiketin önünde, `icon`'un yerinde duran: stilin ikon boyutundan büyük değildir; etiketin, sekmenin hâline (seçili, seçili değil ya da devre dışı) göre olan rengindedir ve kendi rengini kendisi de verebilir. Null, ikonu olduğu gibi bırakır.
- `trailing: (@Composable () -> Unit)?`: Etiketi, `badge`'den önce, ikonun aralığıyla izleyen: etiketin renginde ve yazısıyla; sekmenin gösterdiği hakkında bir söz, yeni olduğunu söyleyen küçük bir `PantrixTag`. Yerini etiketten önce alır; sekme darsa kesilen etikettir. Sekme etiketiyle adlandırılır, ekran okuyucu yuvanın sözlerini ondan sonra okur.
- `tagKey: String?`: Sekmenin otomasyon anahtarı, her dilde aynıdır: sekme `Tab_<tagKey>`, anahtar verilmezse `Tab_<index>` olur. Anahtarı olan bir satırda satırın etiketinin içindedir: `Tabs_mail.Tab_inbox`.

### ItemBadge

`import com.pantrixui.components.elements.badge.ItemBadge`, `com.pantrixui:components` içinden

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

Öğelerini kendisi çizen bir bileşenin bir öğesindeki rozet: bir sekme; bir navigation bar'ın, bir rayın ya da bir sidebar'ın bir hedefi. Bir sayıdır, sayacak bir şey yoksa bir nokta.

Nerede durduğuna bileşen karar verir: bir sekmenin etiketinden sonra, sekme dar kaldığında yerini etiketten alarak; ya da bir hedefin ikonunda, satırların bittiği köşede. Hepsinde bir `PantrixBadge`'dir: öğe hangi durumda olursa olsun onun boyutunda ve onun renklerindedir.

Ekran okuyucu `contentDescription`'ı öğenin etiketinden sonra, öğenin parçası olarak okur: "Gelen kutusu, 3 okunmamış". Tek başına bir sayı neyi saydığını söylemez, bu yüzden açıklaması olmayan rozet sessiz kalır. Bu ancak etiket onu zaten söylüyorsa doğrudur. Varsayılanının olmaması bundandır: null vermek bir karardır.

```kotlin
TabItem(label = "Inbox", badge = ItemBadge(contentDescription = "3 unread", count = 3))
```

Parametreler:

- `contentDescription: String?`: Ekran okuyucunun rozet için, öğenin etiketinden sonra söylediği. Hiçbir şey söylememesi için null.
- `count: Long?`: Gösterilecek sayı; nokta için null. `maxCount`'un üstünde, bir rozetinki gibi, o sayıyı ve bir artıyı yazar: söylenmedikçe `99+`. Bir günlüğün kayıtları bir Int'in tuttuğunu aşabildiği için bir Long'dur; Int alan kurucu aynı rozeti kurar. Sıfırın altındaki bir sayı `0` olarak çizilir.
- `tone: BadgeTone`: Rozetin dolgusunu aldığı renk rolü.
- `colors: BadgeColors?`: Rozetin, tonunun renkleri yerine kendi renkleri: verdikleri kullanılır, gerisi tonunkidir.
- `maxCount: Int`: Tam yazılan en büyük sayı, bir `PantrixBadge`'inki gibi: sayısı yüzleri bulan bir öğe, bir kuyruğun işleri gibi, onu `999`'a çıkarır ve `99+`'nın kaç olduğunu gizleyeceği yerde `186` yazar. Pozitif olmalıdır; `compact` bir rozetin böyle bir sınırı yoktur. Bir bar'ın hedefi dardır: üç haneli bir sayı ikonu kadar geniştir.
- `compact: Boolean`: Sayının bir kartın rakamı gibi binlerle kısaltılarak yazılıp yazılmadığı: `884.4K` ve `1.2M`, temanın dilinde `PantrixStrings.compact`'ın yazdığı gibi, Türkçede `884,4 B`. Binin altında tam yazılır ve `maxCount` onu kesmez. Ekran okuyucu yine `contentDescription`'ı duyar.

Başka bir kurucu:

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

Parametreleri:

- `contentDescription: String?`: what a screen reader says of the badge, as `ItemBadge.contentDescription`.
- `count: Int?`: the number to show, or null for a dot, as `ItemBadge.count`.
- `tone: BadgeTone`: the colour role the badge is filled from.
- `colors: BadgeColors?`: the badge's own colours, in place of its tone's.
- `maxCount: Int`: the largest number that is written out, as `ItemBadge.maxCount`.
- `compact: Boolean`: whether the count is written short, by the thousand, as `ItemBadge.compact`.

### TabIndicator

`import com.pantrixui.components.container.tab.TabIndicator`, `com.pantrixui:components` içinden

```kotlin
enum class TabIndicator
```

`PantrixTabs`'in seçili sekmeyi nasıl işaretlediği.

Değerleri:

- `Underline`: Seçili sekmenin alt kenarı boyunca bir çizgi: satırın altındaki ince çizginin üstüne çizilir. Her platformda varsayılandır.
- `Top`: Aynı çizgi, sekmenin üst kenarı boyunca: değiştirdiği içeriğin altında duran bir satır için.
- `Pill`: Seçili sekmenin arkasında, `primary` rolünün soluk dolgusunda bir hap. Kenarlardan stilin `indicatorPadding`'i kadar içeride durur. Hap satırı ince çizgi çizmez: içeriğin üstünde bir başlık değil, kendi başına bir kontroldür.
- `None`: İşaret çizilmez: seçili sekmeyi yalnızca rengi işaretler.

### TabIndicatorWidth

`import com.pantrixui.components.container.tab.TabIndicatorWidth`, `com.pantrixui:components` içinden

```kotlin
enum class TabIndicatorWidth
```

Bir `TabIndicator.Underline` ya da `TabIndicator.Top` çizgisinin genişliği.

Değerleri:

- `Tab`: Sekme kadar geniş, iç boşluğuyla birlikte. Her platformda varsayılandır.
- `Content`: Sekmenin tuttuğu kadar geniş: ikonu, etiketi ve rozeti, çevrelerindeki boşluk olmadan.

### TabsStyle

`import com.pantrixui.components.container.tab.TabsStyle`, `com.pantrixui:components` içinden

```kotlin
class TabsStyle(
    public val height: Dp = Dp.Unspecified,
    public val horizontalPadding: Dp = Dp.Unspecified,
    public val indicatorHeight: Dp = Dp.Unspecified,
    public val minTabWidth: Dp = Dp.Unspecified,
    public val edgePadding: Dp = Dp.Unspecified,
    public val iconSize: IconSizeSpec = IconSizeSpec.Unspecified,
    public val iconGap: Dp = Dp.Unspecified,
    public val indicator: TabIndicator? = null,
    public val indicatorPadding: Dp = Dp.Unspecified,
    public val dividerWidth: Dp = Dp.Unspecified,
    public val indicatorWidth: TabIndicatorWidth? = null,
    public val labelRole: TypeRole? = null,
    public val labelWeight: FontWeight? = null,
    public val selectedLabelWeight: FontWeight? = null,
    public val gap: Dp = Dp.Unspecified
) : PantrixStyle<TabsStyle>
```

`PantrixTabs`'in geometrisi ve seçili sekmeyi nasıl işaretlediği.

Sabit sekmeler satırın genişliğini paylaşır. Kayan sekmeler etiketleri kadar, en az da `minTabWidth` kadar geniştir. İlkinden önce ve sonuncudan sonra `edgePadding` kadar boşluk kalır. Hava yoğunlukla ölçeklenir: `height`, `horizontalPadding`, `edgePadding`, `iconGap` ve `indicatorPadding`. İşaretin kalınlığı, ikonun boyutu ve bir sekmenin en az genişliği ölçeklenmez. Sekmelerin renkleri stilin parçası değildir: temadan gelir, satırın kendi renkleri varsa `TabsColors`'tan.

Android, Material 3'ün birincil sekmelerini izler, ikon etiketin önündedir. iOS'un kendi sekme satırı yoktur: orada bu işi bölümlü denetim yapar, onu da `TabIndicator.Pill` çizer. iOS'un ve masaüstünün değerleri Pantrix'in kendisinindir.

Parametreler:

- `height: Dp`: Bir sekmenin en az yüksekliği: Android'de 48dp, iOS'ta 44dp, masaüstünde ve web'de 40dp. Burada ne verilirse verilsin sekme hiçbir zaman platformun dokunma hedefinden alçak olmaz.
- `horizontalPadding: Dp`: Sekmenin içinde, ikonundan ya da etiketinden önceki ve etiketinden sonraki boşluk.
- `indicatorHeight: Dp`: Bir `TabIndicator.Underline` ya da `TabIndicator.Top` çizgisinin kalınlığı.
- `minTabWidth: Dp`: Kayan bir sekmenin en az genişliği.
- `edgePadding: Dp`: Kayan sekmelerin ilkinden önceki ve sonuncusundan sonraki boşluk.
- `iconSize: IconSizeSpec`: Bir sekmenin ikonunun boyutu.
- `iconGap: Dp`: Bir sekmenin ikonu ile etiketi ve etiketi ile rozeti arasındaki aralık.
- `indicator: TabIndicator?`: Seçili sekmeyi neyin işaretlediği.
- `indicatorPadding: Dp`: Bir `TabIndicator.Pill` ile işaretlediği sekmenin kenarları arasındaki boşluk.
- `dividerWidth: Dp`: Satırın altındaki ince çizginin kalınlığı: her platformda 1dp, hiç çizgi olmasın diye sıfır; kendi kenarı altlarında duran bir bar'daki sekmeler için.
- `indicatorWidth: TabIndicatorWidth?`: Seçili sekmenin altındaki ya da üstündeki çizginin genişliği: verilmezse sekmenin genişliği, ya da yalnızca sekmenin tuttuğu; sekmeleri ayrı duran bir tasarımın seçili etiketin altını çizmesi gibi.
- `labelRole: TypeRole?`: Bir sekmenin etiketinin yazıldığı yazı ölçeğinin rolü: verilmezse temanın `label`'ı.
- `labelWeight: FontWeight?`: Seçili olmayan bir sekmenin etiketinin kalınlığı: verilmezse rolünün kendi kalınlığı.
- `selectedLabelWeight: FontWeight?`: Seçili sekmenin etiketinin kalınlığı: verilmezse `labelWeight`; seçili sekmeyi kalın, ötekileri yarı kalın yazan bir tasarım gibi. Kalınlığı değişen bir etiket sekmesinin genişliğini yalnızca genişliği paylaşan bir satırda korur: kayan bir satır sekmeleri yeniden dizer.
- `gap: Dp`: İki sekmenin arasında, ikisinin de dışında: verilmezse hiç. Etiketleri ayrı duran ve ilk etiketi satırın kenarından başlayan bir tasarım sekmelere `horizontalPadding` ve `edgePadding` vermez, bu boşluğu `TabIndicatorWidth.Content` ile verir. Yoğunluğu izler.

### TabsColors

`import com.pantrixui.components.container.tab.TabsColors`, `com.pantrixui:components` içinden

```kotlin
data class TabsColors(
    public val selectedContent: Color = Color.Unspecified,
    public val unselectedContent: Color = Color.Unspecified,
    public val indicator: Color = Color.Unspecified,
    public val divider: Color = Color.Unspecified
)
```

Temanın renklerini almayan bir satır için `PantrixTabs`'in neyle boyandığı: verilen renk kullanılır, verilmeyen temanın rolünde kalır.

```kotlin
PantrixTabs(
    tabs = views,
    selectedIndex = view,
    onSelect = { view = it },
    colors = TabsColors(selectedContent = brand, indicator = brand)
)
```

Bunlar seçilebilen sekmelerin renkleridir. Devre dışı sekme, burada ne verilirse verilsin temanın devre dışı yazı rengiyle çizilir.

Parametreler:

- `selectedContent: Color`: Seçili sekmenin etiketi ve ikonu. Temanın `primary` rengidir. Bir hapın üstünde ise `primary` rolünün `onContainer`'ıdır: hapın dolgusuyla eşleşen renk. Hapa `indicator` olarak temanın kendi renklerinden biri verilirse temanın onunla eşleştirdiği renk kendiliğinden gelir. Hiçbir rolde olmayan bir renk verilirse bu da onunla birlikte verilir.
- `unselectedContent: Color`: Öteki sekmelerin etiketi ve ikonu. Temanın `textSecondary` rengidir.
- `indicator: Color`: Seçili sekmeyi işaretleyen şey: altındaki ya da üstündeki çizgi ya da arkasındaki hap. Temanın `primary` rengidir, hap için `primary` rolünün `container`'ıdır.
- `divider: Color`: Satırın altındaki ince çizgi. Hap satırı bu çizgiyi çizmez. Temanın kendi zeminlerinde temanın `divider` rengidir. Sekme satırının kendi dolgusu yoktur: bir dolgunun üstünde, o çizginin okunmayacağı yerde, orada yazılan rengin bir payıdır.
