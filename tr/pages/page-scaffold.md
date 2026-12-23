# Page Scaffold

Bir uygulamanın kabuğunun içindeki bir ekran: başında adı ve yapabildikleri, altında gösterdiği. Kabuk bir kez bir `PantrixScaffold` ile kurulur, gezinmesi dar pencerede altta, geniş pencerede yanda; her ekranı bu çerçeveler. Bu sayfadaki sayfalar kenarlı bir yüzeyin içindedir: sınırları böyle görünür. Kartın pencere seçicisiyle aynı sayfanın dar ve geniş hâli görülür.

- `PantrixPageScaffold` (`com.pantrixui.components.container.page`, `com.pantrixui:components`): Uygulamanın kabuğunun içinde bir ekran: üstte başlığı ve eylemleri, bir üst bölüm, ve barlardan ve klavyeden uzak tutulan, iyi okunduğu kadar geniş içeriği. Anahtar sözcükler: ekran, sayfa düzeni, sayfa başlığı, uygulama barı, araç çubuğu, ekran çerçevesi.

## Özellikler

- **Bar.** Sayfa kendi `PantrixTopBar`'ını çizer, scaffold çizmez: sayfa değişirken başlık da sayfayla gider. Bar'da `title`, `subtitle`, `onBack` verilince bir geri düğmesi ve eylemler durur. Bar'ın başlığı içerikle aynı hizadan, sayfanın kenar boşluğundan başlar. İçerik bar'ın altına kayınca bar'ın alt kenarına bir çizgi çekilir.
- **Geniş sayfada başlık.** `titlePlacement = PageTitlePlacement.Adaptive` ile Expanded'dan itibaren bar yoktur: başlık içeriğin başında büyük yazılır, altında alt başlık, yanında eylemler etiketli düğmelerdir. Daha dar sayfada bar'dadırlar. `PageTitlePlacement.Content` ile başlık her genişlikte içeriktedir ve sayfanın hiç barı yoktur: kendi barını çizen bir kabuğun sayfası.
- **Büyük başlık.** `largeTitle` ile başlık bar'ın altında büyük yazılır ve içerik kaydıkça bar'a çıkar; her platformda aynı.
- **Başlığın üstündeki.** `overline` başlığın üstünde, alt başlık kadar uzağında durur: sayfanın açıldığı yere dönen iz, sayfanın neye ait olduğu. Başlık bar'dayken içeriğin başında, `header`'ın üstündedir.
- **Sayfanın kendi başlığı.** `heading`, başlık içerikteyken başlığın ve alt başlığın yerinde durur: bir projenin adının önünde işareti, yanında durumu, altında ayrıntı satırları. `overline` üstünde, geri düğmesi önünde, eylemler arkasında kalır. `title` sayfayı yine adlandırır: ekran okuyucu, pencere ve olay için; başlık kendi adını `TextRole.Heading` ile sayfanın başlığı yapar. Başlık bar'dayken bar `title`'ı yazar, `heading` çizilmez.
- **Başın zemini.** `colors`'ın `head`'i, barı olmayan bir sayfanın üstünde duran kısmın kenardan kenara zeminidir: kendisi kayan bir içeriğin üstündeki başlık ve `header` (`PageScroll.None`) ile yapışkan başlık. Verilmezse sayfanın zemini.
- **Başlığın altındakiler.** `header` başlığın altında içerikle birlikte kayar: bir açıklama, bir uyarı. `stickyHeader` bar'ın altında durur: sekmeler, arama, süzgeçler. Çizgi o zaman onun altındadır.
- **Eylemler.** `actions` yere göre dizilir: geniş sayfada etiketli düğmeler, birincil olan dolu; Compact'ta ikonlar, adları tooltip'te ve ekran okuyucuda. Sığmayan, Compact'ta ikonu olmayan, verildiği sırayla "…" menüsündedir. `onAction` basılanın anahtarını alır. `trailing` her zaman onların arkasındadır: uygulamanın kendi düğmeleri.
- **Kaydırma.** `PageScroll.Page` ile başlık, `header` ve içerik birlikte kayar. `PageScroll.None` ile içerik bar'ın altındaki yeri doldurur ve kendisi kayar, bırakacağı payı `contentPadding` ile alır. Bir listenin sayfası `PantrixLazyPageScaffold`'dur: başlığı ve `header`'ı listenin ilk satırlarıdır, satırları listenin payını `contentPadding`'den okur (`LazyPageScope`).
- **Genişlik.** Sayfa varsayılan olarak (`PageWidth.Full`) geniş pencerede de bütün genişliği alır: kartlar, bir tablo, bir pano. `PageWidth.Content` okunan bir sayfayı temanın içerik genişliğinde, başlığın hizasında tutar.
- **Paylar ve klavye.** Sayfa çevresindeki `PantrixScaffold`'un payını kendisi okur (`LocalPantrixScaffoldPadding`) ve içindekilere geçirmez: bir sayfanın içindeki sayfa aynı payı bir daha bırakmaz. Sayfa klavyenin üstünde biter; odak alan bir alan alt bar'ın arkasında kalmaz.
- **Pencerenin başlığı.** Sayfa web'de sekmenin, masaüstünde pencerenin başlığını kendi adıyla değiştirir (`PantrixWindowTitle`); uygulama adını `LocalPantrixWindowTitleFormat` ile ekler. Bir sayfanın içindeki sayfa, bu sayfadaki örnekler gibi, başlığı dıştakine bırakır.
- **Ekran okuyucu, olay ve etiketler.** Başlık sayfanın başlığı ve bölmenin adıdır. `tagKey` verilen sayfa her açılışında bir `show` olayı bildirir, başlığını değil etiketini; içine konanlar `TestScope(tagKey)` içindedir.

## Kullanım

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

## Örnekler

### Bir yönetim sayfası

