# Klavye kısayolları

Klavye kısayolları: bir tuş ve onunla basılı tutulanlar. Apple'ın sistemlerinde Command, ötekilerde Ctrl ile: `⌘S` ve `Ctrl+S` aynı kısayoldur.

## Özellikler

- **Kısayol.** `PantrixShortcut(Key.S, command = true)` tuşu ve basılı tutulanları söyler; `writtenOn(system)` onu o sistemin yazdığı gibi verir (`⌥⇧⌘K`, `Ctrl+Alt+Shift+K`), `keysOn(system)` tuş tuş.
- **Dinlemek.** `Modifier.onShortcut(shortcut) { … }` odak o öğede ya da içindeyken kısayolu dinler, içindeki kontrolden önce.
- **Bir karakter.** `PantrixShortcut('?')` bir tuşu değil, yazılan karakteri dinler: "?" İngilizce klavyede Shift ve /, Türkçe klavyede Shift ve *'dır. Odaktaki kontrolden sonra duyulur: bir alana yazılan "?" alanındır.
- **Odağın kökü.** `Modifier.shortcutRoot()` içinde hiçbir şey odakta değilken odağı kendisi tutar: bir ekranın kısayolları, bir alana basılmadan da duyulur.
- **Tarayıcıdan tutmak.** Web'de bir alanda basılan Cmd+F tarayıcının bul çubuğunu da açar: Compose tuşu tarayıcıdan sonra duyar. `Modifier.keepFromBrowser(shortcuts)` odak o öğedeyken tuşları tarayıcıdan tutar; `onShortcut` kendi kısayolunu kendiliğinden tutar.
- **Sistem.** `currentOperatingSystem()` sistemi söyler; `LocalOperatingSystem` bir önizlemede ya da testte başka bir sistemi verir.

## Örnekler

### Bir ekranın kısayolu

İki kısayol: kutu `onShortcut` ile kaydetme kısayolunu ve yazılan "?" karakterini dinler, `shortcutRoot` ile de içinde bir alan odakta değilken odağı kendisi tutar. Bir kısayola bas: sayı artar, yardım açılır ya da kapanır. Alana yazarken kaydetme yine duyulur, alandan önce; "?" ise alana yazılır. Telefonda bir klavye takılıysa çalışır.

```kotlin
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.keycaps.PantrixKeycaps
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.inputs.textfield.PantrixTextField
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.keyboard.onShortcut
import com.pantrixui.foundation.keyboard.shortcutRoot
import com.pantrixui.foundation.theme.PantrixTheme

var saved by remember { mutableIntStateOf(0) }
var help by remember { mutableStateOf(false) }
Column(
    modifier = Modifier
        .widthIn(max = 400.dp)
        .border(1.dp, PantrixTheme.colors.divider, PantrixTheme.shapes.md)
        .shortcutRoot()
        .onShortcut(SAVE) { saved++ }
        .onShortcut(HELP) { help = !help }
        .padding(PantrixTheme.spacing.md),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    Row(
        horizontalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm),
        verticalAlignment = Alignment.CenterVertically
    ) {
        PantrixText(text = "Kaydet")
        PantrixKeycaps(shortcut = SAVE, tagKey = "save")
        PantrixText(text = "Yardım")
        PantrixKeycaps(shortcut = HELP, tagKey = "help")
    }
    PantrixTextField(
        state = rememberTextFieldState(),
        modifier = Modifier.fillMaxWidth(),
        label = "Not",
        tagKey = "shortcut_note"
    )
    PantrixText(
        text = "Kaydedildi: $saved kez",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "saved_count"
    )
    PantrixText(
        text = if (help) "Yardım açık" else "Yardım kapalı",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "help_state"
    )
}

private val SAVE = PantrixShortcut(Key.S, command = true)

private val HELP = PantrixShortcut('?')
```

### Başka bir sistemde

Aynı kısayol üç sistemde. Her satır `LocalOperatingSystem` ile başka bir sistemi verir ve kısayolu o sistemin yazdığı gibi yazar: Apple'ın sistemlerinde simgelerle, ötekilerde adlarla. En üstteki satır bu cihazın sistemidir (`currentOperatingSystem()`).

```kotlin
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.input.key.Key
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.platform.LocalOperatingSystem
import com.pantrixui.foundation.platform.OperatingSystem
import com.pantrixui.foundation.platform.currentOperatingSystem
import com.pantrixui.foundation.theme.PantrixTheme

PantrixText(text = "Bu cihaz: ${currentOperatingSystem().name} · ${SEARCH.writtenOn(currentOperatingSystem())}")
listOf(OperatingSystem.MacOs, OperatingSystem.Windows, OperatingSystem.Linux).forEach { system ->
    CompositionLocalProvider(LocalOperatingSystem provides system) {
        val keys = SEARCH.keysOn(LocalOperatingSystem.current)
        PantrixText(
            text = "${system.name}: ${keys.joinToString(" ")}",
            style = PantrixTheme.typography.footnote,
            color = PantrixTheme.colors.textSecondary
        )
    }
}

private val SEARCH = PantrixShortcut(Key.F, command = true, shift = true)
```

