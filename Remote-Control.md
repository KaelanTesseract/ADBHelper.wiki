# Remote control

**[Deutsch → Fernsteuerung](Fernsteuerung)**

With remote control you start, stop and watch ADBHelper from your phone, from anywhere. ADBHelper keeps running on your PC; the phone only sends the commands.

Remote control is **off by default**. While it is off, ADBHelper makes no connection for it. It works on Windows only, because the code is kept in the Windows Credential Manager.

## Pair your phone

1. In ADBHelper, open **Settings → Remote control**.
2. Tick **Control ADBHelper from your phone**. ADBHelper creates a code for this PC. The status line then shows **No phone yet.**
3. Click **Show QR code** and scan it with your phone's camera. Or click **Copy link** (ADBHelper confirms with **Link copied.**) and open the link on your phone.
4. Bookmark the page on your phone or add it to your home screen, so you can open it again later.

No account and no password are needed. Every installation creates its own code. When you switch remote control off and on again, the code stays the same and your phone keeps working.

While remote control is on, the title bar shows **Remote control on**, and **Settings → Remote control** shows when your phone was last seen.

## What the phone can do

The phone page shows:

- whether the emulator is connected,
- the running action, and the Daily step it is at,
- the same **Activity** panel as on the PC,
- the **Last Daily result** with every step marked **OK** or **Failed**.

The phone can start **Daily**, **AFK Stages**, **Season Legend Trial**, **Union Campaign**, **Dura's Trials**, **Arena**, **Supreme Arena** and **Dream Realm**, and it can **Stop** the running action. Under **My routines** it starts your [custom routines](Daily-Routine#custom-routines).

### Settings on the phone

The **Settings** view on the phone shows the settings of the actions above, the Daily routine and your custom routines. You can change them there, create a new routine with **New**, or delete one.

- The PC applies a change only while nothing runs. During a run the phone shows **Stop the current run to edit the settings.**
- The PC checks every value against the same limits as its own settings.
- The log on the PC notes which settings were changed from which phone.

**Only on the PC:** Hero Scan, Guild Manager Scan, Fishing, Forge Equipment, general settings (language, device, remote control), the device connection and updates.

The buttons on the phone unlock as soon as ADBHelper answers. After a tap the page shows **Sent, waiting for confirmation…** and then **Confirmed.** If another action is already running, the phone shows **Another action is running.**

## Keep the link private

The link and the QR code contain the key to your PC. Anyone who has them can start and stop ADBHelper.

- Do not share the link or screenshots of the QR code.
- Bookmark sync (for example in Chrome or iCloud) copies the link to your other devices. Do not sync it to shared browsers.
- If a phone is lost or the link was shared, click **Generate new code** and confirm. Every paired phone is disconnected and has to scan the new QR code.
- **Forget this PC** on the phone page removes the key from that phone's browser.

## Privacy

- The messages pass through a small relay on dennis-guse.de and are **end-to-end encrypted**. The key is created on your PC and never sent to the server, so the relay cannot read anything.
- ADBHelper opens no port on your PC and accepts only the commands listed above.
- The relay keeps a message for at most 5 minutes and stores no IP addresses. The phone page sets no cookies.
- Details are in the privacy policy on dennis-guse.de and in [relay/PRIVACY.de.md](https://github.com/KaelanTesseract/ADBHelper/blob/main/relay/PRIVACY.de.md) (German).

## When something does not work

| Message | What to do |
| --- | --- |
| *No answer from ADBHelper …* (on the phone) | Check that ADBHelper is running on the PC and remote control is on. If you generated a new code, scan the new QR code. |
| *Relay not reachable, retrying …* | The internet connection of the PC or the phone is down, or the relay is busy. ADBHelper and the page try again by themselves. |
| *This link is broken.* (on the phone) | Copy the link again in ADBHelper, or scan the QR code again. |
| *Please update ADBHelper.* (on the phone) | The page is newer than your ADBHelper. Install the latest update. |
| *Please reload the page.* (on the phone) | Your ADBHelper is newer than the page. Reload the page. |
| Empty buttons on the phone after an update | Reload the page. Since 0.8.3 the page loads its new files by itself. |
| *Remote control stopped unexpectedly.* | Tick the switch again in **Settings → Remote control**. |
