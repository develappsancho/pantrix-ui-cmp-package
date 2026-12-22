English: [RELEASE_NOTES.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.4.0/RELEASE_NOTES.md)

Pantrix UI 0.4.0, 2026-12-22 tarihinde çıktı. `59c25b16397c` commit'inden, Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derlendi.

0.4.0 temaya bir ikon boyutu ölçeği ve bir gölge ölçeği verir; her bileşenin ikonları ve gölgeleri onların birer basamağıdır. Bileşenlere de bir ürünün ekranlarının istediği yuvaları, boyutları ve stil alanlarını getirir: çiplerde, segmentlerde, menü satırlarında, seçicinin seçeneklerinde ve komutlarda baş ve son yuvaları, liste öğelerine ve etiketlere boyutlar, ikon düğmesine kendi stili, bir alanın zorunlu ya da isteğe bağlı sözüyle ön ek ve son ek, iğnelenen bir grafik ipucu, kayıplarıyla bir basamaklı huni, bir grafiğin ekseninde yer etiketleri, ısı haritası bantları, gruplu seçenekler ve komut grupları. Kodu şu yerlerde bozar: bir stilin tuttuğu boyutu artık bir boyut ailesinin tuttuğu yerde (`ListItemStyle`, `TagStyle` ve artık `IconSizeSpec` olarak verilen her ikon boyutu); `PantrixIconButton`'ın bir `IconButtonStyle` aldığı yerde; bir çağrının `PantrixTheme`'in ya da `ChartTooltip`'in içeriğini sırasıyla verdiği yerde; bir sekmenin ya da bir hedefin rozet sayısının okunduğu, artık `Long` olan yerde. Bir uygulamanın Android modülleri Android 37.2'ye karşı derlenir.

## Paketler

| Paket | Önceki sürüme göre (v0.3.0) | Public API | JVM jar'ı |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:foundation` | 22 dosya, 9 commit | 1.856 bildirim: 142 eklendi, 5 değişti | 926,6 KB, 38,6 KB arttı |
| `com.pantrixui:components` | 389 dosya, 34 commit | 4.853 bildirim: 351 eklendi, 77 değişti, 8 kaldırıldı | 8,5 MB, 354,4 KB arttı |
| `com.pantrixui:material3` | yok | 21 bildirim, değişmedi | 22,8 KB, 0,0 KB arttı |
| `com.pantrixui:mcp` | yok | izlenmiyor | 6,6 MB, 352,6 KB arttı |
| `com.pantrixui:detekt-rules` | yok | izlenmiyor | 97,6 KB, değişmedi |
| `com.pantrixui:annotations` | yok | 13 bildirim, değişmedi | 3,8 KB, değişmedi |
| `com.pantrixui:testing` | yok | 91 bildirim, değişmedi | 50,0 KB, 0,0 KB arttı |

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
    implementation("com.pantrixui:components:0.4.0")
}
```

## Kodlama asistanları için

Kütüphanenin kaynaklarından yazılan, kodlama asistanları için belgeler her sürümle ve onun sürümünde gelir: onlardan cevap veren MCP sunucusu, `pantrix-ui` skill'i ve `llms.txt`.

| Ne | Nasıl verilir |
| :--- | :--- |
| MCP sunucusu, bu sürüme ekli `mcp-0.4.0-all.jar`, yerel yayından sonra `~/.m2/repository/com/pantrixui/mcp/0.4.0/` içinde de; JDK 17 ve üstünde çalışır | `claude mcp add pantrix-ui -- java -jar <yol>/mcp-0.4.0-all.jar` ya da bir istemcinin `mcpServers` alanında aynı komut |
| Pantrix UI'ın sitesinin <https://pantrixui.com/mcp> adresinde sunduğu MCP sunucusu; sitenin derlendiği sürümde | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp` ya da bir istemcinin `mcpServers` alanında `"type": "http"` ve `"url"` |
| `pantrix-ui` skill'i, bu sürüme ekli `pantrix-ui-skill-0.4.0.zip` | Bir uygulamanın deposunda `.claude/skills/` içine açılır; ekip onu git'ten alır |
| Claude Code'un `pantrix-ui` eklentisi; skill'i ve sitedeki sunucuyu getirir | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, ardından `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` ve götürdüğü belgeler, web demosunun yanında | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>; ne skill ne MCP okuyan bir asistan için |

## Bütün paketler

### Değişenler

*   **Kırıcı:** Pantrix UI Android 37.2'ye karşı derleniyor ve ona bağlı bir uygulama Android modüllerini Android 37.2'ye karşı derler (`compileSdk { version = release(37) { minorApiLevel = 2 } }`): kütüphanelerin Android arşivleri bunu istiyor ve 37.1'e karşı bir derleme `checkAarMetadata`'da durur.

## Foundation

`com.pantrixui:foundation`

### Eklenenler

*   `PantrixStrings.optional`, boş kalabilecek bir alanın kelimesi, her yerleşik pakette: `Optional`, `İsteğe bağlı` ve `اختياري`.
*   `PantrixTheme.iconSizes` bir ikon boyutu ölçeği, `PantrixIconSizes`: `xs` 12dp'den `xl` 24dp'ye. `PantrixTheme` onu `iconSizes` olarak alıyor ve yoğunluk, yazıyı ölçeklemediği gibi onu da ölçeklemiyor. Bir stil ondan bir adımı bir `IconSizeRole` ile, ölçeğin dışında bir boyutu `IconSizeSpec.Fixed` ile istiyor; `IconSizeSpec.toDp()` birini geçerli temada okuyor, `ComponentTokenOverrides.iconSize` da bir markanınkini.
*   `PantrixTheme.shadows` bir gölge ölçeği, `PantrixShadows`: `xs`'ten `xl`'ye, bir sayfanın gölgelerini çizdiği gibi çiziliyor; her biri bir kayma, bir bulanıklık, bir yayılma ve bir rengi olan `ShadowLayer`'lardan bir `PantrixShadow`. `PantrixTheme` onu `shadows` olarak alıyor. Bir stil ondan bir basamağı `ShadowRole` ile, kendi gölgesini `ShadowSpec.Fixed` ile istiyor; `Modifier.pantrixShadow` da herhangi bir öğenin altına bir gölge çiziyor.

