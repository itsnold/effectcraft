# EffectCraft 0.25.1 — Android 0.2.7-alpha

This Android alpha uses [EffectCraft v0.25.1](https://github.com/storytold/effectcraft/releases/tag/v0.25.1).

## What's changed

- Upstream improves `.aep` import speed and compatibility, moves media decoding to the shared Craft
  libraries and reworks how the editor budgets its caches.
- The Graph Editor follows the active theme and draws curves through every keyframe. Effect Controls
  can lock to a layer, and numeric fields accept arithmetic such as `960/2`.
- The Shift modifier enables upstream timeline snapping from the keyboard or Android shortcut bar.
  Dragging near an edge still scrolls time during layer edits and marquee selection, and a phone
  marquee uses the taller property rows.
- The Android build includes phone navigation, touch and pen editing, Android file pickers and
  local project storage.

## Install and back up first

Download `EffectCraft-0.25.1-android.0.2.7-alpha.apk` and allow installation from your browser/file manager.
Check its SHA-256 against `SHA256SUMS.txt`. Requires Android 10+, OpenGL ES 3 and a recent Android
System WebView. This is not a Play Store release.

This APK is a **non-debuggable release build**, signed with the fork's permanent release key.
It is not the debug-signed APK from Actions. The package remains `io.github.itsnold.ecdroid`,
version code **18**. It retains the certificate used for previous public APKs, so Android can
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

A device-model, Android-version and WebView-version matrix has **not yet been recorded** for this
candidate. There is no measured RAM/chipset minimum. Begin with short 720p projects and back up
project files and source media externally.

The updated build must pass APK/browser validation, the full Rust quality gate and
signature/non-debuggable checks before publication. Results will be linked on this release.
Release-signed installation, recovery and device-specific acceptance remain tracked in
[the release checklist](https://github.com/itsnold/effectcraft/blob/android/docs/android-release.md).

Source and licences: https://github.com/itsnold/effectcraft (MIT OR Apache-2.0; asset notices in
ATTRIBUTION.md and the packaged licences). Original EffectCraft: https://github.com/storytold/effectcraft.
