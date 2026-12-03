Türkçesi: [RELEASE_NOTES.tr.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.3.0/RELEASE_NOTES.tr.md)

Pantrix UI 0.3.0, released on 2026-12-03. It is built from the commit `a09761b33e02`, with Kotlin 2.5.0 and Compose Multiplatform 1.13.0.

0.3.0 moves Pantrix UI to Kotlin 2.5.0 and Compose Multiplatform 1.13.0. An app that takes it builds with Kotlin 2.5.0 or newer and compiles its Android modules against Android 37.1, as Compose 1.13.0 asks; that is the one break. The `String` overloads of the text fields that take a `visualTransformation` are deprecated with Compose's `VisualTransformation`, and a call that gives none keeps working as it is. Charts export again where Compose 1.13 stopped a drawing with an arc, keep what the keys pointed at under a mouse that stands still, and a JSON view on the JS build shows the line its caller selects. On iOS a checkbox, a switch and a multi-select's option are told to assistive technologies as a toggle with its value, as Compose 1.13 tells them, and no longer as selected: an app's UI test there reads their value.

## Packages

| Package | Changed since v0.2.3 | Public API | JVM jar |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:components` | 189 files, 4 commits | 4,509 declarations: 6 added | 8.1 MB, 28.9 KB more |
| `com.pantrixui:mcp` | 1 file, 1 commit | not tracked | 6.3 MB, 7.4 KB more |
| `com.pantrixui:detekt-rules` | none | not tracked | 97.6 KB, 0.0 KB less |
| `com.pantrixui:annotations` | none | 13 declarations, none changed | 3.8 KB, unchanged |
| `com.pantrixui:foundation` | 7 files, 4 commits | 1,714 declarations, none changed | 888.0 KB, 1.9 KB more |
| `com.pantrixui:material3` | none | 21 declarations, none changed | 22.7 KB, 0.1 KB more |
| `com.pantrixui:testing` | none | 91 declarations, none changed | 50.0 KB, 0.3 KB more |

A module of the JVM alone keeps no ABI dump, so its public API is not counted.

## Getting the packages

The packages are on GitHub Packages, in the repository they are distributed from, <https://github.com/develappsancho/pantrix-ui-cmp-package>. GitHub asks for a token to read them even there: a classic personal access token that may read packages (`read:packages`), given as the Gradle properties `GitHubPackagesUsername` and `GitHubPackagesPassword`, in `~/.gradle/gradle.properties`. A project's `settings.gradle.kts`:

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

Built from the library's own repository, `./gradlew clean publishToMavenLocal` puts them in the local Maven repository instead, and a project names it in place of GitHub Packages:

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenLocal()
        google()
        mavenCentral()
    }
}
```

And a module's dependency:

```kotlin
dependencies {
    implementation("com.pantrixui:components:0.3.0")
}
```

## For coding assistants

The library's documents for coding assistants, written from its sources, come with each release in its version: the MCP server that answers from them, the skill `pantrix-ui` and `llms.txt`.

| What | How it is given |
| :--- | :--- |
| The MCP server, `mcp-0.3.0-all.jar`, attached to this release and in `~/.m2/repository/com/pantrixui/mcp/0.3.0/` after a local publish; it runs on JDK 17 or newer | `claude mcp add pantrix-ui -- java -jar <path>/mcp-0.3.0-all.jar`, or the same command in a client's `mcpServers` |
| The MCP server that Pantrix UI's site serves at <https://pantrixui.com/mcp>, of the release the site is built with | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp`, or `"type": "http"` and its `"url"` in a client's `mcpServers` |
| The skill `pantrix-ui`, `pantrix-ui-skill-0.3.0.zip`, attached to this release | Unzipped into `.claude/skills/` in an app's repository, where the team gets it through git |
| Claude Code's plugin `pantrix-ui`, which brings the skill and the server on the site | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, then `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` and the documents it leads to, beside the web demo | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>, for an assistant that reads neither skills nor MCP |

## Every package

### Changed

- **Breaking:** Pantrix UI is built with Kotlin 2.5.0 and Compose Multiplatform 1.13.0, and brings Compose 1.13.0 to an app that depends on it: the app builds with Kotlin 2.5.0 or newer, and its Android modules compile against Android 37.1 (`compileSdk { version = release(37) { minorApiLevel = 1 } }`), which Compose 1.13.0 asks for.

## Components

`com.pantrixui:components`

### Changed

- On iOS `PantrixCheckbox`, `PantrixSwitchButton` and the options of `PantrixMultiSelect` are told to assistive technologies as a toggle, with their state as their value, as Compose Multiplatform 1.13 tells every toggle: a checkbox or a switch has the words of its state (`PantrixStrings.on` and `off`) and an option `1` or `0`, and none of them is selected any longer. An app's UI test on iOS that looked for a checked one as selected, in Maestro or XCUITest, reads its value instead.

### Deprecated

- The `String` overloads of `PantrixTextField`, `PantrixFilledTextField`, `PantrixAutoResizeTextField` and `PantrixFilledAutoResizeTextField` that take a `visualTransformation`, since Compose 1.13 deprecates `VisualTransformation`: the text is shown through the `TextFieldState` overload's `outputTransformation`, and a password is `PantrixSecureTextField`'s. A call that gives no `visualTransformation` takes a new `String` overload without it, as it is, and code built against an earlier version keeps working.

### Fixed

- A chart's export makes its file again on the desktop, iOS and the web with Compose Multiplatform 1.13: a pie, a gauge, a rounded bar or any other arc had stopped it with an `IllegalArgumentException`.
- `PantrixJsonView` shows the line its `selectedPath` names on the JS build with Compose Multiplatform 1.13 too, when that path changes after a line was pressed: the line had stayed as it was until something else about it changed.
- A chart keeps what the keys, a press or another chart sharing its `ChartState` went to while a mouse stands still over it: the mouse no longer takes it back each time the chart lays itself out again, on Android and, with Compose Multiplatform 1.13, on the desktop, iOS and the web.

### Public API

<details>
<summary>6 declarations added to `com.pantrixui:components`</summary>

- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledAutoResizeTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 27 parameters)`
- `final fun PantrixFilledTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 25 parameters)`
- `final fun PantrixTextField(String, Function1<String, Unit>, Modifier?, Boolean, … 25 parameters)`

</details>

## Other packages

`com.pantrixui:mcp` has no lines in the changelog for this version.

`com.pantrixui:detekt-rules` has no lines in the changelog for this version.

`com.pantrixui:annotations` has no lines in the changelog for this version.

`com.pantrixui:foundation` has no lines in the changelog for this version.

`com.pantrixui:material3` has no lines in the changelog for this version.

`com.pantrixui:testing` has no lines in the changelog for this version.
