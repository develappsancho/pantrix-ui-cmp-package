English: [RELEASE_NOTES.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/1.1.0/RELEASE_NOTES.md)

Pantrix UI 1.1.0, 2026-12-30 tarihinde çıktı. `af43e98b24e7` commit'inden, Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derlendi.

1.1.0, 1.0.0 üzerine kurulan uygulamaların istediklerini getirir. Bir liste satırı bütünüyle bir anahtar ya da onay kutusu olabiliyor, platformun paylaşım sayfası dosya da alıyor, bir veri tablosunun satırları başlıkların altında gruplanıyor, bir kısayol yazılan karakterin kendisi olabiliyor. Sankey grafiğinin, yığılmış çubukların, durum izleyicinin, listeyle ayrıntısının, gezinme şeridinin, kenar çubuğunun, sheet'in ve dolu metin alanının daha ince ayarları var. Yarım yazılmış bir tarih formunun gönderilmesini engelliyor, ekran okuyucu bir grafiğin her serisine basabiliyor, Android'de bir modal açıldığı sayfanın yazı boyutunu koruyor. 1.0.0'daki bir uygulama olduğu gibi derlenir; yalnızca `HapticType` üzerindeki `else`'siz bir `when`'in sayacağı yeni bir değer var.

## Paketler

| Paket | Önceki sürüme göre (v1.0.0) | Public API | JVM jar'ı |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 42 dosya, 2 commit | 1.902 bildirim: 7 eklendi, 2 değişti | 956,0 KB, 9,1 KB arttı |
| `com.pantrixui:components` | 174 dosya, 9 commit | 4.889 bildirim: 44 eklendi, 17 değişti | 8,8 MB, 95,7 KB arttı |
| `com.pantrixui:detekt-rules` | 2 dosya, 3 commit | izlenmiyor | 103,0 KB, 0,4 KB arttı |
| `com.pantrixui:mcp` | 1 dosya, 1 commit | izlenmiyor | 6,8 MB, 89,1 KB arttı |
| `com.pantrixui:annotations` | yok | 13 bildirim, değişmedi | 3,8 KB, değişmedi |
| `com.pantrixui:material3` | yok | 21 bildirim, değişmedi | 22,8 KB, değişmedi |
| `com.pantrixui:testing` | 12 dosya, 1 commit | 102 bildirim: 11 eklendi, 1 değişti | 54,5 KB, 4,5 KB arttı |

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
    implementation("com.pantrixui:components:1.1.0")
}
```

## Kodlama asistanları için

Kütüphanenin kaynaklarından yazılan, kodlama asistanları için belgeler her sürümle ve onun sürümünde gelir: onlardan cevap veren MCP sunucusu, `pantrix-ui` skill'i ve `llms.txt`.

| Ne | Nasıl verilir |
| :--- | :--- |
| MCP sunucusu, bu sürüme ekli `mcp-1.1.0-all.jar`, yerel yayından sonra `~/.m2/repository/com/pantrixui/mcp/1.1.0/` içinde de; JDK 17 ve üstünde çalışır | `claude mcp add pantrix-ui -- java -jar <yol>/mcp-1.1.0-all.jar` ya da bir istemcinin `mcpServers` alanında aynı komut |
| Pantrix UI'ın sitesinin <https://pantrixui.com/mcp> adresinde sunduğu MCP sunucusu; sitenin derlendiği sürümde | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp` ya da bir istemcinin `mcpServers` alanında `"type": "http"` ve `"url"` |
| `pantrix-ui` skill'i, bu sürüme ekli `pantrix-ui-skill-1.1.0.zip` | Bir uygulamanın deposunda `.claude/skills/` içine açılır; ekip onu git'ten alır |
| Claude Code'un `pantrix-ui` eklentisi; skill'i ve sitedeki sunucuyu getirir | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, ardından `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` ve götürdüğü belgeler, web demosunun yanında | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>; ne skill ne MCP okuyan bir asistan için |

## Foundation

`com.pantrixui:foundation`

### Eklenenler