*   `PantrixStrings.compact` ve `PantrixStrings.percent`, `decimal` gibi `minFractionDigits` alıyor: bir kesri bitiren sıfırlar ona kadar korunuyor, `319.0K` ve `5.0%`; hepsi bir basamak gösteren bir sayı sütununun yazdığı gibi.

*   `LocalPantrixGround` ve `ProvidePantrixGround`, bir uygulamanın kendi dolgusunun, üstünde duranlara ne olduğunu söylemesini sağlıyor: okunurluk denetimi yarı saydam bir dolguyu, bir markanın mavisi üzerinde altıda bir beyaz bir karoyu, önceden okuyamadığı yerde o zeminin üstünde okuyor.

### Değişenler

*   **Kırıcı:** `PantrixTheme`, `iconSizes`'ı `content`'inin hemen önünde alıyor: bütün argümanlarını konumla veren bir çağrı içeriği adıyla verir.

### Düzeltilenler

*   `BoxWithPantrixWindow`, onu çağıran her yeniden çizildiğinde, kutuyu hiçbir şey yeniden ölçmese de çağıranın ona son verdiğini çiziyor: `PantrixScaffold`'unun inset'leri verilen bir `PantrixSidebar`, pencere başlangıç kenarının genişliğinin altına daraltılıp yeniden genişletildikten sonra kendisine ilk söylenen satırı işaretlemeyi sürdürüyordu.

### Public API

`com.pantrixui:foundation` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `PantrixStrings(…)`
- `PantrixStrings.compact(…)`
- `PantrixStrings.copy(…)`
- `PantrixStrings.percent(…)`
- `PantrixTheme(…)`

<details>
<summary>`com.pantrixui:foundation` paketine eklenen 142 bildirim</summary>

- `abstract fun resolve(PantrixIconSizes): Dp in IconSizeSpec`
- `abstract fun resolve(PantrixShadows): PantrixShadow in ShadowSpec`
- `constructor(Array<out ShadowLayer>...) in PantrixShadow`
- `constructor(Color, Dp, Dp, Dp, Dp) in ShadowLayer`
- `constructor(Dp) in IconSizeSpec.Fixed`
- `constructor(Dp, Dp, Dp, Dp, Dp) in PantrixIconSizes`
- `constructor(List<ShadowLayer>) in PantrixShadow`
- `constructor(PantrixShadow) in ShadowSpec.Fixed`
- `constructor(PantrixShadow, PantrixShadow, PantrixShadow, PantrixShadow, PantrixShadow) in PantrixShadows`
- `enum entry ExtraLarge in IconSizeRole`
- `enum entry ExtraLarge in ShadowRole`
- `enum entry ExtraSmall in IconSizeRole`
- `enum entry ExtraSmall in ShadowRole`
- `enum entry Large in IconSizeRole`
- `enum entry Large in ShadowRole`
- `enum entry Medium in IconSizeRole`
- `enum entry Medium in ShadowRole`
- `enum entry None in ShadowRole`
- `enum entry Small in IconSizeRole`
- `enum entry Small in ShadowRole`
- `final class Fixed : IconSizeSpec in IconSizeSpec`
- `final class Fixed : ShadowSpec in ShadowSpec`
- `final class PantrixIconSizes`
- `final class PantrixShadow`
- `final class PantrixShadows`
- `final class ShadowLayer`
- `final enum class IconSizeRole : IconSizeSpec, Enum<IconSizeRole>`
- `final enum class ShadowRole : ShadowSpec, Enum<ShadowRole>`
- `final fun (IconSizeSpec).toDp(): Dp`
- `final fun (Modifier).pantrixShadow(PantrixShadow, Shape): Modifier`
- `final fun (ShadowSpec).toShadow(): PantrixShadow`
- `final fun ProvidePantrixGround(Color, Function2<Composer, Int, Unit>)`
- `final fun com_pantrixui_foundation_token_iconsize_IconSizeSpec_Fixed$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_iconsize_IconSizeSpec_Unspecified$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_iconsize_PantrixIconSizes$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_PantrixShadow$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_PantrixShadows$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowLayer$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowSpec_Fixed$stableprop_getter(): Int`
- `final fun com_pantrixui_foundation_token_shadow_ShadowSpec_Unspecified$stableprop_getter(): Int`
- `final fun component1(): Color in ShadowLayer`
- `final fun component1(): Dp in PantrixIconSizes`
- `final fun component1(): List<ShadowLayer> in PantrixShadow`
- `final fun component1(): PantrixShadow in PantrixShadows`
- `final fun component2(): Dp in PantrixIconSizes`
- `final fun component2(): Dp in ShadowLayer`
- `final fun component2(): PantrixShadow in PantrixShadows`
- `final fun component225(): String in PantrixStrings`
- `final fun component226(): String in PantrixStrings`
- `final fun component3(): Dp in PantrixIconSizes`
- ve 92 tane daha

</details>

## Bileşenler

`com.pantrixui:components`

### Eklenenler

