English: [RELEASE_NOTES.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/1.0.0/RELEASE_NOTES.md)

Pantrix UI 1.0.0, 2026-12-23 tarihinde çıktı. `3a3cef7b1eec` commit'inden, Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derlendi.

1.0.0, Pantrix UI'ın ilk kararlı sürümüdür: Android, iOS, masaüstü ve web için, içinde Material olmadan Compose Foundation üstüne kurulu 108 bileşen. Bundan sonra 1.x'in bir sürümüyle derlenen bir uygulama, sonraki her sürümle olduğu gibi derlenir ([CONTRIBUTING.tr.md](./CONTRIBUTING.tr.md#uyumluluk)). Bu yüzden API'de değişecek ne kaldıysa burada, tek seferde değişir: bir dil paketinin sözcükleri, grafiklerin yığılması, yönü ve adları, her grafikte tek bir parametre sırası, sekmelerle gezinme için tek bir rozet; kullanımdan kaldırılmış ya da gizli olanlar da gider. Her biri aşağıda, yerine geçenle birlikte **Kırıcı** diye işaretlidir; 0.4.0'dan gelen bir uygulama yalnızca orada adı geçen çağrıları değiştirir. Gezinme bar'ının ve şeridinin hangi etiketleri yazacağını, şeride bir alt bölüm ve bir hizalama, sekmeye yuvalar, iki parmakla taşınan bir graf ve bir grafiğin etiketlerinin yazılma sırasını getirir; oklar gezinmede dolaşır ve yoğun grafikler birkaç kat hızlı çizilir.

## Paketler

| Paket | Önceki sürüme göre (v0.4.0) | Public API | JVM jar'ı |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 41 dosya, 7 commit | 1.895 bildirim: 266 eklendi, 3 değişti, 227 kaldırıldı | 946,9 KB, 20,3 KB arttı |
| `com.pantrixui:components` | 465 dosya, 8 commit | 4.844 bildirim: 106 eklendi, 37 değişti, 113 kaldırıldı | 8,7 MB, 243,7 KB arttı |
| `com.pantrixui:detekt-rules` | 13 dosya, 3 commit | izlenmiyor | 102,6 KB, 4,9 KB arttı |
| `com.pantrixui:mcp` | 11 dosya, 2 commit | izlenmiyor | 6,7 MB, 67,1 KB arttı |
| `com.pantrixui:annotations` | yok | 13 bildirim, değişmedi | 3,8 KB, değişmedi |
| `com.pantrixui:material3` | 1 dosya, 1 commit | 21 bildirim, değişmedi | 22,8 KB, değişmedi |
| `com.pantrixui:testing` | yok | 91 bildirim, değişmedi | 50,0 KB, değişmedi |

Yalnızca JVM'e derlenen bir modülün ABI dökümü yoktur; bu yüzden public API'si sayılmaz.

## Paketleri almak

Paketler GitHub Packages'tadır, dağıtıldıkları depoda: <https://github.com/develappsancho/pantrix-ui-cmp-package>. GitHub onları okumak için orada da bir token ister: paket okuyabilen (`read:packages`) klasik bir kişisel erişim token'ı, `~/.gradle/gradle.properties`'te `GitHubPackagesUsername` ve `GitHubPackagesPassword` özellikleriyle. Kullanan projenin `settings.gradle.kts`'i:

```kotlin
dependencyResolutionManagement {
    repositories {
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/develappsancho/pantrix-ui-cmp-package")
            credentials(PasswordCredentials::class)
        }
        google()
        mavenCentral()
    }
}
```

Kütüphanenin kendi deposundan derlenince `./gradlew clean publishToMavenLocal` onları yerel Maven deposuna koyar; proje o zaman GitHub Packages'ın yerine onu anar:

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenLocal()
        google()
        mavenCentral()
    }
}
```

Bir modülün bağımlılığı da:

```kotlin
dependencies {
    implementation("com.pantrixui:components:1.0.0")
}
```

## Kodlama asistanları için

Kütüphanenin kaynaklarından yazılan, kodlama asistanları için belgeler her sürümle ve onun sürümünde gelir: onlardan cevap veren MCP sunucusu, `pantrix-ui` skill'i ve `llms.txt`.

| Ne | Nasıl verilir |
| :--- | :--- |
| MCP sunucusu, bu sürüme ekli `mcp-1.0.0-all.jar`, yerel yayından sonra `~/.m2/repository/com/pantrixui/mcp/1.0.0/` içinde de; JDK 17 ve üstünde çalışır | `claude mcp add pantrix-ui -- java -jar <yol>/mcp-1.0.0-all.jar` ya da bir istemcinin `mcpServers` alanında aynı komut |
| Pantrix UI'ın sitesinin <https://pantrixui.com/mcp> adresinde sunduğu MCP sunucusu; sitenin derlendiği sürümde | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp` ya da bir istemcinin `mcpServers` alanında `"type": "http"` ve `"url"` |
| `pantrix-ui` skill'i, bu sürüme ekli `pantrix-ui-skill-1.0.0.zip` | Bir uygulamanın deposunda `.claude/skills/` içine açılır; ekip onu git'ten alır |
| Claude Code'un `pantrix-ui` eklentisi; skill'i ve sitedeki sunucuyu getirir | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, ardından `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` ve götürdüğü belgeler, web demosunun yanında | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>; ne skill ne MCP okuyan bir asistan için |

