# Scanners

**[Deutsch → Scanner](Scanner)**

The two scanners read data from the game and save it as JSON files on your PC. Both need the game language set to **English**. Both are marked **Beta** on the dashboard because they are not yet fully tested. Check the files before you import them.

The files go into a new folder for each run under `%APPDATA%\ADBHelper\scans`. After the scan, click **Copy export path** on the card and paste the path into File Explorer.

## AFKJ Tracker Scan

Reads the ascension and exclusive weapon levels of your heroes.

1. Click **Start** on the **AFKJ Tracker Scan** card.
2. Wait until the card shows the number of **HEROES SCANNED**.
3. Click **Copy export path**.
4. Open [AFKJ Tracker](https://afkj-tracker.vercel.app/) and import `afkj_tracker_backup.json` from that folder.

If the result is marked **partial**, some heroes could not be read for sure. Check them before you import.

## Guild Manager Scan

Exports guild data for [AFKJ Guild Manager](https://afkj-guildmanager.vercel.app/):

- the Dream Realm days you choose (**Past Dream Realm days**),
- Supreme Arena,
- the current Season AFK phase,
- guild activeness.

### Optional: name matching

With the `guild_states` API URL and key from AFKJ Guild Manager, ADBHelper reads your guild member list and matches names and IDs.

1. Open the gear on the **Guild Manager Scan** card.
2. Paste the HTTPS `guild_states` API URL. If the URL already contains the key, ADBHelper moves it into the key field.
3. Enter the **Guild Manager API key** if it is not filled in yet.

URL and key are stored in the Windows Credential Manager, not in a plain file. The key is only sent in the request header. **Forget saved access** removes both.

### Import

Import the JSON files from the export folder in AFKJ Guild Manager. If an export is marked partial, check it before you import.
