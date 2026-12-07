# Hilfe bei Problemen

**[English → Troubleshooting](Troubleshooting)**

## „Keine autorisierten ADB-Geräte gefunden“

1. Prüfe, ob der Emulator läuft und AFK Journey offen ist. Starte MuMu Player, bevor du auf **Geräte suchen** klickst.
2. Prüfe, ob MuMu Player auf Laufwerk **A:** oder **B:** installiert ist. Dort läuft er nicht richtig. Installiere ihn neu auf `C:` oder einem anderen Laufwerk.
3. Prüfe, ob ADB-Debugging (USB-Debugging) an ist.
4. Tippe am Handy auf **Zulassen**, wenn es nach USB-Debugging fragt.
5. Klicke in ADBHelper noch einmal auf **Einstellungen → Geräte suchen**.
6. Für einen anderen Emulator als MuMu Player trägst du unter **ADB-Pfad** den Pfad zu seiner `adb.exe` ein. Siehe [Einstellungen](Einstellungen#adb-pfad).

### Was im Log steht

Öffne nach **Geräte suchen** die Log-Datei von heute (**Einstellungen → Log-Dateien → Log-Ordner öffnen**):

| Log-Zeile | Was du tun kannst |
| --- | --- |
| *ADB: kein adb gefunden* | Starte MuMu Player einmal oder trage unter **ADB-Pfad** den Pfad zur `adb.exe` (im Ordner von MuMu Player) ein. |
| *kein MuMu-Player-Port antwortet* | Starte MuMu Player und warte, bis Android geladen ist. Klicke dann noch einmal auf **Geräte suchen**. |
| *… ist offline* | Starte MuMu Player neu. Bringt ein anderes Programm ein eigenes adb mit (zum Beispiel ein anderer Emulator oder ein Handy-Werkzeug), schließe es. |
| *… ist nicht autorisiert* | Erlaube USB-Debugging im Emulator oder am Handy. |

## „Bitte zuerst ein verbundenes Gerät auswählen“

Öffne **Einstellungen** und wähle dein Gerät unter **Gerät auswählen**.

## Windows meldet „Der Computer wurde durch Windows geschützt“

ADBHelper hat keine Code-Signatur. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Mach das nur bei Dateien von der [offiziellen Release-Seite](https://github.com/KaelanTesseract/ADBHelper/releases).

## Die Aktion findet den richtigen Bildschirm nicht

- Stelle die Spielsprache auf **Englisch**.
- Nutze **Hochformat 9:16**.
- Schließe Popups oder Events, die den Bildschirm verdecken, und starte neu.
- Klicke nicht in den Emulator, während ADBHelper läuft.

## „Zu wenige Diamanten“ oder ein Kauf wurde übersprungen

ADBHelper kauft nur im Rahmen deines Budgets und erst, wenn der Preis sicher erkannt ist. Erhöhe das Budget unter [Routine einrichten](Routine-einrichten#käufe) oder setze es auf 0, um den Kauf abzuschalten.

## „Die Signatur des Updates ist ungültig“

Der Download war beschädigt oder stammt nicht vom offiziellen Release. Es wurde nichts installiert. Lade ADBHelper neu von der [Release-Seite](https://github.com/KaelanTesseract/ADBHelper/releases/latest).

## „Update check failed: http status: 403“

Versionen vor 0.7.4 fragten die GitHub-Schnittstelle, die nur wenige Anfragen pro Stunde erlaubt. Lade **ADBHelper-Setup-x64.exe** von der [Release-Seite](https://github.com/KaelanTesseract/ADBHelper/releases/latest) und installiere es über deine Version. Deine Einstellungen bleiben. Ab 0.7.4 kommt diese Meldung nicht mehr.

## Das Update kann die Datei nicht ersetzen

Eine ältere einzelne EXE braucht einen Ordner, in dem du schreiben darfst. Verschiebe sie aus `C:\Programme` heraus oder nutze den Installer.

## „Die automatische Wiederherstellung ist nach drei Spielneustarts fehlgeschlagen“

Das Spiel ließ sich dreimal hintereinander nicht zurückholen. Prüfe den Emulator, starte ihn notfalls neu und starte die Aktion noch einmal.

## Die Daily nennt am Ende fehlgeschlagene Schritte

Ein fehlgeschlagener Schritt hält die Daily nicht mehr an; ADBHelper macht mit dem nächsten Schritt weiter und zählt die fehlgeschlagenen am Ende auf. In der Log-Datei des Tages (**Einstellungen → Log-Dateien → Log-Ordner öffnen**) steht, warum ein Schritt nicht geklappt hat. Schau im Spiel nach einem Fenster oder einem ungewohnten Bildschirm und starte die Daily noch einmal. Scheitert derselbe Schritt immer wieder, melde ihn (siehe unten).

## „Can't find service: package“

Die Daily wurde gestartet, während der Emulator noch hochfuhr. Seit 0.7.2 wartet ADBHelper, bis Android bereit ist. Siehst du die Meldung, aktualisiere ADBHelper.

## Die Fernsteuerung verbindet sich nicht

Siehe [Fernsteuerung](Fernsteuerung#wenn-etwas-nicht-geht).

## Heldenporträts oder Bilder im Comp Builder fehlen

Öffne die **Hero Box** und klicke auf **Bilder laden**. ADBHelper lädt das signierte Bilderpaket deiner Version aus ihrem GitHub-Release. Meldet es, dass Signatur oder Prüfsumme nicht passen, wurde nichts verändert; versuche es später noch einmal oder installiere das neueste Release.

## Ein Held steht unter „Nicht erkannt“

ADBHelper hat den Namen nicht geraten. Ordne den Helden einmal in der [Hero Box](Hero-Box-und-Heldendatenbank#nicht-erkannte-helden) zu; spätere Scans erkennen ihn dann.

## Ein Problem melden

Eröffne ein [Issue auf GitHub](https://github.com/KaelanTesseract/ADBHelper/issues) und gib an:

- die ADBHelper-Version (**Einstellungen → App-Updates**),
- die Aktion, die lief,
- deinen Emulator oder dein Handy und die Auflösung,
- die Fehlermeldung,
- wenn möglich ein Bildschirmfoto vom Spiel,
- die Log-Datei des Tages (**Einstellungen → Log-Dateien → Log-Ordner öffnen**).
