# DirectorFM

A mod for Football Manager 27 that lets you play as the club's **Director**, with an AI head coach.

You run recruitment, transfers, contracts and the staff, and you hire and fire the head coach. He picks the team, trains it and manages the matches. FM27 has no director's career; DirectorFM makes you one in the game's own data (FM's own screens call the job Technical Director), so the board, the inbox and the club's staff deal with you as the director.

This repository hosts DirectorFM's releases.

## Download

From the [latest release](https://github.com/robdmac/DirectorFM/releases/latest):

| Download | For |
|---|---|
| [DirectorFM-macOS.dmg](https://github.com/robdmac/DirectorFM/releases/latest/download/DirectorFM-macOS.dmg) | the Mac |
| [DirectorFM-Windows-Linux.zip](https://github.com/robdmac/DirectorFM/releases/latest/download/DirectorFM-Windows-Linux.zip) | Windows, and Linux with Proton |
| [DirectorFM-RegenerateFM-macOS.dmg](https://github.com/robdmac/DirectorFM/releases/latest/download/DirectorFM-RegenerateFM-macOS.dmg) | DirectorFM with [RegenerateFM](https://regenerate.fm), the Mac |
| [DirectorFM-RegenerateFM-Windows-Linux.zip](https://github.com/robdmac/DirectorFM/releases/latest/download/DirectorFM-RegenerateFM-Windows-Linux.zip) | DirectorFM with RegenerateFM, Windows and Linux |

**Already have RegenerateFM?** Download DirectorFM on its own and install it over the top; there's no need to uninstall anything. Your faces, key and settings are kept.

Release candidates for testing are listed as pre-releases on the [releases page](https://github.com/robdmac/DirectorFM/releases).

Needs Football Manager 27 on Steam (27.2.1).

## Install

- **Mac:** quit Steam, open the DMG and run DirectorFM Installer. It finds FM27, copies its files beside the game and sets FM27's Steam launch option. Apple Silicon Macs need Rosetta 2; the installer offers to install it.
- **Windows:** close FM27. In Steam, right-click Football Manager 27 > Manage > Browse local files. Copy everything inside the ZIP's "Copy into game folder" into that folder, replacing files if asked.
- **Linux (Steam with Proton):** quit Steam (Steam > Exit), unzip and run `./install-linux.sh`. It needs python3.

The first start after installing takes a few minutes longer while BepInEx prepares the game. Later starts are as quick as before.

Then start a new career: on the manager profile screen, choose **Start as: Director** before Start Game.

DirectorFM keeps its decisions for each saved game in the game folder's `BepInEx/director/save-state`. Keep that folder with your saves, and use local saves rather than Steam Cloud for DirectorFM careers.

## Updates

DirectorFM checks for a newer release once each time FM27 starts. When there is one, the board tells you in your inbox. Download it from the [releases page](https://github.com/robdmac/DirectorFM/releases) and install it over the old one with the game closed; your careers are kept.

## With RegenerateFM

DirectorFM and RegenerateFM use the same BepInEx install. If you already have RegenerateFM, install DirectorFM on its own over the top: there's no need to uninstall RegenerateFM, and its faces, key and settings are kept. The combined download is for installing both at once. Removing one with its installer keeps the other working.

## Remove

- **Mac:** run DirectorFM Installer and choose Uninstall (Steam must be quit).
- **Linux:** `./install-linux.sh --remove`.
- **Windows:** delete `BepInEx/plugins/Director` in the game folder. If no other plugins are left in `BepInEx/plugins`, you can also delete what you copied in.

Your saved games' decisions (`BepInEx/director`) are kept unless you delete them.

## Problems

Open an [issue](https://github.com/robdmac/DirectorFM/issues) with your OS, the download you used, and the game folder's `BepInEx/LogOutput.log`.

## Licence

DirectorFM is free to download and use. Copyright © 2026 Rob Macrae, all rights reserved: please don't redistribute modified copies, or sell it. See [LICENSE](LICENSE).

DirectorFM bundles BepInEx and other open-source software under their own licences; their licence texts are in each download's `licenses` folder, and each release's `DirectorFM-third-party-source.zip` has the source of the GPL and LGPL parts.

Football Manager is a trademark of Sports Interactive. DirectorFM is not affiliated with or endorsed by Sports Interactive or SEGA.

## Contributors
- Netanel Pam
