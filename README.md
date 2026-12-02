# Termux Modern

Full **Termux** (`com.termux`) rebuilt from the official open-source repository [termux/termux-app](https://github.com/termux/termux-app), with a modern Material UI/UX refresh. Real Linux environment (bash, apt, git, python, node) — the full Termux bootstrap is bundled inside the APK.

## Download

- **Download page (APK):** https://termux-modern-apk-os5p55-preview.freebuff.site/
- **Mirror:** https://gofile.io/d/YpqUbKuz

| Build | Size | SHA-256 |
| --- | --- | --- |
| release (signed) | 115 MB | `8a77ac26340f51cbc4899753ed5db29756ad16afec0b41392b49de78065cc9c9` |
| debug | 120 MB | `d88d9d7eb3407a1111967de40cbc4a79c44710afa2cd6e30992a7e9fee788bad` |

Package `com.termux`, version 0.118.0, minSdk 21 (Android 5+), ABIs: arm64-v8a, armeabi-v7a, x86, x86_64.

> The release APK is signed with its own key, so uninstall any other Termux build first — a different signature cannot update in place.

## What changed vs upstream

UI/UX only — the terminal engine, PTY layer, bootstrap and Termux:API integration are untouched upstream code.

- **New design tokens** — `app/src/main/res/values/colors.xml` and `values-night/colors.xml` add an emerald accent, drawer surfaces, ripple and toolbar colours for day and night.
- **Redesigned drawer** — `app/src/main/res/layout/activity_termux.xml`: 292dp panel, rounded background (`drawable/drawer_background.xml`), app title + subtitle header, 44dp settings touch target, padded session list and rounded tonal action buttons.
- **Modern session rows** — `layout/item_terminal_sessions_list.xml`: 56dp rows, 14dp rounded ripple background (`drawable/session_item_bg.xml`), emerald status dot (`drawable/session_dot.xml`).
- **Theme-aware list colours** — `TermuxSessionsListViewController.java` now uses theme colours instead of hardcoded black/white/red.
- **Toolbar refresh** — 46dp extra-keys bar, emerald active keys, cleaner text-input row with sane padding.

## Build it yourself

```bash
git clone --depth 1 https://github.com/termux/termux-app.git
cd termux-app
# apply the changes described above (theme/colour resources + layouts)
echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew assembleDebug assembleRelease
```

Requires JDK 17, Android SDK platform 36, build-tools 36.0.0 and NDK 29.0.14206865 (the app compiles a small JNI PTY shim with ndk-build).

This build was produced with Gradle 9.2.1 / AGP 8.13.2 and signed with `apksigner`.

## License

Termux is licensed under the **GPLv3**. This repository contains only documentation and the modified resource files; the rest of the source is upstream [termux/termux-app](https://github.com/termux/termux-app) — any redistribution of this build must follow the GPLv3 (source available, same licence).