### Tarayıcıdan tutmak

Alanın kendi karşıladığı bir tuş. Alan Cmd+F'yi ya da Ctrl+F'yi kendisi dinler (`onPreviewKeyEvent`) ve `keepFromBrowser` ile tarayıcıdan tutar: web'de alana yazarken bu tuşa basılınca tarayıcının bul çubuğu açılmaz, yalnızca sayı artar. Öteki platformlarda tuş zaten yalnızca uygulamanındır.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.text.input.rememberTextFieldState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.key.Key
import androidx.compose.ui.input.key.onPreviewKeyEvent
import androidx.compose.ui.unit.dp
import com.pantrixui.components.elements.text.PantrixText
import com.pantrixui.components.inputs.textfield.PantrixTextField
import com.pantrixui.foundation.keyboard.PantrixShortcut
import com.pantrixui.foundation.keyboard.keepFromBrowser
import com.pantrixui.foundation.platform.LocalOperatingSystem
import com.pantrixui.foundation.theme.PantrixTheme

var found by remember { mutableIntStateOf(0) }
val system = LocalOperatingSystem.current
Column(
    modifier = Modifier.widthIn(max = 400.dp),
    verticalArrangement = Arrangement.spacedBy(PantrixTheme.spacing.sm)
) {
    PantrixText(text = "Aramak için ${FIND.writtenOn(system)}")
    PantrixTextField(
        state = rememberTextFieldState(),
        modifier = Modifier
            .fillMaxWidth()
            .keepFromBrowser(listOf(FIND))
            .onPreviewKeyEvent { event -> FIND.isPressedBy(event, system).also { if (it) found++ } },
        label = "Metin",
        tagKey = "browser_text"
    )
    PantrixText(
        text = "Arandı: $found kez",
        style = PantrixTheme.typography.footnote,
        color = PantrixTheme.colors.textSecondary,
        tagKey = "found_count"
    )
}