## Foundation

`com.pantrixui:foundation`

### Eklenenler

*   `ShapeRole.ExtraLarge`: bir bileşenin şeklinin, `PantrixShapes.xl` için bir adı olmayan adımı.
*   `PantrixStrings.minusSign`: bir paketin sıfırın altındaki bir niceliğin önüne yazdığı işaret, verilmedikçe `-`.
*   `PantrixIcons.Home`, `Bell` ve `Grid`; bulunulan hedef için dolu çizilen dokuz ikon, `HomeFilled`, `BellFilled`, `GridFilled`, `InboxFilled`, `StarFilled`, `FolderFilled`, `PersonFilled`, `CalendarFilled` ve `SettingsFilled`; ve bütün seti bir listede veren `PantrixIcons.all`.
*   `PantrixOpacity`: bileşenlerin bir rengin ne kadarını üstlerine ve altlarına serdiği, `Hover`, `Press`, `LineOnFill` ve üç pay daha; uygulamanın kendi kontrolü için.
*   `ComponentTokenOverrides` bir markanın açıp kapattıklarını (`flags`) ve verdiği süreleri (`millis`) de alıyor: `"switch.thumbAlwaysLight"`, `"tooltip.pointerRestMillis"`.
*   `PantrixTimePoint.parseDateMath`, UTC'den farkı yazılmayan bir anı ve yalnız bir günü de okuyor: `offsetAt`'in söylediği saatte, verilmedikçe cihazınkinde.
*   `PantrixStrings`'te `named`, `valueRange` ve `sentenceSeparator` var: bir grafiğin ekran okuyucuya söylediklerini birleştirdiği sözler.

### Değişenler

*   **Kırıcı:** Bir `PantrixStrings` paketi başka birinden yalnızca değişen sözcüklerle kuruluyor: `copy(close = "Schließen")` yerine `PantrixStrings.English.copy { close = "Schließen" }`. Kurucusu artık herkese açık değil. Sözcükler eskisi gibi okunuyor, `PantrixTheme.strings.close`, ve sonraki bir sürümde eklenen bir sözcük hiçbir paketi bozmuyor.

### Düzeltilenler

*   `PantrixStrings.Arabic` sıfırın altındaki bir niceliği, çevresindeki yazı ters yöne aksa da eksisini rakamlarının önünde tutan işaretle yazıyor: Unicode'un dil verisindeki gibi.
*   Android'in azaltılmış hareketi, yüksek karşıtlıklı metni ve renk düzeltmesi, kullanıcı uygulama çalışırken açıp kapattıkça izleniyor; bir kez okunuyordu.
*   `PantrixColors.contentColorFor`, dolgu olarak kullanılan `onSurface` için `textInverse` veriyor: onunla doldurulan bir yüzey üstünde okunan bir renkle yazıyor.
*   Tanılama, penceresinin boyutu yokken, başka bir sekmenin arkasında açılmış bir tarayıcı sekmesinde olduğu gibi, bir denetimi artık küçük dokunma hedefi diye bildirmiyor.
*   Tarayıcıda bir yazı tipinin dosyası, ondan kaç ağırlık çizilirse çizilsin, bir kez okunuyor ve ağırlıkları birlikte geliyor: yazı tipini beklemeyen bir uygulama birkaç kez değil, bir kez yeniden yerleşiyor.

### Public API

`com.pantrixui:foundation` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `ComponentTokenOverrides(…)`
- `PantrixStrings.copy(…)`
- `PantrixTimePoint.Companion.parseDateMath(…)`

`com.pantrixui:foundation` paketinden kaldırılan bildirimler; onları kullanan çağrı bozulur:

- `constructor(String, String, String, String, … 226 parameters) in PantrixStrings`
- `final fun component1(): String in PantrixStrings`
- `final fun component10(): String in PantrixStrings`
- `final fun component100(): String in PantrixStrings`
- `final fun component101(): List<String> in PantrixStrings`
- `final fun component102(): List<String> in PantrixStrings`
- `final fun component103(): List<String> in PantrixStrings`
- `final fun component104(): String in PantrixStrings`
- `final fun component105(): String in PantrixStrings`
- `final fun component106(): String in PantrixStrings`
- `final fun component107(): String in PantrixStrings`
- `final fun component108(): String in PantrixStrings`
- `final fun component109(): String in PantrixStrings`
- `final fun component11(): String in PantrixStrings`
- `final fun component110(): String in PantrixStrings`
- `final fun component111(): String in PantrixStrings`
- `final fun component112(): String in PantrixStrings`
- `final fun component113(): String in PantrixStrings`
- `final fun component114(): String in PantrixStrings`
- `final fun component115(): String in PantrixStrings`
- `final fun component116(): String in PantrixStrings`
- `final fun component117(): String in PantrixStrings`
- `final fun component118(): PantrixTimeWords in PantrixStrings`
- `final fun component119(): String in PantrixStrings`
- `final fun component12(): String in PantrixStrings`
- `final fun component120(): String in PantrixStrings`
- `final fun component121(): String in PantrixStrings`
- `final fun component122(): String in PantrixStrings`
- `final fun component123(): String in PantrixStrings`
- `final fun component124(): String in PantrixStrings`
- `final fun component125(): String in PantrixStrings`
- `final fun component126(): String in PantrixStrings`
- `final fun component127(): String in PantrixStrings`
- `final fun component128(): String in PantrixStrings`
- `final fun component129(): String in PantrixStrings`
- `final fun component13(): String in PantrixStrings`
- `final fun component130(): String in PantrixStrings`
- `final fun component131(): String in PantrixStrings`
- `final fun component132(): String in PantrixStrings`
- `final fun component133(): String in PantrixStrings`
- `final fun component134(): String in PantrixStrings`
- `final fun component135(): String in PantrixStrings`
- `final fun component136(): String in PantrixStrings`
- `final fun component137(): String in PantrixStrings`
- `final fun component138(): String in PantrixStrings`
- `final fun component139(): String in PantrixStrings`
- `final fun component14(): String in PantrixStrings`
- `final fun component140(): String in PantrixStrings`
- `final fun component141(): String in PantrixStrings`
- `final fun component142(): String in PantrixStrings`
- ve 177 tane daha

