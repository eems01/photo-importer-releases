# Photo Importer: downloads

Photo Importer copies photos and videos from a camera memory card into dated folders named after the subject you type. It remembers what was already imported. It runs on Windows, macOS and Linux; check the [system requirements](#system-requirements) before downloading.

```text
2026\20260815_Milky_Way\20260815_Milky_Way 001.NEF
                        20260815_Milky_Way 001.JPG
                        20260815_Milky_Way 002.NEF
                        20260815_Milky_Way 001.MOV

Pattern: YYYY\YYYYMMDD_Input_Tag_Name\YYYYMMDD_Input_Tag_Name ###.ext
```

- `Input_Tag_Name` is the subject you type for each group.
- `###` numbers photos from 001 in each folder; videos have their own sequence.
- When a shot was taken as both RAW and JPEG, both files share the number. You can choose to import RAW only, JPEG only, or both. The same choice applies to a RAW video clip recorded with an MP4/MOV copy.
- `.ext` is the camera's own extension:
  - RAW photos: Nikon `.NEF`, Canon `.CR3`/`.CR2`, Sony `.ARW`, Fujifilm `.RAF`, Pentax `.PEF`/`.DNG`
  - compressed photos: `.JPG`, `.HEIF`
  - video: `.MOV`, `.MP4`, `.MTS`
  - RAW video: Nikon `.NEV`, Canon `.CRM`, Blackmagic `.BRAW`, RED `.R3D`

Avoiding duplicates:
- An import history records every imported file, so rescanning a card (even after the camera's file numbers reset) leaves what was already imported unchecked.
- Before copying, the app also looks in that date's destination folders for shots already saved there (same size and contents) and offers to skip them.
- The history grows by about 25 MB per 100,000 files. Older entries can be archived in **Options → Data Folder Maintenance**; archived imports are still recognized.

**Download:** open [the latest release](../../releases/latest) and pick the zip for your system. The file name shows the version and build time, for example `PhotoImporter-macOS-0.3.0-20261201-1941.zip`.

> **Free to use, at your own risk, with no support.** Please read the [terms of use](#terms-of-use) below before using it.

## System requirements

| | Runs on | Doesn't run on |
|---|---|---|
| **Windows** | Windows 10 or 11, 64-bit | Windows 7, 8 or 8.1; 32-bit Windows. Windows on ARM isn't tested. |
| **macOS** | macOS 14 Sonoma or later, on a Mac with Apple Silicon (M1 or later) | Intel Macs; macOS 13 Ventura or earlier |
| **Linux** | 64-bit PC (x86_64) with a desktop: Ubuntu 22.04 or later, Debian 12+, Fedora 36+, Linux Mint 21+, or another distribution with glibc 2.35 or later | Older distributions; ARM computers such as the Raspberry Pi |

To check your Mac: Apple menu → **About This Mac** shows the chip (it must say Apple M1, M2, …) and the macOS version.

## Install

- **Windows:** unzip and run `PhotoImporter-Windows\PhotoImporter\PhotoImporter.exe`. If SmartScreen warns about an unknown app, choose **More info → Run anyway**.
- **macOS:**
  1. Unzip the download on the Mac and drag `PhotoImporter.app` to **Applications**. Don't run it from Dropbox or another cloud folder.
  2. In Terminal, run `xattr -cr /Applications/PhotoImporter.app`, or right-click the app → **Open** the first time.
- **Linux:** unzip and run `PhotoImporter-Linux/PhotoImporter/PhotoImporter`. If it complains about a Qt "xcb" plugin, run `sudo apt install libxcb-cursor0`.

## Update

Your import history and settings are kept separately from the app, so updating never touches them.

**From version 0.3.0 on, use Download & install in the app.** When the app says a new version is available:
1. It shows the backup size, where the previous version is kept, and how to go back.
2. It downloads and verifies the update, test-starts it, and backs up your data.
3. Then it swaps the versions and restarts. If anything fails, your current version stays as it is.

The app checks this page once a day; you can turn that off in **Options**.

**Updating by hand:** close the app on every computer first, then:
- **Windows / Linux:** delete the old `PhotoImporter-Windows` (or `-Linux`) folder and unzip the new one in the same place.
- **macOS:** unzip the new version, drag it to Applications, choose **Replace**, and run the `xattr` command again.

## Going back to an earlier version

- **If the app starts:** go to **Options → About → Earlier versions & backups**. You can switch to the previous version that was kept, download any earlier version, or restore a data backup. Backups are made automatically before updates; the last 5 are kept.
- **If the app won't start:** open `HOW-TO-GO-BACK.txt` and follow it. It's written for your computer and placed:
  - next to the app folder on Windows/Linux
  - in `~/Library/Application Support/PhotoImporter/previous/` on a Mac
- **In short:**
  - **Windows/Linux:** rename the `PhotoImporter` folder to `PhotoImporter.broken`, then rename `PhotoImporter.previous` to `PhotoImporter`.
  - **Mac:** drag `PhotoImporter.app` from that `previous` folder into Applications and choose Replace, then run `xattr -cr /Applications/PhotoImporter.app`.
- **Any version:** every released version stays available on the [releases page](../../releases).

## Terms of use

Photo Importer is free software provided "as is", without warranty of any kind, express or implied, including the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the author be liable for any claim, damages or other liability, including loss of photos or other data, arising from the use of this software.

- **No support:** questions and feedback are read when possible, but replies, fixes, updates and new versions aren't promised.
- **Keep backups:** keep your own copy of your photos until you've checked the imported copies. Deleting files from the memory card is optional and off by default.

Using Photo Importer means you accept these terms.
