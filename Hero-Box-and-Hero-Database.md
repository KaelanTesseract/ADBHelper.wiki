# Hero Box and hero database

**[Deutsch → Hero Box und Heldendatenbank](Hero-Box-und-Heldendatenbank)**

The **Hero Box** tab next to **Dashboard** shows all your heroes with portrait, ascension (left), name and EX weapon level (right). You can turn it into a picture for Discord.

![The Hero Box tab](images/hero-box-en.png)

## Fill the Hero Box

1. In AFK Journey, open the **Resonating Hall** and set its faction filter to **All**. The scan only sees the heroes the hall shows.
2. In ADBHelper, open the **Hero Box** tab.
3. Click **Scan ascension and EX weapon**.
4. ADBHelper walks through your heroes and reads both values. Leave the emulator alone until it is done.

Ascensions are shown as L+, M+, S, S+ and P1 to P4.

Filter the list with **Faction** and **Class**. At the top you see how many heroes you own, for example "98 of 120 heroes owned".

## Heroes that were not recognized

ADBHelper names each hero by the title above its name, for example "Misty Scorpion". It never guesses. If it is not sure, the hero appears under **Not recognized** with its picture.

1. Choose the hero under **Pick a hero** and click **Assign**.
2. If the hero is not in the list yet, type its name and click **Add as new hero**.

Later scans recognize this hero by themselves.

## Create a picture for Discord

1. Enter your name in **Name on the picture**, for example your in-game name. It is kept for next time.
2. Click **Create picture**.
3. Paste it in Discord with **Ctrl+V**.

The picture has one panel per faction with its symbol and a count per ascension. Inside a faction, heroes are sorted by ascension, highest first. It is also saved as `hero-box.png` in `%APPDATA%\ADBHelper`.

## Hero database

**Settings → Hero database → Scan hero database** reads the current stats of every hero you own into `%APPDATA%\ADBHelper\heroes.json`. All other heroes of the game are listed there with their basic facts. A full scan takes a while.

- **Only heroes without data or older than … days** skips heroes that were scanned recently.
- **Stop** ends the scan. Everything read so far is saved.
- **Open folder** shows the file.

The skills with every level come with the picture package (data from gacha.gg).

## Pictures

Hero portraits and symbols come with ADBHelper: the installer brings them, and every update brings the matching signed picture package. If pictures are missing, click **Load pictures** in the Hero Box. It loads the signed pictures of your ADBHelper version from its GitHub release.
