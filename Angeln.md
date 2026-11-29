# Angeln (Vorschau)

**[English → Fishing](Fishing)**

**Angeln** befischt jede Stelle, die noch Versuche hat, auf allen freigeschalteten Karten. Du kannst es irgendwo in der Spielwelt starten, auch in deinem Homestead.

> **Angeln ist noch eine Vorschau.** ADBHelper fragt vor dem Start nach. Behalte den Emulator im Blick und drücke **Stop**, wenn etwas falsch aussieht.

## So geht's

1. Stell dich irgendwo in die Spielwelt oder in dein Homestead. Vom Homestead aus tippt ADBHelper zuerst auf **World** und wartet, bis die Welt geladen ist.
2. Klicke auf der Kachel **Angeln** auf **Starten**.
3. ADBHelper zeigt den Hinweis. Klicke auf **Trotzdem starten** oder **Abbrechen**.
4. Der Zähler **GEFANGEN** steigt. Die Aktion endet von selbst, wenn keine Stelle mehr Versuche hat.

## Was passiert

1. **Karten absuchen.** ADBHelper öffnet die Weltkarte und geht jeden freigeschalteten Reiter der Kartenleiste durch. Gesperrte Karten werden übersprungen. Es zoomt heraus und sucht Ansicht für Ansicht nach Angelstellen.
2. **Zu jeder Stelle laufen.** Es öffnet eine Stelle und lässt deine Figur hinlaufen. Öffnet das Spiel beim Ankommen das Angeln, übernimmt ADBHelper sofort.
3. **Angeln.** Es wirft aus, tippt beim Anbiss, wenn der Zeiger die **Mitte** des Zeitbalkens erreicht (die beste Chance auf größere Fische), und hält die Leine beim Ziehen.
4. **Von selbst aufhören**, wenn keine Stelle mehr Versuche hat.

Stehst du beim Start schon an einer Stelle oder ist der Angelbildschirm offen, kommt diese Stelle zuerst dran.

## Gut zu wissen

- Jede Stelle wird mit voller Geschwindigkeit befischt, etwa 20 Bilder pro Sekunde.
- Beißt lange nichts, verlässt ADBHelper die Stelle und geht zur nächsten.
- Ist eine Stelle nicht erreichbar, wird der Rest dieser Karte in diesem Lauf übersprungen. Die Schlussmeldung sagt dann, dass Stellen oder Karten übersprungen wurden.
- ADBHelper beobachtet den Bildschirm über einen Live-Stream, um schnell zu reagieren. Startet der Stream nicht, angelt es mit langsameren Screenshots weiter.
- Der Emulator muss im Hochformat 9:16 laufen.