*   `PantrixListItem` `headlineMaxLines` alıyor: bir satırda kesilen bir başlık, yanındaki satırlar kadar yüksek duruyor.
*   `CheckboxStyle.checkStrokeWidth`, işareti ve çizgiyi kendi kalınlıklarında çiziyor, kenarı ince ve işareti daha kalın bir kutu; `labelRole`, `labelWeight` ve `supportingRole` kutunun yanındaki sözlerin yazısını belirliyor.
*   `ChipStyle.reservesTouchTarget` false verilince bir çip kendi boyunda yerleşiyor, çevresindeki hedefe bir basış yine ona ulaşıyor; böylece çip satırları bir tasarımın çizdiği kadar yakın duruyor.
*   `NavigationIndicator.Underline`, bir çubuğun geçerli hedefini etiketinin altında, `NavigationBarStyle.underlineWidth` ve `underlineThickness`'in söylediği en ve kalınlıkta kısa bir çizgiyle işaretliyor.
*   `DialogStyle.iconContainerSize` ve `iconShape` bir diyaloğun ikonunu `DialogColors.iconContainer` renginde bir karonun üstüne koyuyor, `headerAlignment` ikonu, başlığı ve mesajı başa alıyor.
*   `PantrixMenuItem` bir `leading` ve bir `trailing` yuvası alıyor: bir satırın etiketinden önce bir workspace'in işareti, ondan sonra bir sayı.
*   Bir menünün satırları, bir tasarımın çizdiği gibi panelin içinde ve kendi köşeleriyle durabiliyor: `MenuStyle.horizontalPadding` panelin yanlarındaki boşluk, `itemShape` ise dolgusunun ve odak halkasının aldığı satır köşeleri. `MenuColors.selectedContainer` seçili satırı dolduruyor, `selectedContent` onu yazıyor; verilmezse temanın dolguyla eşlediği renk. Seçimi dolgu söylüyorsa `MenuStyle.checksSelected` false olunca onay işareti çizilmiyor. `MenuStyle.labelRole` ve `labelWeight` satırların yazısını, `PantrixMenuItem(textStyle)` ise tek bir satırınkini belirliyor; içindeki renk, seçeneklerin altındaki daha sessiz bir eylemi yazıyor.
*   `PageScaffoldStyle.headingActionsAlignment`, sayfanın içeriğindeki bir başlıktan sonraki eylemlerin satırlarına göre nerede durduğunu belirliyor: `Alignment.Bottom` onları başlığın altındaki satırla hizalıyor. Verilmezse ortada kalıyorlar.
*   `TextFieldStyle.textWeight`, yazılan metnin ve bir seçimin ya da bir seçicinin kutusunda gösterdiğinin kalınlığını belirliyor; yer tutucu rolünün kendi kalınlığını koruyor.
*   `SidebarStyle.columnMarker`, sütunun da uygulamanın bulunduğu satırı rayın çubuğuyla kendi kenarında işaretlemesini sağlıyor. Verilmezse işaretlemiyor.
*   `IconButtonStyle`, `PantrixIconButton`'ın `ButtonStyle`'dan ayrı kendi geometrisi: her `ButtonSize`'da düğmenin ve ikonunun ne kadar büyük olduğu. Bir tema ikon düğmelerini ve metin düğmelerini her birini kendi yoluyla boyutlandırabiliyor.
*   `PantrixTag` dört boyutta geliyor, `TagSize.ExtraSmall`, `Small`, `Medium` ve `Large`; her birinin yüksekliği, boşluğu, ikonu, noktası ve sözlerinin yazısı bir `TagSizeStyle`'da: bir adın yanında büyük harfli bir durum ya da bir rol, bir satırın etiketi ve bir panelin üstünde tek başına duran bir etiket. Bir etiket söylenmedikçe `Medium` ve eskisi gibi görünüyor.
*   Bileşenlerin stilleri, yükseltilerinin yerine bir sayfanınki gibi çizilen bir gölge veriyor: `CardStyle.shadow`, yükseltilmiş bir kartı çerçeveli bir kart gibi kenarlayan `CardStyle.hairline` ile; dolu bir düğmenin kendi renginde çizilen `ButtonStyle.solidShadow` ve `outlineShadow`; `SegmentButtonStyle.pillShadow`; ve `MenuStyle.shadow`, `DialogStyle.shadow` ve `SheetStyle.shadow`. `PantrixSurface` bir `shadow` alıyor.
*   `SegmentButtonStyle.borderWidth` izin içine `SegmentButtonColors.border` renginde bir kenar çiziyor; `SegmentButtonStyle.segmentGap` parçaları ayırıyor; `labelRole` ve `labelWeight` de etiketlerin yazısını veriyor.
*   `ProvideSkeletonColors` ve `ProvideTextFieldColors` içlerindeki her iskelete ve her alana, renk verilmediği yerde renklerini veriyor; bir bileşenin kendisi için çizdikleri de buna giriyor. `TextFieldColors.errorLabel`, metni yanlış olan bir alanın etiketinin rengi, verilmezse hatanınki; `TextFieldStyle.supportingRole` ve `errorWeight` kutunun altındaki yardımın ve hata mesajının yazısını veriyor. `AlertColors.title` bir uyarının başlığını kendi renginde yazıyor.
*   Bir stil sözlerine yazı ölçeğinin bir basamağını ve bir kalınlık veriyor: `ButtonSizeStyle.labelRole` ve `labelWeight` her düğme boyutunun etiketini, `TagSizeStyle.textRole` ve `textWeight` her etiket boyutunun sözlerini, `EmptyStateStyle.titleRole`, `titleWeight`, `descriptionRole` ve `descriptionWeight` de bir boş durumunkini; düğmeleri, etiketleri ya da başlıkları kalın olan bir marka onları temasında bir kez veriyor.
*   `AvatarColors.border` bir avatarın çevresine, resminin üstüne `AvatarStyle.borderWidth` genişliğinde bir kenar çiziyor; `AvatarStyle.initialsWeight` de baş harflerini kendi kalınlıklarında yazıyor.
*   `EmptyStateStyle.iconShape` bir boş durumun ikonunu dairesi yerine köşeli bir kutuya, şekil ölçeğinin bir adımına ya da kendi şekline koyuyor.
*   `PantrixDivider`, `PantrixHorizontalDivider` ve `PantrixVerticalDivider` bir `dash` alıyor: çizgiyi başından başlayarak kesiklere bölen, bir kesik ve bir boşluktan bir `DividerDash`; kesikli bir çizginin bir formun eylemlerini ayırdığı gibi.
*   `PantrixDataTable` `rowQuiet` bir satırı kapalı bir satır kadar soluk çiziyor ve satır yine açılıyor; bir `DataTableColumn`'ın `span`'i bir satırın hücresini arkasındaki kolonlara yayıyor, bir tablonun `colspan`'i gibi; `DataTableStyle.edgePadding` tablonun yanlarına hücrelerin arasındakinden ayrı bir pay bırakıyor, başlığın dolgusu ve çizgileri yine yanlara uzanıyor; `DataTableStyle.rowDash` satırların arasındaki çizgileri kesikli çiziyor. Kolonun `span`'siz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `PantrixTopBar`, başlığı bir slot olan bir aşırı yüklemede, başlığın yerinde uygulamanın kendi bir şeyini alıyor: bir logo ya da bir arama.
*   `SupportingPaneScaffoldStyle.side` destek panelini ana içeriğin başına koyuyor, `SupportingPaneSide.Start`, yan sheet'i de oradan geliyor; `besideFrom` onu daha dar bir genişlik sınıfından, bir tabletin Medium penceresi gibi, yanda tutuyor. Bir iskelenin yan sheet'i baş kenar boyunca da durabiliyor.

