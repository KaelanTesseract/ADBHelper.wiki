# Fernsteuerung

**[English → Remote control](Remote-Control)**

Mit der Fernsteuerung startest, stoppst und beobachtest du ADBHelper von deinem Handy aus, egal wo du bist. ADBHelper läuft weiter auf deinem PC; das Handy schickt nur die Befehle.

Die Fernsteuerung ist **von Haus aus aus**. Solange sie aus ist, baut ADBHelper dafür keine Verbindung auf. Sie geht nur unter Windows, weil der Code in der Windows-Anmeldeinformationsverwaltung liegt.

## Handy koppeln

1. Öffne in ADBHelper **Einstellungen → Fernsteuerung**.
2. Setze den Haken bei **ADBHelper vom Handy aus steuern**. ADBHelper erzeugt einen Code für diesen PC. In der Statuszeile steht dann **Noch kein Handy verbunden.**
3. Klicke auf **QR-Code anzeigen** und scanne ihn mit der Kamera deines Handys. Oder klicke auf **Link kopieren** (ADBHelper bestätigt mit **Link kopiert.**) und öffne den Link auf dem Handy.
4. Setze auf dem Handy ein Lesezeichen oder lege die Seite auf den Startbildschirm, damit du sie später wieder öffnen kannst.

Du brauchst kein Konto und kein Passwort. Jede Installation erzeugt ihren eigenen Code. Schaltest du die Fernsteuerung aus und wieder ein, bleibt der Code gleich und dein Handy funktioniert weiter.

Solange die Fernsteuerung an ist, steht in der Titelleiste **Fernsteuerung an**, und unter **Einstellungen → Fernsteuerung** siehst du, wann dein Handy zuletzt da war.

## Was das Handy kann

Die Seite auf dem Handy zeigt:

- ob der Emulator verbunden ist,
- die laufende Aktion und bei welchem Daily-Schritt sie ist,
- denselben Bereich **Aktivität** wie am PC,
- das **Letzte Daily-Ergebnis**, jeder Schritt mit **OK** oder **Fehler**.

Vom Handy aus startest du **Daily**, **AFK Stages**, **Season Legend Trial**, **Union Campaign**, **Dura's Trials**, **Arena**, **Supreme Arena** und **Dream Realm**, und mit **Stopp** hältst du die laufende Aktion an. Unter **Meine Routinen** startest du deine [eigenen Routinen](Routine-einrichten#eigene-routinen).

### Einstellungen auf dem Handy

Die Ansicht **Einstellungen** auf dem Handy zeigt die Einstellungen der Aktionen oben, die Daily-Routine und deine eigenen Routinen. Dort kannst du sie ändern, mit **Neu** eine Routine anlegen oder eine löschen.

- Der PC übernimmt eine Änderung nur, wenn gerade nichts läuft. Während eines Laufs zeigt das Handy **Beende den aktuellen Lauf, um die Einstellungen zu bearbeiten.**
- Der PC prüft jeden Wert gegen dieselben Grenzen wie seine eigenen Einstellungen.
- Das Log am PC hält fest, welche Einstellungen von welchem Handy geändert wurden.

**Nur am PC:** Helden-Scan, Guild-Manager-Scan, Angeln, Ausrüstung schmieden, die allgemeinen Einstellungen (Sprache, Gerät, Fernsteuerung), die Geräteverbindung und Updates.

Die Knöpfe auf dem Handy werden frei, sobald ADBHelper antwortet. Nach einem Tipp steht dort **Gesendet, warte auf Bestätigung…** und dann **Bestätigt.** Läuft schon eine andere Aktion, zeigt das Handy **Es läuft bereits eine andere Aktion.**

## Link geheim halten

Der Link und der QR-Code enthalten den Schlüssel zu deinem PC. Wer sie hat, kann ADBHelper starten und stoppen.

- Gib den Link nicht weiter und teile keine Bildschirmfotos vom QR-Code.
- Die Lesezeichen-Synchronisierung (zum Beispiel in Chrome oder iCloud) kopiert den Link auch auf deine anderen Geräte. Synchronisiere ihn nicht in Browser, die andere mitbenutzen.
- Geht ein Handy verloren oder wurde der Link geteilt, klicke auf **Neuen Code erzeugen** und bestätige. Alle gekoppelten Handys werden getrennt und müssen den neuen QR-Code scannen.
- **Diesen PC vergessen** auf der Handy-Seite löscht den Schlüssel aus dem Browser dieses Handys.

## Datenschutz

- Die Nachrichten laufen über ein kleines Relay auf dennis-guse.de und sind **Ende-zu-Ende verschlüsselt**. Der Schlüssel entsteht auf deinem PC und wird nie an den Server geschickt. Das Relay kann deshalb nichts lesen.
- ADBHelper öffnet keinen Port auf deinem PC und nimmt nur die oben genannten Befehle an.
- Das Relay hebt eine Nachricht höchstens 5 Minuten auf und speichert keine IP-Adressen. Die Handy-Seite setzt keine Cookies.
- Einzelheiten stehen in der Datenschutzerklärung auf dennis-guse.de und in [relay/PRIVACY.de.md](https://github.com/KaelanTesseract/ADBHelper/blob/main/relay/PRIVACY.de.md).

## Wenn etwas nicht geht

| Meldung | Was du tun kannst |
| --- | --- |
| *Keine Antwort von ADBHelper …* (auf dem Handy) | Prüfe, ob ADBHelper auf dem PC läuft und die Fernsteuerung an ist. Hast du einen neuen Code erzeugt, scanne den neuen QR-Code. |
| *Relay nicht erreichbar, neuer Versuch …* | Die Internetverbindung von PC oder Handy ist weg, oder das Relay ist ausgelastet. ADBHelper und die Seite versuchen es von selbst erneut. |
| *Dieser Link ist beschädigt.* (auf dem Handy) | Kopiere den Link in ADBHelper erneut oder scanne den QR-Code noch einmal. |
| *Bitte aktualisiere ADBHelper.* (auf dem Handy) | Die Seite ist neuer als dein ADBHelper. Installiere das neueste Update. |
| *Bitte lade die Seite neu.* (auf dem Handy) | Dein ADBHelper ist neuer als die Seite. Lade die Seite neu. |
| Leere Knöpfe auf dem Handy nach einem Update | Lade die Seite neu. Seit 0.8.3 lädt die Seite ihre neuen Dateien von selbst. |
| *Die Fernsteuerung wurde unerwartet beendet.* | Setze den Haken unter **Einstellungen → Fernsteuerung** wieder. |