<details>
<summary>`com.pantrixui:foundation` paketine eklenen 266 bildirim</summary>

- `enum entry ExtraLarge in ShapeRole`
- `final class Words in PantrixStrings`
- `final fun com_pantrixui_foundation_l10n_PantrixStrings_Words$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_opacity_PantrixOpacity$stableprop_getter(): Int`
- `final fun flag(String): Boolean? in ComponentTokenOverrides`
- `final fun millis(String): Int? in ComponentTokenOverrides`
- `final fun named(String, String): String in PantrixStrings`
- `final fun valueRange(String, String): String in PantrixStrings`
- `final object PantrixOpacity`
- `final val Bell in PantrixIcons`
- `final val BellFilled in PantrixIcons`
- `final val CalendarFilled in PantrixIcons`
- `final val DisabledOnFill in PantrixOpacity`
- `final val FolderFilled in PantrixIcons`
- `final val Grid in PantrixIcons`
- `final val GridFilled in PantrixIcons`
- `final val Home in PantrixIcons`
- `final val HomeFilled in PantrixIcons`
- `final val Hover in PantrixOpacity`
- `final val InboxFilled in PantrixIcons`
- `final val LineOnFill in PantrixOpacity`
- `final val PersonFilled in PantrixIcons`
- `final val Press in PantrixOpacity`
- `final val QuietOnFill in PantrixOpacity`
- `final val SettingsFilled in PantrixIcons`
- `final val StarFilled in PantrixIcons`
- `final val SwitchOff in PantrixOpacity`
- `final val all in PantrixIcons`
- `final val com_pantrixui_foundation_l10n_PantrixStrings_Words$stableprop`
- `final val com_pantrixui_foundation_token_opacity_PantrixOpacity$stableprop`
- `final val flags in ComponentTokenOverrides`
- `final val millis in ComponentTokenOverrides`
- `final val minusSign in PantrixStrings`
- `final val namedTemplate in PantrixStrings`
- `final val sentenceSeparator in PantrixStrings`
- `final val valueRangeTemplate in PantrixStrings`
- `final var absoluteTime in PantrixStrings.Words`
- `final var am in PantrixStrings.Words`
- `final var apply in PantrixStrings.Words`
- `final var autoRefresh in PantrixStrings.Words`
- `final var back in PantrixStrings.Words`
- `final var billionsTemplate in PantrixStrings.Words`
- `final var breadcrumb in PantrixStrings.Words`
- `final var bytesTemplate in PantrixStrings.Words`
- `final var cancel in PantrixStrings.Words`
- `final var caretDown in PantrixStrings.Words`
- `final var caretLeft in PantrixStrings.Words`
- `final var caretRight in PantrixStrings.Words`
- `final var caretUp in PantrixStrings.Words`
- `final var characterCountTemplate in PantrixStrings.Words`
- ve 216 tane daha

</details>

## Bileşenler

`com.pantrixui:components`

### Eklenenler

