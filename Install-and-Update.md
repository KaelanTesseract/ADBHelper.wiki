# Install and update

**[Deutsch → Installation und Updates](Installation-und-Updates)**

## What you need

- A Windows 11 or Windows 10 PC (64-bit).
- An Android emulator or phone with AFK Journey. ADBHelper works best with **MuMu Player** ([download](https://www.mumuplayer.com/installation/)). It is found automatically.
  Do not install MuMu Player on drive **A:** or **B:**. It does not work properly there. Use `C:`, `D:` or another drive letter.
- AFK Journey in **portrait 9:16** and with the **English** game language. ADBHelper recognises the game by its English screens.

You do not need administrator rights and you do not need Rust or any other tools.

## Install

1. Open the [latest release](https://github.com/KaelanTesseract/ADBHelper/releases/latest).
2. Download **ADBHelper-Setup-x64.exe**.
3. Run the file.
4. Windows may show **"Windows protected your PC"**. ADBHelper is not code-signed, so this is normal for new versions. Click **More info**, then **Run anyway**.
5. Follow the installer. It installs ADBHelper for your Windows user in `%LOCALAPPDATA%\Programs\ADBHelper` and adds a Start menu entry.
6. Start ADBHelper from the Start menu.

ADBHelper is only offered as this installer. The release also contains **ADBHelper-Windows-x64.exe**. That file is for the built-in updater, please do not download it by hand.

## Move from the standalone EXE to the installer

Older versions also came as a single EXE without installation. These copies keep updating. To switch to the installed version:

1. In the standalone copy, open **Settings**.
2. Under **Install ADBHelper**, click **Install now**. If an action is running, stop it first.
3. ADBHelper downloads the installer, checks its signature, starts it, and closes.
4. When the installed version starts, it asks what to do with the old file: **Delete old copy**, **Show in folder**, or **Keep it**.

Your settings and your Daily routine stay as they are.

## Updates

- ADBHelper looks for a new version when it starts and every six hours, also while it is minimised.
- A green icon next to **Settings** shows that an update is ready. Click it to read the patch notes.
- Click **Download and install**. If an action is running, the update waits until it is done.
- ADBHelper checks the download and restarts by itself.
- ADBHelper reads new versions straight from the GitHub release page. No GitHub login is needed. If GitHub limits requests for a while, ADBHelper says so; just try again later.
- If the patch notes cannot be loaded, the update is still shown, with a link to the release page.
- Each update also brings the matching signed picture package with hero portraits, symbols and Comp Builder pictures. ADBHelper does not load pictures from other websites.

To check by hand: **Settings → App updates → Check for updates**.

Every update is signed. If the signature does not match, ADBHelper does not install it. In that case download ADBHelper again from the official release page.

<details>
<summary>Check a download yourself (optional)</summary>

Each release has `.minisig` files next to the downloads. With [minisign](https://jedisct1.github.io/minisign/) and the file [`minisign.pub`](https://github.com/KaelanTesseract/ADBHelper/blob/main/minisign.pub) from the repository:

```text
minisign -Vm ADBHelper-Setup-x64.exe -p minisign.pub
```

</details>

## Uninstall

1. Open **Windows Settings → Apps → Installed apps**.
2. Find **ADBHelper** and click **Uninstall**.

Your settings, Daily routine, Hero Box data and Comp Builder teams stay in `%APPDATA%\ADBHelper`. If you install again later, they are still there. Delete that folder if you want to remove everything.
