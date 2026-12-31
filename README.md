<img width="2728" height="642" alt="2_zoom_automatic_mockup" src="https://github.com/user-attachments/assets/670abde9-cc1e-423d-acae-7be69a0f81c0" />
<img width="1814" height="1170" alt="1_zoom_levels_mockup" src="https://github.com/user-attachments/assets/974ad47b-f305-4643-8736-c0431ba6bfd7" />
<img width="1500" height="960" alt="3_zoom_with_every_map_size" src="https://github.com/user-attachments/assets/2caa3f5b-de4e-4886-bb26-6a6731de43da" />
<img width="1940" height="790" alt="6_lane_safeguard" src="https://github.com/user-attachments/assets/a0fa570e-062d-42ef-ad2b-4ab7be934bf5" />
<img width="1300" height="470" alt="5_menu" src="https://github.com/user-attachments/assets/a407c60a-1a67-4645-8d83-c77097198666" />
<img width="1940" height="790" alt="4_before_and_after" src="https://github.com/user-attachments/assets/517ef58c-03f4-46ee-bb00-8e47d0b16b34" />
<img width="1460" height="710" alt="3_map" src="https://github.com/user-attachments/assets/84da559f-48d6-4d01-94a2-5597937b8170" />
<img width="1460" height="710" alt="2_song_title" src="https://github.com/user-attachments/assets/c07f0548-562e-4b3b-8f2f-489a6145907d" />
<img width="1460" height="710" alt="1_directions" src="https://github.com/user-attachments/assets/44263bd6-c8fb-4509-ab2d-3427b3b890f2" />
<img width="1820" height="820" alt="1_turn_card_before_after_mockup" src="https://github.com/user-attachments/assets/8618aa51-5c93-4e2e-a211-a0060d747fd2" />
<img width="1500" height="1164" alt="2_clean_edges_mockup" src="https://github.com/user-attachments/assets/405a922c-cd67-4430-9974-213b0e6c63ea" />
<img width="1500" height="1164" alt="3_android_auto_size_mockup" src="https://github.com/user-attachments/assets/5e7b7e7f-5f2d-4b9b-b0ee-0e4ebcc29838" />
<img width="1500" height="1164" alt="4_full_mockup" src="https://github.com/user-attachments/assets/d3d5ec59-57a1-4b5d-86dc-fbb6262d989d" />
<img width="1500" height="1164" alt="5_music_card_mockup" src="https://github.com/user-attachments/assets/1808ca5d-91ca-4fa2-994e-dcd4aec3419b" />
<img width="1500" height="1366" alt="6_settings_menu_before_after" src="https://github.com/user-attachments/assets/5cfa6d21-f165-4740-bd44-39b2a9153200" />

# CarPlay Advanced Installer

