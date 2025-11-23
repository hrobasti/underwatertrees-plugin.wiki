# Build & Release Guide 🧱

Follow these steps to produce a clean UnderwaterTrees release.

## 1️⃣ Prerequisites
- **JDK 21** – `java -version` should report 21.x.
- **Git** – for cloning, tagging, and submodules.
- **Gradle wrapper** – already checked in; no global install needed.
- **Network access** – resolves dependencies from Maven Central + `https://repo.papermc.io/`.

## 2️⃣ Workspace Layout
Clone the repositories side-by-side so the composite build can find `turtle-lib`:
```
/workspace/
  underwatertrees-plugin/
  turtle-lib/
```
`settings.gradle` already includes `:plugins:turtle-lib` and points it to `../turtle-lib`. If you prefer the published artifact, remove the include and add the Maven coordinate back to `dependencies { implementation 'com.hro_basti:turtle-lib:<version>' }`.

## 3️⃣ Environment Checks
1. (Optional) Regenerate the wrapper after Gradle bumps:
   ```
   gradle wrapper --gradle-version 8.10.2
   ```
2. Validate toolchain:
   ```
   ./gradlew -version
   ```
   Output should mention Java 21 + Gradle 8.10.2.
3. IDE import hints:
   - Use the Gradle import wizard.
   - Refresh after opening (IntelliJ: *Reload All Gradle Projects*, VS Code: *Gradle: Refresh* + *Java: Clean the Java Language Server Workspace*).
   - Ensure run/debug configs invoke the wrapper script (`./gradlew` or `gradlew.bat`).

## 4️⃣ Standard Build
```bash
./gradlew clean build
```
- Compiles against Paper API `1.21.10`.
- Produces `build/libs/UnderwaterTrees-<version>.jar`.
- Injects the version number into `paper-plugin.yml` via `processResources`.

## 5️⃣ Focused Commands
- `./gradlew test` – run unit tests (none today, but ready for future suites).
- `./gradlew jar` – quick, unshaded build for profiling.

## 6️⃣ Version Workflow
`version.properties` is the single source of truth:
```
version=x.y.z
```
Release steps:
1. Edit `version.properties` with the new semver or pre-release tag.
2. Run `./gradlew clean build`.
3. Commit and tag (`git commit`, `git tag vX.Y.Z`).
4. Publish `build/libs/UnderwaterTrees-<version>.jar` along with license notices.

## 7️⃣ Troubleshooting Table
| Issue | Cause | Fix |
| --- | --- | --- |
| Toolchain/JDK mismatch | JAVA_HOME points to older JDK | Install JDK 21 and restart your IDE/terminal. |
| Paper API not resolving | Firewall blocks `repo.papermc.io` | Allow outbound HTTPS or configure a mirror. |
| turtle-lib missing | Repository not cloned as sibling | Clone `turtle-lib` next to UnderwaterTrees or swap back to the published coordinate. |

## 8️⃣ Automation Tips
- CI should run `./gradlew clean build --warning-mode all` to surface deprecations.
- Upload artifacts, `NOTICE`, and the copied `licenses/` folder (if distributing outside git) together.