private val FIND = PantrixShortcut(Key.F, command = true)
```

## API

### PantrixShortcut

`import com.pantrixui.foundation.keyboard.PantrixShortcut`, `com.pantrixui:foundation` içinden

```kotlin
class PantrixShortcut(
    public val key: Key,
    public val command: Boolean = false,
    public val shift: Boolean = false,
    public val alt: Boolean = false
)
```

Bir tuş ve onunla birlikte basılı tutulan değiştiriciler: bir komutu klavyeden çalıştıran şey; Mac'te `⌘K`, başka yerde `Ctrl+K`.

`command`, bir sistemin kısayollarının başladığı tuştur: Apple'ın sistemlerinde Command, ötekilerde Control; böylece bir kısayol her platform için bir kez yazılır. Bir kısayol, tuşu değiştiricileri basılıyken ve başka hiçbiri basılı değilken indiğinde basılmış olur: `⌘K`'ya `⇧⌘K` basmaz, Mac'te `⌃K` de basmaz.

```kotlin
val search = PantrixShortcut(Key.K, command = true)
search.writtenOn(OperatingSystem.MacOs) // "⌘K"
search.writtenOn(OperatingSystem.Windows) // "Ctrl+K"
```

Harflerin, rakamların, okların, işlev tuşlarının, Enter'ın, Escape'in, Tab'ın, boşluğun, Backspace'in, Delete'in, Home'un, End'in, sayfa tuşlarının ve yaygın işaretlerin kendi adları vardır. Başka bir tuş numarasıyla yazılır.

Her klavyede başka bir tuşta duran bir işaret, hangi tuş ve değiştiriciler yazarsa yazsın, yazılan `character`'le bir kısayoldur: `?` İngilizce klavyede Shift ve `/`, Türkçe klavyede Shift ve `*`'dır.

```kotlin
val help = PantrixShortcut('?')
help.writtenOn(OperatingSystem.Windows) // "?"
```

Parametreler:

- `key: Key`: basılan tuş: bir `character` olan kısayol için `Key.Unknown`.
- `command: Boolean`: Apple'ın sistemlerinde Command'ın, ötekilerde Control'ün basılı olup olmadığı.
- `shift: Boolean`: Shift'in basılı olup olmadığı.
- `alt: Boolean`: Apple'ın sistemlerinde Option'ın, ötekilerde Alt'ın basılı olup olmadığı.

Başka bir kurucu:

```kotlin
constructor(character: Char)
```

The `character` typed, by whichever key of the reader's keyboard has it. It takes no modifiers: those the keyboard types it with are the keyboard's own. A letter is told from its capital.

Parametreleri:

- `character: Char`

Üyeleri:

- `character: Char?`: Yazılan karakter, ya da bir `key` olan kısayol için null.
- `fun isPressedBy(event: KeyEvent, system: OperatingSystem): Boolean`: `event`'in bu kısayolu `system`'de basıp basmadığı: tuşunun inmesi, değiştiricileri basılıyken ve başka hiçbiri basılı değilken, ya da Command da Control de basılı değilken `character`'inin yazılması.
- `fun keysOn(system: OperatingSystem, strings: PantrixStrings = PantrixStrings.English): List<String>`: Bu kısayolun tuşları, `system`'in yazdığı gibi, her biri bir tuş kapağına, onun sırasıyla: Apple'ın sistemlerinde Option, Shift, Command ve tuş (`⌥`, `⇧`, `⌘`, `K`); ötekilerde Control, Alt, Shift ve tuş.

  `strings`: okurun dilinin sözleri, `PantrixTheme.strings`: klavyenin üstüne ad yazmadığı tek tuş, boşluk tuşu için. Öteki adlar her dilde tuşların üstünde yazanlardır.
- `fun writtenOn(system: OperatingSystem, strings: PantrixStrings = PantrixStrings.English): String`: Bu kısayolun `system`'de yazılışı: Apple'ın sistemlerinde `⌥⇧⌘K`, ötekilerde `Ctrl+Alt+Shift+K`.

  `strings`: okurun dilinin sözleri, boşluk tuşu için: `keysOn`'a bakın.

### Modifier.onShortcut

`import com.pantrixui.foundation.keyboard.onShortcut`, `com.pantrixui:foundation` içinden

```kotlin
fun Modifier.onShortcut(
    shortcut: PantrixShortcut,
    enabled: Boolean = true,
    onTrigger: () -> Unit
): Modifier
```

Odak bu düğümdeyken ya da içindeyken `shortcut` basılınca `onTrigger`'ı çalıştırır; odaktaki kontrole tuş verilmeden önce: odaktaki bir alan, çalıştırdığı kısayolun harfini yazmaz.

Bir tuş yalnızca odaktaki kontrole ve çevresindeki düğümlere verilir. Bütün pencerenin bir kısayolu için bunu pencerenin köküne, `shortcutRoot` ile birlikte koy; o, başka hiçbir şey odakta değilken odağı tutar: o olmadan bir kısayol, bir şey odaklanana dek duyulmaz.

```kotlin
Box(Modifier.shortcutRoot().onShortcut(PantrixShortcut(Key.K, command = true)) { palette = true }) { … }
```

Bir tuşun bastığı iki kısayoldan dıştaki çalışır. Bir kısayol çalıştıktan sonra tuşun kalkışı da odaktaki kontrolden saklanır; öyle ki Enter ile basılan bir düğme onu kendi basışı sanmaz. Temanın tanılaması açıkken, bunun çevresindeki bir düğümün de duyduğu bir kısayol `PantrixCheck.ShadowedShortcut` olarak bildirilir: burada hiç çalışmaz.

Bir karakter olan kısayol, `PantrixShortcut('?')`, önce değil en son duyulur: tuş ondan önce odaktaki denetime verilir, böylece bir alan karakteri yazar ve kısayol kimsenin yazmadığı yerde çalışır. Bir karakterin bastığı iki kısayoldan içteki çalışır.

Web'de, çalışırken ve odak bu düğümdeyken ya da içindeyken kısayolunu tarayıcıdan tutar (`keepFromBrowser`): bir alanda basılan Cmd+F onu çalıştırır, tarayıcının bul çubuğunu da açmaz.

Parametreler:

- `shortcut: PantrixShortcut`: onu çalıştıran tuş ve değiştiriciler.
- `enabled: Boolean`: çalışıp çalışmadığı: çalışmayan, tuşunu geçirir.
- `onTrigger: () -> Unit`: çalıştırdığı.

### Modifier.shortcutRoot

`import com.pantrixui.foundation.keyboard.shortcutRoot`, `com.pantrixui:foundation` içinden

```kotlin
fun Modifier.shortcutRoot(): Modifier
```

İçinde hiçbir şey odakta değilken bu düğümün odağı tutmasını sağlar; böylece üstündeki ve çevresindeki kısayollara o sırada basılan tuşlar verilir.

Bir tuş, odaktaki kontrole ve o kontrolün çevresindeki düğümlere verilir. Hiçbir şey odakta değilken, başta, henüz hiçbir şey odaklanmadan ve odak kaldırıldıktan sonra, hiçbirine verilmez ve bir pencerenin kökündeki kısayol duyulmaz. Bu düğüm o zamanlarda odağı alır ve onu isteyen neyse ona bırakır. Hiçbir şey çizmez, ekran okuyucuya bir şey söylemez ve Tab için bir durak değildir: ondan Tab, tuttuklarının içine gider.

Bunu bir pencerenin köküne, pencerenin kısayollarıyla (`onShortcut`) birlikte bir kez koy. Pantrix'in bir modal'ı bunun üstünde kendi penceresidir; açıkken altındaki odak olduğu yerde kalır. Bir pencerede iki kök yan yana durduğunda, biri ötekine yerini bırakırken iki ekranın bir an durduğu gibi, odağı tutan onu bırakmaz.

### Modifier.keepFromBrowser

`import com.pantrixui.foundation.keyboard.keepFromBrowser`, `com.pantrixui:foundation` içinden

```kotlin
fun Modifier.keepFromBrowser(shortcuts: List<PantrixShortcut>): Modifier
```

Odak bu düğümdeyken ya da içindeyken tarayıcının `shortcuts` üzerine bir şey yapmasını önler; böylece uygulamanın kendi karşıladığı bir tuş yalnızca uygulamanın onunla yaptığını yapar: Cmd+F uygulamanın kendi aramasını açar, tarayıcınınkini de açmaz.

Web'de Compose, bir metin alanında basılan tuşu ancak tarayıcı onu aldıktan sonra karşılar ve tarayıcıdan Tab'dan başka bir şey tutmaz: bir alanda Cmd+F, Ctrl+H ya da F3 tarayıcının bul çubuğunu, geçmişini ya da sonraki eşleşmesini de açardı. Bu düğüm, böyle bir tuş inerken tarayıcıya onu bırakmasını söyler; Compose onu yine duyar. Alanda yazan bir tuş, Cmd ya da Ctrl olmadan bir karakter yazan tuş, tarayıcıya bırakılır ve tarayıcı onu yazar: Compose böyle bir tuşu alandaki hiçbir kısayola vermez. Alanın dışında Compose karşıladığı tuşu tarayıcıdan kendisi tutar. Öteki platformlarda uygulamanın tuşları yalnızca uygulamanındır ve orada bir şey yapmaz.

`onShortcut` kendi kısayolunu tarayıcıdan bu yolla tutar. Bu, bir düğümün kendi karşıladığı tuşlar içindir:

```kotlin
val find = PantrixShortcut(Key.F, command = true)
val system = LocalOperatingSystem.current
PantrixTextArea(
    state = text,
    modifier = Modifier
        .keepFromBrowser(listOf(find))
        .onPreviewKeyEvent { event -> find.isPressedBy(event, system).also { if (it) finding = true } },
    label = "Text"
)
```

Parametreler:

- `shortcuts: List<PantrixShortcut>`: tarayıcıdan tutulan kısayollar; her biri, kompozisyonun yazıldığı sistemde (`LocalOperatingSystem`) `PantrixShortcut.isPressedBy`'ın dediği gibi basılır.

### LocalOperatingSystem

`import com.pantrixui.foundation.platform.LocalOperatingSystem`, `com.pantrixui:foundation` içinden

```kotlin
val LocalOperatingSystem: ProvidableCompositionLocal<OperatingSystem>
```

Bir kompozisyonun üstünde yazıldığı işletim sistemi: bir test ya da önizleme başkasını vermedikçe `currentOperatingSystem`. Klavye kısayollarının neyle başladığını, Command'la mı Control'le mi, ve nasıl yazıldıklarını o belirler.

### OperatingSystem

`import com.pantrixui.foundation.platform.OperatingSystem`, `com.pantrixui:foundation` içinden

```kotlin
enum class OperatingSystem
```

`currentOperatingSystem`'in bildirdiği bir işletim sistemi. Platformun geometrisinin karar vermediğini belirler: bir kısayolun Command ile mi Control ile mi başladığı gibi.

Değerleri:

- `Android`: Android: bir telefonda, bir tablette ya da katlanabilir bir cihazda.
- `Ios`: iOS ve iPadOS.
- `MacOs`: macOS: klavye kısayollarının başında Command tuşu durur.
- `Windows`: Windows: klavye kısayollarının başında Control tuşu durur.
- `Linux`: Linux, ChromeOS ve burada sayılmayan her sistem.

Üyeleri:

- `isApple: Boolean`: Sistemin, klavye kısayollarının Command tuşuyla başladığı Apple sistemlerinden biri olup olmadığı.

### currentOperatingSystem

`import com.pantrixui.foundation.platform.currentOperatingSystem`, `com.pantrixui:foundation` içinden

```kotlin
fun currentOperatingSystem(): OperatingSystem
```

Kodun çalıştığı işletim sistemi; tarayıcıda, tarayıcının çalıştığı sistem.

`currentPlatformType` gibi bir tema varsayılanı değildir: masaüstündeki bir iOS geometrisi önizlemesi yine masaüstünün sisteminde çalışır ve masaüstünün klavyesiyle yazılır.
