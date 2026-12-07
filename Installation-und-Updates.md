# Installation und Updates

**[English → Install and update](Install-and-Update)**

## Was du brauchst

- Einen PC mit Windows 11 oder Windows 10 (64 Bit).
- Einen Android-Emulator oder ein Handy mit AFK Journey. Am besten funktioniert ADBHelper mit **MuMu Player** ([Download](https://www.mumuplayer.com/installation/)). Er wird automatisch gefunden.
  Installiere MuMu Player nicht auf Laufwerk **A:** oder **B:**. Dort läuft er nicht richtig. Nimm `C:`, `D:` oder einen anderen Laufwerksbuchstaben.
- AFK Journey im **Hochformat 9:16** und mit **englischer** Spielsprache. ADBHelper erkennt das Spiel an den englischen Bildschirmen.

Du brauchst keine Administratorrechte und weder Rust noch andere Werkzeuge.

## Installieren

1. Öffne das [neueste Release](https://github.com/KaelanTesseract/ADBHelper/releases/latest).
2. Lade **ADBHelper-Setup-x64.exe** herunter.
3. Starte die Datei.
4. Windows zeigt eventuell **„Der Computer wurde durch Windows geschützt“**. ADBHelper hat keine Code-Signatur, darum ist das bei neuen Versionen normal. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.
5. Folge dem Installer. Er installiert ADBHelper für deinen Windows-Benutzer in `%LOCALAPPDATA%\Programs\ADBHelper` und legt einen Eintrag im Startmenü an.
6. Starte ADBHelper über das Startmenü.

ADBHelper gibt es nur noch als diesen Installer. Im Release liegt zusätzlich **ADBHelper-Windows-x64.exe**. Diese Datei ist für die eingebaute Update-Funktion, bitte lade sie nicht selbst herunter.

## Von der einzelnen EXE zur Installation wechseln

Ältere Versionen gab es auch als einzelne EXE ohne Installation. Diese Kopien bekommen weiter Updates. So wechselst du zur installierten Version:

1. Öffne in der einzelnen Kopie die **Einstellungen**.
2. Klicke unter **ADBHelper installieren** auf **Jetzt installieren**. Läuft gerade eine Aktion, beende sie vorher.
3. ADBHelper lädt den Installer, prüft seine Signatur, startet ihn und schließt sich.
4. Beim ersten Start der installierten Version fragt ADBHelper, was mit der alten Datei passieren soll: **Alte Kopie löschen**, **Im Ordner zeigen** oder **Behalten**.

Deine Einstellungen und deine Daily-Routine bleiben erhalten.

## Updates

- ADBHelper sucht beim Start und alle sechs Stunden nach einer neuen Version, auch wenn es minimiert ist.
- Ein grünes Symbol neben **Einstellungen** zeigt ein Update an. Ein Klick darauf öffnet die Patchnotes.
- Klicke auf **Herunterladen und installieren**. Läuft gerade eine Aktion, wartet das Update, bis sie fertig ist.
- ADBHelper prüft den Download und startet von selbst neu.
- ADBHelper liest neue Versionen direkt von der Release-Seite bei GitHub. Ein GitHub-Konto brauchst du nicht. Begrenzt GitHub gerade die Anfragen, sagt ADBHelper das; versuche es dann einfach später noch einmal.
- Lassen sich die Patchnotes nicht laden, erscheint das Update trotzdem, mit einem Link zur Release-Seite.
- Jedes Update bringt außerdem das passende signierte Bilderpaket mit Heldenporträts, Symbolen und den Bildern für den Comp Builder. ADBHelper lädt keine Bilder von anderen Webseiten.

Von Hand prüfen: **Einstellungen → App-Updates → Auf Updates prüfen**.

Jedes Update ist signiert. Passt die Signatur nicht, installiert ADBHelper es nicht. Lade ADBHelper dann neu von der offiziellen Release-Seite.

<details>
<summary>Einen Download selbst prüfen (freiwillig)</summary>

Jedes Release hat `.minisig`-Dateien neben den Downloads. Mit [minisign](https://jedisct1.github.io/minisign/) und der Datei [`minisign.pub`](https://github.com/KaelanTesseract/ADBHelper/blob/main/minisign.pub) aus dem Repository:

```text
minisign -Vm ADBHelper-Setup-x64.exe -p minisign.pub
```

</details>

## Deinstallieren

1. Öffne **Windows-Einstellungen → Apps → Installierte Apps**.
2. Suche **ADBHelper** und klicke auf **Deinstallieren**.

Deine Einstellungen, die Daily-Routine, die Daten der Hero Box und deine Comp-Builder-Teams bleiben in `%APPDATA%\ADBHelper`. Installierst du später neu, sind sie noch da. Lösche den Ordner, wenn du alles entfernen willst.
