# EffectCraft 0.24.1 — Android 0.2.6-alpha

This Android alpha uses [EffectCraft v0.24.1](https://github.com/storytold/effectcraft/releases/tag/v0.24.1).

## What's changed

- The editor includes the upstream releases through v0.24.1, including improvements to .aep import
  reporting and Orientation expressions.
- The Shift modifier enables upstream timeline snapping from the keyboard or Android shortcut bar.
  Dragging near an edge still scrolls time during layer edits and marquee selection, and a phone
  marquee uses the taller property rows.
- The Android build includes phone navigation, touch and pen editing, Android file pickers and
  local project storage.

## Install and back up first

Download `EffectCraft-0.24.1-android.0.2.6-alpha.apk` and allow installation from your browser/file manager.
Check its SHA-256 against `SHA256SUMS.txt`. Requires Android 10+, OpenGL ES 3 and a recent Android
System WebView. This is not a Play Store release.

This APK is a **non-debuggable release build**, signed with the fork's permanent release key.
It is not the debug-signed APK from Actions. The package remains `io.github.itsnold.ecdroid`,
version code **17**. It retains the certificate used for previous public APKs, so Android can
accept it as an in-place update without uninstalling. Keep external project/media backups anyway.

Signing certificate SHA-256 (not the APK checksum):

```text
CD:14:4E:25:C7:F8:1C:26:4C:2E:47:03:5C:4B:C4:F6:9F:35:20:54:09:57:80:9B:77:D2:AB:3D:4C:23:20:98
```

Existing debug builds may have a different signing key. **Export your projects and source media
before uninstalling an older build**; uninstalling erases private app storage. Subsequent public
updates must use the same release key.

## Known limitations

Alpha software: start with short, small projects. This is a WebView/WASM editor, not a hardware-
accelerated native video pipeline. Heavy effects/software video exports may be slow or exhaust
memory. Background rendering and recovery after Android kills the process are not guaranteed.
Some specialist panels remain desktop-oriented. Keep external copies of projects and media.
Pressure-sensitive brush width, tilt-controlled painting and eraser-end tools are not implemented.
Physical-stylus behavior and release-signed device acceptance of this candidate remain unverified.

## Compatibility and validation

The maintainer reports that the current Android development build works. A device-model,
Android-version and WebView-version matrix has **not yet been recorded**, so this is an early
community alpha, not a certification of every phone or tablet. There is no measured RAM/chipset
minimum. Begin with short 720p projects and back up project files and source media externally.

The updated build must pass APK/browser validation, the full Rust quality gate and
signature/non-debuggable checks before publication. Results will be linked on this release.
Release-signed installation, recovery and device-specific acceptance remain tracked in
[the release checklist](https://github.com/itsnold/effectcraft/blob/android/docs/android-release.md).

Source and licences: https://github.com/itsnold/effectcraft (MIT OR Apache-2.0; asset notices in
ATTRIBUTION.md and the packaged licences). Original EffectCraft: https://github.com/storytold/effectcraft.