*   `PantrixAlert` bir `actionPlacement` alıyor: `AlertActionPlacement.End` eylemini metnin yanına, alert'in sonuna, yüksekliğinin ortasına koyuyor; böylece geniş bir pencerede bir iki satırlık bir alert metninden yüksek olmuyor. Varsayılan `AlertActionPlacement.Under` onu mesajın altında tutuyor. `AlertStyle.iconSize` ikonunu ve metninin ilk satırını ikon boyutu ölçeğinin bir adımında çiziyor; böylece küçük bir yazı küçük bir ikon alıyor.
*   `PantrixListItem` bir `size` alıyor, dört adımlı bir `ListItemSize`: bir menünün satırları için `ExtraSmall`, bir panelin eylemleri için `Small`, platformun kendi satırı ve varsayılan olan `Medium`, daha büyük bir işaretle başlayan ya da bir sayıyı okuyan satır için `Large`. Her adımın en az yükseklikleri stilin bir `ListItemSizeStyle`'ı, her platformun kendisi.
*   `PantrixChoiceChip`, birinin seçildiği bir sıranın çipi: radyo düğmesi olarak duyuluyor, bir kez seçiliyor ve yeniden seçilmiyor, onay işareti olmadan dolgulu çiziliyor; etiketinin önüne bir ikon ya da bir `leading` yuvası, kendi renginde bir işaret, ardına bir `trailing` yuvası, bir sayı alıyor. `ChipColors.selectedBorder` seçili çipe kenar veriyor. `ChipStyle.labelRole`, `labelWeight` ve `countRole` her çipin etiketini ve bir sayıyı markanın bir yazısında veriyor.
*   `PantrixButton` bir `inline` alıyor: bir satırdaki kelimeler gibi, etiketi kadar alçak ve yanlarında boşluksuz; düzende dokunma hedefi ayırmıyor, parmak onu yine çevresindeki boşluktan buluyor.
*   `PantrixTextField`, `PantrixSecureTextField` ve `PantrixTextArea` bir `optional` alıyor: boş kalabilecek bir alan için temanın kelimesini, `PantrixStrings.optional`, etiketin sonuna yazıyor; ekran okuyucu onu etiketten sonra duyuyor. `TextFieldStyle.labelRole`, `labelWeight` ve `labelGap` etiketin yazısını, kalınlığını ve altındaki boşluğu veriyor.
*   `PantrixPageScaffold` ve `PantrixLazyPageScaffold` bir `overline` alıyor: başlık içerikte bir başlıkken başlığın üstünde, altındaki alt başlık kadar uzağında durur; başlık bar'dayken içeriğin başındadır. Bir sayfanın açıldığı yere dönen yol, bir formun başlığının üstündeki bir ekmek kırıntısı gibi.
*   `PantrixPageScaffold` ve `PantrixLazyPageScaffold` bir `heading` alıyor: başlık içerikte bir başlıkken başlığın ve alt başlığın yerinde durur. Sayfanın kendi başlığı; bir projenin adının önündeki işareti, yanındaki durumu ve altındaki ayrıntı satırları gibi. `title` sayfayı yine ekran okuyucu, pencere ve olay için adlandırır.
*   Kalıpların `colors`'ı olarak verilen `PageScaffoldColors.head`, barı olmayan bir sayfanın üstünde duranın kenardan kenara zemini: kendisi kayan içeriğin üstündeki başlık ve header, ve yapışkan bir header. Başı kartların yüzeyinde olan bir sayfa onu altındaki zeminden ayırır.
*   `PantrixTextField` bir `prefix` ve bir `suffix` alıyor: kutuda metnin önünde ve arkasında, yer tutucunun renginde duran ve metnin parçası olmayan sözler; bir adresin başı, `pantrix.app/w/`, ya da bir sayının birimi, `events` gibi. Ekran okuyucu onları metinle birlikte duyar; birkaç satırlık bir alan ikisini de göstermez.
*   `ChipStyle.borderDash` bir çipin kenarını kesiklere böler, bir ayırıcınınki gibi bir `DividerDash` ile: bir şey eklemeyi öneren çip, eklediği kuralların ardındaki "+ Kural ekle" gibi, böyle ayrılır.
*   `PantrixRadioButton`, `PantrixSwitchButton`'ın aldığı gibi bir `labelStyle` alıyor: etiketinin yazısı, verilmezse temanın `label`'ı; bir modelin kodun yazısıyla adı gibi. Halka, boyu ne olursa olsun etiketin ilk satırında durur; yazıdaki bir renk, radyo düğmesi etkinken etiketin rengidir.
*   `PageScaffoldStyle.maxContentWidth`, `PageWidth.Content` ya da `PageWidth.Centered` bir sayfanın en çok ne kadar geniş olacağını temanın içerik genişliği yerine belirliyor: temanın sayfalarından dar bir formun sütunu, başlığıyla birlikte; bir liste sayfasının satırları da. Oda daha darsa sayfanın kenar payları onun çevresinde kalır.
*   `BreadcrumbStyle.separator` bir izin sayfaları arasındaki işareti seçiyor: `BreadcrumbSeparator.Chevron`, bir ok ve yine temanınki, ya da `BreadcrumbSeparator.Slash`, bir yolun yazıldığı gibi izin yazı stilinde bir eğik çizgi. Stilin onsuz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `PantrixDataTable`, stili ve renkleri istediğinde sıralamalarını bir raporun çizdiği gibi işaretliyor: `DataTableStyle`'ın `sortMark`'ı sıralayan her başlığa iki yönlü bir işaret koyar (`DataTableSortMark.Always`), `sortArrowPlace`'i oku sona yaslanan bir kolonda da adın ardına alır (`DataTableSortArrowPlace.AfterName`); `DataTableColors.sortedHeaderContent` ve tablonun `sortedHeaderTextStyle`'ı sıralayan başlığın adını ve okunu kendi rengiyle ve yazısıyla yazar.
*   `PantrixDataTable` bir `rowFill` alıyor: bir satırın şeridin yerine yattığı, uygulamanın kendi dolgusu; `DataTableStyle.expanderChevron` satırı açan oku satır boyunca baktırır, satır açılınca ok aşağı döner (`DataTableChevron.Along`).
*   `TagStyle.borderDash` bir etiketin kenarını kesiklere böler, bir çipinki gibi bir `DividerDash` ile: gerçeğinin yerine duran bir şeyi, bir emülatörü ya da bir taslağı işaretleyen etiket böyle ayrılır.
*   `ElasticDatePickerStyle.fillsWidth` false verilince esnek tarih seçicinin alanı, verilen genişlik yerine gösterdiği kadar geniştir, hızlı menünün düğmesi ve aralığın adı ya da uçları kadar: bir süzgeç çubuğunun öteki hapları arasında bir hap.
*   `DataTableColumn.fitsContent`, `DataTableColumn.text`'inki de, bir kolonu bir genişlik ya da pay yerine sırasının okuyla başlığı ve en geniş hücresi kadar geniş yapıyor: her dilde sözcüklerinden geniş olmayan, kalanı paylaşan kolonlara bırakan bir sayı ya da tarih kolonu. Hücreleri ölçtüğü kopyalar hiç görünmez: etiketleri sayılmaz, bir hücredeki açık menü bir kez açılır ve içlerindeki hiçbir şey bildirilmez.
*   `TabBadge.maxCount`, bir sekmenin rozetinin tam yazdığı en büyük sayı, `PantrixBadge`'inki gibi: sayısı yüzleri bulan bir sekme, `999` verilince `99+` yerine `186` yazar. Rozetin onsuz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `NavigationBadge.maxCount` aynısını bir navigation bar'ın ya da bir navigation rail'in hedefi için yapar: `999` verilince rozeti `99+` yerine `142` yazar. Rozetin onsuz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `PantrixDataTable` bir `rowAccent` alıyor: bir satırın baş kenarında, kutularından önce ve listede kaydın başında, bir tonun rolünün renginde bir işaret; `rowTone` gibi bütün satırı boyamadan ötekilerin arasında çöken bir oturum. `DataTableStyle`'ın `accentWidth`'i, `accentInset`'i ve `accentCorner`'ı işaretin genişliğini, satırın üstünden ve altından uzaklığını ve kenardan uzak köşelerinin yuvarlaklığını belirler: verilmezse 3dp, satırın bütün yüksekliği ve köşeli.
*   Süzgeç olan `PantrixChip(label, selected, onSelectedChange)` bir `leading` ve bir `trailing` yuvası alıyor: etiketinin önünde, açıkken de kapalıyken de onay işaretinin yerinde duran ve ardından gelen, ikonun renginde; bir olay listesinin tür süzgeçlerinin bir türün noktasını ve sayısını `● Custom 3.28M` diye çizdiği gibi, `PantrixChoiceChip`'in yuvalarının yaptığı gibi. Çip tek bir onay kutusu kalır; önünde yuvası olmayan süzgeç onay işaretini eskisi gibi gösterir.
*   `ChartAxis.placeLabel` bir grafiğin ekseninin her yerini bir `ChartPlaceLabel` olarak yazıyor: adı, altında daha küçük bir `secondLine` ve kendi `color`'ı ve `weight`'i; günlük bir grafiğin her günün numarasını haftanın gününün üstüne, hafta sonunun günlerini çubuklarının renginde yazdığı gibi. İki satırlı bir ad eksenin aralığı için tek bir yerdir, adlar eğik yazılınca tek satıra iner, tooltip'te ve ekran okuyucuya bütün olarak söylenir.
*   `PantrixMenu` bir `titleTrailing` yuvası alıyor: başlığının satırının sonunda, başlığın yazısında ve renginde duran şey; bir alan adı menüsünün `DOMAIN`'den sonra `5 domains` yazdığı gibi. Yalnızca bir `title` ile çizilir, panelin satırında da sheet'in başlık satırında da; ekran okuyucu onu başlıktan sonra duyar.
*   `SegmentOption` bir `leading` ve bir `trailing` yuvası alıyor: etiketinin önünde ikonunun yerinde duran ve ardından gelen, segmentin durumunun etiket renginde ve yazısında; bir panonun bir segmentin içinde saydığı gibi, `Endpoints 214`, ya da her durum grubunu kendi renginde bir noktayla işaretlediği gibi. Segmentin adı yine etiketidir. Seçeneğin onlarsız kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `PantrixBadge(compact)`, `TabBadge.compact` ve `NavigationBadge.compact` bir rozetin sayısını temanın dilinde, binlerle kısaltarak yazıyor, bir kartın rakamını yazdığı gibi: İngilizcede `884.4K`, Türkçede `884,4 B`; binin altında tam yazılır ve `maxCount` onu kesmez. `PantrixBadge(count: Long?)` bir Int'in tuttuğunu aşan bir sayıyı, bir günlüğün kayıtları gibi, çiziyor.
*   `PantrixFunnelChart` bir ürünün adım hunisini çiziyor: `FunnelShape.Steps` çubuklarını grafiğin kenarına oturtur; `loss` (`FunnelLoss`) her aşamanın bir öncekine göre kaybettiğini çubuğunun üstüne ya da çevresine, tehlike rolünün soluk dolgusunda ve sığıyorsa sayısıyla koyar, oturan bir çubuğun üstünde kutunun tepesine, `FunnelLoss.format` ile `countColor` ve `countWeight` içinde yazarak; oturan bir çubuk yalnızca boşta kalan ucunda yuvarlanır, kaybı üstünde duruyorsa köşeli olur ve onun yerine kaybın kutusu yuvarlanır; çubuklar eksenin renginde bir çizginin üstünde durur; `stageHead` ve `stageFoot` çağıranın kendi parçasını bir aşamanın iki ucuna, çizim alanının dışına koyar, bir adımın erişimini sütununun üstüne, numarasını ve adını altına yazar gibi.
*   Çıkarılabilen `PantrixChip(label, onClick)`, süzgeç çipi gibi bir `leading` ve bir `trailing` yuvası alıyor: etiketinin önünde sessiz bir sözcük, `where device_brand = Samsung`, ve arkasında, çıkarma düğmesinden önce bir sayı.
*   `SelectOption.group` bir `PantrixSelect`'in ya da bir `PantrixMultiSelect`'in seçeneklerini gruplar hâlinde, her birini adının ve listenin o gruptan kaç seçenek gösterdiğinin altında listeliyor; iki seçici de seçeneklerinin altına bir not, bir `footer` alıyor. `SelectOption` etiketinin altında bir `supportingText` ve ikonunun yerinde kendi `leading` işaretini alıyor. İki seçici de `empty` (listenin satırı olmadığında, aranan verilerek ne dediği), `loading` (seçenekler okunurken yer tutucu satırlar) ve `sheetTitle` (etiketten ayrı sheet başlığı) alıyor; `PantrixSelect` kutusunun sonunda, seçimin ardından bir not olan `trailing`'i alıyor. Bir seçeneğin işareti etiketinin satırında duruyor. `SelectStyle.minListWidth` listeyi dar bir kutudan geniş yapıyor; `groupRole` ve `groupWeight` bir grup başlığının yazısını veriyor. Seçeneğin grupsuz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `ButtonStyle.borderDash` kenarı olan bir düğmenin kenarını, `ChipStyle.borderDash`'in bir çipinkini çizdiği gibi kesik çiziyor: eklediği adımların altında tam genişlikte bir "Add step".
*   `ChartTooltip(pin = true)` tooltip alan her grafikte, bir grafiğin tooltip'ini basılan yerde, başında bir kapatma düğmesiyle, okuyucu onu kapatana ya da başka bir yere basana kadar açık tutuyor; ekranın `ChartState.selection` olarak kurduğu yer de böyle tutuluyor.
*   `PantrixCommandPalette` `groups` (`CommandGroup`: başlığın `count`'u, grubun `loading` yer tutucuları ve `noteLeading` işaretinin ardındaki `note`'u; notu olan grup, başka bir şey listelenirken komutsuz da listelenir), bir `footer`, yazılan verilerek uygulamanın kendi `empty` yeri ve `presentation` (`CommandPalettePresentation`) alıyor: telefonda bütün pencerenin üstünde, alanının yanında temanın `PantrixStrings.cancel`'ıyla. `PantrixCommand` bir `leading` işareti, bir `trailing` uç ve bir `monospace` etiket alıyor; onlarsız kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `TabsStyle.indicatorWidth` (`TabIndicatorWidth.Content`) yalnızca sekmenin tuttuğunun altını çiziyor; `labelRole`, `labelWeight` ve `selectedLabelWeight` etiketlerin yazısını ve kalınlıklarını veriyor; `gap` sekmeleri birbirinden ayırıyor.
*   `PantrixTextField`, `PantrixSecureTextField` ve `PantrixTextArea` `required` alıyor: temanın `PantrixStrings.required`'ı etiketin sonunda `Optional`'ın yerinde duruyor.
*   `PopoverStyle.padding` ve `PopoverStyle.shadow` bir popover'ın kenarının içindeki boşluğu ve gölgesini veriyor, bir menünün ve bir sheet'in stili gibi.
*   `TextFieldStyle.countPlacement` (`FieldCountPlacement.Label`) bir alanın sayacını etiketinin sonuna yazıyor; `labelPlacement` (`FieldLabelPlacement.Start`) `labelWidth` ile etiketi alanın başında bir sütuna koyuyor: `PantrixTextField` gibi çizilen her alanda.
*   `PantrixRadioButton(supportingTextStyle)` yardımını, etkinken ve hatada değilken, kendi renginde yazıyor.
*   `PantrixMenuItem(closes = false)` menüsünü açık tutuyor, menünün bir bölümünü onun yerinde açan bir satır gibi.
*   `PantrixTag(leading)` uygulamanın kendi işaretiyle başlıyor; `PantrixTag(dot, pulse)` ve `PantrixBadge(pulse)` canlı bir nokta çiziyor: ondan büyüyüp solan bir halka, sistem daha az hareket istediğinde duran.
*   `SidebarItem.badge` bir kenar çubuğunun satırına bir `NavigationBadge` koyuyor: sütunda sonunda, rayda ikonunun üstünde. Onsuz kurucusuna karşı derlenmiş kod çalışmayı sürdürür.
*   `HeatmapScale.bands` (`HeatmapBand`) bir ısı haritasının ya da bir treemap'in ölçeğini, açıklamanın yazdığı, her biri bir renkte adlı bantlara bölüyor; `PantrixHeatmap(plainColumns)` sütunları gölgelemeden bırakıyor, rakamlarını yazıyor ve ölçeğe katmıyor. Bantsız kurucusuna karşı derlenmiş kod çalışmayı sürdürür.

