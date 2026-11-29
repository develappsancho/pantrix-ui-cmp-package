Türkçesi: [RELEASE_NOTES.tr.md](https://github.com/develappsancho/pantrix-ui-cmp-package/blob/main/releases/0.2.3/RELEASE_NOTES.tr.md)

Pantrix UI 0.2.3, released on 2026-11-29. It is built from the commit `dd5fe6eca233`, with Kotlin 2.4.21 and Compose Multiplatform 1.12.2.

0.2.3 lets a command palette list what only the app can find. What is typed in `PantrixCommandPalette` is the app's to read, as `query`, and the commands its own search finds, on its server say, are listed whatever is typed with `PantrixCommand.alwaysListed`. While that search has not answered, `searching` puts a spinner in the field and an empty list says that it is being searched; the highlight stays where it was moved as the answer comes in. A call of `PantrixCommandPalette` is as it was, and code built against 0.2.2 that calls it is built again: the two new parameters stand before `tagKey`. Code built against 0.2.2's `PantrixCommand` keeps working.

## Packages

| Package | Changed since v0.2.2 | Public API | JVM jar |
| :--- | :--- | :--- | :--- |
| `com.pantrixui:components` | 8 files, 1 commit | 4,503 declarations: 2 added, 1 changed | 8.1 MB, 4.6 KB more |
| `com.pantrixui:foundation` | 5 files, 1 commit | 1,714 declarations: 2 added, 2 changed | 886.1 KB, 0.2 KB more |
| `com.pantrixui:mcp` | none | not tracked | 6.3 MB, 10.4 KB more |
| `com.pantrixui:detekt-rules` | none | not tracked | 97.7 KB, unchanged |
| `com.pantrixui:annotations` | none | 13 declarations, none changed | 3.8 KB, unchanged |
| `com.pantrixui:material3` | none | 21 declarations, none changed | 22.6 KB, unchanged |
| `com.pantrixui:testing` | 2 files, 2 commits | 91 declarations, none changed | 49.8 KB, unchanged |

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
    implementation("com.pantrixui:components:0.2.3")
}
```

## For coding assistants

The library's documents for coding assistants, written from its sources, come with each release in its version: the MCP server that answers from them, the skill `pantrix-ui` and `llms.txt`.

| What | How it is given |
| :--- | :--- |
| The MCP server, `mcp-0.2.3-all.jar`, attached to this release and in `~/.m2/repository/com/pantrixui/mcp/0.2.3/` after a local publish; it runs on JDK 17 or newer | `claude mcp add pantrix-ui -- java -jar <path>/mcp-0.2.3-all.jar`, or the same command in a client's `mcpServers` |
| The MCP server that Pantrix UI's site serves at <https://pantrixui.com/mcp>, of the release the site is built with | `claude mcp add --transport http pantrix-ui https://pantrixui.com/mcp`, or `"type": "http"` and its `"url"` in a client's `mcpServers` |
| The skill `pantrix-ui`, `pantrix-ui-skill-0.2.3.zip`, attached to this release | Unzipped into `.claude/skills/` in an app's repository, where the team gets it through git |
| Claude Code's plugin `pantrix-ui`, which brings the skill and the server on the site | `claude plugin marketplace add develappsancho/pantrix-ui-cmp-package`, then `claude plugin install pantrix-ui@pantrix-ui` |
| `llms.txt` and the documents it leads to, beside the web demo | <https://develappsancho.github.io/pantrix-ui-cmp-package/llms.txt>, for an assistant that reads neither skills nor MCP |

## Components

`com.pantrixui:components`

### Added

- `PantrixCommandPalette`'s `query`, what is typed in its field, hoisted: an app reads it to search for commands of its own as it changes, such as on its server. The palette still empties it as it closes.
- `PantrixCommandPalette`'s `searching`: while the app's search has not answered, a spinner stands at the field's end and a list with nothing in it says that it is being searched, not that nothing matches.
- `PantrixCommand.alwaysListed`, for a command the app found itself: it is listed whatever is typed, first in its group and in the order it was given. Code built against 0.2.2's constructor keeps working.

### Changed

- `PantrixCommandPalette` keeps the highlight on the command it was moved to while its commands change under the same text, as when an app's search answers; typing still starts it again at the first command.

### Public API

Changed in `com.pantrixui:components`, so code built against the version before is built again, and a call may change:

- `PantrixCommandPalette(…)`

<details>
<summary>2 declarations added to `com.pantrixui:components`</summary>

- `constructor(String, String, String?, ImageVector?, … 10 parameters) in PantrixCommand`
- `final val alwaysListed in PantrixCommand`

</details>

## Foundation

`com.pantrixui:foundation`

### Added

- `PantrixStrings.searching`, what a list that is being searched says while the search the app asked for has not answered, in English, Turkish and Arabic.

### Public API

Changed in `com.pantrixui:foundation`, so code built against the version before is built again, and a call may change:

- `PantrixStrings(…)`
- `PantrixStrings.copy(…)`

<details>
<summary>2 declarations added to `com.pantrixui:foundation`</summary>

- `final fun component224(): String in PantrixStrings`
- `final val searching in PantrixStrings`

</details>

## Other packages

`com.pantrixui:mcp` has no lines in the changelog for this version.

`com.pantrixui:detekt-rules` has no lines in the changelog for this version.

`com.pantrixui:annotations` has no lines in the changelog for this version.

`com.pantrixui:material3` has no lines in the changelog for this version.

`com.pantrixui:testing` has no lines in the changelog for this version.
