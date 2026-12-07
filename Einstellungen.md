# Einstellungen

**[English → Settings](Settings)**

Klicke oben rechts auf **Einstellungen**. Aktionseinstellungen, Daily-Routine und Sprache liegen in `%APPDATA%\ADBHelper` und bleiben bei Neustarts und Updates erhalten.

![Die Seite Einstellungen](images/settings-de.png)

Im Bereich **App-Updates** steht auch deine ADBHelper-Version.

## Sprache

Wähle **English** oder **Deutsch**. Voreingestellt ist Englisch.

### Eigene Sprache hinzufügen

1. Lade [`en.ftl`](https://github.com/KaelanTesseract/ADBHelper/blob/main/locales/en.ftl) herunter.
2. Übersetze den Text hinter jedem `=`. Ändere nichts vor dem `=` und nichts in `{ }`.
3. Setze `language-name` auf den Namen deiner Sprache, zum Beispiel `Français`.
4. Speichere die Datei als `%APPDATA%\ADBHelper\languages\<code>.ftl`, zum Beispiel `fr.ftl` oder `pt_BR.ftl`.
5. Starte ADBHelper neu. Die Sprache steht jetzt unter **Sprache**.

Texte, die in deiner Datei fehlen, erscheinen auf Englisch.

## Geräteverbindung

| Knopf | Was er macht |
| --- | --- |
| **Geräte suchen** | Sucht Emulatoren und Handys mit ADB-Debugging. |
| **Gerät auswählen** | Legt fest, welches Gerät ADBHelper steuert. |
| **AFK Journey starten** | Startet das Spiel auf dem Gerät. |
| **Spiel beenden** | Schließt das Spiel. |
| **Zurück** | Sendet die Android-Zurück-Taste. |

### ADB-Pfad

ADBHelper sucht ADB selbst an diesen Stellen:

1. im Feld **ADB-Pfad** (oder in den Umgebungsvariablen `ADB_PATH` oder `ADBUTILS_ADB_PATH`),
2. `adb.exe` im Windows-`PATH`,
3. bei MuMu Player, in jeder Version und auf jedem Laufwerk, auch ältere Versionen wie MuMuPlayer 6 (installiert als `Nemu`). ADBHelper liest den Installationsordner aus Windows und durchsucht zusätzlich die Netease-Ordner. Die Suche läuft bei jedem Start, darum findet es MuMu Player auch nach einem Update oder Umzug.

Für einen anderen Emulator trägst du den vollständigen Pfad zu seiner `adb.exe` ein und klickst auf **Pfad übernehmen**. Lass das Feld leer, um ADB aus dem `PATH` zu nutzen.

Bei MuMu Player probiert ADBHelper die Ports 7555, 16384, 16416, 16448, 16480 und 5555. Mit der Umgebungsvariable `MUMU_ADB_PORT` probiert es deinen eigenen Port zuerst.

Jedes **Geräte suchen** schreibt ins Log, welches adb genutzt wird, welcher MuMu-Player-Port antwortet und warum ein Gerät noch nicht nutzbar ist. Siehe [Hilfe bei Problemen](Hilfe-bei-Problemen#keine-autorisierten-adb-geräte-gefunden).

## Log-Dateien

ADBHelper schreibt pro Tag eine Log-Datei und behält die letzten sieben Tage. **Log-Ordner öffnen** zeigt sie. Häng die Datei an, wenn du ein Problem meldest.

## Heldendatenbank

**Heldendatenbank scannen** liest die Werte aller eigenen Helden in `heroes.json`. Siehe [Hero Box und Heldendatenbank](Hero-Box-und-Heldendatenbank#heldendatenbank).

## Fernsteuerung

**ADBHelper vom Handy aus steuern** schaltet die Fernsteuerung ein. Von Haus aus ist sie aus. Hier zeigst du den QR-Code an, kopierst den Link oder erzeugst einen neuen Code und siehst, wann dein Handy zuletzt da war. Siehe [Fernsteuerung](Fernsteuerung).

## App-Updates

- **Auf Updates prüfen** sucht sofort nach einer neuen Version.
- **Update und Patchnotes anzeigen** öffnet die Notizen zur neuen Version.
- **GitHub-Repository** öffnet die Projektseite.

Siehe [Installation und Updates](Installation-und-Updates#updates).

## ADBHelper installieren

Erscheint nur in älteren Kopien ohne Installation. Siehe [Installation und Updates](Installation-und-Updates#von-der-einzelnen-exe-zur-installation-wechseln).

## Hinweise und Lizenzen Dritter

Listet die Open-Source-Bausteine, aus denen ADBHelper besteht.