*   `ShareSheet.share` dosya da gönderiyor, bir resim de, yanlarında bir metinle; `ShareSheet.takesFiles` sayfanın bunu yapıp yapmadığını söylüyor. Android'de onları kütüphanenin kendi sağlayıcısı ödünç veriyor, `<uygulamanın kimliği>.com.pantrixui.shared`; onu uygulamaya `foundation`'ın manifesti ekliyor. `TestShareSheet` dosyaları `sharedFiles`'ta tutuyor.
*   `PantrixShortcut('?')`, hangi tuşta olursa olsun, yazılan karakterle bir kısayol: `PantrixKeycaps` onu bir kapağa yazıyor, `Modifier.onShortcut` bir alanın yazmadığı yerde çalıştırıyor.
*   `HapticType.KeyPress`, uygulamanın çizdiği bir klavyenin tuşu için: Android'in klavye dokunuşu, iOS'un seçimi. Uygulamanın `HapticType` üzerindeki `else`'siz bir `when`'i onu da saymalı.
*   `PantrixStrings.spaceKey`, boşluk tuşunun bir kapakta nasıl anıldığı, ve onun için `PantrixShortcut.keysOn` ile `writtenOn`'un `strings`'i: Türkçe bir sayfa "Boşluk" diyor.

### Değişenler

*   Pantrix Symbols'te bir `PantrixShortcut`'ın Apple'ın sistemlerinde yazıldığı oklar da var, `← ↑ → ↓ ↩ ↖ ↘`: kendi yazı tipinde olmayan bir marka tarayıcıda onların yerine kutu, Enter için de emoji çiziyordu.

### Düzeltilenler

*   `PantrixStrings.timeWords`'ün sözleri paketlerinin `digits`'iyle sayıyor: 0–9 rakamları verilen bir Arapça paket "15 gün önce"yi Arapçanın kendi rakamlarıyla yazıyordu.

### Public API

`com.pantrixui:foundation` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `PantrixShortcut.keysOn(…)`
- `PantrixShortcut.writtenOn(…)`

<details>
<summary>`com.pantrixui:foundation` paketine eklenen 7 bildirim</summary>

- `constructor(Char) in PantrixShortcut`
- `enum entry KeyPress in HapticType`
- `final val spaceKey in PantrixStrings`
- `final var character in PantrixShortcut`
- `final var spaceKey in PantrixStrings.Words`
- `open fun share(List<PantrixFile>, String?, String?, Function1<ShareResult, Unit>) in ShareSheet`
- `open val takesFiles in ShareSheet`

</details>

## Bileşenler

`com.pantrixui:components`

### Eklenenler

