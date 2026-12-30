# Değişiklik Günlüğü

English: [CHANGELOG.md](./CHANGELOG.md)

Pantrix UI'da nelerin değiştiği, kütüphaneyi kullanan biri için.

*   **Biçim:** bu dosya [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)'u, sürümler de [Semantic Versioning](https://semver.org/spec/v2.0.0.html)'i izler.
*   **Kırıcı değişiklikler:** 1.x içinde bir sürümle derlenen bir uygulama, sonraki her sürümle olduğu gibi derlenir; söz [CONTRIBUTING.tr.md](./CONTRIBUTING.tr.md#uyumluluk)'dedir. 1.0.0'dan önce bir minor sürüm API'yi bozabiliyordu. Bozan bir değişiklik **Kırıcı** diye işaretlenir.
*   **Hangi değişiklik satır alır:** hangilerinin aldığını ve satırın nasıl yazıldığını [CONTRIBUTING.tr.md](./CONTRIBUTING.tr.md#değişiklik-günlüğü) anlatır.

## [1.1.0] - 2026-12-30

1.1.0, 1.0.0 üzerine kurulan uygulamaların istediklerini getirir. Bir liste satırı bütünüyle bir anahtar ya da onay kutusu olabiliyor, platformun paylaşım sayfası dosya da alıyor, bir veri tablosunun satırları başlıkların altında gruplanıyor, bir kısayol yazılan karakterin kendisi olabiliyor. Sankey grafiğinin, yığılmış çubukların, durum izleyicinin, listeyle ayrıntısının, gezinme şeridinin, kenar çubuğunun, sheet'in ve dolu metin alanının daha ince ayarları var. Yarım yazılmış bir tarih formunun gönderilmesini engelliyor, ekran okuyucu bir grafiğin her serisine basabiliyor, Android'de bir modal açıldığı sayfanın yazı boyutunu koruyor. 1.0.0'daki bir uygulama olduğu gibi derlenir; yalnızca `HapticType` üzerindeki `else`'siz bir `when`'in sayacağı yeni bir değer var.

### Eklenenler

#### Foundation

`com.pantrixui:foundation`

*   `ShareSheet.share` dosya da gönderiyor, bir resim de, yanlarında bir metinle; `ShareSheet.takesFiles` sayfanın bunu yapıp yapmadığını söylüyor. Android'de onları kütüphanenin kendi sağlayıcısı ödünç veriyor, `<uygulamanın kimliği>.com.pantrixui.shared`; onu uygulamaya `foundation`'ın manifesti ekliyor. `TestShareSheet` dosyaları `sharedFiles`'ta tutuyor.
*   `PantrixShortcut('?')`, hangi tuşta olursa olsun, yazılan karakterle bir kısayol: `PantrixKeycaps` onu bir kapağa yazıyor, `Modifier.onShortcut` bir alanın yazmadığı yerde çalıştırıyor.
*   `HapticType.KeyPress`, uygulamanın çizdiği bir klavyenin tuşu için: Android'in klavye dokunuşu, iOS'un seçimi. Uygulamanın `HapticType` üzerindeki `else`'siz bir `when`'i onu da saymalı.
*   `PantrixStrings.spaceKey`, boşluk tuşunun bir kapakta nasıl anıldığı, ve onun için `PantrixShortcut.keysOn` ile `writtenOn`'un `strings`'i: Türkçe bir sayfa "Boşluk" diyor.

#### Bileşenler

`com.pantrixui:components`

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

#### Foundation

`com.pantrixui:foundation`

*   Pantrix Symbols'te bir `PantrixShortcut`'ın Apple'ın sistemlerinde yazıldığı oklar da var, `← ↑ → ↓ ↩ ↖ ↘`: kendi yazı tipinde olmayan bir marka tarayıcıda onların yerine kutu, Enter için de emoji çiziyordu.

#### Bileşenler

`com.pantrixui:components`

*   `PantrixElasticDatePicker`'ın `timeWindowButtons`'ı, alanın yanında durunca aralığın sözlerine yer kalmıyorsa, telefonda olduğu gibi, alanın altına iner.
*   `PantrixTwoPane` her panelin içeriğine panelin yerini pencere olarak söylüyor: `PantrixTheme.window` ve `PantrixTheme.layout` dar bir panelde de bütün pencereyi söylüyordu, panel iskeletlerinde ise hiç öyle değildi.
*   Kat yeri yerinin içinden dik geçen, düz açılmış bir katlanabilirde `PantrixListDetailScaffold` listeyi ve ayrıntıyı en az genişliklerinden, `minListWidth` ve `minDetailWidth`'ten başlayarak yan yana gösteriyor: yanında bir ray duran böyle bir ekran ona tek panel bırakıyordu.
*   Yalnızca okunan, `onClick`'i ya da `onCheckedChange`'i olmayan bir `PantrixCheckbox`, `PantrixRadioButton` ve `PantrixSwitchButton` dokunma hedefi ayırmıyor: kendisi basılan bir karttaki, kartın koyduğu yerde duruyor. Devre dışı olan hedefini koruyor.

#### Araçlar

`com.pantrixui:detekt-rules`

*   detekt'in `UntaggedControl`'ı, `onClick` verilip `tagKey` verilmeyen `PantrixCard` ve `PantrixTag`'i de bildiriyor.
*   detekt'in `UntaggedControl`'ı, `onCheckedChange` verilip `tagKey` verilmeyen bir `PantrixListItem`'ı bildiriyor.

### Düzeltilenler

#### Foundation

`com.pantrixui:foundation`

*   `PantrixStrings.timeWords`'ün sözleri paketlerinin `digits`'iyle sayıyor: 0–9 rakamları verilen bir Arapça paket "15 gün önce"yi Arapçanın kendi rakamlarıyla yazıyordu.

#### Bileşenler

`com.pantrixui:components`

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

#### Araçlar

`com.pantrixui:detekt-rules`

*   detekt'in `UntaggedControl`'ı, etiketini `modifier`'ında `Modifier.pantrixTestTag` ile koyan bir kontrolü de Compose'un `testTag`'iyle koyan gibi kabul ediyor: kütüphanenin kendi modifier'ını bildiriyordu.

## [1.0.0] - 2026-12-23

1.0.0, Pantrix UI'ın ilk kararlı sürümüdür: Android, iOS, masaüstü ve web için, içinde Material olmadan Compose Foundation üstüne kurulu 108 bileşen. Bundan sonra 1.x'in bir sürümüyle derlenen bir uygulama, sonraki her sürümle olduğu gibi derlenir ([CONTRIBUTING.tr.md](./CONTRIBUTING.tr.md#uyumluluk)). Bu yüzden API'de değişecek ne kaldıysa burada, tek seferde değişir: bir dil paketinin sözcükleri, grafiklerin yığılması, yönü ve adları, her grafikte tek bir parametre sırası, sekmelerle gezinme için tek bir rozet; kullanımdan kaldırılmış ya da gizli olanlar da gider. Her biri aşağıda, yerine geçenle birlikte **Kırıcı** diye işaretlidir; 0.4.0'dan gelen bir uygulama yalnızca orada adı geçen çağrıları değiştirir.
Gezinme bar'ının ve şeridinin hangi etiketleri yazacağını, şeride bir alt bölüm ve bir hizalama, sekmeye yuvalar, iki parmakla taşınan bir graf ve bir grafiğin etiketlerinin yazılma sırasını getirir; oklar gezinmede dolaşır ve yoğun grafikler birkaç kat hızlı çizilir.

### Eklenenler

#### Foundation

`com.pantrixui:foundation`

*   `ShapeRole.ExtraLarge`: bir bileşenin şeklinin, `PantrixShapes.xl` için bir adı olmayan adımı.
*   `PantrixStrings.minusSign`: bir paketin sıfırın altındaki bir niceliğin önüne yazdığı işaret, verilmedikçe `-`.
*   `PantrixIcons.Home`, `Bell` ve `Grid`; bulunulan hedef için dolu çizilen dokuz ikon, `HomeFilled`, `BellFilled`, `GridFilled`, `InboxFilled`, `StarFilled`, `FolderFilled`, `PersonFilled`, `CalendarFilled` ve `SettingsFilled`; ve bütün seti bir listede veren `PantrixIcons.all`.
*   `PantrixOpacity`: bileşenlerin bir rengin ne kadarını üstlerine ve altlarına serdiği, `Hover`, `Press`, `LineOnFill` ve üç pay daha; uygulamanın kendi kontrolü için.
*   `ComponentTokenOverrides` bir markanın açıp kapattıklarını (`flags`) ve verdiği süreleri (`millis`) de alıyor: `"switch.thumbAlwaysLight"`, `"tooltip.pointerRestMillis"`.
*   `PantrixTimePoint.parseDateMath`, UTC'den farkı yazılmayan bir anı ve yalnız bir günü de okuyor: `offsetAt`'in söylediği saatte, verilmedikçe cihazınkinde.
*   `PantrixStrings`'te `named`, `valueRange` ve `sentenceSeparator` var: bir grafiğin ekran okuyucuya söylediklerini birleştirdiği sözler.

#### Bileşenler

`com.pantrixui:components`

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

#### Araçlar

`com.pantrixui:detekt-rules`

*   `UntaggedControl` artık `onSelect` verilip `tagKey` verilmeyen bir grafiği de bildiriyor: `PantrixChart` ile ailesinin grafikleri, `PantrixPieChart`'tan `PantrixGanttChart`'a kadar ötekiler ve `PantrixStatusTracker`. `onSelect` verilmeyen grafiğe dokunmuyor.
*   Açılmadıkça kapalı duran `DrawnPastTheFile`: bir grafiğin çizdiği, SVG ve PDF dosyasının tutmayacağı şeyi, örneğin bir katmanı, bir görseli ya da dairesel bir geçişi bildirir.

### Değişenler

#### Foundation

`com.pantrixui:foundation`

*   **Kırıcı:** Bir `PantrixStrings` paketi başka birinden yalnızca değişen sözcüklerle kuruluyor: `copy(close = "Schließen")` yerine `PantrixStrings.English.copy { close = "Schließen" }`. Kurucusu artık herkese açık değil. Sözcükler eskisi gibi okunuyor, `PantrixTheme.strings.close`, ve sonraki bir sürümde eklenen bir sözcük hiçbir paketi bozmuyor.

#### Bileşenler

`com.pantrixui:components`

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

#### Bileşenler

`com.pantrixui:components`

*   **Kırıcı:** Değer üzerindeki metin alanlarının, 0.3.0'dan beri kullanımdan kalkmış olan `visualTransformation` alan hâlleri: tutulduğundan başka türlü gösterilen bir metin bir `TextFieldState` ve bir `outputTransformation`, bir parola `PantrixSecureTextField` alıyor.
*   **Kırıcı:** Ayırıcıların `DefaultThickness` ve `DefaultStartIndent`'i: bir ayırıcı söylenmedikçe `1.dp` kalınlığında ve girintisiz.
*   **Kırıcı:** Daha eski bir sürümle derlenmiş kod için tutulan gizli kurucular ve işlevler. Bir uygulama eskisi gibi derleniyor; Pantrix üzerine kurulu bir kütüphane, her sürümde olduğu gibi yeniden derleniyor.

### Düzeltilenler

#### Foundation

`com.pantrixui:foundation`

*   `PantrixStrings.Arabic` sıfırın altındaki bir niceliği, çevresindeki yazı ters yöne aksa da eksisini rakamlarının önünde tutan işaretle yazıyor: Unicode'un dil verisindeki gibi.
*   Android'in azaltılmış hareketi, yüksek karşıtlıklı metni ve renk düzeltmesi, kullanıcı uygulama çalışırken açıp kapattıkça izleniyor; bir kez okunuyordu.
*   `PantrixColors.contentColorFor`, dolgu olarak kullanılan `onSurface` için `textInverse` veriyor: onunla doldurulan bir yüzey üstünde okunan bir renkle yazıyor.
*   Tanılama, penceresinin boyutu yokken, başka bir sekmenin arkasında açılmış bir tarayıcı sekmesinde olduğu gibi, bir denetimi artık küçük dokunma hedefi diye bildirmiyor.
*   Tarayıcıda bir yazı tipinin dosyası, ondan kaç ağırlık çizilirse çizilsin, bir kez okunuyor ve ağırlıkları birlikte geliyor: yazı tipini beklemeyen bir uygulama birkaç kez değil, bir kez yeniden yerleşiyor.

#### Bileşenler

`com.pantrixui:components`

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

## [0.4.0] - 2026-12-22

0.4.0 temaya bir ikon boyutu ölçeği ve bir gölge ölçeği verir; her bileşenin ikonları ve gölgeleri onların birer basamağıdır. Bileşenlere de bir ürünün ekranlarının istediği yuvaları, boyutları ve stil alanlarını getirir: çiplerde, segmentlerde, menü satırlarında, seçicinin seçeneklerinde ve komutlarda baş ve son yuvaları, liste öğelerine ve etiketlere boyutlar, ikon düğmesine kendi stili, bir alanın zorunlu ya da isteğe bağlı sözüyle ön ek ve son ek, iğnelenen bir grafik ipucu, kayıplarıyla bir basamaklı huni, bir grafiğin ekseninde yer etiketleri, ısı haritası bantları, gruplu seçenekler ve komut grupları. Kodu şu yerlerde bozar: bir stilin tuttuğu boyutu artık bir boyut ailesinin tuttuğu yerde (`ListItemStyle`, `TagStyle` ve artık `IconSizeSpec` olarak verilen her ikon boyutu); `PantrixIconButton`'ın bir `IconButtonStyle` aldığı yerde; bir çağrının `PantrixTheme`'in ya da `ChartTooltip`'in içeriğini sırasıyla verdiği yerde; bir sekmenin ya da bir hedefin rozet sayısının okunduğu, artık `Long` olan yerde. Bir uygulamanın Android modülleri Android 37.2'ye karşı derlenir.

### Eklenenler

#### Foundation

`com.pantrixui:foundation`

*   `PantrixStrings.optional`, boş kalabilecek bir alanın kelimesi, her yerleşik pakette: `Optional`, `İsteğe bağlı` ve `اختياري`.
*   `PantrixTheme.iconSizes` bir ikon boyutu ölçeği, `PantrixIconSizes`: `xs` 12dp'den `xl` 24dp'ye. `PantrixTheme` onu `iconSizes` olarak alıyor ve yoğunluk, yazıyı ölçeklemediği gibi onu da ölçeklemiyor. Bir stil ondan bir adımı bir `IconSizeRole` ile, ölçeğin dışında bir boyutu `IconSizeSpec.Fixed` ile istiyor; `IconSizeSpec.toDp()` birini geçerli temada okuyor, `ComponentTokenOverrides.iconSize` da bir markanınkini.
*   `PantrixTheme.shadows` bir gölge ölçeği, `PantrixShadows`: `xs`'ten `xl`'ye, bir sayfanın gölgelerini çizdiği gibi çiziliyor; her biri bir kayma, bir bulanıklık, bir yayılma ve bir rengi olan `ShadowLayer`'lardan bir `PantrixShadow`. `PantrixTheme` onu `shadows` olarak alıyor. Bir stil ondan bir basamağı `ShadowRole` ile, kendi gölgesini `ShadowSpec.Fixed` ile istiyor; `Modifier.pantrixShadow` da herhangi bir öğenin altına bir gölge çiziyor.

*   `PantrixStrings.compact` ve `PantrixStrings.percent`, `decimal` gibi `minFractionDigits` alıyor: bir kesri bitiren sıfırlar ona kadar korunuyor, `319.0K` ve `5.0%`; hepsi bir basamak gösteren bir sayı sütununun yazdığı gibi.

*   `LocalPantrixGround` ve `ProvidePantrixGround`, bir uygulamanın kendi dolgusunun, üstünde duranlara ne olduğunu söylemesini sağlıyor: okunurluk denetimi yarı saydam bir dolguyu, bir markanın mavisi üzerinde altıda bir beyaz bir karoyu, önceden okuyamadığı yerde o zeminin üstünde okuyor.

#### Bileşenler

`com.pantrixui:components`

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

*   **Kırıcı:** Pantrix UI Android 37.2'ye karşı derleniyor ve ona bağlı bir uygulama Android modüllerini Android 37.2'ye karşı derler (`compileSdk { version = release(37) { minorApiLevel = 2 } }`): kütüphanelerin Android arşivleri bunu istiyor ve 37.1'e karşı bir derleme `checkAarMetadata`'da durur.

#### Foundation

`com.pantrixui:foundation`

*   **Kırıcı:** `PantrixTheme`, `iconSizes`'ı `content`'inin hemen önünde alıyor: bütün argümanlarını konumla veren bir çağrı içeriği adıyla verir.

#### Bileşenler

`com.pantrixui:components`

*   **Kırıcı:** `ListItemStyle`, kendi `oneLineHeight`, `twoLineHeight` ve `threeLineHeight`'ı yerine her `ListItemSize` için bir `ListItemSizeStyle` tutuyor: `extraSmall`, `small`, `medium` ve `large`. Onları veren bir stil artık `medium`'da veriyor; bir markanın `listItem.oneLineHeight`'ı ve öteki ikisi `listItem.size.medium.oneLineHeight` ve benzerleri oldu.
*   **Kırıcı:** her bileşenin ikonu temanın ikon boyutu ölçeğinin bir adımı: bir stilin ikon boyutu `Dp` yerine bir `IconSizeSpec` (`ButtonSizeStyle.iconSize`, `IconStyle.size`, `TagSizeStyle.iconSize`, `ListItemStyle.chevronSize`, `DataTableStyle.sortIconSize` ve öbürleri) ve daha büyük bir ölçek verilen bir tema her bileşenin ikonunu daha büyük çiziyor. Bir preset'in ölçeğin dışındaki boyutu en yakın adıma taşındı: masaüstünün ve web'in çiplerinde, seçicilerinde, segmentlerinde, kenar çubuğunda ve metin alanlarında, iOS'un segmentlerinde ve Android'de ve iOS'ta veri tablosunun sıralama okunda 18dp'den 16dp'ye; iOS'un akordeonlarında, sekmelerinde, menülerinde ve komut paletinde ve masaüstünün ve web'in kenar çubuğu rayında 22dp'den 24dp'ye; iOS'un etiketlerinde 13dp'den 14dp'ye. En büyük adımın ötesindeki boyutlar, büyük bir düğmeninki, bir dosya bırakma alanınınki ve bir boş durumunki, sabit kalıyor.
*   **Kırıcı:** `TagStyle`, `shape`'inin ve `borderWidth`'inin yanında her `TagSize` için bir `TagSizeStyle` tutuyor: `extraSmall`, `small`, `medium` ve `large`. Bir etiketin yüksekliği, boşluğu, ikonu ve noktası her etiket için değil, bir boyut için veriliyor, `TagStyle(medium = TagSizeStyle(height = 28.dp))`; bir markanın token'ları da `tag.size.<boyut>.height` ve benzerleri. `PantrixTag`'in `textStyle`'ı footnote'un yerine değil, boyutunun yazısının üstüne geliyor: verdiği alanlar boyutunkilerin yerine geçiyor.
*   `PantrixSelect`'in kutusu seçilen seçeneğin ikonunu ya da `leading` işaretini yazdığının önünde gösteriyor.
*   **Kırıcı:** `ChartTooltip`, `pin`'i `content`'inin hemen önünde alıyor: `content`'i dördüncü argümanı olarak konumla veren bir çağrı onu adıyla verir. `pin`'siz kurucuya karşı derlenmiş kod çalışmayı sürdürür.
*   **Kırıcı:** `TabBadge.count` ve `NavigationBadge.count` bir `Long?`, bir günlüğün sayıları bir Int'in tuttuğunu aştığı için. `Int` bir sayıyla kurulan rozet, bir Int alan kurucuyla eskisi gibi kurulur; sayıyı okuyan kod bir `Long` okur, bunlara ve `PantrixBadge`'e çıplak bir `null` olarak verilen `count` da artık hiç verilmez.
*   **Kırıcı:** `PantrixIconButton`'ın `style`'ı bir `ButtonStyle` değil, bir `IconButtonStyle`. Metin düğmeleri arasındaki bir ikon düğmesi, bir düğme grubunda, bir araç çubuğunda, bir sayfanın eylemlerinde ya da bir durum çubuğunda, onlar kadar yüksek olsun diye yine onların `ButtonStyle`'ının boyutlarını alıyor.

#### Material 3

`com.pantrixui:material3`

*   Köprü Material 3 1.9.0 yerine 1.13.0 üzerine kuruluyor ve ona bağlı bir uygulamaya onu getiriyor.

### Düzeltilenler

#### Foundation

`com.pantrixui:foundation`

*   `BoxWithPantrixWindow`, onu çağıran her yeniden çizildiğinde, kutuyu hiçbir şey yeniden ölçmese de çağıranın ona son verdiğini çiziyor: `PantrixScaffold`'unun inset'leri verilen bir `PantrixSidebar`, pencere başlangıç kenarının genişliğinin altına daraltılıp yeniden genişletildikten sonra kendisine ilk söylenen satırı işaretlemeyi sürdürüyordu.

#### Bileşenler

`com.pantrixui:components`

*   `FormState.field`'ın bir alanı kurallarını her çizimde yeniden alıyor: gösterdiği mesaj, bir ekranın temanın dilinden kurduğu kelimeleri izliyor; eskiden dil değişince ilk çizimdekini koruyordu.
*   Bir `PantrixPageScaffold`'un ya da `PantrixLazyPageScaffold`'un içerikteki başlığının altındaki satır, `subtitleStyle` bir renk veriyorsa o rengi alıyor, vermiyorsa temanın `textSecondary`'sinde kalıyor: stilin rengi önceden yok sayılıyordu.
*   Bir `PantrixLink` nerede durursa dursun kendi düğümü oluyor: tuttuğunu tek bir şey olarak okuyan bir `PantrixAlert`'ün eyleminde bir test onu etiketiyle buluyor ve bir ekran okuyucu onu bir bağlantı olarak duyuyor; eskiden uyarının sözlerinin bir parçasıydı.
*   Bir `PantrixSecureTextField`'ın metnini gösteren buton ve bir metin alanının temizleme butonu dokunma hedefinin genişliğini ve kendi yüksekliklerini koruyor: hedef kutunun üstüne ve altına uzanıyor; dokunma hedefinden alçak bir stilin alanı, butonun onu hedef kadar uzun yaptığı yerde artık stilinin söylediği kadar uzun.
*   Lejantı çizim alanının üstünde ya da altında duran bir grafik, yerleşmeden önce ne kadar uzun olduğu sorulunca yerleştiği yüksekliği söylüyor, lejantınkini grafiğin genişliğinde ve boşluğuyla: `PantrixChart`, `PantrixLineChart`, `PantrixBarChart`, `PantrixAreaChart`, `PantrixRangeChart`, `PantrixWaterfallChart`, `PantrixCandlestickChart`, `PantrixPieChart`, `PantrixScatterChart`, `PantrixRadarChart` ve `PantrixPolarChart`, renk ölçeği orada duran `PantrixHeatmap` ve `PantrixTreemap` de. Önceden yalnızca çizim alanının yüksekliğini söylüyordu: en uzun çocuğu kadar uzun bir satır (`Modifier.height(IntrinsicSize.Max)`) onu sıkıştırıyor, bir kartta altında duranı kesiyordu.

## [0.3.0] - 2026-12-03

0.3.0, Pantrix UI'ı Kotlin 2.5.0'a ve Compose Multiplatform 1.13.0'a taşır. Onu alan bir uygulama Kotlin 2.5.0 ya da daha yenisiyle derlenir ve Android modüllerini Compose 1.13.0'ın istediği Android 37.1'e karşı derler; tek kırılma budur. Metin alanlarının `visualTransformation` alan `String` aşırı yüklemeleri Compose'un `VisualTransformation`'ıyla birlikte kullanımdan kalkar; onu vermeyen bir çağrı olduğu gibi çalışır. Grafikler, Compose 1.13'ün yaylı bir çizimde durdurduğu dışa aktarmayı yine yapar ve duran bir farenin altında klavyenin gösterdiği yeri tutar; JS derlemesindeki JSON görünümü de çağıranın seçtiği satırı gösterir. iOS'ta onay kutusu, anahtar ve çoklu seçimin seçeneği yardımcı teknolojilere, Compose 1.13'ün söylediği gibi, değeriyle bir aç/kapa denetimi olarak söylenir, artık seçili olarak değil: bir uygulamanın oradaki UI testi değerlerini okur.

### Değişenler

*   **Kırıcı:** Pantrix UI Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derleniyor ve ona bağlı bir uygulamaya Compose 1.13.0'ı getiriyor: uygulama Kotlin 2.5.0 ya da daha yenisiyle derlenir, Android modülleri de Compose 1.13.0'ın istediği Android 37.1'e karşı derlenir (`compileSdk { version = release(37) { minorApiLevel = 1 } }`).

#### Bileşenler

`com.pantrixui:components`

*   iOS'ta `PantrixCheckbox`, `PantrixSwitchButton` ve `PantrixMultiSelect`'in seçenekleri yardımcı teknolojilere, Compose Multiplatform 1.13'ün her aç/kapa denetimini söylediği gibi, durumları değerleri olan bir aç/kapa denetimi olarak söyleniyor: onay kutusunun ya da anahtarın değeri durumunun sözü (`PantrixStrings.on` ve `off`), seçeneğinki `1` ya da `0`; hiçbiri artık seçili değil. iOS'ta işaretli olanı Maestro'da ya da XCUITest'te seçili diye arayan bir uygulama testi onun yerine değerini okur.

### Kullanımdan kalkacaklar

#### Bileşenler

`com.pantrixui:components`

*   `PantrixTextField`, `PantrixFilledTextField`, `PantrixAutoResizeTextField` ve `PantrixFilledAutoResizeTextField`'ın `visualTransformation` alan `String` aşırı yüklemeleri, Compose 1.13 `VisualTransformation`'ı kullanımdan kaldırdığı için: metin `TextFieldState` alan aşırı yüklemenin `outputTransformation`'ıyla gösterilir, şifre de `PantrixSecureTextField`'ındır. `visualTransformation` vermeyen bir çağrı onsuz yeni bir `String` aşırı yüklemesine, olduğu gibi gider; daha önceki bir sürüme karşı derlenmiş kod çalışmayı sürdürür.

### Düzeltilenler

#### Bileşenler

`com.pantrixui:components`

*   Bir grafiğin dışa aktarması Compose Multiplatform 1.13 ile masaüstünde, iOS'ta ve web'de dosyasını yine yapıyor: bir pasta, bir gösterge, köşesi yuvarlak bir çubuk ya da başka bir yay onu bir `IllegalArgumentException` ile durduruyordu.
*   `PantrixJsonView`, Compose Multiplatform 1.13 ile JS derlemesinde de, bir satıra basıldıktan sonra `selectedPath` değişince onun gösterdiği satırı seçili gösteriyor: satır, onunla ilgili başka bir şey değişene kadar eski hâlinde kalıyordu.
*   Bir grafik, üstünde bir fare dururken klavyenin, bir basışın ya da aynı `ChartState`'i paylaşan öteki grafiğin gittiği yeri tutuyor: grafik her yeniden yerleştiğinde fare onu artık geri almıyor; Android'de ve, Compose Multiplatform 1.13 ile, masaüstünde, iOS'ta ve web'de.

## [0.2.3] - 2026-11-29

0.2.3, bir komut paletinin yalnızca uygulamanın bulabildiklerini de listelemesini sağlar. `PantrixCommandPalette`'e yazılanı uygulama `query` olarak okur; kendi aramasının, örneğin sunucusunun bulduğu komutlar `PantrixCommand.alwaysListed` ile, yazılan ne olursa olsun listelenir. Arama yanıtlamamışken `searching` alana bir spinner koyar, boş bir liste de arandığını söyler; yanıt gelirken vurgu taşındığı yerde kalır. `PantrixCommandPalette`'in bir çağrısı olduğu gibidir; onu çağıran, 0.2.2'ye karşı derlenmiş kod yeniden derlenir: iki yeni parametre `tagKey`'in önünde durur. 0.2.2'nin `PantrixCommand`'ına karşı derlenmiş kod çalışmayı sürdürür.

### Eklenenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixCommandPalette`'in `query`'si, alanına yazılan, dışarıda tutulan: bir uygulama onu, değiştikçe kendi komutlarını, örneğin sunucusunda, aramak için okur. Palet kapanırken onu yine boşaltır.
*   `PantrixCommandPalette`'in `searching`'i: uygulamanın araması yanıtlamamışken alanın sonunda bir spinner durur, boş bir liste de hiçbir şeyin eşleşmediğini değil, arandığını söyler.
*   `PantrixCommand.alwaysListed`, uygulamanın kendisinin bulduğu bir komut için: yazılan ne olursa olsun listelenir, grubunda ilk ve verildiği sırayla. 0.2.2'nin kurucusuyla derlenmiş kod çalışmayı sürdürür.

#### Foundation

`com.pantrixui:foundation`

*   `PantrixStrings.searching`, aranan bir listenin, uygulamanın istediği arama yanıtlamamışken söylediği; İngilizce, Türkçe ve Arapça.

### Değişenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixCommandPalette`, aynı metin dururken komutları değişirse, bir uygulamanın araması yanıtladığında olduğu gibi, vurguyu taşındığı komutta tutar; yazmak onu yine ilk komuta getirir.

## [0.2.2] - 2026-11-28

0.2.2, bir karşılaştırmanın satırlarında neyin yanlış olduğunu söylemesini sağlar. `PantrixDiffView`, `PantrixCodeBlock`'un çizdiği gibi, bir satırın iki tarafına da bir `CodeMark` çizer: çubuğunu, satırın altında da mesajını, onu söyleyeni ve eylemlerini; işaretli bir satır hiç katlanmaz. Kodlama asistanlarının belgeleri, kütüphane büyüdükçe eskiyen sayılar yazmaz. 0.2.1'e karşı derlenmiş kod çalışmayı sürdürür: yeni olan, eskinin yanına eklenir.

### Eklenenler

#### Bileşenler

`com.pantrixui:components`

*   `DiffLine.beforeMark` ve `DiffLine.afterMark`, `PantrixDiffView`'ın bir satırının her tarafı hakkında söylenen, bir `CodeMark` olarak: tarafın başındaki çubuk, mesaj, onu söyleyen ve işaretin eylemleri satırın altında düğmeler olarak, değişmeyen bir satırda da işaretin bandı. İşaretli bir satır hiç katlanmaz. `DiffLine.copy` `diffLines`'ın verdiği satırları işaretler; 0.2.1'in kurucusuyla derlenmiş kod çalışmayı sürdürür.

### Düzeltilenler

#### Araçlar

`com.pantrixui:mcp`

*   Kodlama asistanlarının rehberi ve test rehberi, MCP sunucusunun belgelerinde ve `llms-full.txt`'de, kütüphane büyüdükçe eskiyen sayılar yazmaz: 24 rehber, demo'nun 118 sayfası ve 4,7 MB'lık bir `llms-full.txt` diyorlardı, 0.2.1'de 29 rehber, 126 sayfa ve 5,2 MB var.

## [0.2.1] - 2026-11-11

0.2.1, 0.2.0'dan sonra bulunan iki şeyi düzeltir. Bir fare uzun bir listenin kaydırma başparmağını uzağa sürüklediğinde liste doğrudan oraya konur: `PantrixCodeEditor`'daki elli bin satırlık bir belge böyle bir sürüklemenin her adımında takılıyordu, Pantrix'in kaydırma çubuğu olan her uzun liste de öyle. Kodlama asistanları için belgeler de kod editörünün örneklerinin kodunu bütün taşır; yedisi ham bir dizgi olarak yazılmış bir yardımcının ilk satırında duruyordu. Genel API değişmez.

### Düzeltilenler

#### Bileşenler

`com.pantrixui:components`

*   Bir fare, uzun bir listenin kaydırma çubuğunun başparmağını bir ekrandan uzağa sürüklediğinde liste doğrudan oraya konur; `PantrixCodeEditor`, `PantrixCodeBlock`, `PantrixJsonView`, `PantrixLazyTreeView`, `PantrixDiffView`, `PantrixDataTable` ve `Modifier.pantrixScrollBar` verilen bir `LazyColumn`'da: liste piksel piksel kaydırılıyor ve geçtiği her satırı kuruyordu, elli bin satırlık bir belgenin sürüklenmesi her adımda neredeyse bir saniye takılıyordu.

#### Araçlar

`com.pantrixui:mcp`

*   MCP sunucusunun belgeleri, web demosunun yanındaki `llms-full.txt` ve `pantrix-ui.json` da, yardımcısı ilk kolonda kapanan ham bir dizgi olan bir örneğin kodunu bütün taşır: `PantrixCodeEditor`'ın yedi örneği yardımcının ilk satırında, `private val TASKS = """`'ta duruyordu ve derlenmiyordu.

## [0.2.0] - 2026-11-11

0.2.0, belgelerle ve kodla çalışan bir uygulama için sekiz bileşen ekler: `PantrixCodeEditor`, `PantrixLazyTreeView`, `PantrixKeycaps`, `PantrixGraph`, `PantrixToolbar`, `PantrixStatusBar`, `PantrixDiffView` ve `PantrixEmptyState`; hepsi 108. Çevrelerinde bir paylaşım sayfası, panodaki metin ve bir düğümün duyduğu yapıştırma, önizlemeler için bir tema, bir dilin aramadaki küçük harfleri ve listeleri, kapanan ve henüz kaydedilmemiş sekmeler, `PantrixDataTable`'da seçili bir hücre ve içerik genişliğinde, ortada duran bir sayfa gelir. İki değişiklik bir çağrıyı bozar: `tagKey` her bileşenin son parametresidir, bütün argümanları konumla verilen bir `DataTableColumn` da sonuncusunu adıyla verir. iOS'ta bir tablonun semantik ağacı üçte bir kadar küçülür, bir listenin sayfası da odağı alttaki bar'ın üstünde tutar.

### Eklenenler

#### Bileşenler

`com.pantrixui:components`

*   `CodeTokenKind.Property` ve `CodeTokenKind.Tag`: bir üyenin ya da bir ayarın adı (bir JSON nesnesinin anahtarı, bir XML öğesinin niteliği) ve bir işaretleme dilinde bir öğenin adı; onları renklendirmek için `CodeBlockColors.property` ve `CodeBlockColors.tag`. `PantrixCodeBlock`, kendi renkleri verilene kadar bir niteliği tipin, bir etiketi anahtar sözcüğün renginde çizer: birine sahip diller ötekine pek sahip değildir.
*   `PantrixCodeEditor`, 101. bileşen: yazılan ve değiştirilen kod; her uzunlukta, satır satır bir `CodeEditorState`'te tutulur (`rememberCodeEditorState`; uygulama onu `replace`, `setText` ve `edit` ile değiştirir), uygulamanın kendi `CodeHighlighter`'ıyla renklendirilir, satırları numaralıdır. Bir editörün tuşları vardır: seçimin satırlarında Tab ve Shift+Tab, girintiyi koruyan satır besleme, bir sözcüklük geri alma, satırları taşıma, kopyalama ve silme, yorumlar ve eşleşen parantez; dilin `CodeSyntax`'ına göre yazıldıkça kapanan parantez ve tırnaklar; satırlarda, imleç üstündeyken de bantlarını koruyan, ve metnin parçalarında, altı çizili ya da vurgulu (`CodeRangeStyle`), işaretler (`CodeRangeMark`), imlecin satırının bandının üstünde; o bant yalnızca editör odaktayken çizilir; imleci taşımadan ekrana getirilen satırlar (`CodeEditorState.revealLines`); yana kaymak yerine sıra sıra alttan devam eden uzun satırlar (`softWrap`); bir bul ve değiştir çubuğu, aynısı durumda da (`CodeSearch`, `findNext`, `findAll`, `replaceNext`, `replaceAll`, `CodeFind`); telefonun klavyesinin üstünde bir tuş satırı (`CodeKey`); `CodeEditorStyle` ve `CodeEditorColors`. Sekme masaüstünde, iOS'ta ve web'de dört boşluk genişliğindedir; tarayıcıda editörün tuşları yalnızca onundur; Android'in klavyesinden sözcük önerisi istenmez; Ctrl+/ klavyenin yerleşiminde "/" yazan tuştur da, Türkçe ya da Almanca klavyede Ctrl+Shift+7.
*   `PantrixGraph`, 104. bileşen: sürüklenen, tekerlekle kayan ve yakınlaştırılan bir zeminde düğümler ve aralarındaki bağlar (`GraphState`, `rememberGraphState`: `zoomIn`, `zoomOut`, `zoomTo`, `fit` ve `bringIntoView`); grafik onları `GraphDirection`'ın yönünde bir ağaç olarak, bir düğümün iki ebeveyni olduğunda katmanlara dizer; bir döngüyü kapatan bağ geriye çizilir. Her kart, grafiğin çizdiği bir çerçevenin içinde uygulamanın içeriğidir (`GraphNodeScope`); `GraphNode`'unun boyutu verildiğinde yalnızca görünürken kompoze edilir. Seçili kart ve açık kartlar uygulamanındır; `expandedToLevel` onları bir derinliğe kadar açar. Oklar kartlar arasında grafiğin yönünde gezinir; ekran okuyucu her kartın yerini ve düzeyini duyar. `GraphFoldButton`, `PantrixGraphZoom`, `GraphLink`, `GraphGround`, `GraphLinkShape`, `GraphStyle` ve `GraphColors` ile birlikte.
*   `PantrixKeycaps`, 103. bileşen: bir `PantrixShortcut`'ın tuşları, her biri kendi kapağında, uygulamanın çalıştığı sistemin sırasıyla ve adlarıyla; ekran okuyucu kısayolu bir kez, sistemin yazdığı gibi okur; kapaklar yanlarındaki yazının çizgisinde durur. İki boyutu (`KeycapsSize`) ve `KeycapsStyle`, `KeycapSizeStyle` ile `KeycapsColors`'ı vardır.
*   `PantrixLazyTreeView`, 102. bileşen: kendi alanında kayan ve yalnızca görünen satırlarını kompoze eden çok satırlı bir ağaç; satırları, seçimi, açınca yüklemesi ve süzmesi `PantrixTreeView`'ünkilerdir. `TreeViewState`'i (`rememberTreeViewState`) satırların nereye kaydığını tutar; `scrollToKey` görünen bir satırı en kısa yoldan görünüme getirir; ağaç yerleşmeden istenirse yerleşimi bekler ve o zaman görünürde olan satır yerinde kalır. Tuşlar vardıkları satıra kaydırır, Tab görünürdeki bir satıra gelir.
*   `TreeNode.styledLabel`: bir düğümün etiketini kendi biçimleriyle, bir belgenin sözdizimi renkleri gibi, süzmenin işaretlerinin altında çizer; seçili satırda ve seçilemeyen satırda öteki biçimleri kalır, rengi satırın kendi rengidir; kendi dolgusu olan bir parça kendi rengini korur. `TreeViewStyle.labelRole`: etiketlerin yazıldığı yazı, kodunki gibi. `PantrixTreeView`'ün ve `PantrixLazyTreeView`'ün `trailing`'i: her satırın sonuna düğümü için bir şey çizer.
*   `TreeRowAction` ve `PantrixTreeView` ile `PantrixLazyTreeView`'ün `rowAction`'ı: bir satırın seçilmekten başka yaptığı iş, bir değerin bağlantısını açmak gibi; satırın sonunda bir simge düğmesi olarak çizilir, simgesi öteki satırların sonundaki şeylerle aynı çizgide biter ve çevresinde platformun dokunma hedefi kadar yerde basılır. Ona basmak eylemi satırı seçmeden çalıştırır, odaktaki satırda Shift+Enter da çalıştırır, ekran okuyucuya satırın eylemleri arasında sunulur.
*   `PantrixCodeBlock`'ta ve `PantrixCodeEditor`'da `CodeMark.bar`, `CodeMark.showBar` ve `CodeMark.gutter`: işaretli bir satırın çubuğunun, bandınki değilse tonu, bir karşılaştırmanın gösterdiği fark için olduğu gibi, ya da hiç çubuk olmaması, yalnızca bant; ve satırın numarasının önünde bir işaret, bir karşılaştırmanın eklediği, çıkardığı ve değiştirdiği satırlar için `+`, `−` ve `~` gibi. Kurucunun ve `copy`'nin eski hâlleri, onlarla derlenmiş kod için durur.
*   `PantrixTwoPane`'in `onFirstSizeChange`'i: panellerin arasındaki boşluğa bir tutamak koyar; parmak, işaretçi, ok tuşları ve ekran okuyucu birinci paneli onunla, ikincinin yanında ya da üstünde, büyütür ve küçültür. Boyut, `firstSize` hangi türle verildiyse o türle bildirilir. Bir kat yeri yeri ikiye ayırıyorsa tutamak yoktur.
*   `PaneHandleColors`: iki panelin arasındaki tutamağın çubuğunun renkleri; dururken, işaretçinin altında ve sürüklenirken, odakta. `PantrixTwoPane`'e, `PantrixListDetailScaffold`'a ve `PantrixSupportingPaneScaffold`'a `handleColors` olarak verilir; verilmeyen renk temanınki kalır.
*   `DataTableColumn`'un ve `DataTableColumn.text`'in `subtitle`'ı: tabloda bir kolonun başlığının altında, daha küçük yazılan ikinci bir satır; kolonun değerlerinin türü. Ekran okuyucu onu başlıktan sonra okur. Kurucunun ve fonksiyonun eski hâlleri, onlarla derlenmiş kod için durur.

*   `PantrixJsonView`'in iki biçiminde de `selectedPath`, `onSelect` ve `state`: bir değerin başladığı satır, bir ağacın satırı gibi, basışla ve Enter ile seçilir; oku ve boşluk onu katlar. Seçili satır baştan sona doldurulur (`JsonViewColors.selectedContainer` ve `selectedContent`) ve Tab ona gelir. `JsonViewState` (`rememberJsonViewState`) bir yolun satırını, ona giden yolu açarak, `scrollToPath` ile kısa yoldan ekrana getirir. `JsonViewColors`'un kurucusunun ve `copy`'sinin eski hâlleri, onlarla derlenmiş kod için durur.

*   `PantrixFileDrop`'un `actionLabel`'ı ve `dragOverLabel`'ı: temanın sözleri uygulamanınki olmadığında, tek dosya alan bir alanda olduğu gibi, alanın etiketinin altındaki satır, öteki yol, ve üstüne bir şey sürüklenirken söylediği için kendi sözleri. İkisi de verilmezse alan eskiden söylediğini söyler.

*   `PantrixToolbar`, 105. bileşen: bir ekranın ya da bir bölmenin yapabildiklerinden bir satır; `start`'ında ve `end`'inde `ToolbarItem`'lar (`Button`, `IconButton`, `Menu` ve `Divider`). Yeri yetmeyince öğeleri en düşük `priority`'den başlayarak birer birer yer açar: simgeli bir düğme önce simgesiyle çizilir, yine sığmazsa bir sonraki bir şey bırakmadan kendi "…" menüsüne katlanır; orada her biri aynı etiketle bir satırdır, altında menünün her zaman tuttuğu `menuItems` (`ToolbarMenuItem`); katlanan bir `Menu` satırlarını menünün yerinde açar. Bar tek bir Tab durağıdır, oklarla, Home ve End ile gezilir; `ToolbarStyle` ve `ToolbarColors` ile birlikte.
*   `PantrixDiffView`, 107. bileşen: iki metnin satır satır karşılaştırması (`diffLines`, Myers'ın en kısa düzenlemesi), görünümün genişliğine göre yan yana ya da tek sütunda (`DiffLayout`). Çıkan satır danger rolünün yumuşak dolgusunda ve önünde −, eklenen success rolününkinde ve önünde +; başka yazılan satırın değişen sözcükleri daha koyu bir payla, en çok benzeyen satırlar karşı karşıya. `context` satırdan uzaktaki değişmeyen satırlar basınca açılan bir satıra katlanır; uzun satırlar kendi altında sürer ya da iki sütun yana birlikte kayar; isteğe bağlı başlıklar kaç satırın değiştiğini söyler. `DiffViewState` (`rememberDiffViewState`) değişiklikleri (`changes`, `DiffChange`) tutar, `scrollToChange` ile birini ekrana getirir ve gösterileni bir çubukla işaretler; Alt ve oklar onu taşır. Uygulamanın kendi karşılaştırması `DiffLine` olarak verilir; uzun metinler ana iş parçacığının dışında karşılaştırılır; `ignoreWhitespace` satırları boşlukları olmadan karşılaştırır. `DiffViewStyle`, `DiffViewColors` ve ekran okuyucuya söylenenler için `PantrixStrings`'in sözleriyle.
*   `PantrixStatusBar`, 106. bileşen: bir pencerenin ya da bir bölmenin altında işlerin nasıl durduğunu söyleyen kısa bar; `start`'ında ve `end`'inde `text`, `button` ve uygulamanın kendi `item`'ı (`StatusBarScope`). İşaretçinin altında 28dp, telefonda ve tablette 32dp'dir; 24dp'lik düğmeleri uzatılmaz, platformun dokunma hedefine kadar barın dışından basılır, "…" düğmesi de dokunmada ona yetecek genişlikte çizilir; yeri olmayan `priority`'ye göre "…" menüsüne katlanır; `live` verilen sözcükler değişince söylenir. `StatusBarStyle` ve `StatusBarColors` ile birlikte.

*   `PantrixEmptyState`, 108. bileşen: bir yerin gösterecek bir şeyi yokken gösterdiği, ilk öğesinden önceki bir liste, hiçbir şey bulamayan bir arama, bir belge bekleyen bir bölme: nötr dolguda bir dairede bir `icon`, bir `title`, callout'un yazısında bir `description` ve altlarında uygulamanın kendi `action`'ı; verilen genişliğin ortasında, sözleri 360dp'den geniş akmadan; başlık ve açıklama tek parça okunur. `EmptyStateStyle` ve `EmptyStateColors` ile.
*   `PantrixLazyTreeView(source)` ve `TreeSource`, bir liste olarak verilemeyecek kadar büyük bir ağaç için: ağaç her açık dalın kaç çocuğu olduğunu sorar, bir düğümü de yalnızca satırı görünmek üzereyken ister; yüz bin çocuklu bir dal ekrandaki satırlar kadar tutar. `TreeSource.indexOf` henüz gösterilmemiş bir anahtarı, açık bir dal ve `scrollToKey` için bulur. Satırlarını birer birer seçer ya da hiç seçmez, süzgeci yoktur.
*   `TreeNode.childCount`: çocukları henüz gelmemiş bir dalın kaç çocuğu olacağı; ekran okuyucuya kapalı satırda söylenir.
*   `PantrixDataTable(selectedCell)` ve `DataTableCell`: satırının ve kolonunun anahtarıyla seçili tek hücre, temanın birincil renginde, satırı kadar yüksek bir çerçeveyle; listede kaydın o kolonun satırı, hücrenin `Cell_<row>/<column>` etiketiyle. Ekran okuyucuya seçili olan olduğu söylenir; satırı tek bir düğme olan yerde onu ayrı okur.
*   `PageTitlePlacement.Content`: sayfanın başlığı her genişlikte içeriğinde bir başlıktır ve sayfanın barı yoktur; kendi barını çizen bir kabuğun içindeki sayfa için; `PantrixPageScaffold(titleStyle, subtitleStyle)` ve `PantrixLazyPageScaffold`'taki aynıları o başlığın yazısını verir, bir açılış ekranının büyük başlığı; `PageScaffoldStyle.headingGap` ve `subtitleMaxWidth`, o başlığın başlığıyla satırı arasındaki boşluk ve satırın ne kadar geniş olduğu; ve `PageWidth.Centered`, içerik genişliğinde, başlığıyla birlikte sayfanın ortasında duran bir sayfa.
*   `TabItem.onClose` ve `PantrixTabs(trailing)`: sonundaki bir çarpıyla, Delete ile ve ekran okuyucunun eylemiyle kapanan bir sekme; son sekmenin hemen ardında, yenisini açan bir "+" düğmesi; `TabItem.unsaved`, çarpının yerinde, işaretçinin altında ve odakta çarpıya dönen bir nokta, ekran okuyucuya kaydedilmedi diye söylenir.
*   `TabsStyle.dividerWidth`: satırın altındaki ince çizginin kalınlığı, hiç çizgi için sıfır.
*   `PantrixMenu(title)`, panelde satırların üstünde bir satır ve dar bir pencerede sheet'in başlığı, ekran okuyucu onu menünün adı olarak duyar; `PantrixMenuItem(trailingText, trailingTextStyle)`, bir satırın sonunda, dokunmayla kullanılan platformda da yazılan bir iki sözcük.
*   `PantrixTag(onClick, trailingIcon)`: bir şeyin nasıl durduğunu söyleyen ve onu değiştireni açan bir etiket, sonunda bir okla bir düğme; sıkışık bir satırda kendi yüksekliğini korur ve çevresinden, platformun dokunma hedefi kadar basılır.
*   `CodeMark.actions` ve `CodeMarkAction`: bir kod düzenleyicinin gösterdiği mesajın altında bir ya da iki düğme; Ctrl+. ya da Cmd+. odağı onlara götürür, fare ya da odak içindeyken not yerinde kalır. `CodeMark.description`: ekranda hiçbir şeyin söylemediği yerde ekran okuyucuya işaretli bir satırın ya da parçanın söylenen adı, kod düzenleyicide ve kod bloğunda.
*   `CodeRangeStyle.Current`: tonunun renginde bir çerçeveyle vurgulanan bir parça, uygulamanın üstünde olduğu.
*   `PantrixSegmentButton`'a grubun adı, `ToolbarItem.Button`'a ve `ToolbarItem.Menu`'ye ekran okuyucunun düğmeye bar'da ve "…" menüsünde dediği ad olarak `contentDescription`; `ToolbarItem.Button.selected`, geçerli görünümün düğmesi: Soft düğmenin dolgusuyla çizilir, seçili diye söylenir ve "…" menüsünde işaretlidir.

#### Foundation

`com.pantrixui:foundation`

*   `PantrixIcons.Image`, çerçeveli bir resim, ve `PantrixIcons.ExternalLink`, uygulamanın dışında açılan bir bağlantı; sağdan sola düzende aynalanmaz.
*   `PantrixStrings`, kod editörünün sözcüklerini İngilizce, Türkçe ve Arapça taşır: bul çubuğununkileri (`replace`, `replaceAll`, `matchCase`, `wholeWord`, `regularExpression`, `previousMatch`, `nextMatch`, `matchPosition`, `matchCount`, `invalidRegularExpression`), tuş satırınınkileri (`indent`, `undo`, `redo`, `caretLeft`, `caretRight`, `caretUp`, `caretDown`) ve adınınkileri (`codeEditor`, `codeEditorKeys`).
*   `Modifier.keepFromBrowser(shortcuts)`: odak bir düğümdeyken ya da içindeyken, o düğümün kendi karşıladığı tuşlar üzerine tarayıcının bir şey yapmasını önler: web'de bir metin alanında basılan Cmd+F uygulamanın kendi aramasını açar, tarayıcının bul çubuğunu da açmaz. Öteki platformlarda bir şey yapmaz.
*   `PantrixStrings.paneSize`: klavyenin ve ekran okuyucunun iki panelin arasındaki tutamağı tanıdığı ad; İngilizce, Türkçe ve Arapça.
*   `PantrixCheck.GraphCycle`: tanılama, bir grafiğin bağları bir döngüye girdiğinde bunu bildirir; `Modifier.checkGraphCycles` uygulamanın kendi grafiğinin döngüyü kapatan bağlarını ona söyler.
*   `PantrixIcons.FitScreen`, bir çerçevenin çevresinde dört köşe, bir şeyin hepsini bir arada göstermek için; sağdan sola düzende aynalanmaz. `PantrixStrings.fitToView`, onun düğmesinin adı, ve `PantrixStrings.itemPosition`, bir öğenin yanındakiler arasındaki yeri, ekran okuyucunun söylediği gibi; İngilizce, Türkçe ve Arapça.
*   `PantrixClipboard.readText()`: panodaki düz metni okur, panoda metin yoksa ya da okunamıyorsa `null` verir. `ClipboardTraits.readable` okunacak bir pano olup olmadığını söyler: tarayıcı onu yalnızca güvenli bir bağlamdaki ve `navigator.clipboard.read`'i olan bir sayfaya verir, ekransız bir JVM'in de panosu yoktur.
*   `Modifier.onPaste`: odak düğümündeyken ya da içindeyken, oradaki bir metin alanı almadıkça okuyucunun yapıştırmasını, Cmd+V'yi ya da Ctrl+V'yi duyar. Web'de tarayıcının kendi yapıştırmasını duyar; tarayıcı metni okuyucuya sormadan verir. Tarayıcının menülerinden, tuşsuz gelen yapıştırmayı da duyar: odağın içinde olduğu en içteki düğüm alır, ya da odağı kendisi tutan bir pencere kökünün altındaki en dıştaki. iOS'ta odakta UIKit'in bir metin girişi varken tuşu UIKit'e bırakır.
*   `PantrixPreviewTheme`: bir önizlemenin bir ekranı çizdiği tema; makine ne olursa olsun verilen platformda, koyu ya da açık, verilen pencerede ve anda, içindeki uygulama teması da bunları koruyarak; böylece `commonMain`'deki bir önizleme bir hâli, onun `PantrixTestTheme`'deki ekran görüntüsü testinin gösterdiği gibi gösterir.

*   `PantrixIcons.ChevronUp`, `Code`, `Settings`, `Sun`, `Moon`, `Clipboard`, `History`, `Delete` ve `Share`, bir uygulamanın kendi ekranları için: bir aramanın önceki eşleşmesi, bir dilde yazılan, ayarları, açık ve koyu görünüm, yapıştırma, önceden açılanlar, atma ve başka yere gönderme. Hiçbiri sağdan sola düzende aynalanmaz.

*   `Modifier.checkTouchTarget(min, beyond)`: basışı çizdiğinin dışına taşan bir denetimin basıldığı alanı tanılamaya söyler, bu alan hedeften küçükse `PantrixCheck.SmallTouchTarget` bildirir; ve `PantrixStrings.statusBar`, ekran okuyucunun bir durum barına verdiği ad, İngilizce, Türkçe ve Arapça.

*   `PantrixTheme.isDark`: en yakın temanın koyu olup olmadığı; renklerini buna göre kendisi seçen bir uygulama teması için.
*   `PantrixLocale.fold(text)` ve `PantrixLocale.contains(text, part)`: bir metin, bu dilin küçük harfleriyle, noktalı ve noktasız I Türkçede ve Azericede olduğu gibi, metin kadar uzun; onunla bir arama.
*   `PantrixStrings.fullDate(day, month, year)`, ayının adıyla ve haftanın günü olmadan bir tarih (`fullDateTemplate`), ve `PantrixStrings.list(items, conjunction)`, dilin "ve"siyle ya da, `ListConjunction.Or` ile, "veya"sıyla bir cümlede birleşen adlar (`listPairTemplate`, `listSeparator`, `listEndTemplate`, `listOrPairTemplate`, `listOrEndTemplate`), ve `PantrixStrings.listWithMore(items, more)`, söylenmeyen adları sonda sayan liste (`othersTemplate`); İngilizce, Türkçe ve Arapça; `PantrixStrings.unsaved`, kaydedilmemiş bir sekmeden ekran okuyucunun duyduğu.
*   `ShareSheet`, `rememberShareSheet()`, `LocalShareSheet` ve `ShareResult`: bir metni ya da bir bağlantıyı başka bir uygulamaya göndermek için platformun sayfası, Android'in seçicisi, iOS'un `UIActivityViewController`'ı ve tarayıcının `navigator.share`'i; masaüstünde ve olmayan tarayıcıda null.

#### Test

`com.pantrixui:testing`

*   `TestClipboard.putText(text)`: testin panosuna, başka bir uygulamanın kopyaladığı gibi bir metin koyar; ekran onu `readText()` ile okur, web dışında Cmd+V ya da Ctrl+V ile de yapıştırır.
*   `SemanticsNodeInteraction.performPaste(text, clipboard, system)`: bir düğümde yapıştırma tuşuyla bir metin yapıştırır, `Modifier.onPaste` onu her platformda duyar; web'de sayfaya tarayıcının yapıştırmasını da gönderir.

*   `TestShareSheet` ve `SharedText`: testin kendi paylaşım sayfası; verilen her metni tutar, testin dediğini yanıtlar. `PantrixTestTheme` ekrana bir tane verir, hiçbir sistem sayfası açılmaz.

#### Araçlar

`com.pantrixui:mcp`

*   MCP sunucusu hangi derleme olduğunu söyler: `initialize`'ın verdiği sürümü, derlendiği commit'i ve jar'ının ne zaman yazıldığını taşır (`0.1.2-SNAPSHOT+7f42363d.20261110T1231Z`), `get_changelog` da bunu söyleyerek başlar. Başlatıldığı jar diskte daha yeniyken her cevap, yeni bir oturumun yenisinden cevap alacağını söyleyen bir notla biter: asistan başlattığı sunucuyu bütün bir oturum boyunca tutar.

### Değişenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixCommandPalette`, komutlarının kısayollarını `PantrixKeycaps` ile çizer: her kapak temanın `background`'uyla dolar, biraz daha geniş ve bir sonrakinden biraz daha uzaktır.
*   **Kırıcı:** Bütün argümanları konumla verilen `DataTableColumn(…)` ve `DataTableColumn.text(…)` çağrıları sonuncusunu, `cell`'i ya da `text`'i, artık adıyla verir: `subtitle` ondan önce durur. Onu sondaki lambda olarak ya da adıyla veren çağrı, ve kütüphanenin önceki hâliyle derlenmiş kod, olduğu gibi kalır.
*   **Kırıcı:** `tagKey` her bileşenin, `TabItem`'ın, `PantrixCommand`'ın ve `AccordionSection`'ın son parametresidir; ondan sonra yalnızca bileşenin çizdiği içerik lambdası gelir: ondan sonra duranlar artık hemen önünde durur, örneğin `interactionSource`, `controlPosition`, bir bileşenin metinlerinin stilleri (`textStyle`, `labelStyle`, `headlineStyle`…), `presentation`, grafiklerin `export`'u ve onunla aldıkları ayarlar, `PantrixMenuItem`'ın `selected`'ı ve `supportingText`'i, `PantrixElasticDatePicker`'ın `autoRefresh`'ten sonraki ayarları, `TabItem.badge`, `PantrixCommand.supportingText` ve `AccordionSection.trailing`. Bunları adıyla veren çağrı olduğu gibidir; `tagKey`'i konumla veren onu adıyla verir, kütüphanenin önceki hâline karşı derlenmiş kod da yeniden derlenir.
*   Ekran okuyucu bir `PantrixDataTable`'ın her hücresini, ve dar bir tablonun dönüştüğü listede bir kaydın her satırını, tek bir düğüm olarak okur: bir satırın kolon adını değeriyle, bir hücrenin tuttuğu basılacak şeyi ayrıca. Bir tablonun semantik ağacı üçte bir kadar küçülür; iOS o ağacı, okunurken, her değişiklikte baştan sona dolaşır. Bir test, bir hücrenin içindeki bir şeye verilen etiketi `useUnmergedTree = true` ile bulur.

#### Foundation

`com.pantrixui:foundation`

*   Web'de `Modifier.onShortcut`, çalışırken ve odak düğümünün içindeyken kısayolunu tarayıcıdan tutar: bir metin alanında basılan kısayol, tarayıcının o tuşla yaptığını artık bir de yapmaz.

### Düzeltilenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixLazyPageScaffold`'un odağı alan bir satırı alttaki bir bar'ın üstünde gösterilir: içeriğe listenin payı, `LazyPageScope.contentPadding`, verilir ve her satır onu `Modifier.scrollPadding` ile söyler. Pay listenin kendi kaydırmasının dışında duruyordu ve odak bar'ın arkasına gidiyordu. İçeriğin alıcısı bir `LazyListScope` olan `LazyPageScope`'tur: çağrı olduğu gibidir, kütüphanenin önceki hâline karşı iOS ya da web için derlenmiş kod yeniden derlenir.
*   Yeniden boyutlanan bir `PantrixListDetailScaffold`'ın, `PantrixSupportingPaneScaffold`'ın ve `PantrixTwoPane`'in tutamağı, şeridi boşluktan genişse şeridin üstündeki bir dokunuşu alttaki panele bırakır: telefonda tutamağın yanında bir panelin kenarına yapılan dokunuş, tutamağın aldığı yerde artık panele gider; ayırıcının yönündeki bir sürükleme, aynı yönde kayan bir panelin üstünde bile, tutamağı yine taşır.
*   Bir `TextFieldState`'in `PantrixTextField`'ı, `PantrixFilledTextField`'ı, `PantrixAutoResizeTextField`'ı, `PantrixFilledAutoResizeTextField`'ı, `PantrixSecureTextField`'ı ve `PantrixFilledSecureTextField`'ı, `onKeyboardAction`'ı olup eylem adlandırmayan tek satırlık bir alana, forma bağlı aşırı yüklemeleri gibi `ImeAction.Done` verir: varsayılan eylem işleyiciye hiç ulaşmıyordu ve Enter hiçbir şey çağırmıyordu.
*   `PantrixBreadcrumb`, satırı ona iki sayfasının arasındaki işaretlerden az yer verdiğinde, bir satırın ağırlık verdiği çocuğa verebildiği gibi, kendi sonunda kesilir: artık yanındakinin üstüne çizilmez.
*   `PantrixCodeBlock` bir sekmeyi masaüstünde, iOS'ta ve web'de dört boşluk genişliğinde dizer; bir boşluk genişliğindeydi: sekmeyle girintili kod artık kenara dayanmış durmaz. Android sekmeyi eskisi gibi kendi duraklarında dizer.

*   `PantrixCommandPalette`'in arama alanı ekran okuyucuya, boşken gösterdiği sözlerle, temanın "Search commands"ıyla ya da paletin `placeholder`'ıyla adlanır; adı yoktu ve tanılama onu `MissingName` diye bildiriyordu.

#### Foundation

`com.pantrixui:foundation`

*   `systemPantrixLocale()` iOS'ta iPhone'un ilk sıradaki dilini ve bölge ayarını verir: paketi dil bildirmeyen bir uygulama, sözcükleri Kotlin'de olan bir uygulama gibi, orada geliştirme dilini alıyordu; Türkçe bir iPhone'da İngilizceyi.
*   Tanılama boş bir adı (`PantrixCheck.MissingName` ve `Modifier.checkName`), iki düğümün taşıdığı bir etiket gibi, bir buçuk saniye boş kalınca bildirir: bir an geç gelen bir ad, uygulamanın kaynaklarından okunan sözcüklerin tarayıcıda geldiği gibi, sözcükler yüklenirken artık bildirilmez.

#### Test

`com.pantrixui:testing`

*   Bir `window` verilen `PantrixTestTheme` testin çizdiği bütün yerin üstünde durur: içinde, boyutsuz bir ekranın üstünde tek başına çizilen bir `PantrixDialog` ya da `PantrixSheet` bütün çizilir ve düğmelerine basılabilir; hiç ölçülmüyordu.

## [0.1.1] - 2026-11-02

0.1.1, 0.1.0'dan sonra bulunanları düzeltir: iOS klib'leri artık UIKit'in sınıflarını bağlamaz, onlardan biri Xcode 27.2 ile paylaşılan iOS kodunun commonize edilmesini engelliyordu; web'de sayfanın `<html lang>`'ı uygulamanın en dıştaki temasının dilini söyler; klib'ler de kaynak dosyalarını deponun köküne göre adlandırır, oysa onları derleyen makinedeki yolları bir uygulamaya taşıyorlardı. Genel API değişmez. Web uyumluluğu rehberinin yeni bir bölümü, Safari 27.2'nin Compose'un Wasm sürümünü neden boş bıraktığını ve bir sayfanın yükleyicisinin WebKit'e bunun yerine JavaScript sürümünü nasıl verdiğini anlatır.

### Düzeltilenler

#### Foundation

`com.pantrixui:foundation`

*   iOS klib'leri `com.pantrixui.foundation.adaptive.uikit` içinde UIKit'in hiçbir sınıfını, örneğin `UIHinge`'i, tutmaz: o paket yalnızca kütüphanenin katlanmayı ve dikey çubuğu okuyan kendi bildirimlerini bağlar. Kotlin/Native'in bağlamalarında olmayan her UIKit sınıfını da bağlıyordu ve Xcode 27.2 ile bunlardan biri onların bilmediği bir tipi andığı için paylaşılan iOS kodu commonize edilemiyordu.
*   Web'de en dıştaki `PantrixTheme`, `locale`'inin dilini sayfanın `<html lang>`'ına yazar ve uygulama dilini değiştirdikçe onu izler: ekran okuyucu sayfayı açıldığı dilde okuyordu, tarayıcı da çeviriyi o dilden öneriyordu. İçindeki bir tema hiçbir şeyi değiştirmez; tema çıkınca sayfanın kendi `lang`'ı geri gelir.

### Güvenlik

*   Kütüphanenin klib'leri, bir uygulamanın web ve iOS derlemesinin okuduğu, her kaynak dosyasını deponun köküne göre adlandırır: derleyen makinedeki tam yolunu, o kullanıcının adı ve klasörleriyle tutuyorlardı ve web için derlenen bir uygulama bu yolları Wasm'ında taşıyordu. `foundation`, `components`, `annotations`, `testing` ve `material3`.

## [0.1.0] - 2026-11-01

0.1.0, altı önizlemeden sonra Pantrix UI'ın ilk sürümü. Ondan önce önizlemeleri kullananın karşılaşacağı hatalar gözden geçirildi ve düzeltildi: hiçbir şeyin açamadığı bir bağlantı, başarısız olan bir yenileme ve genişliği olmayan bir kenar artık uygulamaya ulaşmaz; renkli bir bar'ın sekmeleri ve düğmeleri onun üstünde okunur; aramalar harfleri temanın dilinin yazdığı gibi karşılaştırır; bir kontrolün üstündeki imleç bir tıklamanın neye basacağını gösterir. İki ad, üstüne bir şey kurulmadan değişir: `DividerAlign`'ın değerleri ve `PantrixTooltip`'in `modifier`'ının neye uygulandığı. Paketleri hâlâ yalnızca GitHub Packages'tadır ve bir token ister; Maven Central sonra gelir.

### Değişenler

#### Bileşenler

`com.pantrixui:components`

*   **Kırıcı:** `DividerAlign`'ın değerleri, kütüphanenin öteki enum'ları gibi `Start`, `Center` ve `End` yazılır: önceden `START`, `CENTER` ve `END` idi.
*   **Kırıcı:** `PantrixTooltip`'in `modifier`'ı kontrolün yerine uygulanır; böylece bir hizalama ya da ağırlık kontrolü yerleştirir, etiket de onunla gider: önceden etikete uygulanıyordu.
*   Basılınca bir şey seçen her kontrol, üstünde imleç dururken kendi renginden silik bir örtüyle örtülür, menünün satırlarının ve takvimin günlerinin örtüldüğü gibi; böylece fare bir tıklamanın neye basacağını gösterir: `PantrixButton`, `PantrixIconButton`, `PantrixChip`, `PantrixSegmentButton`, `PantrixTabs`, `onClick`'i olan bir `PantrixCard`, `PantrixCheckbox`, `PantrixRadioButton`, `PantrixSwitchButton`, `PantrixPagination`, gezinme bar'ının ve rayının hedefleri, bir grafiğin lejantı, bir snackbar'ın düğmeleri, metin, tarih, saat ve parola alanlarının ve elastic tarih seçicinin içindeki düğmeler.
*   `PantrixSelect`, `PantrixMultiSelect` ve `PantrixJsonView` harfleri temanın dilinin küçük yazdığı gibi karşılaştırır: Türkçede "i" "İzmir"i bulur, "Isparta"yı bulmaz; "ı" "Isparta"yı bulur. `jsonViewSearchPaths` arayacağı `language`'ı alır.
*   `PantrixTimePicker`'ın saat sütunu, `maxTime` `minTime`'dan önce geldiğinde 24 saatte `minTime`'ın saatiyle başlar; böylece bir gecenin saatleri bir arada durur: 22, 23, 00 ve sonrası.

### Düzeltilenler

#### Foundation

`com.pantrixui:foundation`

*   Genişliği sıfır verilen `Modifier.focusRing` halka çizmez: Compose onu saç teli kalınlığında çiziyordu.

#### Bileşenler

`com.pantrixui:components`

*   `PantrixLink(url)`, cihazda hiçbir şeyin açamadığı bir adresi, Compose'un bir metnin bağlantılarında yaptığı gibi bırakır: önceden uygulamayı durduruyordu.
*   `PantrixElasticDatePicker`'ın Yenile düğmesi, `onRefresh`'i hata attığında dönmeyi bırakır: önceden hata uygulamayı durduruyordu.
*   Stili genişlik vermeyen bir kenar, halka ya da çizgi çizilmez: `PantrixChip`, `PantrixAlert`, `PantrixTag`, `PantrixFileItem`, `PantrixFileDrop`, `PantrixTextField`, `PantrixFilledTextField`, `PantrixRadioButton`, `PantrixCheckbox`, `PantrixSidebar`'ın kılavuzu, `PantrixButtonGroup`'un ayırıcısı ve bir select'in işaretli satırı onu saç teli kalınlığında çiziyordu.
*   Üstüne ne yazıldığını söyleyen bir dolguda, markanın renginde bir üst bar'da, `PantrixTabs`'in seçili sekmesi ve çizgisi, `ButtonVariant.Outline` ve `ButtonVariant.Text` düğmeler, kendi dolgusu olmayan bir ikon düğmesi ve oradaki odak halkası dolgunun söylediği gibi yazılır: önceden temanın dolgudan zor ayırt edilen `primary`'siyle çiziliyorlardı.

## [0.1.0-alpha06] - 2026-11-01

0.1.0'ın altıncı önizlemesi, kodlama asistanları ve onların üstüne kurulan araçlar için: MCP sunucusu Türkçe de arar, bir sorunun sözcüklerinin en çoğunu taşıyanı öne koyar ve sekiz aracının cevabını veri olarak da verir.

### Eklenenler

#### Araçlar

`com.pantrixui:mcp`

*   MCP sunucusunun araçları Türkçe de arar ve cevaplarının bileşenleri, sayfaları, rehberleri, örnekleri, bildirimleri ve ikonları hangi dilde vereceğini seçen bir `language` alır, `en` ya da `tr`: `search_components` "bildirim" ile `PantrixSnackbarHost`'u, "tarih seçici" ya da "tarih secici" ile `PantrixDatePicker`'ı bulur.
*   MCP sunucusunun sekiz aracı, `search_components`, `get_component_metadata`, `search_api`, `get_api`, `search_icons`, `search_documentation`, `list_examples` ve `get_example`, cevabını çağrının yapılandırılmış içeriğinde veri olarak da verir; biçimini çıktı şemaları söyler: cevaptan kendi sayfasını kuran bir program için.
*   Kodlama asistanlarının belgelerinde kütüphanenin Türkçesi veri olarak, `tr/pantrix-ui.json`, ve modüllerin API'sinin Türkçesi, `tr/api/<modül>.md`, var; her bileşenin açıklaması ve anahtar sözcükleri ve her ikonun açıklaması Türkçedir.

### Değişenler

#### Araçlar

`com.pantrixui:mcp`

*   MCP sunucusunun aramaları önce bir sorunun sözcüklerinin en çoğunu ve sorunun andığı bir anahtar sözcüğü taşıyanı getirir: "a comment box with several lines" önce `PantrixTextArea`'yı getirir; önceden `PantrixLineChart` önce geliyordu.

### Düzeltilenler

#### Araçlar

`com.pantrixui:mcp`

*   `search_icons` bir ikonun sağdan sola okunan bir dilde yansıdığını bir kez söyler: önceden iki kez söylüyordu.

## [0.1.0-alpha05] - 2026-10-31

0.1.0'ın beşinci önizlemesi: katlanabilir bir cihaz açılıp kapandıktan hemen sonra iOS'ta açılan katmanlar, her tarayıcıda açılan bir web uygulaması için bir rehber ve Wasm çalıştıramayan bir tarayıcı için JavaScript sürümüyle web demosu.

### Düzeltilenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixModal`, `PantrixDialog`, `PantrixSheet` ve `PantrixCommandPalette`, iOS'ta pencere boyut değiştirdikten hemen sonra açıldıklarında, katlanabilir bir cihaz açılıp kapanınca olduğu gibi, pencereyi doldurur ve scrim'lerini çizer: önceden uygulamayı "Size(2147483647 x 2147483647) is out of range" ile durduruyorlardı.

## [0.1.0-alpha04] - 2026-10-31

0.1.0'ın dördüncü önizlemesi: web'de yedek fontlar, böylece bir tarayıcı Mac tuşlarının işaretleri için Google'dan font indirmez; ve MCP sunucusunu Pantrix UI'ın kendi sitesinden getiren Claude Code eklentisi.

### Eklenenler

#### Foundation

`com.pantrixui:foundation`

*   **Yedek fontlar:** `PantrixTypeface(fonts, fallbacks)`, bir tarayıcının yazı tipinin hiçbir fontunda olmayan bir karakteri çizdiği fontları verir. Yazı tipiyle birlikte okunurlar ve `areTypefacesLoaded` onları da bekler; böylece Compose for Web böyle bir karakter için Google'ın sunucularından Noto fontu indirmez: her ziyaretçinin tarayıcısı onu Google'dan istiyordu, çevrimdışı bir sayfa onu boş bırakıyordu ve bir içerik güvenliği politikası Google'a izin vermek zorunda kalıyordu.
*   **Pantrix Symbols:** `PantrixTypeface.Default`, bir `PantrixShortcut`'ın Apple'ın sistemlerinde yazıldığı işaretler (`⌘ ⇧ ⌥ ⌫ ⌦ ⇥ ⇞ ⇟ ⎋`) için Noto'nun fontlarından kesilmiş 3 KB'lık Pantrix Symbols'a başvurur; bir tarayıcı bunları şimdiye dek Google'dan indiriyordu. Lisansı, SIL Open Font License 1.1, kütüphanenin kaynaklarında onunla birlikte gelir.

### Değişenler

#### Araçlar

`com.pantrixui:mcp`

*   Paket deposunun Claude Code eklentisi `pantrix-ui` MCP sunucusunu da getirir, Pantrix UI'ın sitesinin sunduğu adresiyle, `https://pantrixui.com/mcp`: onu kuran bir asistanın ne Java'ya ne de jar'a ihtiyacı olur.

### Düzeltilenler

#### Araçlar

`com.pantrixui:mcp`

*   MCP sunucusunun jar'ı girdisi bitince çıkar; girdi son mesajın hemen ardından bittiğinde de, `printf … | java -jar`'ın gönderdiği gibi: önceden çalışmayı sürdürüyordu.

## [0.1.0-alpha03] - 2026-10-30

0.1.0'ın üçüncü önizlemesi, kodlama asistanları için: sunucuyu kendi adresinde sunan bir site için HTTP üzerinden MCP sunucusu, ve her sürümle sunucunun jar'ı, skill ve `llms.txt`.

### Eklenenler

#### Araçlar

`com.pantrixui:mcp`

*   `PantrixMcp.http()`, MCP sunucusunu Streamable HTTP üzerinden, hiçbir web çatısına bağlı olmadan verir; sunucuyu kendi adresinde sunan bir site için: bir asistana o zaman yalnızca adres verilir, ne Java ne jar gerekir.
*   Her sürüm MCP sunucusunun jar'ını ve `pantrix-ui` skill'ini kendi dosyaları olarak taşır, web demosunun sayfaları `llms.txt`'yi ve götürdüğü belgeleri sunar, paket deposu da `pantrix-ui` eklentisi skill'i getiren bir Claude Code eklenti pazarıdır.

### Değişenler

#### Araçlar

`com.pantrixui:mcp`

*   `com.pantrixui:mcp`, ona bağlanan bir derlemeye MCP'nin Kotlin SDK'sını da verir, çünkü `PantrixMcp.server()` SDK'nın `Server`'ını döndürür.

## [0.1.0-alpha02] - 2026-10-30

0.1.0'ın ikinci önizlemesi, tek bir değişiklikle: bir sayfa varsayılan olarak geniş bir pencerenin bütün genişliğini alır.

### Değişenler

#### Bileşenler

`com.pantrixui:components`

*   `PantrixPageScaffold` ve `PantrixLazyPageScaffold` varsayılan olarak sayfanın bütün genişliğini alır (`width = PageWidth.Full`): geniş bir pencere 1040 dp'nin ötesini artık boş bırakmaz; `PageWidth.Content` okunan bir sayfayı temanın içerik genişliğinde tutar.

## [0.1.0-alpha01] - 2026-10-29

Kütüphanenin ilk sürümü 0.1.0'ın ilk önizlemesi: API'si 0.1.0'a kadar değişebilen bir alfa. Kotlin 2.4.21 ve Compose Multiplatform 1.12.2 ile derlenir.

Hedefleri:

*   Android, API 30 ve üstü;
*   iOS: cihazlar ve Apple silikonlu Mac'te simülatör;
*   JVM;
*   JS ve Wasm.

Şunları taşır; her modül yayınlandığı adın altında.

### Eklenenler

#### Foundation

`com.pantrixui:foundation`

*   **Tema:** `PantrixTheme`, bir markanın görünüşünü tek bir yerde toplayan `DesignPreset`, iç içe temalar, uygulamanın okurunun seçtiği koyuluk için bir preset'in renkleri (`rememberPantrixColors(preset, darkTheme)`) ve Android'de ve iOS'ta sistem çubuklarının, klavyenin ve sistem kontrollerinin sistemin koyu modunu değil temayı izlemesi (`followSystemBars`).
*   **Tokenlar:**
    *   renk rolleri, palet ve içerik rengi;
    *   tip ölçeği, yazı tipleri, kod için bir yazı tipi (`rememberPantrixTypography(typeface, codeTypeface)`) ve web'de yazı tiplerini tek tek ya da bir liste olarak bekleyen bir kapı;
    *   boşluklar, şekiller, yükseklik, yoğunluk ve platforma göre bileşen stilleri;
    *   sistemin azaltılmış hareket ayarına uyan hareket.
*   **Erişilebilirlik:** odak halkaları, dokunma alanları, modal katmanlar, odaktaki alanı barların altında bırakmamak ve her platformun kendi alışkanlıkları.
*   **Uyarlanabilir yerleşim:**
    *   pencere boyut sınıfları, kırılma noktaları, sayfa kenar boşlukları, yerleşim sütunları ve en fazla içerik genişliği;
    *   Android'de ve iOS'ta katlanabilir cihazların duruşları ve kat yerinin bir yanında kalan overlay'ler;
    *   iOS'un katlanabilir bir iPhone'un dış ekranında gösterdiği dikey bar.
*   **Yerelleştirme:** Türkçe, İngilizce ve Arapça metinler, sağdan sola yerleşim, haftanın başladığı gün, her dilin kendi rakamlarıyla sayılar ve dile göre alfabetik sıralama.
*   **Platform hizmetleri:** dokunsal geri bildirim, pano, dosya seçme, bırakma ve kaydettirme (`FileSaver`), klavye kısayolları, alanın dışına dokununca klavyenin kapanması (`Modifier.clearFocusOnTap`), yeniden boyutlandırma işaretçileri, sistem ayarları, pencerenin gösterilen ekranın adıyla anılması ve bir tarih kütüphanesi olmadan tarihler ve saatler.
*   **Testler ve ürünler için:** otomasyon etiketleri (`TestScope`; bir testin aradığı etiket için `pantrixTestTagOf`; uygulamanın kendi açtığı bir penceredeki etiketlerin Android'in otomasyonuna ulaşması için `Modifier.pantrixAutomationRoot`), bir testin ya da önizlemenin verdiği ekran saati, dosya seçici ve dosya kaydedici (`LocalPantrixClock`, `LocalFilePicker`, `LocalFileSaver`) ve analitik için arayüz olayları; olaylar, etiketlerini semantik ağacın dışında tutan bir derlemede de (`TestTagPolicy.Off`) her bileşenin etiketini taşır.
*   **Tanılama:** temasına `diagnostics` verilen, çalışan bir ekranın denetimleri: iki düğümde aynı etiket, okunmayan renkler, sıkışan bir dokunma hedefi, boş bir ad, kendi sözleri olmayan bir dil ve gölgede kalan bir kısayol. Bulguları günlüğe gider ya da bir test için saklanır; `contrastRatio` iki rengi WCAG 2.2'nin ölçtüğü gibi ölçer.

#### Bileşenler

`com.pantrixui:components`

Her biri `Pantrix…` adını taşıyan 100 bileşen:

*   **Öğeler:**
    *   metin, ikonlar ve görseller;
    *   düğmeler, ikon düğmeleri, düğme grupları, etiketleri kendi yazı stiliyle yazılabilen segment düğmeleri, altı hep ya da yalnızca işaretçinin altında çizili bağlantılar (`LinkUnderline`) ve chip'ler;
    *   rozetler, avatarlar, ayırıcılar, iskeletler ve dönen yükleme işaretleri;
    *   onay kutuları, radyo düğmeleri ve radyo grupları, etiketi kendi yazı stiliyle yazılabilen anahtarlar; her birinin denetimi etiketinin önünde ya da satırın sonunda (`ControlPosition`);
    *   bir dosya bırakma alanı ve dosya satırları;
    *   bir ekranın kendi içeriği için bir kaydırma çubuğu: onunla kayan bir sütun (`Modifier.pantrixVerticalScroll`) ve tembel bir liste (`Modifier.pantrixScrollBar`).
*   **Girdiler:** metin alanları (dolgulu ve şifreli halleriyle; birkaç satırlık kutuları metnin ne kadar kaydığını gösterir), metinle birlikte uzayan alanlar ve metin kutuları (çerçeveli ve dolgulu): bir tutamaçla boyutlanır, metinleri sınırı geçebilir (`TextLimit`) ve Ctrl ya da Cmd ile Enter gönderir.
*   **Tarih ve saat:** bir tarih seçici, bir saat seçici, maskeli tarih ve saat alanları ve aralıklar için esnek bir tarih seçici.
*   **Kapsayıcılar:** bir yüzey, gövdesi verilen yüksekliği dolduran ve eylemleri altta duran bir kart, bir akordeon, iletisinde kod ve bağlantı da olabilen, uygulama verdiğinde kendi yazısıyla yazılan, kenarı kendi renginde çizilebilen ve yatay ile dikey iç boşluğu ayrı verilebilen bir uyarı, sekmeler, geri düğmesiyle bir üst bar, bir scaffold, onun içinde bar'ı ya da başlığı, yere göre dizilen eylemleri ve bir liste biçimiyle bir sayfa ve onun dışında formunun yanında bir vitrinle, dar bir yerde yalnızca formuyla bir ekran; uyarlanabilir liste-ayrıntı, destek paneli, masa duruşu ve iki panel yerleşimleriyle.
*   **Gezinme:** bir metin satırı kadar alçak durabilen bir breadcrumb, bir gezinme barı, bir gezinme rayı ve grupları bir başlık taşıyabilen, satırları ve başlıkları kendi yazı stiliyle yazılabilen ve sığmayan satırlarında bir kaydırma çubuğu olan bir kenar çubuğu.
*   **Katmanlar:** uygulamanın kendi modal katmanı (`PantrixModal`), bir dialog, alt, son ya da baş kenar boyunca bir sheet, bir popover, seçili satırında bir işaret ve bir satırın etiketinin altında, kendi yazı stiliyle de yazılabilen ikinci bir satırla bir menü, bir tooltip, bir snackbar, bir seçim, çoklu bir seçim, komutları ikinci bir satır taşıyabilen bir komut paleti ve bir uygulamanın üstünde temasının tanılamasının bulduğunu gösteren bir inspector.
*   **Veri:** bir başlık, üstündeki ve altındaki satırlar, onu başlatan ve bitiren şey, bir ok başı ve altında bir çizgiyle liste satırları (`PantrixListItem`), bir veri tablosu, bir ağaç görünümü, bir carousel, başlığının başında sekmeleri, kendi yazı stili ve satırları kurulmadan bir satırın ondan isteyebildiği bir yüksekliğiyle bir kod bloğu, bir JSON görünümü, uygulamanın verdiği bir yazı stiliyle de yazılabilen etiketler ve sayfaya atlama ile sayfa boyutuyla birlikte sayfalama.
*   **Grafikler:**
    *   çizgi, alan, aralık, sütun, şelale ve mum grafikleri ve serilerini bir araya getiren bir grafik;
    *   pasta ve polar grafikler, bir gösterge, bir ilerleme halkası, bir ölçü grubu, bir durum izleyici ve bir sparkline;
    *   dağılım ve radar grafikleri, bir ısı haritası ve bir ağaç haritası;
    *   huni, Sankey ve Gantt grafikleri.

    Yakınlaştırma, bir gezinme şeridi ve PNG, SVG ve PDF olarak dışa aktarmayla birlikte gelirler.
*   **Formlar:** `FormState` ve alanları; kurallarıyla, hatalarıyla ve gönderimle. Metin alanları, metin kutuları, onay kutusu, radyo grubu, anahtar, seçimler ve tarih ve saat alanları bir alana doğrudan bağlanır.

#### Açıklamalar

`com.pantrixui:annotations`

*   Her bileşeni araçlar için tarif eden `@PantrixComponent` ve `@PantrixExample`: adı, grubu, açıklaması ve anahtar sözcükleri, kısa örnekleri. `@PantrixComponentPart` bir bileşenin parçasını işaretler.

#### Material 3

`com.pantrixui:material3`

*   Pantrix'in temasıyla Material 3'ünkü arasında iki yönlü bir köprü: `PantrixThemeFromMaterial` bir Material temasının içindeki Pantrix bileşenlerine onun renklerini, yazılarını ve şekillerini, `followSystemBars = false` denmedikçe sistemin çubuklarına da onun koyuluğunu verir; `MaterialThemeFromPantrix` bir Pantrix temasının içindeki Material bileşenlerine Pantrix'inkileri. `toPantrixColors`, `toColorScheme`, `toPantrixTypography`, `toMaterialTypography`, `toPantrixShapes` ve `toMaterialShapes` bir temanın değerlerini ötekininkine çevirir; `PantrixContentFromMaterial` ve `MaterialContentFromPantrix`, karışık bir ekranda bir sistemin içerik rengini ve yazı stilini ötekinin bileşenlerine geçirir. Material 3 1.9.0'a göre derlenir; uygulamanın daha yeni Material 3'ü kullanılan olur.

#### Test

`com.pantrixui:testing`

*   Bir uygulamanın testleri için, her hedefte: bir bileşeni etiketiyle bulmak (`onPantrixNode`, `hasPantrixTag`, `pantrixTags`), sabit varsayılanlı bir tema (`PantrixTestTheme`, `onEachPlatform`), pano, dosya seçici, dosya kaydedici, analitik, dokunsal geri bildirim ve saat için test çiftleri; tanılamanın bulguları, adlar, dokunma hedefleri, kısayollar ve yazı için doğrulamalar. Android'de bir Compose testinin başlattığı etkinliği de getirir.

#### Araçlar

`com.pantrixui:detekt-rules`, `com.pantrixui:mcp`

*   Kütüphaneyi kullanan bir uygulama için detekt kuralları: okuma yönünü izleyen yerleşim (`FixedSideLayout`), ne gösterdiğini söyleyen görseller (`ImageWithoutDescription`) ve `tagKey` taşıyan kontroller (`UntaggedControl`); bu üçü kendiliğinden açık. Kütüphanenin kendi kuralları da bir uygulamanın açabileceği kurallar olarak gelir.
*   Kodlama asistanları için `com.pantrixui:mcp`: kütüphanenin kaynaklarından yazılan belgeleri (`llms.txt`, `llms-full.txt`, demo'nun her sayfası için bir sayfa, her modülün API'si, uygulamalara dönük rehberler ve şemasıyla `pantrix-ui.json`), demo sayfalarının, rehberlerin ve değişiklik günlüğünün Türkçesini de, `pantrix-ui` skill'i ve onlardan on iki araç, dokuz kaynak ve üç prompt'la cevap veren bir MCP sunucusu. `all` sınıflandırıcılı jar'ı sunucuyu kendi başına çalıştırır ve paketlediklerinin lisanslarını taşır.
