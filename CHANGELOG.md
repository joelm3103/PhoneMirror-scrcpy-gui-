# Changelog

All notable changes to Phone Mirror are documented here. Version numbers follow the releases on GitHub.

## 2026-12-23

Keeps wireless debugging status in sync, checks pull requests on Windows and Ubuntu, and makes Windows builds available from GitHub Actions.

The Files dialog can select all displayed files for download.

### Added

- Select all shown files or clear the selection in **Get from phone**. ([PR #5](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/pull/5))
- Run the test suite, type check, and Electron build on Windows and Ubuntu in pull request CI. Cover the wireless device scan race with an integration test. ([PR #2](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/pull/2))
- Build the Windows installer and portable executable on each update to `main` and store each file as a downloadable Actions artifact. ([PR #3](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/pull/3))

### Fixed

- Wait for ADB to report the phone ready and refresh the Phones list before confirming a Wi-Fi connection. Report a failed disconnect as an error. ([PR #2](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/pull/2))

## 2026-12-14

Makes the two file-transfer directions easier to find.

### Changed

- Show both transfer directions as prominent buttons, with an accent fill for the current selection ([PR #1](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/pull/1)).

## 2026-11-30

Retrospective entry for file transfer in both directions over adb. ADR-1 records the decision in [`docs/DECISIONS.md`](docs/DECISIONS.md).

### Added

- Open **Files…** on the selected phone to send files and folders, install APKs, or browse phone folders and copy files back to the PC. Sending supports drag and drop and defaults to `/sdcard/Download`. Downloads preserve existing files by adding a number to the name. Transfers run sequentially with live progress and a Cancel button. Folder copies and APK installs show indeterminate progress. Large folder listings show the first 500 rows with a count, and the dialog explains Android scoped-storage restrictions. ([PR #1](https://github.com/Timoteee/PhoneMirror-scrcpy-gui-/pull/1))

## 2026-11-11

Retrospective entry for restoring builds from a fresh clone after Electron 45 removed its installation hook.

### Fixed

- Provision the Electron runtime during `npm install` and `npm ci` so `npm run dev` works after a clean install. The README documents `npx install-electron` as the manual fallback. ([commit](https://github.com/joelm3103/PhoneMirror-scrcpy-gui-/commit/d662ab1c0d8e36acf8a67888d2784b6c10deeaf0))

## 1.1.0 — 2026-11-06

Linux x64 packages, alongside the Windows builds.

- Debian package (`PhoneMirror_<version>_amd64.deb`) and AppImage
- Bundles the official scrcpy 5.0.1 Linux build, including adb
- The Debian package installs udev rules so adb can open the phone over USB
- A phone that Linux cannot open is labeled as a USB permission problem

## 1.0.0 — 2026-11-06

First public release of Phone Mirror for 64-bit Windows.

- Lists phones from `adb devices -l` and refreshes every two seconds
- Starts one scrcpy window for the selected phone, or one window for every ready phone
- Connects over Wi-Fi, pairs with an Android 11+ pairing code, or switches a USB phone to Wi-Fi
- Picture, sound, window, input, and capture options, with Everyday, Low latency, High quality, and Recording presets
- Saves your own presets on this PC
- Shows the exact scrcpy argument list and a session log
- Explains common adb and scrcpy failures in plain language
- Light, dark, and system themes
- Bundles the official scrcpy 5.0.1 Windows build, including adb
- Portable exe and an NSIS installer