*   `LocalPantrixBarUpright`, bir `PantrixTopBar`'a gezinme ikonu ve eylemleri olarak verilenlere sistemin dikey bar'ında, iPhone Duo'nun bir düğmenin yazısının kesildiği dar sütununda durduklarını söylüyor.
*   `PantrixSankeyChart` `labels` alıyor: her düğümün saydığı miktar, adından sonra, `ChartDataLabels`'ının `format`'ının yazdığı gibi, örneğin bütünün payı olarak. İkisine birden yer yoksa ad kısalır, değer durur.
*   `SankeyLink.color`: bir akışın, çıktığı düğümün rengi yerine kendi rengi; bandı ve tooltip'teki satırı için.
*   `PantrixDataTable` `rowGroup` alıyor, bir satırın içinde olduğu `DataTableGroup`: grubun art arda gelen satırlarının üstünde, kolonları boydan boya geçen bir başlık duruyor ve grubun adını, sayısını yazıyor; tabloda da, dar bir tablonun dönüştüğü listede de. `groupHeader` ikisinin yerine başlığın içini çiziyor, `DataTableStyle.groupMinHeight` başlığı bir satırdan alçak ya da yüksek yapıyor.
*   `PantrixListItem` `supportingLeading` alıyor: `supportingText`'in önünde, onun ilk satırının ortasında bir etiket, küçük bir ikon ya da bir nokta. İkisine yer yetmeyince metin kesiliyor.
*   `NavigationRailStyle.indicatorHoldsLabel` ile bir `PantrixNavigationRail`'in hapı bulunulan hedefin ikonunu ve etiketini birlikte sarıyor; `indicatorShape` hapın şekli.
*   `FilledTextFieldStyle`'da yazılanın ve yer tutucunun kalınlığı için `textWeight` ve `placeholderWeight`, etiketin boş bir alanın üstünde de küçük durduğu ve yer tutucunun altında kaldığı `keepsLabelRaised` var. `FilledTextFieldColors.outline` dinlenirken çizilen çerçeve.
*   `SheetStyle`'da başlığın ve çarpının sheet'in kenarlarından uzaklığı olan `horizontalPadding`, bir yan sheet'in çarpısını çerçeveli bir düğmenin içine alan `closeButtonShape` var. `SheetColors`'ın `closeContainer`'ı ve `closeBorder`'ı o düğmenin.
*   `PantrixListItem` `checked` ve `onCheckedChange` alıyor: bütünüyle bir anahtar ya da onay kutusu olan (`ListItemControl`) bir satır. Neresine basılsa çevriliyor, ekran okuyucuya tek bir denetim ve bir yere götüren satırlarla aynı hizada. `controlPosition` denetimi satırın sonuna ya da başına koyuyor.
*   `StatusBlock.fraction` bir `PantrixStatusTracker`'ın bloğunu kısmen dolduruyor, `highlighted` bloklarının bir aralığının altına çizgi çiziyor.
*   `ChartStyle.stackGap` yığılmış çubukların parçalarını birbirinden ayırıyor.
*   `ListDetailScaffoldStyle.besideFrom`, `SupportingPaneScaffoldStyle`'daki gibi, listeyle ayrıntının hangi genişlik sınıfından başlayarak yan yana durduğu: dik tutulan bir tablet için `Medium`.
*   `SidebarStyle.headerDivider` bir `PantrixSidebar`'ın başlığının altındaki çizgiyi kaldırıyor.

### Değişenler

*   `PantrixElasticDatePicker`'ın `timeWindowButtons`'ı, alanın yanında durunca aralığın sözlerine yer kalmıyorsa, telefonda olduğu gibi, alanın altına iner.
*   `PantrixTwoPane` her panelin içeriğine panelin yerini pencere olarak söylüyor: `PantrixTheme.window` ve `PantrixTheme.layout` dar bir panelde de bütün pencereyi söylüyordu, panel iskeletlerinde ise hiç öyle değildi.
*   Kat yeri yerinin içinden dik geçen, düz açılmış bir katlanabilirde `PantrixListDetailScaffold` listeyi ve ayrıntıyı en az genişliklerinden, `minListWidth` ve `minDetailWidth`'ten başlayarak yan yana gösteriyor: yanında bir ray duran böyle bir ekran ona tek panel bırakıyordu.
*   Yalnızca okunan, `onClick`'i ya da `onCheckedChange`'i olmayan bir `PantrixCheckbox`, `PantrixRadioButton` ve `PantrixSwitchButton` dokunma hedefi ayırmıyor: kendisi basılan bir karttaki, kartın koyduğu yerde duruyor. Devre dışı olan hedefini koruyor.

### Düzeltilenler

