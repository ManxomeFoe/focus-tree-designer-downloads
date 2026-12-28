# Ironworks for Windows

A Windows app for modding Hearts of Iron IV: design national focus trees and events, and redraw the map, without writing script by hand.

Ironworks was called Focus Tree Designer until version 1.0.2. The installer and the folder your projects are in keep the old name.

This page holds the installer. Its versions are under [Releases](https://github.com/ManxomeFoe/focus-tree-designer-downloads/releases).

## What you need

- 64-bit Windows 10 or 11
- Hearts of Iron IV, for the map, icons and names

## Installing

1. Download `Focus-Tree-Designer-Setup.exe` from the newest release.
2. Open it. It installs for you only, so it does not need an administrator.
3. Windows may say **Windows protected your PC**. The app is not signed by a publisher Windows knows, so it shows this for a new download. Press **More info**, then **Run anyway**.

Download it only from this page. To check that your file is the real one, open PowerShell in the folder it is in and run this. The result should match the SHA-256 written in the release:

```powershell
Get-FileHash .\Focus-Tree-Designer-Setup.exe
```

The app finds the game through Steam. If your game is somewhere else, choose its folder with **File > Find the Game**.

## Updates

The app looks here for a newer version when it starts, and tells you if there is one. Nothing is downloaded or installed until you say so. You can also look yourself with **Help > Check for Updates**.

## Your mods

Nothing is written to a mod until you have seen the list of changes and agreed, and a backup is made first. The game's own files and Workshop mods are never changed. This is a new app, so keep a copy of your mod somewhere else too.

Removing the app keeps your projects. They are in `%APPDATA%\Focus Tree Designer`.

## Something wrong?

Open an [issue](https://github.com/ManxomeFoe/focus-tree-designer-downloads/issues) and say what you did and what happened.

---

This is a fan-made tool. It is not made or endorsed by Paradox Interactive.