*   `NavigationLabels`: `PantrixNavigationBar` ya da `PantrixNavigationRail`'in hangi hedeflerinin etiketini yazdığı: hepsi, yalnızca bulunulan hedef, ya da hiçbiri.
*   `PantrixNavigationRail` dibinde duran bir `footer` alıyor; `alignment` hedeflerini başlıkla alt yuvanın arasındaki yerin üstüne, ortasına ya da altına koyuyor.
*   Ok tuşları `PantrixNavigationBar`'da, `PantrixNavigationRail`'de, `PantrixSidebar`'da ve onun rayındaki bir bölümün açtığında odağı hedeften hedefe taşıyor, seçmeden.
*   `TabItem`, `SegmentOption` gibi, `leading` ve `trailing` yuvalarını alıyor: bir sekmenin etiketinin yanında bir söz ya da bir `PantrixTag`.
*   `PantrixTopBar`'ın `expandedTitleStyle`'ı: çöken bir bar'ın büyük başlığının yazıldığı stil.
*   Tek satırlık bir `PantrixText`, `overflow`'u `TextOverflow.MiddleEllipsis` ya da `TextOverflow.StartEllipsis` ise her platformda ortasından ve başından kesiliyor: Compose bunu yalnızca Android'de yapıyor.
*   `pantrixTextLinkStyles`: uygulamanın kendi metninin içindeki bir bağlantı için `PantrixLink`'in görünüşü.
*   `PopoverColors`, `DialogColors` ve `SheetColors`'ın `content`'i: içlerindekilerin yazıldığı renk.
*   `PantrixPopover`'ın `passesPresses`'i: dışına basmak onu kapatıyor ve bastığı şeye de ulaşıyor; tek basış bir popover'dan ötekine geçiyor.
*   `PantrixGraph`'ın `panning`'i: `GraphPanning.TwoFingers` ile grafiğe düşen tek parmak, içinde durduğu sayfayı kaydırıyor, grafiği iki parmak taşıyor.
*   `PantrixCodeBlock` ve `PantrixJsonView`'ın kopyalama düğmesinin adını bir ipucu söylüyor.
*   İmlecin olduğu yerde, `PantrixDataTable`'ın listesinin sıralandığı adların altında, adlar sığmadığı sürece bir kaydırma çubuğu duruyor.
*   `ChartDataLabels` bir `priority` alıyor: grafikte hepsine yer yoksa hangi değerlerin etiketinin önce yazılacağı; sırayla, en büyük ya da en son (`ChartDataLabelPriority`).
*   Bir grafikte ok tuşlarının gittiği yer ekran okuyucuya söyleniyor, yakından bakılan grafik de hangi kısmının göründüğünü söylüyor.

### Değişenler

*   **Kırıcı:** `PantrixBarChart` ve `PantrixAreaChart` yalnızca `stacking` ile yığılıyor: `stacked = true` yerine `ChartStacking.Normal`, paylar için `ChartStacking.Percent`, yığmamak için söylenmedikçe geçerli olan `null`.
*   **Kırıcı:** `PantrixBarChart`, `PantrixRangeChart` ve `PantrixWaterfallChart`, `PantrixChart`'ın aldığı `orientation`'ı alıyor: `horizontal = true` yerine `ChartOrientation.Horizontal`. `PantrixFunnelChart` Compose'unkini alıyor: `Orientation.Horizontal`.
*   **Kırıcı:** Bir `TabItem`'ın, `NavigationItem`'ın ve `SidebarItem`'ın rozeti artık `ItemBadge`: aynı alanlarla `TabBadge` ve `NavigationBadge`'in yerini alıyor.
*   **Kırıcı:** `PantrixScatterChart`'a balonları `sizes` anlatıyor: `sizeAxis`'in `ChartAxis`'i yerine `title`, `format` ve `max` alanlı bir `BubbleSizes`.
*   **Kırıcı:** `SankeyAlign.Start` ve `SankeyAlign.End`, sağdan sola okunan bir dilde yer değiştiren `Left` ve `Right`'ın yeni adları.
*   **Kırıcı:** Birkaç grafiğin aldığı şeyin adı artık tek bir grafiğin adı değil: `RadarGrid` yerine `RadialGrid`, `HeatmapScale` ve `HeatmapBand` yerine `chart.common`'daki `ChartColorScale` ve `ChartColorBand`, `DecimationAlgorithm` yerine `ChartDecimationAlgorithm`.
*   **Kırıcı:** Her grafik parametrelerini tek bir sırayla alıyor; iki ağaç da `trailing`'i ve `rowAction`'ı `style`'dan önce. Argümanlarını adıyla veren bir çağrı olduğu gibi kalıyor; `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart`, `PantrixPolarChart`, `PantrixHeatmap`, `PantrixTreemap`, `PantrixFunnelChart`, `PantrixSankeyChart`, `PantrixGanttChart`, `PantrixGauge`, `PantrixMeterGroup`, `PantrixStatusTracker` ya da `PantrixSparkline`'a sırayla verenler adlarını yazıyor.
*   **Kırıcı:** `PantrixDialog` ve `PantrixSheet`'te `title`, isteğe bağlı bir parametre gibi `modifier`'dan sonra geliyor.
*   **Kırıcı:** `PantrixNavigationBar`, `showLabels` yerine `labels` alıyor: `NavigationLabels.Always` ya da `NavigationLabels.Never`.
*   **Kırıcı:** `PantrixProgressCircle` ve `ProgressCircleStyle` artık spinner'ın yanında, `com.pantrixui.components.elements.progresscircle`'da; yalnızca import değişiyor.
*   **Kırıcı:** Bir `PantrixSidebar`'ın rayındaki ipuçları, satırları gibi sidebar'ın kendi etiketinin içinde etiketleniyor: aynı öğeli iki rayın paylaştığı `Tooltip_<öğenin anahtarı>` yerine `Sidebar_<tagKey>.Tooltip_<öğenin anahtarı>`.
*   `PantrixPopover`, `PantrixMenu` ve select'lerin, tarih ve saat alanlarının listeleri, yanında durdukları şey kaydırılıp görünmez olunca kapanmak istiyor; dışına basmak onları kapatıyorsa.
*   Bir `PantrixCard`, `PantrixDialog` ya da `PantrixPopover` içindeki, stili verilmeyen bir yazı temanın `label`'ı yerine `body`'siyle yazılıyor; `PantrixCardSkeleton`'ın satırları da o boyda. Bir yazıyı eski hâline kendi stili, bir kartın bütününü `ProvidePantrixTextStyle(PantrixTheme.typography.label)` getirir. O boydaki popover başlığı yarı kalın.
*   Bir `PantrixGraph`'ın kartları kendi yakınlaştırma düğmelerinin üstündeki yere sığdırılıyor ve altlarından çekilebiliyor; dokunmayla kullanılan platformda düğmeler daha sıkı duruyor.
*   `PantrixElasticDatePicker`'ın sözleri ekranı açık kaldıkça saati izliyor ("~ 15 dakika önce"); bir ucun paneli takvimine yeri olan yanda açılıyor, böylece sekmeden sekmeye yan değiştirmiyor.
*   Hiçbir rolün olmayan bir renkle doldurulan `PantrixCard`'ın içindekiler `textPrimary` ile yazılıyor, içindeki çizgi kartın kendi kenarı gibi çiziliyor.
*   `PantrixSidebar`'ın ikonu olmayan bir üst düzey satırı rayda ok yerine etiketinin ilk harfiyle duruyor.
*   Kod bloğunun, kod düzenleyicinin ve fark görünümünün renklerindeki `annotation`, verilmedikçe temanın danger rolü yerine `textSecondary`'si: danger aynı satırlarda bir hatayı işaretliyor.
*   `SheetStyle.margin`, dokununca sheet'i kapatan scrim şeridi, daha sıkı bir temada artık küçülmüyor: platformun dokunma hedefi kadar kalıyor.
*   `PantrixSkeletonText` en az bir satır istiyor ve hiç satır verilmeyince `IllegalArgumentException` atıyor: hiçbir şey çizmeyip yine de bir şeyin yüklendiğini söylüyordu.
*   `PantrixSankeyChart` her düğümü bağlı olduklarıyla aynı hizada tutuyor; bir kolonu geçip ileriye giden akış, kolonun düğümlerinin arkasından değil yanından geçiyor.
*   On binlerce yeri olan bir grafik çizgilerini, alanlarını, bantlarını, çubuklarını ve mumlarını birkaç kat hızlı çiziyor; yakından bakılan grafik kaydırılırken çizginin altındaki dolgu renklerini koruyor.

