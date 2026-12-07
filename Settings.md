# Settings

**[Deutsch → Einstellungen](Einstellungen)**

Click **Settings** at the top right. Your action settings, the Daily routine and the language are saved in `%APPDATA%\ADBHelper` and stay after restarts and updates.

![The Settings page](images/settings-en.png)

The **App updates** section also shows your ADBHelper version.

## Language

Pick **English** or **Deutsch**. English is the default.

### Add your own language

1. Download [`en.ftl`](https://github.com/KaelanTesseract/ADBHelper/blob/main/locales/en.ftl).
2. Translate the text after each `=`. Do not change the part before `=` or anything in `{ }`.
3. Set `language-name` to the name of your language, for example `Français`.
4. Save the file as `%APPDATA%\ADBHelper\languages\<code>.ftl`, for example `fr.ftl` or `pt_BR.ftl`.
5. Restart ADBHelper. The language now shows up under **Language**.

Texts that are missing in your file are shown in English.

## Device connection

| Button | What it does |
| --- | --- |
| **Find devices** | Looks for emulators and phones with ADB debugging. |
| **Select device** | Picks the device ADBHelper should control. |
| **Launch AFK Journey** | Starts the game on the device. |
| **Close game** | Closes the game. |
| **Back** | Sends the Android back button. |

### ADB path

ADBHelper finds ADB by itself in these places:

1. the path in **ADB path** (or the environment variables `ADB_PATH` or `ADBUTILS_ADB_PATH`),
2. `adb.exe` from the Windows `PATH`,
3. MuMu Player, in any version and on any drive, including older versions such as MuMuPlayer 6 (installed as `Nemu`). ADBHelper reads its install folder from Windows and also searches the Netease folders. The search runs at every start, so it follows MuMu Player after an update or a move.

For another emulator, enter the full path to its `adb.exe` and click **Apply path**. Leave the field empty to use ADB from `PATH`.

For MuMu Player, ADBHelper tries the ports 7555, 16384, 16416, 16448, 16480 and 5555. Set the environment variable `MUMU_ADB_PORT` to try your own port first.

Every **Find devices** writes to the log which adb is used, which MuMu Player port answered, and why a device cannot be used yet. See [Troubleshooting](Troubleshooting#no-authorized-adb-devices-found).

## Log files

ADBHelper writes one log file per day and keeps the last seven days. **Open log folder** shows them. Attach the file when you report a problem.

## Hero database

**Scan hero database** reads the stats of every hero you own into `heroes.json`. See [Hero Box and hero database](Hero-Box-and-Hero-Database#hero-database).

## Remote control

**Control ADBHelper from your phone** switches remote control on. It is off by default. Here you show the QR code, copy the link or generate a new code, and see when your phone was last seen. See [Remote control](Remote-Control).

## App updates

- **Check for updates** looks for a new version now.
- **Show update and patch notes** opens the notes of the new version.
- **GitHub repository** opens the project page.

See [Install and update](Install-and-Update#updates).

## Install ADBHelper

Only shown in older standalone copies. See [Install and update](Install-and-Update#move-from-the-standalone-exe-to-the-installer).

## Third-party notices and licenses

Lists the open-source parts ADBHelper is built with.