### Değişenler

*   **Kırıcı:** `ListItemStyle`, kendi `oneLineHeight`, `twoLineHeight` ve `threeLineHeight`'ı yerine her `ListItemSize` için bir `ListItemSizeStyle` tutuyor: `extraSmall`, `small`, `medium` ve `large`. Onları veren bir stil artık `medium`'da veriyor; bir markanın `listItem.oneLineHeight`'ı ve öteki ikisi `listItem.size.medium.oneLineHeight` ve benzerleri oldu.
*   **Kırıcı:** her bileşenin ikonu temanın ikon boyutu ölçeğinin bir adımı: bir stilin ikon boyutu `Dp` yerine bir `IconSizeSpec` (`ButtonSizeStyle.iconSize`, `IconStyle.size`, `TagSizeStyle.iconSize`, `ListItemStyle.chevronSize`, `DataTableStyle.sortIconSize` ve öbürleri) ve daha büyük bir ölçek verilen bir tema her bileşenin ikonunu daha büyük çiziyor. Bir preset'in ölçeğin dışındaki boyutu en yakın adıma taşındı: masaüstünün ve web'in çiplerinde, seçicilerinde, segmentlerinde, kenar çubuğunda ve metin alanlarında, iOS'un segmentlerinde ve Android'de ve iOS'ta veri tablosunun sıralama okunda 18dp'den 16dp'ye; iOS'un akordeonlarında, sekmelerinde, menülerinde ve komut paletinde ve masaüstünün ve web'in kenar çubuğu rayında 22dp'den 24dp'ye; iOS'un etiketlerinde 13dp'den 14dp'ye. En büyük adımın ötesindeki boyutlar, büyük bir düğmeninki, bir dosya bırakma alanınınki ve bir boş durumunki, sabit kalıyor.
*   **Kırıcı:** `TagStyle`, `shape`'inin ve `borderWidth`'inin yanında her `TagSize` için bir `TagSizeStyle` tutuyor: `extraSmall`, `small`, `medium` ve `large`. Bir etiketin yüksekliği, boşluğu, ikonu ve noktası her etiket için değil, bir boyut için veriliyor, `TagStyle(medium = TagSizeStyle(height = 28.dp))`; bir markanın token'ları da `tag.size.<boyut>.height` ve benzerleri. `PantrixTag`'in `textStyle`'ı footnote'un yerine değil, boyutunun yazısının üstüne geliyor: verdiği alanlar boyutunkilerin yerine geçiyor.
*   `PantrixSelect`'in kutusu seçilen seçeneğin ikonunu ya da `leading` işaretini yazdığının önünde gösteriyor.
*   **Kırıcı:** `ChartTooltip`, `pin`'i `content`'inin hemen önünde alıyor: `content`'i dördüncü argümanı olarak konumla veren bir çağrı onu adıyla verir. `pin`'siz kurucuya karşı derlenmiş kod çalışmayı sürdürür.
*   **Kırıcı:** `TabBadge.count` ve `NavigationBadge.count` bir `Long?`, bir günlüğün sayıları bir Int'in tuttuğunu aştığı için. `Int` bir sayıyla kurulan rozet, bir Int alan kurucuyla eskisi gibi kurulur; sayıyı okuyan kod bir `Long` okur, bunlara ve `PantrixBadge`'e çıplak bir `null` olarak verilen `count` da artık hiç verilmez.
*   **Kırıcı:** `PantrixIconButton`'ın `style`'ı bir `ButtonStyle` değil, bir `IconButtonStyle`. Metin düğmeleri arasındaki bir ikon düğmesi, bir düğme grubunda, bir araç çubuğunda, bir sayfanın eylemlerinde ya da bir durum çubuğunda, onlar kadar yüksek olsun diye yine onların `ButtonStyle`'ının boyutlarını alıyor.