### Kaldırılanlar

*   **Kırıcı:** Değer üzerindeki metin alanlarının, 0.3.0'dan beri kullanımdan kalkmış olan `visualTransformation` alan hâlleri: tutulduğundan başka türlü gösterilen bir metin bir `TextFieldState` ve bir `outputTransformation`, bir parola `PantrixSecureTextField` alıyor.
*   **Kırıcı:** Ayırıcıların `DefaultThickness` ve `DefaultStartIndent`'i: bir ayırıcı söylenmedikçe `1.dp` kalınlığında ve girintisiz.
*   **Kırıcı:** Daha eski bir sürümle derlenmiş kod için tutulan gizli kurucular ve işlevler. Bir uygulama eskisi gibi derleniyor; Pantrix üzerine kurulu bir kütüphane, her sürümde olduğu gibi yeniden derleniyor.

### Düzeltilenler

*   `PantrixIconButton`'ın ikonundaki ve `PantrixSidebar`'ın raydaki satırındaki rozet bütün çiziliyor: düğmenin şekli, dışına taşan parçayı kesiyordu. Raya sığmayacak kadar uzun bir sayı da rayın kenarını aşmak yerine ikonun başına daha yakın duruyor.
*   `PantrixTimePicker`, seçim yokken aldığı ilk saatten ve ilk dakikadan başlıyor: `minTime` dokuzken, hiçbiri seçilemeyen, ondan önceki beş saatle açılıyordu. Bir saat alanının seçicisi de, şimdiki saat seçilemiyorsa, orada açılıyor.
*   Bir `PantrixElasticDatePicker`'ın miktar kutuları, hangi rakamlarla yazılırsa yazılsın, seçicinin geri kalanı gibi dilin kendi rakamlarıyla yazılıyor: Arapçada Batı rakamlarıyla açılıyorlardı.
*   Bir formun gönderilmesi, uygulamanın dokunarak kullanıldığı Android'de odak almayan ilk hatalı alanı da görünür yere getiriyor: `PantrixSelect` ve `PantrixCheckbox` orada odak almaz.
*   Enter, değer alan `PantrixTextField`, `PantrixFilledTextField` ve onların kendiliğinden boyutlanan türlerinde, alan tek satırlık olup `keyboardOptions` bir eylem adı vermeyince de `keyboardActions`'ı çalıştırıyor.
*   Adını `contentDescription`'dan alan bir `PantrixTextArea` TalkBack'in satır ve sayfa adımlarını koruyor.
*   Android'de klavyeyle açılan `PantrixSelect` ilk seçeneği yerine seçili olandan, açılır penceredeki `PantrixTimePicker` da saatten başlıyor.
*   Basılı tutulan ya da hızlı basılan bir ok tuşu `PantrixDataTable`'ı ve `PantrixCodeBlock`'u basıldığı kadar kaydırıyor.
*   `PantrixSheet`, kapanırken `edge`'i, `halfOpen`'ı ya da `fullScreen`'i değişse de en son gösterildiği kenardan ve boyda çıkıyor.
*   `PantrixSidebar`, raydaki bir bölüme basılmasını temanın analitiğine, sütunda olduğu gibi, `expand` ve `collapse` olarak bildiriyor.
*   Kenarı olmayan bitişik bir `PantrixButtonGroup`'un düğmeleri arasındaki çizgi, temanın zeminleri için olan kenar rengi yerine dolgularında yazılanın bir payı.
*   Seçim kabul etmeyen bir takvimde bir aralığın iki ucu aradaki günlerden ayrılıyor.
*   `PantrixImage`, çağıranın `modifier`'ını her bileşen gibi kendi etiketinin ve açıklamasının dışına koyuyor.
*   `PantrixCodeEditor` imlecin satırını ekranın dibinden bütünüyle yukarı getiriyor.
*   Tek satırlık bir metin alanı, klavye açılınca etiketi ve yardım metniyle bütün olarak görünür kalıyor: klavyenin üstünde yalnızca imlecin satırı tutuluyordu.
*   Android'de `PantrixCodeBlock`, `PantrixCodeEditor` ve `PantrixDiffView`'daki bir sekme, öteki platformlardaki gibi dört boşluk genişliğinde ve sekme olarak kopyalanıyor.
*   Telefona ya da tablete bağlanan bir fare `PantrixDataTable`'ın başlığının ucunu sürükleyebiliyor, kaydırma çubuklarını ve `PantrixCarousel`'in düğmelerini görüyor; Android'de bağlanan bir klavye bir tablonun, bir kod bloğunun ve bir farkın satırlarını kaydırıyor, ekran okuyucu da `PantrixCodeEditor`'ün tuşlarını duyuyor.
*   Temanın `background`'u üstündeki bir kartta `PantrixDivider`, `surface`'teki gibi temanın `divider`'ı.
*   Kendi dolgusu olan aranabilir bir `PantrixSelect`, boş arama alanının sözlerini seçeneklerinden soluk gösteriyor.
*   Kendi kabı verilen bir metin alanındaki düğmenin odak halkası alanın metin renginde çiziliyor.
*   `PantrixCodeBlock`, `PantrixJsonView` ya da `PantrixDiffView`'ın düğmesiyle, kopyaladığını hâlâ söylerken yapılan ikinci bir kopya ekran okuyucuya yeniden söyleniyor.
*   Sayıların ya da anların yatay grafiği, yanındaki sütuna orada yazılanın genişliğini veriyor.
*   Genişliği seçeneklerinden sorulan bir `PantrixSelect`, bir seçeneğin `leading`'ini ikon sayıyor.
*   `PantrixTreeView` ve `PantrixLazyTreeView`'ün ok tuşları ne kadar hızlı gelirse gelsin her biri bir adım atıyor: odak bir öncekini izlemeden basılan bir tuş, odağın ayrıldığı satırdan yürüyordu.
*   Kendiliğinden dönen bir `PantrixCarousel`, bir düğmesine tıklandıktan sonra fare gidince dönmeyi sürdürüyor: onu yalnızca klavyenin odağı bekletiyor.
*   Bir grafiğin ipucuna sığmayan uzun bir değer kesiliyor, serisinin adı yanında kalıyor.
*   iPhone Duo'nun dış ekranında bir `PantrixPageScaffold`'un `actions`'ı ve `trailing`'i sistemin dikey çubuğunda üst üste duruyor, boyuna sığmayanlar sayfanın menüsünde: yan yana dizilince ekranın dışına taşıyorlardı.
*   Dar bir `PantrixDataTable`'ın listesinde tek bir düğme olan bir kaydın bütün değerleri, kolonları düz yazıysa VoiceOver'a veriliyor: iOS'ta Compose bir düğmenin yalnızca ilk beş yazısını okuyor.
*   `PantrixKeycaps`'ın Apple sistemlerinde yazdığı işaretlerin hepsi, sistemin kendi yazı tipiyle, aynı kalınlıkta: `⇧` iOS'ta ve tarayıcıda inceydi. Bir kısayolun tuş kapakları aynı boyda.
*   `PantrixDiagnosticsInspector`'ın bulguları sheet'lerinin yanlarında boşluk bırakıyor; düğmesi iPhone Duo'nun dış ekranındaki sistemin dikey bar'ının dışında duruyor.
*   `PantrixDiffView` tarayıcıda uzun iki metni sayfanın iki karesi arasında azar azar karşılaştırıyor; karşılaştırma bitene kadar sayfayı tutuyordu.
*   Bir grafiğin, tarih alanının, takvimin, dosya bırakma bölgesinin, çoklu seçimin ve diff'in ekran okuyucuya söyledikleri dilin kendi işaretleriyle birleştiriliyor: Arapça kendi virgülüyle sıralıyor.
*   `PantrixPieChart`'ın dışındaki yazılar, değerler değişirken dilimlerle birlikte yeni yerlerine gidiyor, atlamıyor.
*   `PantrixScatterChart`'ın görünmeyen noktalarında ve `PantrixGanttChart`'ın görünmeyen görevlerinde ekran okuyucunun durağı yok.
*   Masaüstünde ve tarayıcıda `PantrixTreeView` ile `PantrixLazyTreeView`'ın bir satırına, takvimin bir gününe ve `PantrixToolbar`'ın bir düğmesine fareyle basmak odağı ona verir, oklar oradan sürer: önceden odağı yalnızca Tab'ın durduğu öğe alıyordu.
*   Bir basıştan sonra oklar ve bir kontrolde gezen öteki tuşlar, gittikleri yerde odak halkasını gösterir: `PantrixTreeView`, `PantrixJsonView`, `PantrixToolbar`, `PantrixTabs`, `PantrixRadioGroup`, `PantrixSegmentButton`, takvimler ve saat ile gezinmenin bar'ları, şeridi ve yan menüsü. Önceden halkayı yalnızca Tab geri getiriyordu.
*   Çizgi grafiğinin değer etiketleri, noktanın kendi çizgisinin geçmediği yanına yazılır; çizgi iki yandan da geçiyor ve yakında başka bir nokta duruyorsa yazılmaz.
*   Satırlarına göre alçak kalan bir `PantrixGanttChart`'ın adları birbirinin üstüne geleceği yerde yazılmaz; önce grupların adları kalır.
*   Dar bir sankey'in son iki sütununun adları aralarındaki yeri paylaşır, üst üste yazılmaz.
*   `PantrixFileDrop`, üstünde bir dosya sürüklenirken tanılamada okunması zor diye bildirilmez: o sırada görünmeyen eylemi ölçülüyordu.

