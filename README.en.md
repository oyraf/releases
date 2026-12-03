<img src="images/oyraf.png" width="56" height="56" alt="Oyraf logo">

# Oyraf

[Türkçe README](README.md)

**Bring your games into one library, choose what to play next, and pick up where you left off.**

[![Latest release](https://img.shields.io/github/v/release/oyraf/releases?label=Latest%20release&color=bf713a)](https://github.com/oyraf/releases/releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-x64-1677aa)](https://github.com/oyraf/releases/releases/latest)
[![Linux x64](https://img.shields.io/badge/Linux-x64-3b7850)](https://github.com/oyraf/releases/releases/latest)
[![Tauri 2](https://img.shields.io/badge/Tauri-2-e4ab29)](https://tauri.app/)
[![React 19](https://img.shields.io/badge/React-19-087ea4)](https://react.dev/)

[Download](https://github.com/oyraf/releases/releases/latest) · [Explore the library](#library) · [Play on the big screen](#big-screen-mode) · [Installation and updates](#installation-and-updates) · [Development](#development)

![Oyraf library showing game covers, the navigation menu, and library controls with the Cam interface and Codx colors.](images/kitaplik.png)

*An example game library with the default Cam interface and Codx color scheme. The screenshots show the Turkish interface.*

Oyraf is a free desktop app for organizing your game collection. It brings together games from different stores, installations on external drives, and entries you add by hand. Your library, notes, and play history are stored in a local database.

**Interface languages.** Oyraf supports Turkish and English. To switch from the default Turkish interface, go to **Ayarlar → Genel → Dil → English**. Once switched, the same setting is under **Settings → General → Language**. Some legal text, release notes, and system messages may still appear in Turkish.

## Library

- **Import.** Scan installations from supported desktop clients, import libraries from connected accounts where the provider allows it, add folders and shortcuts, or restore a Playnite backup into Oyraf.
- **Organize.** Use tags, favorites, series, ratings, and notes together. Merge duplicate entries from different sources, build collections based on rules, and assign tags automatically.
- **Browse.** Switch between cover, list, board, and game detail views. Use search and filters to find games in your backlog, installed titles, or a specific series. Drag library pages in the sidebar to reorder them.
- **Plan.** Move cards between status columns in the Game Plan, such as your backlog, games you are playing, and games you have finished. Undo a change or edit multiple games at once.

<details>
<summary>Game Plan preview</summary>

![Oyraf Game Plan with games grouped into status columns in the default interface.](images/oyun-plani.png)

</details>

## Game profiles and play history

Each game page brings together cover art, a description, sources, screenshots, and personal notes. When data is available, it can also show release dates, review scores, estimated completion times, system requirements, and prices. A separate setting controls whether the playability badge appears on covers.

Launch games from Oyraf and track sessions and playtime. The journal and statistics views show recent sessions and a breakdown of your collection. The local screenshot gallery reads from folders you connect. The installer archive matches installer files on your drives to their games.

## Big-screen mode

**Ufuk, Yörünge, Buhar, Sahne, Dalga, Kronik, Raf**, and **Kadran** give your library different fullscreen layouts. In **Settings**, find the fullscreen section of the theme settings, choose a theme, and select **Open in fullscreen**. Oyraf automatically takes the window fullscreen.

- **Switch with your controller.** Enable switching with the controller’s Guide button in the game and controller settings. Pressing the Xbox or PlayStation logo button brings Oyraf to the foreground and opens the fullscreen console view.
- **Use the same controls across themes.** Navigate with a controller, keyboard, or mouse. On a controller, **A** runs the selected game’s primary action, **X** opens details, and **B** returns to the desktop from the main screen. Fullscreen settings open with the active theme selected.
- **Dalga.** The selected game’s cover and title appear in the lower-right corner. Use the same area to browse the previous or next game. Open settings from the upper-right corner.

The game and controller settings can minimize Oyraf when a game starts, bring it back to the foreground when the session ends, and pause background tasks while you play.

You can choose the desktop interface and color scheme independently. Settings also include text size, high contrast, and reduced motion options.

## Sources

| What you want to do | How it works in Oyraf |
| --- | --- |
| Find installed games | Scan Steam, Epic, GOG, Ubisoft, EA, and other supported local clients, along with folders you select. |
| Import store libraries | Supported connections include Steam, Epic, GOG, Xbox, EA, Amazon, and itch.io. Availability varies by account and provider. Experimental connections are marked in the app. |
| Get game information and artwork | Use sources such as Steam, IGDB, MobyGames, Wikidata, and SteamGridDB. Some services require an API key. |
| Browse catalogs and giveaways | Subscription catalogs and limited-time free games have dedicated views. |
| Build an emulation library | Connect your local ROM folders and emulators. Supply your own games, ROMs, and BIOS files. |

Service information, terms, and attributions are available under **Settings → Legal** and in the installation package.

## Installation and updates

| Platform | Package | Availability |
| --- | --- | --- |
| Windows x64 | NSIS installer | [Download from GitHub](https://github.com/oyraf/releases/releases/latest). |
| Linux x64 | AppImage | [Download the first Linux package](https://github.com/oyraf/releases/releases/latest). Tested on Ubuntu 22.04. |

1. On Windows, run the installer. If WebView2 is missing, installation requires an internet connection. On Linux, make the AppImage executable and open it.
2. On first launch, use the source settings to choose your clients, accounts, or folders, then start a scan.
3. Use **Settings → Backup** to back up your library.

When upgrading on Windows, you can choose to continue without uninstalling your existing version. Signed updates are available under **Settings → About**. Oyraf verifies the package signature and version. If startup checks are enabled, you’ll be notified when an update is available. Installation starts when you choose to update.

On Linux, keep the AppImage in a writable folder if you want to update from within Oyraf. Connections that rely on persistent credential storage have limited support in the first Linux release.

## Data and licensing

On Windows, Oyraf stores your library, settings, and cache in `%APPDATA%\com.broa.oyraf\`. Credentials are protected by Windows DPAPI and tied to your Windows account. Library backups and password-protected credential backups are separate.

Oyraf is free and closed source. Installers and release notes are published in the [public distribution repository](https://github.com/oyraf/releases). Third-party components are distributed under their own licenses. The installation package includes the terms of use and third-party licenses.

## Development

Oyraf uses React and TypeScript for the interface, Tauri and Rust for the desktop layer, and SQLite for local storage. Changes and platform notes are available in the [release history](https://github.com/oyraf/releases/releases).

When reporting a problem, include your operating system, the Oyraf version shown under **Settings → About**, and steps to reproduce the issue. [Report an issue](https://github.com/oyraf/releases/issues)
