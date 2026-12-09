# Scanner

**[English → Scanners](Scanners)**

Die beiden Scanner lesen Daten aus dem Spiel und speichern sie als JSON-Dateien auf deinem PC. Beide brauchen die Spielsprache **Englisch**. Auf dem Dashboard sind beide als **Beta** markiert, weil sie noch nicht vollständig getestet sind. Prüfe die Dateien, bevor du sie importierst.

Die Dateien landen bei jedem Lauf in einem neuen Ordner unter `%APPDATA%\ADBHelper\scans`. Klicke nach dem Scan auf der Kachel auf **Exportpfad kopieren** und füge den Pfad im Explorer ein.

## AFKJ Tracker Scan

Liest Aufstiegsstufe und Exklusivwaffen-Stufe deiner Helden.

1. Klicke auf der Kachel **AFKJ Tracker Scan** auf **Starten**.
2. Warte, bis die Kachel die Zahl der **HELDEN ERFASST** zeigt.
3. Klicke auf **Exportpfad kopieren**.
4. Öffne [AFKJ Tracker](https://afkj-tracker.vercel.app/) und importiere dort `afkj_tracker_backup.json` aus diesem Ordner.

Ist das Ergebnis als **partial** markiert, konnten einige Helden nicht sicher gelesen werden. Prüfe sie vor dem Import.

## Guild Manager Scan

Exportiert Gildendaten für [AFKJ Guild Manager](https://afkj-guildmanager.vercel.app/):

- die gewählten Dream-Realm-Tage (**Vergangene Dream-Realm-Tage**),
- Supreme Arena,
- die aktuelle Season-AFK-Phase,
- die Gildenaktivität.

### Freiwillig: Namensabgleich

Mit der `guild_states`-API-URL und dem Schlüssel aus AFKJ Guild Manager liest ADBHelper deine Mitgliederliste und gleicht Namen und IDs ab.

1. Öffne das Zahnrad auf der Kachel **Guild Manager Scan**.
2. Füge die HTTPS-`guild_states`-API-URL ein. Steckt der Schlüssel schon in der URL, verschiebt ADBHelper ihn ins Schlüsselfeld.
3. Trage den **Guild-Manager-API-Schlüssel** ein, falls das Feld noch leer ist.

URL und Schlüssel liegen in der Windows-Anmeldeinformationsverwaltung, nicht in einer offenen Datei. Der Schlüssel wird nur im Header der Anfrage gesendet. **Gespeicherten Zugang entfernen** löscht beides.

### Import

Importiere die JSON-Dateien aus dem Exportordner in AFKJ Guild Manager. Ist ein Export als partial markiert, prüfe ihn vor dem Import.
