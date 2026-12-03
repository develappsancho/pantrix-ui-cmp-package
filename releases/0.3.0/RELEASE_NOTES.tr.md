English: [RELEASE_NOTES.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.3.0/RELEASE_NOTES.md)

Pantrix UI 0.3.0, 2026-12-03 tarihinde çıktı. `a09761b33e02` commit'inden, Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derlendi.

0.3.0, Pantrix UI'ı Kotlin 2.5.0'a ve Compose Multiplatform 1.13.0'a taşır. Onu alan bir uygulama Kotlin 2.5.0 ya da daha yenisiyle derlenir ve Android modüllerini Compose 1.13.0'ın istediği Android 37.1'e karşı derler; tek kırılma budur. Metin alanlarının `visualTransformation` alan `String` aşırı yüklemeleri Compose'un `VisualTransformation`'ıyla birlikte kullanımdan kalkar; onu vermeyen bir çağrı olduğu gibi çalışır. Grafikler, Compose 1.13'ün yaylı bir çizimde durdurduğu dışa aktarmayı yine yapar ve duran bir farenin altında klavyenin gösterdiği yeri tutar; JS derlemesindeki JSON görünümü de çağıranın seçtiği satırı gösterir. iOS'ta onay kutusu, anahtar ve çoklu seçimin seçeneği yardımcı teknolojilere, Compose 1.13'ün söylediği gibi, değeriyle bir aç/kapa denetimi olarak söylenir, artık seçili olarak değil: bir uygulamanın oradaki UI testi değerlerini okur.

## Paketler

| Paket | Önceki sürüme göre (v0.2.3) | Public API | JVM jar'ı |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:components` | 189 dosya, 4 commit | 4.509 bildirim: 6 eklendi | 8,1 MB, 28,9 KB arttı |
| `com.pantrixui:mcp` | 1 dosya, 1 commit | izlenmiyor | 6,3 MB, 7,4 KB arttı |
| `com.pantrixui:detekt-rules` | yok | izlenmiyor | 97,6 KB, 0,0 KB azaldı |
| `com.pantrixui:annotations` | yok | 13 bildirim, değişmedi | 3,8 KB, değişmedi |
| `com.pantrixui:foundation` | 7 dosya, 4 commit | 1.714 bildirim, değişmedi | 888,0 KB, 1,9 KB arttı |
| `com.pantrixui:material3` | yok | 21 bildirim, değişmedi | 22,7 KB, 0,1 KB arttı |
| `com.pantrixui:testing` | yok | 91 bildirim, değişmedi | 50,0 KB, 0,3 KB arttı |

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
    implementation("com.pantrixui:components:0.3.0")
}
```

## Kodlama asistanları için

Kütüphanenin kaynaklarından yazılan, kodlama asistanları için belgeler her sürümle ve onun sürümünde gelir: onlardan cevap veren MCP sunucusu, `pantrix-ui` skill'i ve `llms.txt`.

| Ne | Nasıl verilir |
| :--- | :--- |
| MCP sunucusu, bu sürüme ekli `mcp-0.3.0-all.jar`, yerel yayından sonra `~/.m2/repository/com/pantrixui/mcp/0.3.0/` içinde de; JDK 17 ve üstünde çalışır | `claude mcp add pantrix-ui -- java -jar <yol>/mcp-0.3.0-all.jar` ya da bir istemcinin `mcpServers` alanında aynı komut |
| Pantrix UI'ın sitesinin <https://pantrixui.com/mcp> adresinde sunduğu MCP sunucusu; sitenin derlendiği sürümde | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp` ya da bir istemcinin `mcpServers` alanında `"type": "http"` ve `"url"` |
| `pantrix-ui` skill'i, bu sürüme ekli `pantrix-ui-skill-0.3.0.zip` | Bir uygulamanın deposunda `.claude/skills/` içine açılır; ekip onu git'ten alır |
| Claude Code'un `pantrix-ui` eklentisi; skill'i ve sitedeki sunucuyu getirir | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, ardından `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` ve götürdüğü belgeler, web demosunun yanında | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>; ne skill ne MCP okuyan bir asistan için |

## Bütün paketler

### Değişenler

*   **Kırıcı:** Pantrix UI Kotlin 2.5.0 ve Compose Multiplatform 1.13.0 ile derleniyor ve ona bağlı bir uygulamaya Compose 1.13.0'ı getiriyor: uygulama Kotlin 2.5.0 ya da daha yenisiyle derlenir, Android modülleri de Compose 1.13.0'ın istediği Android 37.1'e karşı derlenir (`compileSdk { version = release(37) { minorApiLevel = 1 } }`).

## Bileşenler

`com.pantrixui:components`

### Değişenler

*   iOS'ta `PantrixCheckbox`, `PantrixSwitchButton` ve `PantrixMultiSelect`'in seçenekleri yardımcı teknolojilere, Compose Multiplatform 1.13'ün her aç/kapa denetimini söylediği gibi, durumları değerleri olan bir aç/kapa denetimi olarak söyleniyor: onay kutusunun ya da anahtarın değeri durumunun sözü (`PantrixStrings.on` ve `off`), seçeneğinki `1` ya da `0`; hiçbiri artık seçili değil. iOS'ta işaretli olanı Maestro'da ya da XCUITest'te seçili diye arayan bir uygulama testi onun yerine değerini okur.

### Kullanımdan kalkacaklar

*   `PantrixTextField`, `PantrixFilledTextField`, `PantrixAutoResizeTextField` ve `PantrixFilledAutoResizeTextField`'ın `visualTransformation` alan `String` aşırı yüklemeleri, Compose 1.13 `VisualTransformation`'ı kullanımdan kaldırdığı için: metin `TextFieldState` alan aşırı yüklemenin `outputTransformation`'ıyla gösterilir, şifre de `PantrixSecureTextField`'ındır. `visualTransformation` vermeyen bir çağrı onsuz yeni bir `String` aşırı yüklemesine, olduğu gibi gider; daha önceki bir sürüme karşı derlenmiş kod çalışmayı sürdürür.

### Düzeltilenler

*   Bir grafiğin dışa aktarması Compose Multiplatform 1.13 ile masaüstünde, iOS'ta ve web'de dosyasını yine yapıyor: bir pasta, bir gösterge, köşesi yuvarlak bir çubuk ya da başka bir yay onu bir `IllegalArgumentException` ile durduruyordu.
*   `PantrixJsonView`, Compose Multiplatform 1.13 ile JS derlemesinde de, bir satıra basıldıktan sonra `selectedPath` değişince onun gösterdiği satırı seçili gösteriyor: satır, onunla ilgili başka bir şey değişene kadar eski hâlinde kalıyordu.
*   Bir grafik, üstünde bir fare dururken klavyenin, bir basışın ya da aynı `ChartState`'i paylaşan öteki grafiğin gittiği yeri tutuyor: grafik her yeniden yerleştiğinde fare onu artık geri almıyor; Android'de ve, Compose Multiplatform 1.13 ile, masaüstünde, iOS'ta ve web'de.

### Public API

<details>
<summary>`com.pantrixui:components` paketine eklenen 6 bildirim</summary>

- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 25 parameters)`
- `final fun PantrixTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 25 parameters)`

</details>

## Diğer paketler

Değişiklik günlüğünde bu sürüm için `com.pantrixui:mcp` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:detekt-rules` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:annotations` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:foundation` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:material3` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:testing` satırı yok.
