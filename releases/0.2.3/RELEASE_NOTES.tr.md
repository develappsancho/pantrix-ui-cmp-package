English: [RELEASE_NOTES.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.2.3/RELEASE_NOTES.md)

Pantrix UI 0.2.3, 2026-11-29 tarihinde çıktı. `dd5fe6eca233` commit'inden, Kotlin 2.4.21 ve Compose Multiplatform 1.12.2 ile derlendi.

0.2.3, bir komut paletinin yalnızca uygulamanın bulabildiklerini de listelemesini sağlar. `PantrixCommandPalette`'e yazılanı uygulama `query` olarak okur; kendi aramasının, örneğin sunucusunun bulduğu komutlar `PantrixCommand.alwaysListed` ile, yazılan ne olursa olsun listelenir. Arama yanıtlamamışken `searching` alana bir spinner koyar, boş bir liste de arandığını söyler; yanıt gelirken vurgu taşındığı yerde kalır. `PantrixCommandPalette`'in bir çağrısı olduğu gibidir; onu çağıran, 0.2.2'ye karşı derlenmiş kod yeniden derlenir: iki yeni parametre `tagKey`'in önünde durur. 0.2.2'nin `PantrixCommand`'ına karşı derlenmiş kod çalışmayı sürdürür.

## Paketler

| Paket | Önceki sürüme göre (v0.2.2) | Public API | JVM jar'ı |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:components` | 8 dosya, 1 commit | 4.503 bildirim: 2 eklendi, 1 değişti | 8,1 MB, 4,6 KB arttı |
| `com.pantrixui:foundation` | 5 dosya, 1 commit | 1.714 bildirim: 2 eklendi, 2 değişti | 886,1 KB, 0,2 KB arttı |
| `com.pantrixui:mcp` | yok | izlenmiyor | 6,3 MB, 10,4 KB arttı |
| `com.pantrixui:detekt-rules` | yok | izlenmiyor | 97,7 KB, değişmedi |
| `com.pantrixui:annotations` | yok | 13 bildirim, değişmedi | 3,8 KB, değişmedi |
| `com.pantrixui:material3` | yok | 21 bildirim, değişmedi | 22,6 KB, değişmedi |
| `com.pantrixui:testing` | 2 dosya, 2 commit | 91 bildirim, değişmedi | 49,8 KB, değişmedi |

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
    implementation("com.pantrixui:components:0.2.3")
}
```

## Kodlama asistanları için

Kütüphanenin kaynaklarından yazılan, kodlama asistanları için belgeler her sürümle ve onun sürümünde gelir: onlardan cevap veren MCP sunucusu, `pantrix-ui` skill'i ve `llms.txt`.

| Ne | Nasıl verilir |
| :--- | :--- |
| MCP sunucusu, bu sürüme ekli `mcp-0.2.3-all.jar`, yerel yayından sonra `~/.m2/repository/com/pantrixui/mcp/0.2.3/` içinde de; JDK 17 ve üstünde çalışır | `claude mcp add pantrix-ui -- java -jar <yol>/mcp-0.2.3-all.jar` ya da bir istemcinin `mcpServers` alanında aynı komut |
| Pantrix UI'ın sitesinin <https://pantrixui.com/mcp> adresinde sunduğu MCP sunucusu; sitenin derlendiği sürümde | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp` ya da bir istemcinin `mcpServers` alanında `"type": "http"` ve `"url"` |
| `pantrix-ui` skill'i, bu sürüme ekli `pantrix-ui-skill-0.2.3.zip` | Bir uygulamanın deposunda `.claude/skills/` içine açılır; ekip onu git'ten alır |
| Claude Code'un `pantrix-ui` eklentisi; skill'i ve sitedeki sunucuyu getirir | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, ardından `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` ve götürdüğü belgeler, web demosunun yanında | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>; ne skill ne MCP okuyan bir asistan için |

## Bileşenler

`com.pantrixui:components`

### Eklenenler

*   `PantrixCommandPalette`'in `query`'si, alanına yazılan, dışarıda tutulan: bir uygulama onu, değiştikçe kendi komutlarını, örneğin sunucusunda, aramak için okur. Palet kapanırken onu yine boşaltır.
*   `PantrixCommandPalette`'in `searching`'i: uygulamanın araması yanıtlamamışken alanın sonunda bir spinner durur, boş bir liste de hiçbir şeyin eşleşmediğini değil, arandığını söyler.
*   `PantrixCommand.alwaysListed`, uygulamanın kendisinin bulduğu bir komut için: yazılan ne olursa olsun listelenir, grubunda ilk ve verildiği sırayla. 0.2.2'nin kurucusuyla derlenmiş kod çalışmayı sürdürür.

### Değişenler

*   `PantrixCommandPalette`, aynı metin dururken komutları değişirse, bir uygulamanın araması yanıtladığında olduğu gibi, vurguyu taşındığı komutta tutar; yazmak onu yine ilk komuta getirir.

### Public API

`com.pantrixui:components` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `PantrixCommandPalette(…)`

<details>
<summary>`com.pantrixui:components` paketine eklenen 2 bildirim</summary>

- `constructor(String, String, String?, ImageVector?, … 10 parameters) in PantrixCommand`
- `final val alwaysListed in PantrixCommand`

</details>

## Foundation

`com.pantrixui:foundation`

### Eklenenler

*   `PantrixStrings.searching`, aranan bir listenin, uygulamanın istediği arama yanıtlamamışken söylediği; İngilizce, Türkçe ve Arapça.

### Public API

`com.pantrixui:foundation` paketinde değişenler; önceki sürüme karşı derlenen kod yeniden derlenir, bir çağrı değişebilir:

- `PantrixStrings(…)`
- `PantrixStrings.copy(…)`

<details>
<summary>`com.pantrixui:foundation` paketine eklenen 2 bildirim</summary>

- `final fun component224(): String in PantrixStrings`
- `final val searching in PantrixStrings`

</details>

## Diğer paketler

Değişiklik günlüğünde bu sürüm için `com.pantrixui:mcp` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:detekt-rules` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:annotations` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:material3` satırı yok.

Değişiklik günlüğünde bu sürüm için `com.pantrixui:testing` satırı yok.
