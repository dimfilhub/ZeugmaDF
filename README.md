# ZeugmaDF

A Norton Commander-style, two-panel file manager for macOS, in a classic text-mode look.

The name comes from the ancient Greek word Ζεύγμα (*zeûgma*): a pair, a yoke, a bridge.

> **This repository has no source code.** ZeugmaDF is not open source yet, so the code is not published here. The repository is for reporting problems and asking for changes.

![ZeugmaDF showing two panels](screenshots/panels.png)

## Download

Get the latest version from the **[Releases](../../releases/latest)** page: download `ZeugmaDF.zip`, unzip it and drag `ZeugmaDF.app` to your Applications folder.

Requirements: macOS 14 or later, Apple silicon or Intel.

**First launch:** the app is not notarized by Apple, so macOS will warn you the first time. Right-click `ZeugmaDF.app`, choose **Open**, then **Open** again. (Or open System Settings → Privacy & Security and press **Open Anyway**.) You only do this once.

**Or from the Terminal:** remove the download mark from the app, and it opens without the warning:

```bash
xattr -d com.apple.quarantine /Applications/ZeugmaDF.app
```

(Use the path where you put the app. If macOS says there is no such attribute, the app is already clear and nothing is needed.)

## What it does

- **Two panels and the function keys** you know: F3 view, F4 edit, F5 copy, F6 move, F7 new folder, F8 delete to the Trash, F9 menus, F10 quit. Press **F1** in the app for the full key list and the *What's new* notes.
- **Archives as folders:** browse zip, 7z, rar and tar files, pack and convert them (choose .zip, .7z or .rar), edit zips in place. Passwords and split archives with 7-Zip installed.
- **Command line** under the panels, run with zsh in the active folder. `cd`, `cd -` and `exit` are handled by the app, and Tab completes file names.
- **Network shares** (SMB), a built-in viewer with hex mode, a text editor, find, compare and synchronize folders, multi-rename, checksums, bookmarks and Places.
- **Retro computers:** open disk images of the Atari ST, Amiga, Amstrad CPC, ZX Spectrum, Commodore 64 and Atari 8-bit like folders, and launch them in the emulator of your choice.

Optional: [7-Zip](https://www.7-zip.org) (`brew install sevenzip`) adds passwords and split archives. RAR support uses your own copy of `rar`; it is not included.

## Screenshots

**Archives, in bulk.** Select several archives and Convert writes each one as its own .zip, .7z or .rar. Ones already in the chosen format are left alone.

![The Convert dialog with format checkboxes](screenshots/convert.png)

**Built-in viewer** with a hex mode (F3, then F4).

![The viewer showing a file in hex](screenshots/viewer-hex.png)

**Retro disk images** open like folders: here an Atari 8-bit disk, with files copied in with F5.

![An Atari disk image opened as a folder](screenshots/retro-disk.png)

## Report a problem or ask for something

Please use **[Issues](../../issues/new/choose)** (needs a free GitHub account):

- **Bug report:** say what you did, what you expected and what happened. Include the version from *Options → About* (or the title of the F1 help) and your macOS version.
- **Feature request:** describe what you want to do and why. Ideas for how it could work are welcome, but the need matters most.

Before opening a new one, take a quick look at the existing issues; you may be able to add to one.

## Licence

© 2026 Dimitris Filios. All rights reserved. The app is free to download and use. The source code is not published (yet), and until it is, no licence to copy or redistribute it is granted.

The screen font is Px437 IBM VGA, CC BY-SA 4.0.