Bir yönetim panelinin siparişler sayfası. `titlePlacement = PageTitlePlacement.Adaptive`: kartın seçicisinde "Geniş"e geç, başlık ve eylemler içeriğin başına iner ve bar kalkar; "Dar"da bar'dadırlar ve eylemler ikonlara döner. "Arşivle"nin ikonu yoktur: dar sayfada "…" menüsündedir. Basılan eylemin anahtarı sayfanın içinde yazar.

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
        title = "Siparişler",
        subtitle = "12 açık",
        actions = listOf(
            PageAction(key = "new", label = "Yeni sipariş", icon = PantrixIcons.Plus, primary = true),
            PageAction(key = "export", label = "Dışa aktar", icon = PantrixIcons.Download),
            PageAction(key = "archive", label = "Arşivle")
        ),
        onAction = { pressed = it },
        header = {
            PantrixText("Son 30 günün siparişleri", color = PantrixTheme.colors.textSecondary)
        },
        titlePlacement = PageTitlePlacement.Adaptive,
        tagKey = "orders"
    ) {
        PantrixText(pressed?.let { "Son basılan: $it" } ?: "Henüz bir eyleme basılmadı")
        repeat(5) { index ->
            PantrixCard(modifier = Modifier.fillMaxWidth().padding(top = 8.dp)) {
                PantrixText("Sipariş #${1040 + index}", modifier = Modifier.padding(16.dp))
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

### Bar'ın altında sekmeler, kendi kayan bir liste

Sekmeler bar'ın altında durur (`stickyHeader`), liste kendisi kayar (`scroll = PageScroll.None`) ve sayfanın bıraktığı payı `contentPadding` ile alır: son satırı payın içinde, kenar boşluğu satırların içinde. Listeyi kaydır: çizgi sekmelerin altında belirir. Geri düğmesine basınca alt başlık sayar.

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
val tabs = listOf(TabItem("Tümü"), TabItem("Satışta"), TabItem("Tükendi"))
PageExampleFrame {
    PantrixPageScaffold(
        title = "Ürünler",
        subtitle = if (backs == 0) null else "Geri'ye $backs kez basıldı",
        onBack = { backs++ },
        stickyHeader = { PantrixTabs(tabs = tabs, selectedIndex = tab, onSelect = { tab = it }, tagKey = "stock") },
        scroll = PageScroll.None,
        tagKey = "products"
    ) {
        LazyColumn(contentPadding = contentPadding, verticalArrangement = Arrangement.spacedBy(12.dp)) {
            items(List(20) { "${tabs[tab].label}: ürün ${it + 1}" }) { product -> PantrixText(product) }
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

### Büyük başlık ve bir liste

Bir listenin sayfası: `PantrixLazyPageScaffold`. Satırlar göründükçe kurulur; `header` listenin ilk satırıdır. `largeTitle = true`: başlık bar'ın altında büyük yazılır, liste kaydıkça bar'a çıkar. `trailing` bar'ın sonuna uygulamanın kendi düğmesini koyar. `width = PageWidth.Content`: okunan bir liste geniş pencerede temanın içerik genişliğinde kalır. `contentPadding` listenin kenarlarında bıraktığı paydır: her satır onu `Modifier.scrollPadding` ile söyler, ve klavyeyle odağı alan bir satır alttaki bir bar'ın arkasında kalmaz.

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
        title = "Gelen kutusu",
        trailing = {
            PantrixIconButton(PantrixIcons.Search, contentDescription = "Ara", onClick = {}, tagKey = "search")
        },
        header = { PantrixText("4 okunmamış ileti", color = PantrixTheme.colors.textSecondary) },
        largeTitle = true,
        width = PageWidth.Content,
        verticalArrangement = Arrangement.spacedBy(12.dp),
        tagKey = "inbox"
    ) {
        val shown = Modifier.scrollPadding(contentPadding)
        items(List(30) { "İleti ${it + 1}" }) { message -> PantrixText(message, modifier = shown) }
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

### Kabuğun içinde, kendi ölçüleriyle

Kabuğun içinde bir sayfa: `PantrixScaffold`'un alt bar'ı var, sayfa onun payını kendisi okur ve son satırını bar'ın üstünde bırakır. `padding` verilmese de odur (`LocalPantrixScaffoldPadding.current`); burada açıkça yazılı. `style` sayfanın kenar boşluğunu ve bölümlerin arasını değiştirir.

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
                PantrixText("Alt bar", modifier = Modifier.align(Alignment.Center))
            }
        }
    ) {
        PantrixPageScaffold(
            title = "Ayarlar",
            header = { PantrixText("Kenar boşluğu 24 dp, bölümlerin arası 8 dp") },
            padding = LocalPantrixScaffoldPadding.current,
            style = PageScaffoldStyle(horizontalPadding = 24.dp, sectionGap = 8.dp),
            tagKey = "settings"
        ) {
            repeat(12) { index -> PantrixText("Ayar ${index + 1}", modifier = Modifier.padding(vertical = 8.dp)) }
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

### Kendi barı olan bir kabuğun içinde

Kendi barını çizen bir kabuğun içinde bir sayfa: kabuğun barında uygulamanın adı ve belgelerin sekmeleri var, sayfanın ikinci bir barı olmaz. `titlePlacement = PageTitlePlacement.Content`: başlık her genişlikte içeriğin başında, büyük yazıyla, eylemi yanında bir düğmedir; pencerenin başlığı, `show` olayı ve klavyeden kaçış sayfanınkiler olarak kalır. Geniş pencerede başlık `titleStyle` ile temanın display yazısında, altındaki satır `subtitleStyle` ile callout'ta durur, bir açılış ekranı gibi. `PageWidth.Centered`: sayfa temanın içerik genişliğinde, başlığıyla birlikte ortada durur; bunu yalnızca bir Large pencere gösterir, içerik genişliği oradan sınırlanır. `PageScaffoldStyle`'ın `headingGap`'i başlıkla altındaki satırın arasına 8 dp koyar, `subtitleMaxWidth` o satırı en çok 720 dp tutar. Kartın seçicisinde "Dar"a geç: başlık yine içeriktedir, temanın headline'ında.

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
                PantrixText("Uygulamanın kendi barı", modifier = Modifier.align(Alignment.Center))
            }
        }
    ) {
        PantrixPageScaffold(
            title = "Bir şey yapıştırın",
            subtitle = "JSON, CSV, YAML ya da düz metin",
            actions = listOf(
                PageAction(key = "open", label = "Dosya aç", icon = PantrixIcons.Folder, primary = true)
            ),
            titlePlacement = PageTitlePlacement.Content,
            titleStyle = if (wide) PantrixTheme.typography.display else null,
            subtitleStyle = if (wide) PantrixTheme.typography.callout else null,
            width = PageWidth.Centered,
            style = PageScaffoldStyle(headingGap = 8.dp, subtitleMaxWidth = 720.dp),
            tagKey = "start"
        ) {
            PantrixText("Yapıştırılan metin burada okunur.", color = PantrixTheme.colors.textSecondary)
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

### Başlığının üstünde geri dönüş yolu olan bir form

Bir listeden açılan bir form: başlığının üstünde, açıldığı yere dönen bir iz durur (`overline`). İz başlıkla aynı hizadan başlar ve başlıktan alt başlık kadar uzaktadır: ikisinin arası `PageScaffoldStyle`'ın `headingGap`'idir. Başlık içerikteyken (`PageTitlePlacement.Content`) iz başlığın üstündedir; başlık bar'dayken içeriğin başında durur. `overline`'a konan sayfanın `TestScope`'undadır: izin etiketi `new_project.Breadcrumb_trail`'dir.

İzdeki "Projeler"e bas: sayfa kaç kez geri dönüldüğünü yazar. Kartın seçicisinde "Dar"a geç: başlık yine içeriktedir, iz de onun üstünde.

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
        title = "Yeni proje",
        subtitle = "Bir proje, bir uygulamanın topladığı veridir",
        titlePlacement = PageTitlePlacement.Content,
        style = PageScaffoldStyle(headingGap = 4.dp),
        overline = {
            PantrixBreadcrumb(
                items = listOf(
                    BreadcrumbItem(key = "projects", label = "Projeler"),
                    BreadcrumbItem(key = "new", label = "Yeni proje")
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
        PantrixText(if (backs == 0) "Henüz geri dönülmedi" else "Projelere $backs kez dönüldü")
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

### Kendi sütun genişliği olan bir form

Kendi sütun genişliği olan bir form: `width = PageWidth.Centered` sütunu sayfanın ortasına koyar, `PageScaffoldStyle`'ın `maxContentWidth`'i de onun en çok ne kadar geniş olacağını söyler; burada temanın içerik genişliği yerine 480dp. Başlık sütunla birlikte ortada durur. Oda sütundan darsa sütun odayı alır ve sayfanın kenar payları çevresinde kalır.

Kartın seçicisinde "Geniş"e geç: kart 480dp'de kalır ve ortalanır; "Dar"da sayfanın genişliğini alır.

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
        title = "Profil",
        subtitle = "Adın ve e-posta adresin",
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

### Kendi başlığı olan bir sayfa

Bir projenin sayfası, kendi başlığıyla (`heading`): adının önünde işareti, yanında durumu, altında uygulama kimliği ve platformu. Başlık, düz bir başlığın ve alt başlığın yerinde durur; eylem arkasında kalır. Sayfanın adı yine `title`'dır, ekran okuyucu onu duyurur; başlıktaki ad `TextRole.Heading` ile sayfanın başlığıdır. Başlığa konan sayfanın `TestScope`'undadır: durumun etiketi `project.Tag_status`'tur. İçerik kendisi kayar (`PageScroll.None`), başlık üstünde durur; başın zemini kartların yüzeyidir (`PageScaffoldColors`), altındaki zeminden ayrılır.

Durumun etiketine bas: proje etkinle pasif arasında değişir.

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
        actions = listOf(PageAction(key = "key", label = "Yeni anahtar", icon = PantrixIcons.Plus, primary = true)),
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
                            text = if (active) "Etkin" else "Pasif",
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
            text = if (active) "Proje veri alıyor" else "Proje veri almıyor",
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

### Pencerenin başlığı

Pencerenin başlığı bir sayfa olmadan da verilir: `PantrixWindowTitle` ekranın adını, `LocalPantrixWindowTitleFormat` onu pencereye nasıl yazacağını söyler. Anahtarı aç: web'de sekmenin, masaüstünde pencerenin başlığı "Raporlar — Yönetim" olur; kapatınca bu sayfanınki geri gelir. Android'de ve iOS'ta kullanıcıya görünen bir pencere başlığı yoktur.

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
    label = "Pencereye \"Raporlar\" adını ver",
    tagKey = "window_title"
)
if (named) {
    CompositionLocalProvider(LocalPantrixWindowTitleFormat provides PantrixWindowTitleFormat { "$it — Yönetim" }) {
        PantrixWindowTitle("Raporlar")
    }
}
```

## API

### PantrixPageScaffold

`import com.pantrixui.components.container.page.PantrixPageScaffold`, `com.pantrixui:components` içinden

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

Bir uygulamanın kabuğunun içindeki bir ekran: başında başlığı ve yapabildikleri, altında gösterdiği; kabuğun bar'larından, klavyeden ve pencerenin kenarlarından uzakta. Bir uygulama kabuğunu bir kez bir `PantrixScaffold` ile kurar, gezinmesi dar pencerede altta, geniş pencerede yanda; her ekranını bununla.

- **Bar.** Sayfa kendi `PantrixTopBar`'ını çizer, scaffold hiçbirini: bir sayfa ötekinin üstüne kayarken başlık kendi sayfasıyla gider. Bar'da sayfanın `title`'ı ve `subtitle`'ı, `onBack` verilmişse bir geri düğmesi ve `actions` durur. Başlığı içeriğin başladığı yerden, sayfanın kenar boşluğundan başlar. İçerik altına kaydığında bar alt kenarına bir çizgi çeker.

- **Geniş bir sayfada başlık.** `PageTitlePlacement.Adaptive` ile Expanded'dan itibaren sayfanın barı yoktur: başlığı içeriğinin başında, büyük yazıyla bir başlıktır, alt başlığı altında, eylemleri arkasında etiketli düğmelerdir ve içerikle birlikte kayar. Daha darda bar'dadır. Sayfa, bir scaffold gibi, pencerenin değil kendi genişliğine göre gider: bir pencerenin bir parçasındaki sayfa kendini sahip olduğu yere göre dizer. `PageTitlePlacement.Content` ile başlık her genişlikte o başlıktır ve sayfanın hiç barı yoktur: kendi barını çizen bir kabuğun içindeki sayfa.

- **Büyük başlık.** `largeTitle` ile bar'ın başlığı altında büyük yazılmış durur ve içerik kaydıkça bar'a çıkar, her platformda.

- **Üst satır.** `overline`, başlık sayfanın içeriğinde bir başlıkken başlığın üstünde, altındaki alt başlık kadar, stilin `headingGap`'i kadar uzağında durur: sayfanın açıldığı yere dönen yol, bir ekmek kırıntısı ya da sayfanın neye ait olduğu. Başlık bar'dayken içeriğin başında, üst kısmın üstünde durur. Sayfayla birlikte kayar.

- **Sayfanın kendi başlığı.** `heading`, başlık sayfanın içeriğinde bir başlıkken başlığın ve alt başlığın yerinde durur: bir sayfanın kendisi hakkında kelimelerden fazlasıyla yazdığı; bir projenin adının önündeki işareti, yanındaki durumu ve altındaki ayrıntı satırları gibi. Overline üstünde, geri düğmesi önünde, eylemler arkasında kalır. `title` sayfayı yine adlandırır: ekran okuyucu, pencere ve olay için; başlık kendi adını `TextRole.Heading` ile sayfanın başlığı yapar. Başlık bar'dayken bar `title`'ı yazar ve başlık çizilmez.

- **Kendi zemininde bir baş.** `colors`'ın `head`'i, barı olmayan bir sayfanın üstünde duran kısmın, sayfanın kenarından kenarına zeminidir: `PageScroll.None` ile kendisi kayan bir içeriğin üstündeki başlık ve header, ve yapışkan bir header. Aksi halde sayfanın zemini.

- **Üst kısım.** `header` başlığın altında, içeriğin üstünde durur ve onlarla kayar: sayfanın ne için olduğunu söyleyen bir satır, bir uyarı. `stickyHeader` bar'ın altında durur ve orada kalır: sekmeler, bir arama, süzgeçler. Kaydırılmış sayfanın çizgisi o zaman yapışan üst kısmın altındadır.

- **Eylemler.** `actions` yere göre dizilir: geniş bir sayfada her biri etiketli bir düğme, birincil olan dolu; Compact bir sayfada her biri ikonu, etiketi tooltip'te ve ekran okuyucu için. Yeri olmayan, Compact sayfada ikonu da olmayan, verildiği sırayla bir "…" düğmesinin arkasındaki menüdedir. `onAction` basılanın anahtarını alır. `trailing` her zaman onların ardında durur: uygulamanın kendi düğmeleri, bir hesap.

- **Kaydırma.** `PageScroll.Page` ile başlık, üst satırı, üst kısım ve içerik birlikte kayar. `PageScroll.None` ile içerik bar'ın altındaki yeri doldurur ve kendisi kayar, bir tablo ya da bir harita; bırakacağı payı `contentPadding` olarak alır. Bar'ın çizgisi ve büyük başlık onun kaymasını izler. Bir listenin sayfası bir `PantrixLazyPageScaffold`'dur.

- **Genişlik.** Varsayılan `PageWidth.Full` ile sayfanın gösterdiği, geniş bir pencerede de sayfanın genişliğini alır. `PageWidth.Content` ile temanın içerik genişliğinden, `PantrixTheme.layout.maxContentWidth`'ten geniş olmaz ve başta, başlığın altında durur: okunan bir sayfa. `PageWidth.Centered` ile aynı genişliktedir, başlığıyla birlikte sayfanın ortasında: bir başlangıç ekranı. Tasarımı kendi genişliğinde bir sütun çizen bir sayfa, bir formunki gibi, onu temanınkinin yerine stilin `maxContentWidth`'i olarak verir.

- **Pay.** Sayfa `padding`'in söylediğinden uzak durur, verilmezse çevreleyen `PantrixScaffold`'unkinden: bar'larından ve pencerenin paylarından, üstte bar'ın, altta bir bar'ın yerinden. Yanlarında temanın pencerenin sınıfıyla büyüyen sayfa kenar boşluğunu, içeriğinin üstünde ve altında stilin payını bırakır. Tuttuklarına scaffold'un payından hiçbir şey geçirmez: içindeki bir sayfa o payı bir daha bırakmaz.

- **Klavye ve odak.** Sayfa klavyenin üstünde biter; alta yakın odak alan bir alan alttaki bir bar'ın arkasına değil, üstüne getirilir. Klavye açılırken sayfa sıçramaz.

- **Pencerenin başlığı.** Sayfa gösterildiği sürece pencereye kendi adını verir: web'de tarayıcının sekmesine, masaüstünde başlık çubuğuna (`PantrixWindowTitle`). Bir uygulama kendi adını `LocalPantrixWindowTitleFormat` ile ardına yazar. Başka bir sayfanın içeriğindeki bir sayfa, bir sayfanın örneği gibi, pencerenin başlığını içinde durduğu sayfaya bırakır.

- **Ekran okuyucu.** Başlık sayfanın başlığıdır ve sayfa görünüme girerken adıdır; Android'de TalkBack onu söyler. Compose bir bölmenin adını VoiceOver'a söylemez.

- **Gösterildi bildirimi.** `tagKey`'i olan bir sayfa her kompozisyona girişinde temanın analitiğine bir `show` olayı bildirir: bir uygulama ekranlarının görüntülenmesini onunla sayar. Android'de yeniden kurulan bir activity, cihaz döndüğünde olduğu gibi, kompozisyona yeniden girer. Başlık olayda hiç yoktur.

- **Otomasyon.** Sayfa `PageScaffold_<tagKey>`, bar'ı `TopBar_<tagKey>`, bir eylem `PageScaffold_<tagKey>.Action_<key>` ve "…" düğmesi `PageScaffold_<tagKey>.More_actions` etiketini taşır; menüsü `Menu_<tagKey>_actions`'dır. Uygulamanın sayfaya koyduğu, üst satırı, üst kısmı, yapışan üst kısmı, içeriği ve `trailing`, `TestScope(tagKey)` içindedir: orada `save` etiketli bir düğme `orders.Button_save`'dir ve bildirdiği olay `orders` ekranındadır. Bir sayfa yerini ötekine bırakırken, bir geri hareketi tutulurken de, iki sayfa birlikte durur: ikisinin de gösterdiği bir düğme, her sayfanın `trailing`'indeki gibi, her sayfanın kendi `tagKey`'i yoksa iki kez etiketlenir.

- **Okuma yönü.** Sayfa baştan dizilir: dil sağdan sola okunuyorsa sağdan.

Sayfa kendisine verilen yeri alır; o yer iki yönde de sınırlı olmalıdır: bir scaffold'un içeriği ya da `Modifier.fillMaxSize()`.

Parametreler:

- `title: String`: sayfanın adı: bar'ında ya da başlığında, ekran okuyucu için adı ve pencereninki.
- `modifier: Modifier`: sayfanın modifier'ı.
- `subtitle: String?`: başlığın altında bir satır, bir sayı ya da bir durum; yoksa null.
- `onBack: (() -> Unit)?`: sayfanın geri döndüğü yer, bar'ının geri düğmesi olarak; dönülecek bir yer yoksa null. Sistemin geri hareketini, bir el hareketini ya da bir tuşu uygulamanın gezinmesi dinler.
- `actions: List<PageAction>`: sayfanın yapabildikleri, en çok kullanılan başta: yere göre dizilir, geri kalanı bir menüdedir. Her birinin aralarında kendine ait bir anahtarı vardır.
- `onAction: (key: String) -> Unit`: basılan eylemin anahtarını alır.
- `trailing: (@Composable RowScope.() -> Unit)?`: eylemlerin ardında her zaman duran, bir satırda: uygulamanın kendi düğmeleri.
- `header: (@Composable () -> Unit)?`: başlığın altında, içeriğin üstünde duran ve onlarla kayan.
- `stickyHeader: (@Composable () -> Unit)?`: bar'ın altında duran ve sayfa kayarken orada kalan.
- `titlePlacement: PageTitlePlacement`: başlığın her genişlikte bar'da mı, geniş bir sayfanın içeriğinde mi, yoksa her genişlikte içerikte mi olduğu.
- `largeTitle: Boolean`: bar'ın başlığının altında büyük yazılmış durup durmadığı ve sayfa kaydıkça bar'a çıkıp çıkmadığı.
- `width: PageWidth`: Sayfanın gösterdiğinin ne kadar geniş olduğu: sayfanınki ya da başta veya ortada içerik genişliği; stil bir `maxContentWidth` veriyorsa onunki, vermiyorsa temanınki.
- `scroll: PageScroll`: sayfanın mı kaydığı, yoksa içeriğinin mi kendisi kaydığı.
- `padding: PaddingValues`: sayfanın kenarlarında uzak durduğu: verilmezse çevreleyen scaffold'un payı.
- `style: PageScaffoldStyle?`: sayfanın geometrisi, temanınkinin üstünde.
- `titleStyle: TextStyle?`: başlığın, sayfanın içeriğinde bir başlık olduğu yerdeki yazısı, ya da temanın headline'ı için null: bir açılış ekranının büyük başlığı. Bar'daki başlık bar'ın yazısında kalır.
- `subtitleStyle: TextStyle?`: o başlığın altındaki satırın yazısı, ya da temanın body'si için null. Bu kendi rengini vermedikçe satır temanın ikincil metninin rengindedir.
- `overline: (@Composable () -> Unit)?`: başlık sayfanın içeriğinde bir başlıkken onun üstünde duran, başlık bar'dayken içeriğin başında olan: sayfanın açıldığı yere dönen yol, bir ekmek kırıntısı gibi.
- `heading: (@Composable () -> Unit)?`: başlık sayfanın içeriğinde bir başlıkken başlığın ve alt başlığın yerinde duran, ya da onlar için null: sayfanın kendi çizdiği bir başlık. Başlık bar'dayken çizilmez.
- `colors: PageScaffoldColors?`: sayfanın kendi renkleri ya da temanınkiler için null: sabit duran bir başın zemini.
- `tagKey: String?`: sayfanın otomasyon anahtarı, her dilde aynı: sayfanın ve parçalarının etiketlendiği, tuttuklarının TestScope'u ve `show` olayının ait olduğu sayfa.
- `content: @Composable PageScaffoldScope.() -> Unit`: sayfanın gösterdiği, bir sütunda; `PageScroll.None` ile bırakacağı payı `PageScaffoldScope.contentPadding` olarak alır.

### PantrixLazyPageScaffold

`import com.pantrixui.components.container.page.PantrixLazyPageScaffold`, `com.pantrixui:components` içinden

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

İçeriği bir liste olan bir `PantrixPageScaffold`: satırları göründükçe kurulur, başlığı ve üst kısmı listenin ilk satırlarıdır ve onunla birlikte kayar. Gerisi sayfanındır: bar, eylemler, yapışkan üst kısım, bıraktığı pay, klavye, pencerenin başlığı, olay ve etiketler. Odağı alan bir satır, listenin payını, `LazyPageScope.contentPadding`'i, `Modifier.scrollPadding` ile söylüyorsa alttaki bir bar'ın üstünde gösterilir: sayfanın kendi satırları söyler.

Parametreler:

- `title: String`: sayfanın adı: bar'ında ya da başlığında, ekran okuyucu için adı ve pencereninki.
- `modifier: Modifier`: sayfanın modifier'ı.
- `subtitle: String?`: başlığın altında bir satır, bir sayı ya da bir durum; yoksa null.
- `onBack: (() -> Unit)?`: sayfanın geri döndüğü yer, bar'ının geri düğmesi olarak; dönülecek bir yer yoksa null.
- `actions: List<PageAction>`: sayfanın yapabildikleri, en çok kullanılan başta: yere göre dizilir, geri kalanı bir menüdedir.
- `onAction: (key: String) -> Unit`: basılan eylemin anahtarını alır.
- `trailing: (@Composable RowScope.() -> Unit)?`: eylemlerin ardında her zaman duran, bir satırda: uygulamanın kendi düğmeleri.
- `header: (@Composable () -> Unit)?`: başlığın altında listenin ilk satırı olarak duran ve onunla kayan.
- `stickyHeader: (@Composable () -> Unit)?`: bar'ın altında duran ve liste kayarken orada kalan.
- `titlePlacement: PageTitlePlacement`: başlığın her genişlikte bar'da mı, geniş bir sayfanın içeriğinde mi, yoksa her genişlikte içerikte mi olduğu.
- `largeTitle: Boolean`: bar'ın başlığının altında büyük yazılmış durup durmadığı ve liste kaydıkça bar'a çıkıp çıkmadığı.
- `width: PageWidth`: Satırların ne kadar geniş olduğu: sayfanınki ya da baştan veya ortada içerik genişliği; stil bir `maxContentWidth` veriyorsa onunki, vermiyorsa temanınki. Liste her iki durumda da sayfanın bütün genişliğinde kayar.
- `state: LazyListState`: listenin kayması: `rememberLazyListState` ile tutulur, listenin nerede olduğu ondan okunur.
- `verticalArrangement: Arrangement.Vertical`: satırların liste boyunca nasıl durduğu: verilmezse alt alta.
- `padding: PaddingValues`: sayfanın kenarlarında uzak durduğu: verilmezse çevreleyen scaffold'un payı.
- `style: PageScaffoldStyle?`: sayfanın geometrisi, temanınkinin üstünde.
- `titleStyle: TextStyle?`: başlığın, sayfanın içeriğinde bir başlık olduğu yerdeki yazısı, ya da temanın headline'ı için null: bir açılış ekranının büyük başlığı. Bar'daki başlık bar'ın yazısında kalır.
- `subtitleStyle: TextStyle?`: o başlığın altındaki satırın yazısı, ya da temanın body'si için null. Bu kendi rengini vermedikçe satır temanın ikincil metninin rengindedir.
- `overline: (@Composable () -> Unit)?`: başlık listede bir başlıkken onun üstünde duran, başlık bar'dayken listenin ilk satırı olan.
- `heading: (@Composable () -> Unit)?`: başlık listede bir başlıkken başlığın ve alt başlığın yerinde duran, ya da onlar için null; `PantrixPageScaffold`'unki gibi.
- `colors: PageScaffoldColors?`: sayfanın kendi renkleri ya da temanınkiler için null; `PantrixPageScaffold`'unki gibi.
- `tagKey: String?`: sayfanın otomasyon anahtarı, `PantrixPageScaffold`'unki gibi.
- `content: LazyPageScope.() -> Unit`: listenin satırları, bir `LazyColumn`'unkiler gibi; listenin uçlarında bıraktığı pay verilir: her satır onu, satırlardan önce okunarak, `Modifier.scrollPadding` ile söyler (`LazyPageScope.contentPadding`).

### PageAction

`import com.pantrixui.components.container.page.PageAction`, `com.pantrixui:components` içinden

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

Bir sayfanın yapabildiği, başında gösterilen bir şey: dışa aktarmak, süzmek, yeni bir sipariş.

Sayfa eylemlerini yerine göre dizer. Geniş bir sayfada her biri `label`'ı yazan bir düğmedir, `primary` olan dolu; dar bir sayfada her biri `icon`'udur, etiketi ekran okuyucunun ve tooltip'in söylediğidir. Yeri olmayan, dar sayfada ikonu da olmayan, bir "…" düğmesinin arkasındaki menüdedir, eylemlerin verildiği sırayla: ilk verilen en son katlanır.

Parametreler:

- `key: String`: Eyleme basılınca sayfanın `onAction`'ının bildirdiği. Her dilde aynıdır; aynı eylemin anahtarı nerede gösterilirse gösterilsin aynıdır.
- `label: String`: Eylemin adı: düğmenin metni ve ekran okuyucu için adı.
- `icon: ImageVector?`: Yalnızca ikonuna yer olan yerde eylemin yerini tutan, menüde etiketinin önünde duran; hep yazıyla gösterilen bir eylem için null, o eylem dar sayfada menüdedir.
- `primary: Boolean`: Sayfanın asıl bunun için olup olmadığı: geniş sayfada dolu bir düğme. Bir sayfanın en çok bir eylemi birincildir.
- `enabled: Boolean`: Eyleme şimdi basılıp basılamayacağı. Basılamayan, devre dışı metnin rengiyle çizilir.
- `destructive: Boolean`: Eylemin geri alınamayacak bir şeyi silip silmediği ya da bozup bozmadığı: tehlike rengiyle çizilir.
- `tagKey: String?`: Eylemin otomasyon anahtarı, her dilde aynı, `key`'den başka olacaksa: eylem `Action_<tagKey>`'dir, anahtarı olan bir sayfanın etiketinin içinde, `PageScaffold_orders.Action_export` gibi.

### PageTitlePlacement

`import com.pantrixui.components.container.page.PageTitlePlacement`, `com.pantrixui:components` içinden

```kotlin
enum class PageTitlePlacement
```

Bir `PantrixPageScaffold`'un başlığını, alt başlığını ve eylemlerini yazdığı yer.

Değerleri:

- `Bar`: Sayfanın üst bar'ında, genişliği ne olursa olsun.
- `Adaptive`: Sayfa Expanded'dan darken üst bar'da; Expanded'dan itibaren içeriğinin başında büyük yazılmış bir başlık olarak, bar olmadan: bir uygulamanın yönetim sayfasının masaüstünde okunduğu gibi.
- `Content`: Her genişlikte içeriğinin başında bir başlık olarak, sayfanın kendi barı olmadan: uygulamanın adını ve belgelerinin sekmelerini taşıyan kendi barını çizen bir kabuğun içindeki sayfa; orada ikinci bir bar birincinin altında dururdu.

### PageWidth

`import com.pantrixui.components.container.page.PageWidth`, `com.pantrixui:components` içinden

```kotlin
enum class PageWidth
```

Bir `PantrixPageScaffold`'un içeriğinin genişliği.

Değerleri:

- `Content`: Baştan, en çok içerik genişliği: sayfa stilinin `maxContentWidth`'i, yoksa temanınki, `PantrixTheme.layout.maxContentWidth`. Okunan bir sayfa; çünkü geniş bir pencerenin tamamı boyunca uzanan bir satır okunmaz.
- `Full`: Sayfa kadar geniş, varsayılan: kartların sayfası, bir tablo ya da bir pano olan bütün yeri kullanır.
- `Centered`: `Content` gibi en çok içerik genişliği, ama başlığıyla birlikte sayfanın ortasında: bir başlangıç ekranı, sütunu temanın sayfalarından dar bir form ya da geniş bir pencerede okunan, tek sütunu gözün olduğu yerde duran bir sayfa. Sayfanın kendi barı bütün sayfa boyunca kalır.

### PageScroll

`import com.pantrixui.components.container.page.PageScroll`, `com.pantrixui:components` içinden

```kotlin
enum class PageScroll
```

Bir `PantrixPageScaffold`'da kayan.

Değerleri:

- `Page`: Sayfa: başlığı, üst kısmı ve içeriği bar'ın altında birlikte kayar.
- `None`: Sayfanın kendisinden hiçbir şey: içerik bar'ın altındaki yeri doldurur ve kendisi kayar, bir tablo, bir harita ya da sayfanın tutmadığı bir liste; bırakacağı payı `PageScaffoldScope.contentPadding` ile alır.

### PageScaffoldScope

`import com.pantrixui.components.container.page.PageScaffoldScope`, `com.pantrixui:components` içinden

```kotlin
interface PageScaffoldScope : ColumnScope
```

Bir `PantrixPageScaffold`'un içeriğine verilen: içinde dizileceği bir sütun ve bırakacağı pay.

Üyeleri:

- `contentPadding: PaddingValues`: İçeriğin kendisinin bıraktığı pay: sayfa kayıyorsa sıfır, çünkü payı o zaman sayfa bırakır. `PageScroll.None` ile yanlarda sayfanın kenar boşlukları, üstte ve altta sayfanın payı ve alttaki bir bar'ın payıdır; bir liste son satırlarını kendi `contentPadding`'iyle bunun dışına kaydırır.

### LazyPageScope

`import com.pantrixui.components.container.page.LazyPageScope`, `com.pantrixui:components` içinden

```kotlin
interface LazyPageScope : LazyListScope
```

Bir `PantrixLazyPageScaffold`'un içeriğine verilen: satırlarını ekleyeceği liste ve listenin uçlarında bıraktığı pay.

Üyeleri:

- `contentPadding: PaddingValues`: Listenin uçlarında bıraktığı pay: sayfanın yanlardaki kenar boşlukları, üstte ve altta bıraktığı yer, ve listenin altından kaydığı, alttaki bir bar'ın yeri. Bir liste odağı alan satırı kendi kenarından öteye getirmez, ve o kenar o bar'ın arkasındadır: her satır listenin bıraktığını `Modifier.scrollPadding` ile söyler ve bar'ın üstünde gösterilir. Bir satırın kendi kapsamı bu kapsamınkini okuyamaz (bir listenin kapsamları bir DSL'inkidir): satırlardan önce okunur, `val shown = Modifier.scrollPadding(contentPadding)`, ve her birine verilir, `items(orders) { OrderRow(it, shown) }`.

### PageScaffoldStyle

`import com.pantrixui.components.container.page.PageScaffoldStyle`, `com.pantrixui:components` içinden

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

`PantrixPageScaffold`'un geometrisi: sayfanın tuttuklarının çevresindeki ve parçalarının arasındaki yer.

Sayfanın yanlarındaki yer, `horizontalPadding` bir tane vermedikçe temanın sayfa kenar boşluğudur, `PantrixTheme.layout.margin`; pencerenin sınıfıyla büyür. Bar'ın başlığı içeriğin başladığı yerden, o boşluktan başlar. Yerler yoğunluğu izler. Sayfanın renkleri temanındır: zemini ve bar'ın yüzeyi.

Parametreler:

- `horizontalPadding: Dp`: Sayfanın yanlarıyla tuttukları arasındaki yer, scaffold'un payından sonra: verilmezse belirsizdir, yani temanın sayfa kenar boşluğudur.
- `verticalPadding: Dp`: Sayfanın tuttuklarının üstündeki ve altındaki yer: Android'de ve iOS'ta 16dp, masaüstünde ve web'de 24dp.
- `sectionGap: Dp`: Sayfanın başlığı, üst kısmı ve içeriği arasındaki yer: Android'de ve iOS'ta 16dp, masaüstünde ve web'de 24dp.
- `actionGap: Dp`: Sayfanın iki eylemi arasındaki ve eylemlerle yanlarındaki arasındaki yer: 8dp.
- `topBar: TopBarStyle?`: Sayfanın bar'ının kendi geometrisi, temanınkinin üstünde. Bu bir yer vermedikçe bar'ın başlığı `horizontalPadding`'den başlar.
- `headingGap: Dp`: Sayfanın içeriğindeki bir başlığın başlığıyla altındaki satır arasındaki boşluk: belirtilmezse hiç.
- `subtitleMaxWidth: Dp`: O başlığın altındaki satırın en çok ne kadar geniş olduğu, oradaki bir cümle geniş bir pencerede bir bakışta okunsun diye: belirtilmezse başlık kadar geniş.
- `headingActionsAlignment: Alignment.Vertical?`: O başlıktan sonraki eylemlerin satırlarına göre nerede durduğu: belirsizse ortalarında; `Alignment.Bottom` onları başlığın altındaki satırın hizasına indirir, bir sayfanın düğmesini son satırıyla hizalayan bir tasarımın çizdiği gibi.
- `maxContentWidth: Dp`: `PageWidth.Content` ya da `PageWidth.Centered` bir sayfanın gösterdiğinin en çok ne kadar geniş olduğu: belirtilmezse temanın içerik genişliği, `PantrixTheme.layout.maxContentWidth`. Tasarımı kendi genişliğinde tek bir sütun çizen bir sayfa, temanın sayfalarından dar bir formunki gibi, onu burada verir; oda daha darsa sayfanın kenar payları onun çevresinde kalır.

### PageScaffoldColors

`import com.pantrixui.components.container.page.PageScaffoldColors`, `com.pantrixui:components` içinden

```kotlin
data class PageScaffoldColors(
    public val head: Color = Color.Unspecified
)
```

`PantrixPageScaffold`'un ve `PantrixLazyPageScaffold`'un renkleri: bir sayfanın kendi zemininde çizdiği. Verilmeyen bir renk sayfanınkini korur.

Parametreler:

- `head: Color`: Barı olmayan bir sayfanın üstünde duranın, sayfanın kenarından kenarına zemini: kendisi kayan içeriğin üstündeki başlığı ve header'ı, ve yapışkan header'ı. Verilmezse sayfanınki, temanın `background`'u: kartların `surface`'ındaki bir baş, bir kaydı sekmeleriyle başlatan bir sayfanınki gibi, altındaki zeminden ayrılır.

### LocalPantrixScaffoldPadding

`import com.pantrixui.components.container.scaffold.LocalPantrixScaffoldPadding`, `com.pantrixui:components` içinden

```kotlin
val LocalPantrixScaffoldPadding: ProvidableCompositionLocal<PaddingValues>
```

Çevreleyen `PantrixScaffold`'un içeriğine verdiği pay, `content`'ine verildiği gibi: bir ekranı bar'lardan ve paylardan uzak tutan. Scaffold'un derinindeki bir ekran, aralarında bir `PantrixPageScaffold`, onu kendisine aşağı taşınmasını beklemeden burada okur. Bir scaffold'un dışında sıfırdır.

### PantrixWindowTitle

`import com.pantrixui.foundation.platform.PantrixWindowTitle`, `com.pantrixui:foundation` içinden

```kotlin
@Composable
fun PantrixWindowTitle(title: String)
```

Pencereye, o ekran kompozisyonda kaldıkça, içinde gösterilen ekranın adını verir: web'de tarayıcı sekmesinin başlığı, masaüstünde başlık çubuğununki. Tek pencereli, çok ekranlı bir uygulama yoksa ne gösterilirse gösterilsin açıldığı adı taşır: tarayıcının her sekmesi uygulamanın adını söyler, geçmişinin her girdisi de.

```kotlin
PantrixWindowTitle(stringResource(Res.string.orders))
```

- **Nasıl yazılır.** `LocalPantrixWindowTitleFormat` `title`'ı pencereninki olarak yazar: bir uygulama onu bir kez, kökünde verir ve kendi adını her ekranınkinin ardına koyar, `Siparişler · Yönetim`.

- **Aynı anda birkaç.** Biri ötekinin üstüne kayarken iki ekran kompozisyonda birliktedir, yan yana bir liste ve ayrıntısı da: pencereye en son gelen ad verir. O çıkınca ondan öncesi yine ad verir; hiçbiri kalmayınca pencerenin kendi başlığı geri gelir, web'de sayfanın `<title>`'ı, masaüstünde `Window`'una verilen.

- **Android ve iOS.** İkisi de kullanıcısına bir pencere başlığı göstermez: orada bir şey yapmaz.

Tamamı [Pencere Başlığı Rehberi](https://develappsancho.github.io/pantrix-ui-cmp-package/tr/guides/window-title.md)'dedir; bu kütüphane olmadan aynısı da oradadır.

Parametreler:

- `title: String`: ekranın adı, kendi başlığının söylediği gibi: `Siparişler`.

### PantrixWindowTitleFormat

`import com.pantrixui.foundation.platform.PantrixWindowTitleFormat`, `com.pantrixui:foundation` içinden

```kotlin
fun interface PantrixWindowTitleFormat
```

Bir ekranın başlığının penceresininki olarak nasıl yazıldığı: `PantrixWindowTitleFormat { "$it · Admin" }` uygulamanın adını ardına koyar. Bir uygulama onu `LocalPantrixWindowTitleFormat` ile verir.

Üyeleri:

- `fun format(title: String): String`: Adı `title` olan bir ekran için pencerenin başlığı.

Tipin kendisinde:

- `PantrixWindowTitleFormat.Plain: PantrixWindowTitleFormat`: Ekranın başlığı olduğu gibi: bir uygulama başka bir biçim vermedikçe pencerenin adı.

### LocalPantrixWindowTitleFormat

`import com.pantrixui.foundation.platform.LocalPantrixWindowTitleFormat`, `com.pantrixui:foundation` içinden

```kotlin
val LocalPantrixWindowTitleFormat: ProvidableCompositionLocal<PantrixWindowTitleFormat>
```

`PantrixWindowTitle`'ın bir ekranın başlığını penceresininki olarak nasıl yazdığı: verilmezse `PantrixWindowTitleFormat.Plain`.
