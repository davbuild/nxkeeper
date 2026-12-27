# NXKeeper

![GitHub Downloads](https://img.shields.io/github/downloads/davbuild/NXKeeper/total?style=for-the-badge)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/davbuild/?amount=1)

**English** · [Castellano](README.es.md)

Updates the files on a Switch microSD card, backing them up first.
It does not need Python installed: download the executable from
[Releases](https://github.com/davbuild/NXKeeper/releases).

**Note:** the interface is in Spanish. The names in «quotes» below are the labels you will see
on screen, with their meaning in brackets.

Builds are available for Windows and Linux (x86_64). There is no macOS build yet.

**Windows:** run `NXKeeper-windows-x64.exe`. It is not code signed, so SmartScreen may warn you the first time.

**Linux** (x86_64, glibc 2.36 or later: Debian 12, Ubuntu 24.04, Fedora, Arch…):

```sh
tar -xzf NXKeeper-linux-x64.tar.gz
./NXKeeper
```

7z files are opened with `bsdtar`, which some distributions do not install by default:

```sh
# Debian, Ubuntu, Mint
sudo apt install libarchive-tools
# Fedora
sudo dnf install bsdtar
# Arch
sudo pacman -S libarchive
```

On Linux, the card must be mounted (FAT32 or exFAT) and writable by your user. Eject it before
removing it.

The program keeps `backups/`, `cache/` and `ajustes.json` next to the executable, so keep it in a folder
of its own on the computer. If that folder is read-only, they go to `%LOCALAPPDATA%\NXKeeper`
(Windows) or `~/.local/share/nxkeeper` (Linux).

The «microSD» box starts empty; afterwards it remembers the last path loaded.

## Usage

1. **«Analizar»** (Analyze): shows the Atmosphère and Hekate versions and the highest supported firmware.
2. **«Actualizar»** (Update): lists all the homebrew on the card. For programs with no source you can
   set their repository with «Asignar repositorio…» (Assign repository). Press «Buscar actualizaciones»
   (Check for updates), tick what you want and press «Descargar y revisar» (Download and review).
   You see every file that will change before confirming.
   Programs that carry no version inside (payloads, modules, cheats, scripts, icons)
   are downloaded during the check and compared file by file: up to date, or update available.
   **«Cambiar a la alternativa»** (Switch to the alternative): with Chiaki or PPSSPP selected, installs
   Akira or naga's PPSSPP and removes the old one. Settings and saves are not moved to the new one.
3. **«Pack Nexus»** (Nexus pack): downloads the latest release of the variant you choose. It skips
   `sys-patch` and CyberFoil. It keeps your `hekate_ipl.ini` and adds the `kip1=` line that the pack
   requires to the CFW entries.
4. **Your own ZIP or 7z**: applies a ZIP or 7z you downloaded yourself (your own pack, for example).
5. **«Instalación limpia»** (Clean install): the Nexus pack plus the programs you tick. The old files are
   moved to `_switchUpdater_old` on the card, and this can be undone. Never format the card: an emuMMC
   on a RAW partition would be lost, and it is not included in file backups either.
   It also works with an empty card or one without CFW: all programs are ticked. It does not create the emuMMC.
6. **«Copias de seguridad»** (Backups): full backup, restore and delete. Deleting the backup of a clean
   install also removes what that install set aside on the card.
7. **«Tienda»** (Store): the programs from the [Homebrew App Store](https://hb-app.store/switch), with
   search and categories. «Añadir tienda…» (Add store) accepts others in the same format (`repo.json`).
   Installed programs are also recorded for the App Store on the console. It does not replace what is
   already updated under «Actualizar».

It does not matter whether a download comes as ZIP or 7z: it is recognised by its content and
updated the same way (7z files are opened with libarchive: the `tar.exe`
included in Windows 10 and 11, or `bsdtar` on Linux).

## Always, from any menu

The hosts files that block Nintendo are put in place (`atmosphere\hosts\emummc.txt`, `sysmmc.txt` and
`default.txt`). If you already have the file and it blocks, it is left alone; if it does not block,
the lines are added to it.

## Cheats, scripts and icons

- In «Pack Nexus» and «Instalación limpia» you can leave cheats as they are, add them or remove them (reversible).
- TegraScript and TegraExplorer `.te` scripts, and Hekate icons (`nicholemattera/Hekate-Icons`):
  under «Actualizar» and as tick boxes in the clean install. Your images are not replaced.
- `SystemWipe.te` and `SystemRestoreV3.te` erase or replace the console's memory if you run them.

## Payloads

- `payload.bin`, `reboot_payload.bin`, `update.bin` (Hekate) and `fusee.bin` are updated with the
  Nexus pack (or with Atmosphère and Hekate if the card does not use a pack).
- TegraExplorer is updated from its official repository, on the «Actualizar» tab.
- Lockpick_RCM is only detected: its official repository has been taken down and no copies are searched for.

## Themes and cheats

They appear on the «Actualizar» tab.

- **Cheats:** database `HamletDuFromage/switch-cheats-db`. New ones are added. A file of yours is only
  replaced if the database one contains all your cheats (or if you tick «Sobrescribir también mis
  configuraciones», overwrite my settings too).
- **Themes:** the `.nxtheme` files in `themes\` that have a Themezer identifier. That identifier is sent
  to themezer.net. «Posible actualización» (possible update) is based on the date; the review shows
  whether the file changes. Updating the file does not apply it: install it on the console with NXThemes Installer.
- **Game mods, `sys-patch` and signature patches** are not updated.

## What it protects

- Before replacing a file it saves it in `backups\`. Restoring undoes the change.
- Updating only removes files if you choose to remove cheats (they stay in the backup). Old modules
  that a pack no longer includes are left in place.
- It never writes to `Nintendo`, `emuMMC`, `atmosphere\usb_content`, `usb_badges`, `hosts`
  (apart from the block lines above) or the paths listed in `HATS-exclusions-used.json` or
  `config\aio-switch-updater\preserve.txt`.
- It keeps your `.ini` files unless you tick «Sobrescribir también mis configuraciones».

## Limitations

- Entries marked ⓘ only show the version and a link («Abrir página», open page): they are not downloaded.
- It does not update the console firmware.
- It does not download signature patches (sigpatches / sys-patch) or installers for pirated content.
- With a modified pack (Nexus) the base system is locked, so it is not mixed with the official one.
- The program list is fetched at startup from the catalog API (its address can be changed with
  `NXKEEPER_CATALOG_URL`); if it does not answer, the last copy or the built-in list is used. It cannot change the repository or paths of a built-in program, nor Atmosphère, Fusee or Hekate.
- GitHub allows 60 requests per hour without an account; once they run out, its public pages are read.
- Downloads are verified with the SHA-256 that GitHub publishes; if a file has none,
  only its size is checked.

## License

[GNU General Public License v3.0](LICENSE).