### Düzeltilenler

*   `FormState.field`'ın bir alanı kurallarını her çizimde yeniden alıyor: gösterdiği mesaj, bir ekranın temanın dilinden kurduğu kelimeleri izliyor; eskiden dil değişince ilk çizimdekini koruyordu.
*   Bir `PantrixPageScaffold`'un ya da `PantrixLazyPageScaffold`'un içerikteki başlığının altındaki satır, `subtitleStyle` bir renk veriyorsa o rengi alıyor, vermiyorsa temanın `textSecondary`'sinde kalıyor: stilin rengi önceden yok sayılıyordu.
*   Bir `PantrixLink` nerede durursa dursun kendi düğümü oluyor: tuttuğunu tek bir şey olarak okuyan bir `PantrixAlert`'ün eyleminde bir test onu etiketiyle buluyor ve bir ekran okuyucu onu bir bağlantı olarak duyuyor; eskiden uyarının sözlerinin bir parçasıydı.
*   Bir `PantrixSecureTextField`'ın metnini gösteren buton ve bir metin alanının temizleme butonu dokunma hedefinin genişliğini ve kendi yüksekliklerini koruyor: hedef kutunun üstüne ve altına uzanıyor; dokunma hedefinden alçak bir stilin alanı, butonun onu hedef kadar uzun yaptığı yerde artık stilinin söylediği kadar uzun.
*   Lejantı çizim alanının üstünde ya da altında duran bir grafik, yerleşmeden önce ne kadar uzun olduğu sorulunca yerleştiği yüksekliği söylüyor, lejantınkini grafiğin genişliğinde ve boşluğuyla: `PantrixChart`, `PantrixLineChart`, `PantrixBarChart`, `PantrixAreaChart`, `PantrixRangeChart`, `PantrixWaterfallChart`, `PantrixCandlestickChart`, `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart` ve `PantrixPolarChart`, renk ölçeği orada duran `PantrixHeatmap` ve `PantrixTreemap` de. Önceden yalnızca çizim alanının yüksekliğini söylüyordu: en uzun çocuğu kadar uzun bir satır (`Modifier.height(IntrinsicSize.Max)`) onu sıkıştırıyor, bir kartta altında duranı kesiyordu.