### Public API

`com.pantrixui:components` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `ChartDataLabels(…)`
- `ChartDecimation(…)`
- `DialogColors(…)`
- `DialogColors.copy(…)`
- `NavigationItem(…)`
- `PantrixAreaChart(…)`
- `PantrixBarChart(…)`
- `PantrixDialog(…)`
- `PantrixFunnelChart(…)`
- `PantrixGanttChart(…)`
- `PantrixGauge(…)`
- `PantrixGraph(…)`
- `PantrixHeatmap(…)`
- `PantrixLazyTreeView(…)`
- `PantrixMeterGroup(…)`
- `PantrixNavigationBar(…)`
- `PantrixNavigationRail(…)`
- `PantrixPieChart(…)`
- `PantrixPolarChart(…)`
- `PantrixPopover(…)`
- `PantrixRadarChart(…)`
- `PantrixRangeChart(…)`
- `PantrixSankeyChart(…)`
- `PantrixScatterChart(…)`
- `PantrixSheet(…)`
- `PantrixSparkline(…)`
- `PantrixStatusTracker(…)`
- `PantrixTopBar(…)`
- `PantrixTreeView(…)`
- `PantrixTreemap(…)`
- `PantrixWaterfallChart(…)`
- `PopoverColors(…)`
- `PopoverColors.copy(…)`
- `SheetColors(…)`
- `SheetColors.copy(…)`
- `SidebarItem(…)`
- `TabItem(…)`

