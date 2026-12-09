# Fortschritt und Neustart

**[English → Progress and recovery](Progress-and-Recovery)**

## Aktivität

Der Bereich **Aktivität** zeigt den **AKTUELLEN SPIELMODUS** und seine Zähler, zum Beispiel **VERSUCHE**, **SIEGE**, **GECLEART**, **ABGEHOLT** oder **KÄUFE**. Bei Dura's Trials zählt es außerdem **SWEEPS**, bei Ausrüstung schmieden **TEILE GESCHMIEDET**. Nach dem Lauf steht dort der **LETZTE SPIELMODUS**.

## Statistiken

| Wert | Bedeutung |
| --- | --- |
| **LAUFZEIT** | Wie lange der aktuelle Lauf dauert, einschließlich des Wegs in den Spielmodus. |
| **ERFOLGSQUOTE** | Siege geteilt durch Kämpfe mit sicherem Ergebnis. |
| **Ø VERSUCHE / SIEG** | Wie viele Versuche ein Sieg im Schnitt braucht. |
| **Ø VERSUCHE / STAGE** | Versuche bis zur letzten geschafften Stufe, geteilt durch die geschafften Stufen. Versuche an einer noch offenen Stufe zählen nicht. |

Die Diagramme zeigen Siege und Stages über die Zeit und vergleichen die Spielmodi. Fahre mit der Maus über einen Punkt, um die Zahlen zu sehen.

Kämpfe mit unklarem Ergebnis zählen weder als Sieg noch als Niederlage.

Die Zähler beginnen bei jedem neuen Lauf bei null.

## Wartezeiten

ADBHelper misst, wie schnell dein Emulator Bildschirmfotos liefert, und passt seine Wartezeiten an. Der aktuelle Faktor steht zum Beispiel als **Wartezeiten ×1.0** da. Ein langsamer Emulator bekommt automatisch längere Wartezeiten. Du musst nichts einstellen.

## Wenn etwas schiefgeht

ADBHelper versucht, typische Probleme selbst zu lösen:

| Problem | Was ADBHelper tut |
| --- | --- |
| ADB-Verbindung weg | Verbindet neu und öffnet den aktuellen Spielmodus wieder. Nach drei Versuchen ohne Fortschritt hört es auf. |
| Nach 100 Sekunden kein Kampfergebnis | Öffnet den Spielmodus erneut, wenn noch Versuche übrig sind. |
| Spiel geschlossen oder hängt | Startet AFK Journey neu und macht mit der Aktion weiter. Höchstens drei Neustarts pro Aktion. |

Während der Wiederherstellung zeigt die Kachel **NEUSTART**.

Klappt es nicht, hält die Aktion mit einer Meldung an. In der Daily-Routine schlägt nur dieser Schritt fehl, und die Daily macht mit dem nächsten weiter (siehe [Routine einrichten](Routine-einrichten#während-des-laufs)). Siehe [Hilfe bei Problemen](Hilfe-bei-Problemen).