An Android app that installs **[nbtevo-carplay-advanced](https://github.com/st1ng/nbtevo-carplay-advanced)** As well as My Releases on a BMW **NBT Evo (ID5)(ID6)** head unit, without typing SSH commands by hand.

It connects to the car, turns on SSH, backs up every file it is about to change, installs the release you pick, and can put the original files back later.

> [!WARNING]
> Use this only on a car you own, and at your own risk. Park with stable power (engine running or a battery charger connected) before installing or restoring. New builds are checked before release but are not tested on every car. Always keep your backups.

> **This Program was redesigned by Github @bugfinderx @Ghackt. DO NOT SELL MY SOFTWARE.**

---

## Contents

- [What it does](#what-it-does)
- [What you need](#what-you-need)
- [Download and install the app](#download-and-install-the-app)
- [Using the app](#using-the-app)
  - [Choose a connection](#choose-a-connection)
  - [Step 01: Connect your BMW](#step-01-connect-your-bmw)
  - [Step 02: Select release](#step-02-select-release)
  - [Step 03: Back up and install](#step-03-back-up-and-install)
- [Supported head unit builds](#supported-head-unit-builds)
- [iDriveDeck support](#idrivedeck-support)
- [Backups, archive and restore](#backups-archive-and-restore)
- [Uninstall and restart](#uninstall-and-restart)
- [Activity log and diagnostics](#activity-log-and-diagnostics)
- [App updates](#app-updates)
- [Troubleshooting](#troubleshooting)
- [Version history](#version-history)
- [Building from source](#building-from-source)
- [Credits](#credits)
- [Licence](#licence)
- [Support the project](#support-the-project)

---

## What it does

- **Connects** to the head unit over a wired ENET cable or a wireless BM3/MHD adapter.
- **Turns on SSH** on the head unit through an independent third-party diagnostic relay.
- **Lists releases** of nbtevo-carplay-advanced live from GitHub. If you're offline, it uses the list saved in the app.
- **Downloads and verifies** the release you pick, then shows its full release notes.
- **Backs up** every file the install may replace, copying them to your phone before anything changes.
- **Installs** the CarPlay plugin with the project's own installer. It picks the full or basic mode based on your head unit build.
- **Installs iDriveDeck** to its own folder using iDriveDeck's own installer.
- **Restores** any saved backup, then deletes that backup from the phone once the restore succeeds.
- **Archives** backups you want to keep out of the main list, and brings them back from the archive or from the Documents folder.
- **Uninstalls** CarPlay Advanced (backing up first) and **restarts** the head unit.
- **Checks for app updates** and installs new versions of this app.

---

## What you need

- An **Android phone** on Android 10 or newer.
- A BMW with an **NBT Evo (ID5)** head unit.
- One of these connections:
  - **Wired:** a USB-C Ethernet adapter and an **ENET cable** into the car's OBD port.
  - **Wireless:** a compatible **BM3 or MHD wireless ENET adapter**.
- An **internet connection** on the phone (Wi-Fi or mobile data) for GitHub and the SSH relay. Car traffic never goes over this connection, and internet traffic never goes over the car's connection.
- **Ignition on**, and stable power for the whole install.

---

## Download and install the app

1. Open the [Releases page](https://github.com/Ghackt/Carplay-advanced-installer/releases)

Or

2. Open The [Releases page](https://github.com/bugfinderx/Carplay-advanced-installer/releases)

and download the latest `CarPlay_Advanced_Installer_<version>.apk`.
2. Open the APK on your phone. If Android asks, allow installs from your browser or file manager.
3. Optional but recommended: when the app asks, allow **All files access**. Your backups are then also saved to `Documents/CarPlayAdvancedInstaller`, so they survive uninstalling or reinstalling the app.

Every release APK is signed with the same key, so new versions install over old ones without losing your backups.

---

## Using the app

The app opens on a short splash screen ("Welcome to NBT Evo CarPlay Updater"), then the connection chooser.

### Choose a connection

| Option | What it uses |
|---|---|
| **Continue with Wired ENET** | USB-C Ethernet adapter and ENET cable into the OBD port. Car discovery, diagnostics and SSH use the cable. GitHub and the SSH relay use Wi-Fi or mobile data. |
| **Continue with Wireless adapter (BM3 & MHD)** | The adapter's Wi-Fi. Car traffic stays on the adapter's Wi-Fi, and internet requests use a separate connection. Some adapters don't forward the ports the app needs. The app checks this and won't change anything on the car if they're blocked. |

### Step 01: Connect your BMW

1. Plug in the cable or join the adapter's Wi-Fi, and switch the ignition on.
2. Tap **Connect to BMW**. The app finds the head unit, turns on SSH and checks the connection.
3. The first time, confirm the head unit's SSH fingerprint (**Trust fingerprint**).
4. Once connected, the app reads what is currently installed (**Refresh installed version**).

If automatic discovery doesn't work, open **Advanced settings** and use **Connect using manual settings**.

### Step 02: Select release

Tap **Show releases**. The filter menu has five views:

| Filter | Shows |
|---|---|
| **All published** | Everything published |
| **Stable** | Normal releases only |
| **Prerelease / preview** | Pre-releases only |
| **Installable only** | Releases that have the install files, and whose tag contains "Update" |
| **Experimental** | Releases that have the install files, and whose tag does **not** contain "Update" |

Pick a release to read its full notes. Then tap **Download Selected Version**. The app checks the download before it will install anything. **Refresh Release History** reloads the list from GitHub.

### Step 03: Back up and install

Tap **Install selected build**, then confirm. The app:

1. Copies every file the install may replace to your phone.
2. Uploads the release and runs the project's own installer. The installer also keeps its own backup on the head unit.
3. Picks **full** mode on builds known to be safe (see the next section), or **basic** mode otherwise.
4. Adds the backup to **Choose backup and restore**.

When it finishes, restart the head unit if the app asks you to.

---

## Supported head unit builds

The full plugin mode is only allowed on builds checked against known file fingerprints:

| Head unit build | Notes |
|---|---|
| `ID5_1803-510-1749MA_Build_71` | Supported |
| `ID5_1703-490-1650ZD_Build_139` | Supported |
| `ID5_1807-490-1809H_Build_29` | Matched by the HMI binary; any CarPlay library version |
| `ID5_1903-490-1837J_Build_41` | HMI binary, CarPlay library and `mm-ipod` must all match. If `mm-ipod` is a different version, the full plugin is blocked because it isn't safe there. |
HMI	Build	
006_006_006	ID5_1703-490-1650ZD Build 139 (MINI F54, 8.8")	tested in a car
006_017_006	ID5_1803-510-1749MA Build 71	not tried in a car yet
NBTevo_ID5_1607_Release	ID5_1607-490-1610T Build 153 (BMW F20)	mapped by a contributor from a car's HMI; full-screen CarPlay on the BMW common layout (the 900 px slot widened to the 1440 design screen, side panel moved off), tested in a car; the MINI layout of that build has no CarPlay state to widen
NBTevo_ID5_1811_Release	ID5_1811-490-1827D Build 34 (BMW F32)	mapped by a contributor from a car's HMI; HUD directions and knob tilts tested in a car, Full-screen CarPlay not tried yet
NBTevo_ID5_1803_Release	ID5_1803-510-1749I Build 66 (BMW F30)	the installer's scan of a car's HMI, with which the full install ran in that car (above)
NBTevo_ID5_1903_Release	ID5_1903-490-1837J Build 41 (BMW F25, F36)	mapped from a car's HMI (HmiMain3D 027cf939...); full mode not tried in a car yet. Another HmiMain3D of the same build name exists (233ac909..., issue #27): it goes through the scan
NBTevo_ID5_1807_Release	ID5_1807-490-1809H Build 29 (BMW F10/F11 retrofit)	mapped from a car's HMI (006_017_006's code moved); full mode not tried in a 

Other builds can still be scanned and installed in the safer mode, but only after you confirm.

---

## iDriveDeck support

Releases whose name or tag contains **iDriveDeck** (for example `iDriveDeck-Supra-Fullscreen-v0.7.19`) install differently from CarPlay Advanced:

- iDriveDeck goes into its own folder on the head unit: `/var/opt/hmi/data/ID5/Plugins`.
- The app stages the files under `/fs/sda1/opt/carplay-advanced-idrivedeck` and runs **iDriveDeck's own `install.sh`** (`check`, then `install`).
- Restoring an iDriveDeck backup also uses iDriveDeck's own installer (`restore`).
- The normal CarPlay Advanced install path is unchanged.

---

## Backups, archive and restore

All of these are in the **Backups** section.

### Where backups are kept

| Location | What's there |
|---|---|
| Inside the app | `carplay-backups/<id>/` and the list `restore-points.json` |
| Inside the app (archive) | `carplay-archive/<id>/` and the list `archive-points.json` |
| `Documents/CarPlayAdvancedInstaller/` | A copy of `carplay-backups/` and `restore-points.json` (needs **All files access**) |

### Choose backup and restore

- Shows your saved backups, newest first. About five fit at once; scroll for older ones.
- Tap a backup to get **Cancel / Archive / Restore**.
- **Restore** puts the saved files back on the head unit. After a successful restore, that backup is deleted from the phone and from the Documents copy.
- **Archive** moves the backup into the archive and takes it off this list.
- You can also tap and hold a backup to archive it.

### Archive Backups

- Lists your archived backups (**Archived backups (tap one to restore it)**).
- Tap one and choose **Restore to list** to move it back to **Choose backup and restore**.

### Restore From Storage

- Opens a checklist of backups you can bring back:
  - everything in the archive (marked **archived**), and
  - any backup folder in `Documents/CarPlayAdvancedInstaller/carplay-backups` (or in the app's own folder) that isn't already in **Choose backup and restore** (marked **from backup folder**).
- Tick as many as you want and tap **Restore**. The app copies each folder back onto the phone if needed and adds it to **Choose backup and restore**.
- If a folder has no saved details, it's listed as **"Before recovered backup · \<id\>"**.
- On Android 11 and newer this needs **All files access**. If it isn't allowed yet, the button opens that setting for you. Allow it, then tap **Restore From Storage** again.

**Refresh backup list** reloads the backup list.

---

## Uninstall and restart

- **Uninstall CarPlay Advanced (back up first)** backs up the current files, then runs the project's uninstaller to return the head unit to its original state.
- **Restart head unit** asks for confirmation, then restarts the head unit.

---

## Activity log and diagnostics

The **Activity** tab shows the connection and installation log. It starts with a summary block:

```
==== CarPlay Advanced Installer log ====
App version: 1.8.3 (build 56)
Android: 14 (SDK 34)  Device: <your phone>
GitHub source: Ghackt / Carplay-advanced-installer (primary)
Selected release: <release>
Install file: <where it came from, and whether it was verified>
Install file SHA-256: <hash>
========================================
```

| Button | What it does |
|---|---|
| **Save Diagnostic Log** | Saves the log as a file |
| **Share Diagnostic Log** | Shares the log, for example to attach to a GitHub issue |
| **Open Logs** | Opens saved logs |

**Please attach the log whenever you report a problem.**

---

## App updates

The main page checks this repository for a newer APK. Pull down, or tap the update line, to check again. When a new version is available, tap the line to download and install it. Updates only install over the old version if they're signed with the same key, which every official release is.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| **Connection failed** | Check the cable or adapter, the Wi-Fi/ENET link, and that the ignition is on. The app shows recovery steps under **If SSH activation fails**. |
| **Wireless warning: port 6801 not reachable** | Your adapter isn't forwarding BMW diagnostics. Nothing was changed on the car. Try the wired ENET cable. |
| **Releases won't load** | The phone needs Wi-Fi or mobile data. The list saved in the app is still available offline. |
| **Restore From Storage asks for permission** | Allow **All files access** for the app, then tap the button again. |
| **A backup is missing from the list** | Use **Restore From Storage**: it finds archived backups and backup folders in Documents. |
| **Install says the build isn't safe** | Your head unit build or `mm-ipod` version isn't on the supported list. Use the safer mode, or open an issue with your diagnostic log. |
| **New version won't install over the old one** | The APK was signed with a different key. Only official releases from this repo share the key. |

Found a bug? [Open an issue](https://github.com/Ghackt/Carplay-advanced-installer/issues) and attach your diagnostic log.

---

## Version history

| Version | Changes |
|---|---|
| **1.8.3** | The button under Archive Backups is now called **Restore From Storage**. |
| **1.8.2** | Archive and restore messages now open in a small dialog with wrapped text, so they're no longer cut off. |
| **1.8.1** | Restore From Storage now reads `Documents/CarPlayAdvancedInstaller/carplay-backups`. Ticking a checkbox now registers. The archive and restore lists are no longer hidden. Restored backups go back in newest-first order. |
| **1.8.0** | Fixed a crash after tapping **Continue with Wired ENET** or **Continue with Wireless adapter**. |
| **1.7.5** | New Restore button (renamed in 1.8.3) with a checklist of backups to restore. |
| **1.7.4** | Version update. |
| **1.7.3** | Backups can be archived and restored from buttons in the backup dialog. Choose backup and restore shows about five at a time and scrolls. Experimental releases no longer appear under Installable only. |
| **1.7.2** | Backups are deleted from the phone after a successful restore. New **Archive Backups** section. |
| **1.7.1** | iDriveDeck installs to `/var/opt/hmi/data/ID5/Plugins` with its own installer. |
| **1.7.0** | Version update. |
| **1.6.8** | New **Experimental** release filter in Step 02. |
| **1.6.2** | Release notes show in full in their own scroll area. |
| **1.6.0** | Activity log text is easier to read. |
| **1.5.10** | Summary block at the top of every log. |
| **1.5.9** | Venmo and PayPal support links. |
| **1.5.8** | Animated splash screen. |

---

## Building from source

The app was rebuilt from a decompiled APK, so the code is **smali** (Android assembly), not Java. The app's own code is in `smali_classes3/dev/nbtevo/manager/`.

1. Create your own signing key:
   ```bash
   keytool -genkeypair -keystore my.p12 -storetype PKCS12 -alias a -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Assemble with apktool, then sign and align (the source package includes `tools/pack_sign.py` and `build.sh`):
   ```bash
   ./build.sh apktool.jar aapt2 my.p12 a <password>
   ```

The key used for the official releases is **not** included. An APK you sign yourself can't install over an official one, so uninstall the official app first. Turn on the Documents backup copy before you do, or your backups inside the app will be lost.

---

## Credits

All original work belongs to its authors:

- **[@st1ng](https://github.com/st1ng)**: author of [nbtevo-carplay-advanced](https://github.com/st1ng/nbtevo-carplay-advanced), the plugin this app installs.
- **[@Sq00ky](https://github.com/Sq00ky)**: [Supra-iDrive6-Android-Auto](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto), the source of the original NBTEvo Release Manager app.
- **[@BimmerTuner](https://github.com/BimmerTuner)**: the APK this was rebuilt from was shared through [BimmerTuner/Supra-iDrive6-Android-Auto](https://github.com/BimmerTuner/Supra-iDrive6-Android-Auto).
- **@ftojke**, **@Yalozo**, **Mapbox Navigation SDK**, **nanaisu**.

Redesigned and maintained by **[@Ghackt](https://github.com/Ghackt)**, with help from AI.

---

## Licence

- The bundled nbtevo-carplay-advanced files are under the **PolyForm Noncommercial 1.0.0** licence: personal and hobby use only, no selling and no commercial use. Copies of its LICENSE and NOTICE are in [`licenses/`](licenses/).
- Rights in the original app stay with its authors.
- **Do not sell this software.**

---

## Support the project

This software was made out of love and coffee. If you like my work, buy me a coffee (:

- **Venmo:** <https://www.venmo.com/ItsJamesB>
- **PayPal:** <https://www.paypal.me/JamieBland371>