`com.pantrixui:components` paketinden kaldırılan bildirimler; onları kullanan çağrı bozulur:

- `constructor(#A, String, ImageVector?, Boolean, String?) in SegmentOption`
- `constructor(#A, String, ImageVector?, Boolean, String?) in SelectOption`
- `constructor(Boolean, Boolean, Function1<Double, String>?, Function3<List<ChartPoint>, Composer, Int, Unit>?) in ChartTooltip`
- `constructor(CodeTone, String?, String?) in CodeMark`
- `constructor(Color, Color, Color, Color, … 9 parameters) in JsonViewColors`
- `constructor(DiffKind, String?, String?, Int?, Int?, List<TextRange>, List<TextRange>) in DiffLine`
- `constructor(Double, Color, String) in HeatmapBand`
- `constructor(Double?, Double?, Int, Color, Color) in HeatmapScale`
- `constructor(Double?, Double?, Int, Color, Color, List<HeatmapBand>) in HeatmapScale`
- `constructor(Dp, Dp) in ProgressCircleStyle`
- `constructor(Dp, Dp, Dp, Dp, LinkUnderline?) in BreadcrumbStyle`
- `constructor(Dp, Dp, Dp, Dp, TopBarStyle?) in PageScaffoldStyle`
- `constructor(Dp, Dp, Dp, Dp, … 9 parameters) in TabsStyle`
- `constructor(ShapeSpec, Dp, Dp, Dp, Dp, Dp, Dp) in AlertStyle`
- `constructor(String, String, Dp, Float, … 13 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 14 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 15 parameters) in DataTableColumn`
- `constructor(String, String, List<TreeNode>, ImageVector?, String?, Boolean, Boolean, String?) in TreeNode`
- `constructor(String, String, String?, ImageVector?, … 10 parameters) in PantrixCommand`
- `constructor(String, String, String?, ImageVector?, … 9 parameters) in PantrixCommand`
- `constructor(String?, Int?, BadgeTone, BadgeColors?) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?) in TabBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `enum entry Circle in RadarGrid`
- `enum entry Left in SankeyAlign`
- `enum entry Lttb in DecimationAlgorithm`
- `enum entry MinMax in DecimationAlgorithm`
- `enum entry Polygon in RadarGrid`
- `enum entry Right in SankeyAlign`
- `final class HeatmapBand`
- `final class HeatmapScale`
- `final class NavigationBadge`
- `final class ProgressCircleStyle : PantrixStyle<ProgressCircleStyle>`
- `final class TabBadge`
- `final enum class DecimationAlgorithm : Enum<DecimationAlgorithm>`
- `final enum class RadarGrid : Enum<RadarGrid>`
- `final fun <#A2: Any?> text(String, String, Dp, Float, … 15 parameters): DataTableColumn<#A2> in DataTableColumn.Companion`
- `final fun <#A2: Any?> text(String, String, Dp, Float, … 16 parameters): DataTableColumn<#A2> in DataTableColumn.Companion`
- `final fun PantrixAlert(AnnotatedString, Modifier?, AlertTone?, AlertVariant?, … 13 parameters)`
- `final fun PantrixAlert(String, Modifier?, AlertTone?, AlertVariant?, … 13 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 28 parameters)`
- `final fun PantrixFilledTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 26 parameters)`
- `final fun PantrixProgressCircle(Number, Modifier?, Number?, Color, … 10 parameters)`
- `final fun PantrixTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 30 parameters)`
- ve 63 tane daha

