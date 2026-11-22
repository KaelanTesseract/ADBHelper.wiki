# Einstellungen

**[English → Settings](Settings)**

Klicke oben rechts auf **Einstellungen**. Einstellungen und Daily-Routine liegen in `%APPDATA%\ADBHelper` und bleiben bei Updates erhalten.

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
3. in einer normalen MuMuPlayer-Installation.

Für einen anderen Emulator trägst du den vollständigen Pfad zu seiner `adb.exe` ein und klickst auf **Pfad übernehmen**. Lass das Feld leer, um ADB aus dem `PATH` zu nutzen.

MuMuPlayer wird über `127.0.0.1:7555` verbunden. Nutzt deiner einen anderen Port, setze die Umgebungsvariable `MUMU_ADB_PORT`.

## Log-Dateien

ADBHelper schreibt pro Tag eine Log-Datei und behält die letzten sieben Tage. **Log-Ordner öffnen** zeigt sie. Häng die Datei an, wenn du ein Problem meldest.

## App-Updates

- **Auf Updates prüfen** sucht sofort nach einer neuen Version.
- **Update und Patchnotes anzeigen** öffnet die Notizen zur neuen Version.
- **GitHub-Repository** öffnet die Projektseite.

Siehe [Installation und Updates](Installation-und-Updates#updates).

## ADBHelper installieren

Erscheint nur in der einzelnen EXE. Siehe [Installation und Updates](Installation-und-Updates#von-der-einzelnen-exe-zur-installation-wechseln).

## Hinweise und Lizenzen Dritter

Listet die Open-Source-Bausteine, aus denen ADBHelper besteht.