*   iPhone Duo'nun sütununda bir `PantrixTopBar`'ın düğmelerinin çevresindeki çizgi düğmelerin arkasında: bir düğmenin köşesindeki rozetin üstünden geçiyordu.
*   Bir pencere küçültülünce ya da bir cihaz katlanınca veya döndürülünce daralan `scrollable` bir `PantrixTabs` satırı seçili sekmesini görünürde tutuyor: sekme satırın kenarının dışında kalıyordu.
*   `PantrixDataTable`'ın `fitsContent` olan bir kolonunda, satırlar onun sırasında olsun olmasın başlığına ve birkaç kolonlu bir sıradaki yerine yer var: yoğun bir ekrandaki tarayıcı böyle bir başlığı, her platform da `sortedHeaderTextStyle`'ı daha dar olanı kesiyordu.
*   Yazılan ama bir değer etmeyen bir tarih ya da saat, yarım kalan ya da ilkinden önce, sonuncusundan sonra olan, alan zorunlu olmasa da formun gönderilmesini engelliyor: alan hatasını gösterirken form onsuz gidiyordu. Devre dışı bir alan formu tutmuyor: onu kimse düzeltemez.
*   Devre dışı bir `PantrixTextArea` ya da `PantrixFilledTextArea`, `maxLength`'ini aşan metniyle formun gönderilmesini engellemiyor: onu kimse kısaltamaz.
*   `FormState.reset` bir tarih ya da saat alanında bir değer etmeyen rakamları da siliyor: alanda kalıyorlardı.
*   Takvimin ayını çeviren oklar ve başlığı, yedi günden dar bir takvimde de geniş bir takvimdeki kadar yüksek, Android'de 48dp: günlerle birlikte alçalıp bir parmağın dokunma hedefinin altına iniyorlardı.
*   Ekran okuyucu bir `PantrixChart`'ta ve yuvarlak grafiklerde bir yerin her serisine basabiliyor, ötekilere o yerin adlarıyla anılan eylemleri olarak; `ChartTooltip(shared = false)` iken gösterdiği yer de o serinin: yalnız ilk seriye basılabiliyordu.
*   Liste olarak gösterilen bir `PantrixDataTable`'ın `selectedCell`'inin çerçevesi bir kaydın iki satırının arasından fazla taşmıyor: üstündeki sözlerden geçiyordu.
*   `PantrixCodeEditor`'ün kendi işareti olan bir satırı iOS'ta, masaüstünde ve web'de de bandında okunan tek renkle yazılıyor: parçaları kendi renklerinde kalıyordu.
*   `PantrixMeterGroup`'un açıklaması çubuk boyunca `ChartLegendAlignment`'ının dediği yerde, söylenmedikçe ortada duruyor: hep başta duruyordu.
*   Bir bileşenin ekran okuyucuya birkaç parçada söyledikleri dilinin kendi işaretiyle, `listSeparator`'la ayrılıyor: saat alanlarında, `PantrixElasticDatePicker`'da, rozetli bir gezinme hedefinde, `PantrixDataTable`'da, `PantrixDiffView`'da, ağaçlarda, `PantrixJsonView`'da ve `PantrixGraph`'ta. Arapçaya Latin virgülü veriliyordu.
*   Bir `PantrixDialog`'un, `PantrixSheet`'in ve `PantrixPopover`'ın içeriği ilk ve son denetiminin odak halkasını bütün gösteriyor: kaydırma, halkanın kenardaki yanını kesiyordu.
*   Android'de bir `PantrixDialog`'un, `PantrixSheet`'in ya da başka bir modalın içindekiler açıldığı yerin `LocalDensity`'siyle çiziliyor: uygulamanın kendi yazı ölçeği orada unutuluyordu.
*   `PantrixTextField`'ın KDoc'undaki arama alanı örneği derleniyor.

### Public API

`com.pantrixui:components` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `ChartStyle(…)`
- `DataTableStyle(…)`
- `FilledTextFieldColors(…)`
- `FilledTextFieldColors.copy(…)`
- `FilledTextFieldStyle(…)`
- `ListDetailScaffoldStyle(…)`
- `NavigationRailStyle(…)`
- `PantrixDataTable(…)`
- `PantrixListItem(…)`
- `PantrixSankeyChart(…)`
- `PantrixStatusTracker(…)`
- `SankeyLink(…)`
- `SheetColors(…)`
- `SheetColors.copy(…)`
- `SheetStyle(…)`
- `SidebarStyle(…)`
- `StatusBlock(…)`

<details>
<summary>`com.pantrixui:components` paketine eklenen 44 bildirim</summary>

