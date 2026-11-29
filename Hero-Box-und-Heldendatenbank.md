# Hero Box und Heldendatenbank

**[English → Hero Box and hero database](Hero-Box-and-Hero-Database)**

Der Reiter **Hero Box** neben **Dashboard** zeigt alle deine Helden mit Porträt, Aufstieg (links), Name und EX-Waffen-Stufe (rechts). Daraus kannst du ein Bild für Discord machen.

![Der Reiter Hero Box](images/hero-box-de.png)

## Hero Box füllen

1. Öffne in AFK Journey die **Resonating Hall** und stelle dort den Fraktionsfilter auf **Alle**. Der Scan sieht nur die Helden, die die Halle zeigt.
2. Öffne in ADBHelper den Reiter **Hero Box**.
3. Klicke auf **Aufstieg und EX-Waffe scannen**.
4. ADBHelper geht deine Helden durch und liest beide Werte. Lass den Emulator in Ruhe, bis es fertig ist.

Aufstiege stehen als L+, M+, S, S+ und P1 bis P4 da.

Mit **Fraktion** und **Klasse** filterst du die Liste. Oben steht, wie viele Helden du hast, zum Beispiel „98 von 120 Helden im Besitz“.

## Nicht erkannte Helden

ADBHelper erkennt jeden Helden am Beinamen über dem Namen, zum Beispiel „Misty Scorpion“. Es rät nie. Ist es sich nicht sicher, steht der Held mit Bild unter **Nicht erkannt**.

1. Wähle den Helden unter **Held auswählen** und klicke auf **Zuordnen**.
2. Steht der Held noch in keiner Liste, tippe seinen Namen ein und klicke auf **Als neuen Helden anlegen**.

Spätere Scans erkennen diesen Helden dann von selbst.

## Bild für Discord erstellen

1. Trage unter **Name auf dem Bild** deinen Namen ein, zum Beispiel deinen Spielnamen. Er bleibt für das nächste Mal gespeichert.
2. Klicke auf **Bild erstellen**.
3. Füge es in Discord mit **Strg+V** ein.

Das Bild hat pro Fraktion einen Bereich mit Symbol und einer Zählung pro Aufstieg. Innerhalb einer Fraktion stehen die Helden nach Aufstieg sortiert, der höchste zuerst. Es wird außerdem als `hero-box.png` in `%APPDATA%\ADBHelper` gespeichert.

## Heldendatenbank

**Einstellungen → Heldendatenbank → Heldendatenbank scannen** liest die aktuellen Werte aller eigenen Helden in `%APPDATA%\ADBHelper\heroes.json`. Alle anderen Helden des Spiels stehen dort mit ihren Grunddaten. Ein voller Scan dauert eine Weile.

- **Nur Helden ohne Daten oder älter als … Tage** lässt kürzlich gescannte Helden aus.
- **Stopp** beendet den Scan. Alles bis dahin Gelesene bleibt gespeichert.
- **Ordner öffnen** zeigt die Datei.

Die Fertigkeiten mit jeder Stufe kommen mit dem Bilderpaket (Daten von gacha.gg).

## Bilder

Porträts und Symbole kommen mit ADBHelper: Der Installer bringt sie mit, und jedes Update bringt das passende signierte Bilderpaket. Fehlen Bilder, klicke in der Hero Box auf **Bilder laden**. Das lädt die signierten Bilder deiner ADBHelper-Version aus ihrem GitHub-Release.