### Public API

`com.pantrixui:components` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `AccordionStyle(…)`
- `AlertColors(…)`
- `AlertColors.copy(…)`
- `AvatarColors(…)`
- `AvatarColors.copy(…)`
- `AvatarStyle(…)`
- `ButtonSizeStyle(…)`
- `ButtonStyle(…)`
- `CardStyle(…)`
- `ChartAxis(…)`
- `ChartStyle(…)`
- `CheckboxStyle(…)`
- `ChipColors(…)`
- `ChipColors.copy(…)`
- `ChipStyle(…)`
- `CodeBlockStyle(…)`
- `CodeEditorStyle(…)`
- `CommandPaletteStyle(…)`
- `DataTableColors(…)`
- `DataTableColors.copy(…)`
- `DataTableStyle(…)`
- `DialogColors(…)`
- `DialogColors.copy(…)`
- `DialogStyle(…)`
- `DiffViewStyle(…)`
- `ElasticDatePickerStyle(…)`
- `EmptyStateStyle(…)`
- `FileDropStyle(…)`
- `FileItemStyle(…)`
- `FilledTextFieldStyle(…)`
- `IconStyle(…)`
- `JsonViewStyle(…)`
- `ListItemStyle(…)`
- `MenuColors(…)`
- `MenuColors.copy(…)`
- `MenuStyle(…)`
- `NavigationBarStyle(…)`
- `NavigationRailStyle(…)`
- `PageScaffoldStyle(…)`
- `PantrixBadge(…)`
- `PantrixButton(…)`
- `PantrixChip(…)`
- `PantrixCommandPalette(…)`
- `PantrixDataTable(…)`
- `PantrixDivider(…)`
- `PantrixFunnelChart(…)`
- `PantrixHeatmap(…)`
- `PantrixHorizontalDivider(…)`
- `PantrixIconButton(…)`
- `PantrixLazyPageScaffold(…)`
- ve 27 tane daha