- `constructor(String, String, Int?) in DataTableGroup`
- `enum entry Checkbox in ListItemControl`
- `enum entry Switch in ListItemControl`
- `final class DataTableGroup`
- `final enum class ListItemControl : Enum<ListItemControl>`
- `final fun com_pantrixui_components_data_datatable_DataTableGroup$stableprop_getter(): Int`
- `final fun com_pantrixui_components_data_listitem_ListItemAct_Click$stableprop_getter(): Int`
- `final fun com_pantrixui_components_data_listitem_ListItemAct_Toggle$stableprop_getter(): Int`
- `final fun component1(): String in DataTableGroup`
- `final fun component13(): Color in FilledTextFieldColors`
- `final fun component2(): String in DataTableGroup`
- `final fun component3(): Int? in DataTableGroup`
- `final fun component7(): Color in SheetColors`
- `final fun component8(): Color in SheetColors`
- `final fun copy(String, String, Int?): DataTableGroup in DataTableGroup`
- `final fun equals(Any?): Boolean in DataTableGroup`
- `final fun hashCode(): Int in DataTableGroup`
- `final fun toString(): String in DataTableGroup`
- `final fun valueOf(String): ListItemControl in ListItemControl`
- `final fun values(): Array<ListItemControl> in ListItemControl`
- `final val LocalPantrixBarUpright`
- `final val besideFrom in ListDetailScaffoldStyle`
- `final val closeBorder in SheetColors`
- `final val closeButtonShape in SheetStyle`
- `final val closeContainer in SheetColors`
- `final val color in SankeyLink`
- `final val com_pantrixui_components_data_datatable_DataTableGroup$stableprop`
- `final val com_pantrixui_components_data_listitem_ListItemAct_Click$stableprop`
- `final val com_pantrixui_components_data_listitem_ListItemAct_Toggle$stableprop`
- `final val count in DataTableGroup`
- `final val entries in ListItemControl`
- `final val fraction in StatusBlock`
- `final val groupMinHeight in DataTableStyle`
- `final val header in DataTableGroup`
- `final val headerDivider in SidebarStyle`
- `final val horizontalPadding in SheetStyle`
- `final val indicatorHoldsLabel in NavigationRailStyle`
- `final val indicatorShape in NavigationRailStyle`
- `final val keepsLabelRaised in FilledTextFieldStyle`
- `final val key in DataTableGroup`
- `final val outline in FilledTextFieldColors`
- `final val placeholderWeight in FilledTextFieldStyle`
- `final val stackGap in ChartStyle`
- `final val textWeight in FilledTextFieldStyle`

</details>

## Araçlar

`com.pantrixui:detekt-rules`

### Değişenler

*   detekt'in `UntaggedControl`'ı, `onClick` verilip `tagKey` verilmeyen `PantrixCard` ve `PantrixTag`'i de bildiriyor.
*   detekt'in `UntaggedControl`'ı, `onCheckedChange` verilip `tagKey` verilmeyen bir `PantrixListItem`'ı bildiriyor.

### Düzeltilenler

*   detekt'in `UntaggedControl`'ı, etiketini `modifier`'ında `Modifier.pantrixTestTag` ile koyan bir kontrolü de Compose'un `testTag`'iyle koyan gibi kabul ediyor: kütüphanenin kendi modifier'ını bildiriyordu.

## Diğer paketler

Değişiklik günlüğünde bu sürüm için `com.pantrixui:mcp` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:annotations` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:material3` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:testing` satırı yok.

### Public API

`com.pantrixui:testing` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `TestShareSheet(…)`

<details>
<summary>`com.pantrixui:testing` paketine eklenen 11 bildirim</summary>

- `constructor(List<PantrixFile>, String?, String?) in SharedFiles`
- `final class SharedFiles`
- `final fun com_pantrixui_testing_SharedFiles$stableprop_getter(): Int`
- `final fun share(List<PantrixFile>, String?, String?, Function1<ShareResult, Unit>) in TestShareSheet`
- `final fun toString(): String in SharedFiles`
- `final val com_pantrixui_testing_SharedFiles$stableprop`
- `final val files in SharedFiles`
- `final val sharedFiles in TestShareSheet`
- `final val takesFiles in TestShareSheet`
- `final val text in SharedFiles`
- `final val title in SharedFiles`

</details>