<details>
<summary>`com.pantrixui:components` paketine eklenen 106 bildirim</summary>

- `constructor(Double, Color, String) in ChartColorBand`
- `constructor(Double?, Double?, Int, Color, Color, List<ChartColorBand>) in ChartColorScale`
- `constructor(Dp, Dp) in ProgressCircleStyle`
- `constructor(String?, Function1<Double, String>?, Double?) in BubbleSizes`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in ItemBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in ItemBadge`
- `enum entry Always in NavigationLabels`
- `enum entry Circle in RadialGrid`
- `enum entry End in SankeyAlign`
- `enum entry InOrder in ChartDataLabelPriority`
- `enum entry Largest in ChartDataLabelPriority`
- `enum entry Latest in ChartDataLabelPriority`
- `enum entry Lttb in ChartDecimationAlgorithm`
- `enum entry MinMax in ChartDecimationAlgorithm`
- `enum entry Never in NavigationLabels`
- `enum entry OneFinger in GraphPanning`
- `enum entry Polygon in RadialGrid`
- `enum entry Selected in NavigationLabels`
- `enum entry Start in SankeyAlign`
- `enum entry TwoFingers in GraphPanning`
- `final class BubbleSizes`
- `final class ChartColorBand`
- `final class ChartColorScale`
- `final class ItemBadge`
- `final class ProgressCircleStyle : PantrixStyle<ProgressCircleStyle>`
- `final enum class ChartDataLabelPriority : Enum<ChartDataLabelPriority>`
- `final enum class ChartDecimationAlgorithm : Enum<ChartDecimationAlgorithm>`
- `final enum class GraphPanning : Enum<GraphPanning>`
- `final enum class NavigationLabels : Enum<NavigationLabels>`
- `final enum class RadialGrid : Enum<RadialGrid>`
- `final fun PantrixProgressCircle(Number, Modifier?, Number?, Color, … 10 parameters)`
- `final fun brandOverride(ComponentTokenOverrides): ProgressCircleStyle? in ProgressCircleStyle.Companion`
- `final fun com_pantrixui_components_chart_common_ChartColorBand$stableprop_getter(): Int`
- `final fun com_pantrixui_components_chart_common_ChartColorScale$stableprop_getter(): Int`
- `final fun com_pantrixui_components_chart_scatter_BubbleSizes$stableprop_getter(): Int`
- `final fun com_pantrixui_components_elements_badge_ItemBadge$stableprop_getter(): Int`
- `final fun com_pantrixui_components_elements_progresscircle_ProgressCircleStyle$stableprop_getter(): Int`
- `final fun component4(): Color in PopoverColors`
- `final fun component6(): Color in SheetColors`
- `final fun component7(): Color in DialogColors`
- `final fun equals(Any?): Boolean in BubbleSizes`
- `final fun equals(Any?): Boolean in ChartColorBand`
- `final fun equals(Any?): Boolean in ChartColorScale`
- `final fun equals(Any?): Boolean in ItemBadge`
- `final fun equals(Any?): Boolean in ProgressCircleStyle`
- `final fun hashCode(): Int in BubbleSizes`
- `final fun hashCode(): Int in ChartColorBand`
- `final fun hashCode(): Int in ChartColorScale`
- `final fun hashCode(): Int in ItemBadge`
- `final fun hashCode(): Int in ProgressCircleStyle`
- ve 56 tane daha

</details>

## Araçlar

`com.pantrixui:detekt-rules`

### Eklenenler

*   `UntaggedControl` artık `onSelect` verilip `tagKey` verilmeyen bir grafiği de bildiriyor: `PantrixChart` ile ailesinin grafikleri, `PantrixPieChart`'tan `PantrixGanttChart`'a kadar ötekiler ve `PantrixStatusTracker`. `onSelect` verilmeyen grafiğe dokunmuyor.
*   Açılmadıkça kapalı duran `DrawnPastTheFile`: bir grafiğin çizdiği, SVG ve PDF dosyasının tutmayacağı şeyi, örneğin bir katmanı, bir görseli ya da dairesel bir geçişi bildirir.

## Diğer paketler

Değişiklik günlüğünde bu sürüm için `com.pantrixui:mcp` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:annotations` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:material3` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:testing` satırı yok.