`com.pantrixui:components` paketinden kaldırılan bildirimler; onları kullanan çağrı bozulur:

- `final val dotSize in TagStyle`
- `final val height in TagStyle`
- `final val horizontalPadding in TagStyle`
- `final val iconPadding in TagStyle`
- `final val iconSize in TagStyle`
- `final val oneLineHeight in ListItemStyle`
- `final val threeLineHeight in ListItemStyle`
- `final val twoLineHeight in ListItemStyle`

<details>
<summary>`com.pantrixui:components` paketine eklenen 351 bildirim</summary>

- `constructor(#A, String, ImageVector?, Boolean, Function2<Composer, Int, Unit>?, Function2<Composer, Int, Unit>?, String?) in SegmentOption`
- `constructor(#A, String, ImageVector?, Boolean, String?, String?, Function2<Composer, Int, Unit>?, String?) in SelectOption`
- `constructor(Boolean, Boolean, Function1<Double, String>?, Boolean, Function3<List<ChartPoint>, Composer, Int, Unit>?) in ChartTooltip`
- `constructor(Color) in PageScaffoldColors`
- `constructor(Color, Color, DividerDash?, Boolean, Function1<Double, String>?, Color, FontWeight?) in FunnelLoss`
- `constructor(Double, Color, String) in HeatmapBand`
- `constructor(Double?, Double?, Int, Color, Color, List<HeatmapBand>) in HeatmapScale`
- `constructor(Dp, Dp) in DividerDash`
- `constructor(Dp, Dp, Dp) in ListItemSizeStyle`
- `constructor(Dp, Dp, Dp, IconSizeSpec, Dp, TypeRole?, FontWeight?) in TagSizeStyle`
- `constructor(Dp, Dp, IconSizeSpec, Dp, LinkUnderline?, BreadcrumbSeparator?) in BreadcrumbStyle`
- `constructor(Dp, IconSizeSpec) in IconButtonSizeStyle`
- `constructor(IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle, IconButtonSizeStyle) in IconButtonStyle`
- `constructor(ShapeSpec, Dp, Dp, Dp, Dp, Dp, Dp, IconSizeSpec) in AlertStyle`
- `constructor(String, String, Dp, Float, … 15 parameters) in DataTableColumn`
- `constructor(String, String, Dp, Float, … 16 parameters) in DataTableColumn`
- `constructor(String, String, ImageVector?, List<SidebarItem>, String?, Boolean, NavigationBadge?, String?) in SidebarItem`
- `constructor(String, String, String?, ImageVector?, … 13 parameters) in PantrixCommand`
- `constructor(String, String?, Boolean, String?, Function2<Composer, Int, Unit>?) in CommandGroup`
- `constructor(String, String?, Color, FontWeight?) in ChartPlaceLabel`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Int?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in NavigationBadge`
- `constructor(String?, Long?, BadgeTone, BadgeColors?, Int, Boolean) in TabBadge`
- `enum entry Above in FieldLabelPlacement`
- `enum entry Adaptive in CommandPalettePresentation`
- `enum entry AfterName in DataTableSortArrowPlace`
- `enum entry Along in DataTableChevron`
- `enum entry Always in DataTableSortMark`
- `enum entry Below in FieldCountPlacement`
- `enum entry Chevron in BreadcrumbSeparator`
- `enum entry Content in TabIndicatorWidth`
- `enum entry Down in DataTableChevron`
- `enum entry End in AlertActionPlacement`
- `enum entry End in SupportingPaneSide`
- `enum entry ExtraSmall in ListItemSize`
- `enum entry ExtraSmall in TagSize`
- `enum entry FullScreen in CommandPalettePresentation`
- `enum entry Inner in DataTableSortArrowPlace`
- `enum entry Label in FieldCountPlacement`
- `enum entry Large in ListItemSize`
- `enum entry Large in TagSize`
- `enum entry Medium in ListItemSize`
- `enum entry Medium in TagSize`
- `enum entry OnHover in DataTableSortMark`
- `enum entry Panel in CommandPalettePresentation`
- `enum entry Slash in BreadcrumbSeparator`
- `enum entry Small in ListItemSize`
- `enum entry Small in TagSize`
- `enum entry Start in FieldLabelPlacement`
- ve 301 tane daha

</details>

## Material 3

`com.pantrixui:material3`

### Değişenler

*   Köprü Material 3 1.9.0 yerine 1.13.0 üzerine kuruluyor ve ona bağlı bir uygulamaya onu getiriyor.

## Diğer paketler

Değişiklik günlüğünde bu sürüm için `com.pantrixui:mcp` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:detekt-rules` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:annotations` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:testing` satırı yok.
