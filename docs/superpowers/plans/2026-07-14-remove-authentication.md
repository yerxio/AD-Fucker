# Remove Authentication Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove the `FuckAD-Author` dependency and all login, authorization, logout, and remote version-check behavior while preserving LSPosed status display and every non-authentication feature.

**Architecture:** Delete the authentication-only Hooker instead of replacing it with a no-op, then make `MainActivity` derive activation UI solely from `XposedService`. Finally remove the Gradle module and Git submodule link so a clean checkout can build without `FuckAD-Author`.

**Tech Stack:** Kotlin, Android Gradle Plugin, Gradle Kotlin DSL, LibXposed service/API, Android XML resources, Git submodules, PowerShell

---

## File map

- Delete `app/src/main/java/com/hujiayucc/hook/hooker/util/Loader.kt`: it exists only to inject authentication checks into target processes.
- Modify `app/src/main/java/com/hujiayucc/hook/ModuleMain.kt`: stop registering the deleted authentication Hooker.
- Modify `app/src/main/java/com/hujiayucc/hook/ui/activity/MainActivity.kt`: remove `Author` usage and make UI state follow `XposedService` only.
- Modify `app/src/main/res/menu/menu_main.xml`: remove the logout command.
- Modify `app/src/main/res/values/strings.xml`: remove unused logout and update-check text.
- Modify `app/src/main/res/values-en/strings.xml`: remove unused logout and update-check text.
- Modify `app/src/main/res/values-zh-rCN/strings.xml`: remove unused logout and update-check text.
- Modify `app/src/main/res/values-zh-rHK/strings.xml`: remove unused logout and update-check text.
- Modify `app/src/main/res/values-zh-rTW/strings.xml`: remove unused logout and update-check text.
- Modify `app/build.gradle.kts`: remove the app dependency on `:FuckAD-Author`.
- Modify `settings.gradle.kts`: stop including `:FuckAD-Author`.
- Modify `.gitmodules`: remove the `FuckAD-Author` submodule declaration.
- Remove the `FuckAD-Author` gitlink from the Git index.
- Preserve `gkd`, `gkd-selector`, all LSPosed metadata, and all existing non-authentication dependencies.

## Preconditions

- Preserve the user's existing changes in `.gitignore`, `gradle.properties`, `gradle/gradle-daemon-jvm.properties`, `gkd`, and `com.hujiayucc.hook` unless a step explicitly names one of those paths.
- `local.properties` must continue to point to `C:\Users\b2014\AppData\Local\Android\Sdk`.
- Android SDK Platform 37.0 and Build-Tools 37.0.0 must remain installed.
- Gradle must be able to locate a Java 17 toolchain because `app/build.gradle.kts` declares `jvmToolchain(17)`.

### Task 1: Remove the runtime authentication integration

**Files:**
- Delete: `app/src/main/java/com/hujiayucc/hook/hooker/util/Loader.kt`
- Modify: `app/src/main/java/com/hujiayucc/hook/ModuleMain.kt:10-22,74-86`

- [ ] **Step 1: Record the failing authentication-removal baseline**

Run:

```powershell
rg -n "hook\.author|\bAuthor\b|JwtUtils|Loader" app/src/main/java/com/hujiayucc/hook/ModuleMain.kt app/src/main/java/com/hujiayucc/hook/hooker/util/Loader.kt app/src/main/java/com/hujiayucc/hook/ui/activity/MainActivity.kt
```

Expected: matches for the `Loader` import/registration, `Author`, and `JwtUtils`. This is the red baseline; the same scan must return no authentication matches after Task 3.

- [ ] **Step 2: Delete the authentication-only Loader**

Delete:

```text
app/src/main/java/com/hujiayucc/hook/hooker/util/Loader.kt
```

Do not replace it with a no-op class. Its only behavior is hooking every target `Activity.onCreate()` to run authentication.

- [ ] **Step 3: Remove Loader from ModuleMain**

Delete this import:

```kotlin
import com.hujiayucc.hook.hooker.util.Loader
```

Delete this companion property:

```kotlin
val BUILTIN_HOOKERS = listOf(Loader)
```

Replace the Hooker list construction in `onPackageReady()` with:

```kotlin
val hookers = if (ClickInfo.isEnabled()) {
    listOf(ClickInfo) + appHookers
} else {
    appHookers
}
hookers.forEach { it.call(param) }
```

Leave `HookerRegistry`, `SdkHookerRegistry`, `SdkHookerResolver`, `ClickInfo`, and the SDK fallback block unchanged.

- [ ] **Step 4: Verify the runtime module no longer registers authentication**

Run:

```powershell
rg -n "Loader|BUILTIN_HOOKERS|hook\.author|JwtUtils" app/src/main/java/com/hujiayucc/hook/ModuleMain.kt app/src/main/java/com/hujiayucc/hook/hooker/util
```

Expected: no output. Exit code 1 from `rg` is expected when no match exists.

### Task 2: Make MainActivity authentication-free and service-driven

**Files:**
- Modify: `app/src/main/java/com/hujiayucc/hook/ui/activity/MainActivity.kt:27-55,90-158,357-367,443-449`
- Modify: `app/src/main/res/menu/menu_main.xml:3-10`
- Modify: `app/src/main/res/values/strings.xml:43-44`
- Modify: `app/src/main/res/values-en/strings.xml:43-44`
- Modify: `app/src/main/res/values-zh-rCN/strings.xml:43-44`
- Modify: `app/src/main/res/values-zh-rHK/strings.xml:43-44`
- Modify: `app/src/main/res/values-zh-rTW/strings.xml:43-44`

- [ ] **Step 1: Remove Author ownership and initialization**

Delete this import:

```kotlin
import com.hujiayucc.hook.author.Author
```

Delete this field:

```kotlin
private lateinit var author: Author
```

Change the first-time initialization block to:

```kotlin
initializeUI()
initialized = true
checkPermissions()
refreshStatus()
```

This removes both:

```kotlin
author = Author(this, true, prefsBridge)
setupClickListeners()
```

- [ ] **Step 2: Replace authentication/version status checks with XposedService status**

Replace `refreshStatus()` with:

```kotlin
private fun refreshStatus() {
    val currentService = service
    if (currentService == null) {
        updateInactiveStatus()
    } else {
        updateFrameworkStatus(currentService.frameworkName, currentService.apiVersion)
    }
}
```

Delete `setupClickListeners()` completely. The activation header must not install a click listener.

Replace the status methods with:

```kotlin
private fun updateInactiveStatus() {
    with(binding) {
        mainImgStatus.setImageResource(R.drawable.ic_warn)
        mainStatus.text = getString(R.string.not_active)
        mainFramework.text = ""
        mainFramework.visibility = View.GONE
    }
}

private fun updateFrameworkStatus(name: String, apiLevel: Int) {
    with(binding) {
        mainImgStatus.setImageResource(R.drawable.ic_success)
        mainStatus.text = getString(R.string.is_active)
        mainFramework.visibility = View.VISIBLE
        mainFramework.text = getString(R.string.main_framework).format(name, "API $apiLevel")
    }
}
```

Keep `BuildConfig` imported: `initializeUI()` still uses it for the app version, version code, and build time.

- [ ] **Step 3: Refresh safely when the LibXposed service changes**

Replace the `MainActivity.onServiceStateChanged()` body with:

```kotlin
override fun onServiceStateChanged(service: XposedService?) {
    super.onServiceStateChanged(service)
    appListAdapter?.refreshScopeState()
    if (initialized) {
        refreshStatus()
    }
}
```

The `initialized` guard protects view binding during early service callbacks. It replaces the old `Author` initialization guard without changing the listener lifecycle.

- [ ] **Step 4: Remove the logout command**

Delete this branch from `onOptionsItemSelected()`:

```kotlin
R.id.menu_logout -> {
    author.logout()
    true
}
```

