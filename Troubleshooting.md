# Troubleshooting

**[Deutsch → Hilfe bei Problemen](Hilfe-bei-Problemen)**

## "No authorized ADB devices found"

1. Check that the emulator is running and AFK Journey is open. Start MuMu Player before you click **Find devices**.
2. Check that MuMu Player is not installed on drive **A:** or **B:**. It does not work properly there. Reinstall it on `C:` or another drive.
3. Check that ADB debugging (USB debugging) is on.
4. On a phone, tap **Allow** when it asks about USB debugging.
5. In ADBHelper, click **Settings → Find devices** again.
6. For an emulator other than MuMu Player, enter the path to its `adb.exe` under **ADB path**. See [Settings](Settings#adb-path).

### What the log says

After **Find devices**, open **Settings → Log files → Open log folder** and look at today's file:

| Log line | What to do |
| --- | --- |
| *ADB: no adb found* | Start MuMu Player once, or enter the path to `adb.exe` (in MuMu Player's folder) under **ADB path**. |
| *no MuMu Player port answered* | Start MuMu Player and wait until Android has loaded. Then click **Find devices** again. |
| *… is offline* | Restart MuMu Player. If another program brings its own adb (for example another emulator or phone tool), close it. |
| *… is not authorized* | Allow USB debugging in the emulator or on the phone. |

## "Select a connected device first"

Open **Settings** and pick your device under **Select device**.

## Windows says "Windows protected your PC"

ADBHelper is not code-signed. Click **More info**, then **Run anyway**. Only do this for files from the [official release page](https://github.com/KaelanTesseract/ADBHelper/releases).

## The action does not find the right screen

- Set the game language to **English**.
- Use **portrait 9:16**.
- Close pop-ups or events that cover the screen, then start again.
- Do not click in the emulator while ADBHelper runs.

## "Insufficient diamonds" or a purchase was skipped

ADBHelper only buys within your budget and only after confirming the price. Raise the budget in the [Daily routine](Daily-Routine#daily-purchases), or set it to 0 to switch the purchase off.

## "The update signature is not valid"

The download was damaged or does not come from the official release. Nothing was installed. Download ADBHelper again from the [release page](https://github.com/KaelanTesseract/ADBHelper/releases/latest).

## "Update check failed: http status: 403"

Versions before 0.7.4 asked the GitHub API, which only allows a few requests per hour. Download **ADBHelper-Setup-x64.exe** from the [release page](https://github.com/KaelanTesseract/ADBHelper/releases/latest) and install it over your current version. Your settings stay. From 0.7.4 on, this message no longer appears.

## The update cannot replace the file

An older standalone EXE needs a folder you can write to. Move it out of `C:\Program Files`, or use the installer.

## "Automatic recovery failed after three game restarts"

The game could not be brought back three times in a row. Check the emulator, restart it if needed, and start the action again.

## The Daily lists failed steps at the end

A failed step does not stop the Daily any more; ADBHelper continues with the next step and lists the failed ones at the end. Open today's log file (**Settings → Log files → Open log folder**) to see why a step failed. Check the game for a pop-up or an unusual screen and start the Daily again. If the same step keeps failing, report it (see below).

## "Can't find service: package"

The Daily was started while the emulator was still booting. Since 0.7.2, ADBHelper waits until Android is ready. If you see this message, update ADBHelper.

## Remote control does not connect

See [Remote control](Remote-Control#when-something-does-not-work).

## Hero portraits or Comp Builder pictures are missing

Open the **Hero Box** and click **Load pictures**. ADBHelper loads the signed picture package of your version from its GitHub release. If it says the signature or checksum does not match, nothing was changed; try again later or install the latest release.

## A hero is listed under "Not recognized"

ADBHelper did not guess the name. Assign the hero once in the [Hero Box](Hero-Box-and-Hero-Database#heroes-that-were-not-recognized); later scans recognize it.

## Report a problem

Open an [issue on GitHub](https://github.com/KaelanTesseract/ADBHelper/issues) and add:

- the ADBHelper version (**Settings → App updates**),
- the action you ran,
- your emulator or phone and its resolution,
- the error message,
- a screenshot of the game, if you can,
- the log file of that day (**Settings → Log files → Open log folder**).
