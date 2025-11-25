This document targets contributors who need to build Underwater Trees from source, extend functionality, or troubleshoot code-level issues.

## 1. Repository Layout
```
plugins/underwatertrees-plugin/
├─ build.gradle           # Paper plugin build script (shadowJar enabled)
├─ settings.gradle        # Includes ../turtle-lib via composite build
├─ src/main/java/...      # Plugin source
├─ src/main/resources/    # Config + locale templates
└─ THIRD_PARTY_LICENSES.md
```
Timberella depends on `plugins/turtle-lib` via Gradle composite build, so ensure that repository is checked out as a sibling (`../turtle-lib`).

## 2. Tooling & Requirements
- **Java 21** (Temurin or equivalent). Configure `JAVA_HOME` accordingly.
- **Gradle Wrapper** (do not install system Gradle; use `./gradlew` / `gradlew.bat`).
- **Git** for version control.
- IDE of choice (IntelliJ IDEA, VS Code with Java extensions). Enable annotation processing.

## 3. Building & Testing
```bash
./gradlew clean build        # compiles + runs tests + produces shaded jar
./gradlew shadowJar          # only build the shaded Paper artifact
./gradlew test               # run unit tests (currently VersionComparator focus)
```
Artifacts land in `build/libs/underwatertrees-paper-<version>.jar`.

## 4. Versioning
- `version.properties` defines the release version. If missing, Gradle falls back to `gradle.properties` or `-Pversion`.
- Update the file when cutting releases so `paper-plugin.yml` and artifact names stay consistent.

## 5. Coding Guidelines
- Target Java 21 features conservatively (avoid exotic APIs that inflate class files).
- Player-facing text must live in `lang/*.yml` and be rendered via `MessageService`.
- Prefer dependency injection via constructors; avoid static singletons where possible.
- Keep placement/protection logic thread-safe. Most handlers run on the main thread, but watcher callbacks may not, so reschedule critical logic.

## 6. Working with turtle-lib
- UnderwaterTrees pulls `MessageService`, `LangLoader`, `ConfigWatcher`, and `UpdateChecker` from turtle-lib.
- When editing turtle-lib alongside this plugin, Gradle picks up changes automatically through the composite build. To test published coordinates, run `./gradlew :plugins:turtle-lib:publishToMavenLocal` and adjust `settings.gradle` accordingly.

## 7. Localization Workflow
1. Add keys to `src/main/resources/lang/en_US.yml` first.
2. Mirror keys across other locales (machine translations acceptable, but mark TODOs if manual review is pending).
3. Run the plugin once; `MessageService` syncs new keys into deployed `plugins/Timberella/lang/` files without overwriting user customizations.
4. Keep placeholders consistent (`<prefix>`, `<prefix_label>`, `<player>`, etc.). Document any new placeholders in the Server Admin User Guide.

## 8. Testing & QA
- **Unit tests:** Keep them deterministic and focused on pure logic (e.g., version comparison, configuration parsing).
- **Manual QA:** Deploy the shaded jar to a Paper test server, enable debug options (`log-detail`, `metrics-enabled`), and exercise config reloads, update notifications, and sapling placement.
- **Performance:** Watch timings when enabling light override or mass sapling placement; adjust intervals/batch sizes before release if necessary.

## 9. Release Checklist
1. Update `version.properties` and any changelog notes.
2. Run `./gradlew clean build` and ensure tests pass.
3. Verify `THIRD_PARTY_LICENSES.md` lists MiniMessage, bStats, etc.
4. Publish artifacts (GitHub Releases, Modrinth, Hangar as applicable).
5. Announce new locales or config keys in the README/wiki if user-facing behavior changed.

## 10. Contributing
- Fork the repository, create feature branches (`feature/<topic>`), and open pull requests against `main`.
- Keep commits focused; reference issue numbers in commit messages when relevant.
- Expect code review focusing on API stability, permissions security, and localization.
- Portions of the codebase were created with AI assistance; always review generated patches for Paper compliance and licensing.

## 11. FAQ Snippets
- **Gradle can’t find turtle-lib.** Ensure the sibling repository exists (`../turtle-lib`). If you prefer published artifacts, remove the composite include and depend on the Maven coordinate.
- **Watcher tests are flaky.** Run them with `--tests` filters or mock the file watcher to avoid real disk timing issues.
- **How do I debug locale sync?** Set the logger to debug (or temporarily add prints) around `LangLoader.syncLocale` and delete a locale from `plugins/UnderwaterTrees/lang/` to force a merge.
- **Can I add new third-party libraries?** Yes, but update `build.gradle` and `THIRD_PARTY_LICENSES.md`, and confirm the license is compatible with Apache 2.0 distribution.
- **Is hot reload safe?** The `/underwatertrees reload` command rebuilds listeners and watchers synchronously. Keep expensive I/O off the main thread and profile changes before shipping.