Delete this item from `app/src/main/res/menu/menu_main.xml`:

```xml
<item
        android:id="@+id/menu_logout"
        android:title="@string/menu_logout" />
```

- [ ] **Step 5: Remove now-unused authentication/version strings**

Delete these exact entries from the corresponding files:

```xml
<!-- app/src/main/res/values/strings.xml -->
<string name="menu_logout">Logout</string>
<string name="check_version_update">Check version update…</string>

<!-- app/src/main/res/values-en/strings.xml -->
<string name="menu_logout">Logout</string>
<string name="check_version_update">Check version update…</string>

<!-- app/src/main/res/values-zh-rCN/strings.xml -->
<string name="menu_logout">退出登录</string>
<string name="check_version_update">正在检查更新…</string>

<!-- app/src/main/res/values-zh-rHK/strings.xml -->
<string name="menu_logout">登出</string>
<string name="check_version_update">正在檢查更新…</string>

<!-- app/src/main/res/values-zh-rTW/strings.xml -->
<string name="menu_logout">登出</string>
<string name="check_version_update">正在檢查更新…</string>
```

Do not remove `not_active`, `is_active`, or `main_framework`; the service-driven status UI still uses them.

- [ ] **Step 6: Verify UI source and resources contain no authentication entry point**

Run:

```powershell
rg -n "hook\.author|\bAuthor\b|author\.|menu_logout|check_version_update" app/src/main/java/com/hujiayucc/hook/ui/activity/MainActivity.kt app/src/main/res
```

Expected: no output.

### Task 3: Remove the Gradle and Git submodule dependency

**Files:**
- Modify: `settings.gradle.kts:39`
- Modify: `app/build.gradle.kts:308`
- Modify: `.gitmodules:1-3`
- Remove from Git index: `FuckAD-Author`

- [ ] **Step 1: Stop including the Gradle module**

Change:

```kotlin
include(":app", ":FuckAD-Author", ":gkd-selector")
```

to:

```kotlin
include(":app", ":gkd-selector")
```

- [ ] **Step 2: Remove the app dependency**

Delete this line from `app/build.gradle.kts`:

```kotlin
implementation(project(":FuckAD-Author"))
```

Keep the adjacent `implementation(project(":gkd-selector"))` line.

- [ ] **Step 3: Remove the submodule declaration**

Replace `.gitmodules` with exactly:

```ini
[submodule "com.hujiayucc.hook"]
	path = com.hujiayucc.hook
	url = https://github.com/Xposed-Modules-Repo/com.hujiayucc.hook.git
[submodule "gkd"]
	path = gkd
	url = https://github.com/gkd-kit/gkd.git
```

- [ ] **Step 4: Remove only the authentication gitlink from the index**

Run:

```powershell
git rm --cached -- FuckAD-Author
```

Expected: `rm 'FuckAD-Author'`. This removes the tracked gitlink without deleting unrelated worktree content.

- [ ] **Step 5: Run the full static authentication-removal check**

Run:

```powershell
rg -n "FuckAD-Author|com\.hujiayucc\.hook\.author|\bAuthor\b|JwtUtils|menu_logout|check_version_update" settings.gradle.kts app/build.gradle.kts .gitmodules app/src
```

Expected: no output.

Run:

```powershell
git ls-files --stage FuckAD-Author
```

Expected: no output.

- [ ] **Step 6: Review and commit the cohesive removal**

Run:

```powershell
git diff --check
git diff -- settings.gradle.kts app/build.gradle.kts .gitmodules app/src/main
git diff --cached -- FuckAD-Author
```

Expected: no whitespace errors; the diff contains only the approved authentication removal in the named paths.

Stage only the implementation files:

