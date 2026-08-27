# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Home Assistant Launcher is a native Android app (Java) that wraps a Home Assistant web UI in an in-app WebView, adding features a browser tab can't: a PIN/fingerprint lock screen, hiding admin-only menu items from the drawer, and Android-native back-key behavior that mirrors in-page navigation instead of always closing the app.

There is no server/backend component — this is a single-module Android app whose core logic is a thin Activity that delegates web-view behavior to an external library.

## Build commands

This is a standard Gradle-based Android project (single module: `app`).

```bash
./gradlew assembleDebug      # build a debug APK
./gradlew assembleRelease    # build a release APK
./gradlew build              # full build (compile + lint + assemble)
./gradlew clean              # remove build outputs
```

There are no test source sets (`app/src/test`, `app/src/androidTest`) and no lint/format tooling configured in this repo — there is nothing to run beyond the standard Gradle build tasks above.

Key build config:
- `compileSdkVersion` / `targetSdkVersion` 26, `minSdkVersion` 23 (`app/build.gradle`)
- Dependencies are pulled via JitPack (see `allprojects.repositories` in the root `build.gradle`)

## Architecture

The app has only two Java classes, both in `com.baviux.homeassistant.launcher`:

- **`MainActivity`** (`app/src/main/java/.../MainActivity.java`) — the single Activity and entry point. It owns the toolbar, the URL input field, and the `HassWebView`, wires the lock-screen flow, and translates the options menu into `Preferences` reads/writes.
- **`Preferences`** (`app/src/main/java/.../Preferences.java`) — a static, process-wide facade over `SharedPreferences` (via `PreferenceManager.getDefaultSharedPreferences`). Values are cached in static fields and only touch disk on explicit `load(context)` / `save(context)` calls — there is no live/reactive binding, so callers must call `save()` after mutating and `load()` before reading fresh state.

### Feature behavior, by where it's implemented

- **Lock screen**: On `onStart()`, `MainActivity` checks `Preferences.getUseLockScreen()` and a session-expiry timestamp (`SESSION_TIMEOUT_MILLIS` = 10s). If the session has expired, it launches `EnterPinActivity` from the external `com.amirarcane.lock-screen` library and waits for `REQUEST_PIN_CODE`. The session timer is reset in `onStop()`/`onActivityResult()`, effectively re-locking the app after ~10s in the background.
- **Web view / Home Assistant integration**: Delegated almost entirely to the external `HassWebView` component (from `com.github.sjvc:Home-Assistant-WebView`, pulled via JitPack — its source is a separate repo, not part of this codebase). `MainActivity` only configures it: `setHideAdminMenuItems`, `setAdjustBackKeyBehavior`, `setEventHandler` (used to `finish()` the Activity when the WebView signals it's done), and forwards `onBackPressed()` to `mWebView.goBack()`.
- **Hide admin menu items / back-key behavior / hide toolbar**: Toggled from the options menu (`res/menu/menu_main.xml`) in `onOptionsItemSelected`; each toggle updates a `Preferences` field, persists it, and pushes the new value into `mWebView`. "Hide toolbar" is irreversible from within the app (confirmed via an `AlertDialog`) — the UI string in `strings.xml` (`hide_top_bar_warning`) warns the user it can only be undone by clearing app data or reinstalling.
- **URL entry**: The toolbar's `EditText` (`mUrlEditText`) accepts a Home Assistant URL; on IME "Done", the value is saved to `Preferences` and `setupWebView()` reloads the `HassWebView` only if the URL actually changed.

### External dependencies to be aware of

Both of the app's distinguishing features are external libraries, not code in this repo:
- `com.github.sjvc:Home-Assistant-WebView:master-SNAPSHOT` — the WebView wrapper itself (JitPack, tracks `master` — a `-SNAPSHOT` version means builds can pick up upstream changes without a version bump here).
- `com.amirarcane.lock-screen:lockscreen:1.0.0` — the PIN/fingerprint lock screen (`EnterPinActivity`), registered in `AndroidManifest.xml`.

When changing lock-screen or WebView behavior, check whether the change belongs in this repo (Activity wiring, `Preferences`) or upstream in one of those libraries.