```powershell
git add -- settings.gradle.kts app/build.gradle.kts .gitmodules app/src/main/java/com/hujiayucc/hook/ModuleMain.kt app/src/main/java/com/hujiayucc/hook/hooker/util/Loader.kt app/src/main/java/com/hujiayucc/hook/ui/activity/MainActivity.kt app/src/main/res/menu/menu_main.xml app/src/main/res/values/strings.xml app/src/main/res/values-en/strings.xml app/src/main/res/values-zh-rCN/strings.xml app/src/main/res/values-zh-rHK/strings.xml app/src/main/res/values-zh-rTW/strings.xml
git commit -m "refactor: remove authentication integration"
```

Expected: one commit containing the production-code, resource, build, and gitlink removal. User-owned changes outside the listed paths remain unstaged.

### Task 4: Restore remaining source dependencies and run automated verification

**Files:**
- Populate existing submodule: `gkd/selector`
- Generated outputs only: `app/build/`, `.gradle/`

- [ ] **Step 1: Initialize only the remaining build-time submodule**

Run:

```powershell
git submodule sync -- gkd
git submodule update --init gkd
```

Expected: `gkd/selector/build.gradle.kts` and `gkd/selector/src/commonMain` exist. `FuckAD-Author` is not downloaded.

- [ ] **Step 2: Verify Java and Android SDK prerequisites**

Run:

```powershell
java -version
Test-Path "$env:LOCALAPPDATA\Android\Sdk\platforms\android-37.0\android.jar"
Test-Path "$env:LOCALAPPDATA\Android\Sdk\build-tools\37.0.0"
Get-Content local.properties
```

Expected:

- Java runs successfully; Gradle can resolve the declared Java 17 compilation toolchain.
- Both `Test-Path` commands return `True`.
- `local.properties` points at `C\:\\Users\\b2014\\AppData\\Local\\Android\\Sdk` using Java-properties escaping.

- [ ] **Step 3: Run Debug unit tests**

Run:

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

Expected: `BUILD SUCCESSFUL`, including existing Hook DSL, SDK matching, and auto-skip tests.

- [ ] **Step 4: Build and verify the Debug APK**

Run:

```powershell
.\gradlew.bat :app:assembleDebug
```

Expected: `BUILD SUCCESSFUL`. The project-defined `verifyDebugXposedApk` dependency verifies `java_init.list`, `module.prop`, and generated `scope.list` inside the APK.

Confirm the output exists:

```powershell
Test-Path app\build\outputs\apk\debug\app-debug.apk
```

Expected: `True`.

- [ ] **Step 5: Confirm the final working tree did not absorb unrelated changes**

Run:

```powershell
git status --short
git log -3 --oneline
```

Expected: the authentication-removal commit is present. Pre-existing user changes may remain, but no build output or unrelated source file is staged.

### Task 5: Perform device-level acceptance checks

**Files:**
- No source changes expected.

- [ ] **Step 1: Install the Debug APK on the test device**

With USB debugging enabled and the intended device shown by `adb devices`, run:

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" install -r app\build\outputs\apk\debug\app-debug.apk
```

Expected: `Success`.

- [ ] **Step 2: Verify the inactive UI state**

Disable the module in LSPosed or test before enabling it, then open the module UI.

Expected: the header shows the warning icon and “未激活”/“Not Active”; framework details are hidden; tapping the header does nothing; no login dialog appears.

- [ ] **Step 3: Verify the active UI state**

Enable the module for a test target in LSPosed, force-stop/restart the module UI as required by the framework, and reopen it.

Expected: the header shows the success icon, “已激活”/“Activated”, the LSPosed framework name, and API version.

- [ ] **Step 4: Verify preserved functionality**

Open one configured target application and exercise one existing ad-removal rule. If auto-skip is in scope for the device test, enable its accessibility service and exercise one known rule.

Expected: no login dialog appears in either the module or target app; the selected Hook still runs; auto-skip behavior remains unchanged; the module menu has no logout item.

- [ ] **Step 5: Record acceptance result without changing production code**

Record the tested device, Android version, LSPosed API version, target package, and pass/fail result in the implementation handoff message. Do not add device-specific configuration or credentials to Git.
