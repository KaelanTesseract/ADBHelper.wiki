# Routine einrichten

**[English → Daily routine](Daily-Routine)**

Die Kachel **Daily** führt mit einem Klick eine Liste von Schritten von oben nach unten aus. Jeder Kampfschritt verwendet die Einstellungen seiner eigenen Aktionskachel.

## Routine zusammenstellen

1. Beende eine laufende Aktion. Die Routine lässt sich nur ändern, wenn nichts läuft.
2. Klicke auf das **Zahnrad** der Kachel **Daily**.
3. Wähle einen Reiter: **Belohnungen**, **Kämpfe**, **Helden** oder **Shop**. Jeder Reiter zeigt die **Verfügbaren Aktionen**.
4. Ziehe eine Aktion nach **In dieser Reihenfolge ausführen** oder klicke auf ihr **+** (**Ans Ende hinzufügen**).
5. Ändere die Reihenfolge per Ziehen oder mit **Hoch**, **Runter** und **Ans Ende**. **Entfernen** nimmt einen Schritt heraus.
6. Schließe das Fenster. Die Routine wird automatisch gespeichert.
7. Klicke auf der Kachel **Daily** auf **Starten**.

![Das Fenster Daily-Routine](images/daily-editor-de.png)

Eine neue Routine enthält **AFK-Belohnungen** und **Kostenlose Sanduhren**. Neue Aktionen aus Updates kommen nicht von selbst hinzu.

## Verfügbare Schritte

### Belohnungen

| Schritt | Was er macht |
| --- | --- |
| **AFK-Belohnungen** | Öffnet die AFK-Truhe zweimal. |
| **Kostenlose Sanduhren** | Holt bis zu drei kostenlose Sanduhren. |
| **Diamanten-Sanduhren** | Kauft Sanduhren mit Diamanten. Nur wenn du den Schritt hinzufügst. Siehe [Käufe](#käufe). |
| **AFK-Stufenbelohnungen** | Holt die Stufenbelohnungen ab. |
| **Season-Phase-Ranglistenbelohnungen** | Holt die Ranglistenbelohnungen der Season-Phase für District, Server und Guild ab. |
| **Freundesbelohnungen** | **Send & Receive** für Freundschaftspunkte. |
| **Postbelohnungen** | **Read All** im Postfach. |
| **Battle-Pass-Belohnungen** | **Quick Claim**, auch für den Noble Path. |
| **Daily-Questbelohnungen** | Holt die Belohnungen der täglichen Quests ab. |
| **Gildenquestbelohnungen** | **Quick Claim** für die Gildenquests. |

### Kämpfe

Alle Kampfaktionen aus [Aktionen](Aktionen) gibt es als Schritt: AFK Stages, Season Legend Trial, Union Campaign, Dura's Trials, Dream Realm, Arena, Supreme Arena.

### Helden

| Schritt | Was er macht |
| --- | --- |
| **Affinität sammeln** | Tippt jeden Helden zweimal an, um Affinität zu sammeln. |
| **Alle Helden aufwerten** | Wertet in der Resonating Hall auf, bis zu 30 Stufen pro Lauf. |
| **Neue Ausrüstung anlegen** | Nutzt **Quick Equip** für alle sechs Klassen. |

### Shop

| Schritt | Was er macht |
| --- | --- |
| **Emporium-Einkäufe** | Kauft Artikel im Rahmen deiner Budgets. |
| **Noble Tavern · Einzelrekrutierung** | Rekrutiert einmal in der Noble Tavern. |
| **Essenzen tauschen** | Tauscht Essenzen. Setze den Schritt hinter **Emporium-Einkäufe**, um Essenzen aus demselben Lauf zu tauschen. |

## Käufe

Zwei Schritte können Währung ausgeben. Ihre Grenzen stehen direkt am Schritt in **In dieser Reihenfolge ausführen**, sobald du ihn hinzugefügt hast.

**Diamanten-Sanduhren**

| Feld | Bedeutung |
| --- | --- |
| **Käufe pro Tag** | Wie viele Sanduhren pro Tag gekauft werden dürfen (1 bis 10). Voreinstellung: 1. |
| **Diamantenbudget pro Tag** | Wie viele Diamanten dafür pro Tag ausgegeben werden dürfen. Voreinstellung: 50. |

Heutige Käufe zählen zu beiden Grenzen. Setze **Kostenlose Sanduhren** davor, damit zuerst die kostenlosen genutzt werden.

**Emporium-Einkäufe**

| Feld | Bedeutung |
| --- | --- |
| **Invite Letter · Diamantenbudget** | Diamanten für Invite Letters. Ein Invite Letter für 210 Diamanten braucht ein Budget von mindestens 210. |
| **Pal-Coins · Affinität** | Pal-Coins für Affinitätsartikel. **Auch Affinitätsartikel zum Vollpreis** erlaubt auch Artikel ohne Rabatt. |
| **Traumfragmente · Essenzen** | Traumfragmente für Essenzen. |

![Budgets für Diamanten-Sanduhren und Emporium-Einkäufe](images/daily-shop-de.png)

Jedes Budget ist der Höchstbetrag dieser Währung pro Lauf. Ein Budget von **0** überspringt den Kauf.

Kann ADBHelper einen Preis nicht sicher erkennen, kauft es nichts. Manchmal fragt das Spiel **Confirm to use Diamonds?** oder **Use 💎x50 to get 120 minutes worth of AFK Rewards?**. ADBHelper bestätigt nur, wenn der angezeigte Betrag dem geplanten Preis entspricht. Bei jedem anderen Betrag bricht es ab und überspringt das Angebot.

## Während des Laufs

Die Kachel Daily zeigt zum Beispiel **Schritt 2/7 · Arena**. **Stop** beendet die ganze Routine, nicht nur den aktuellen Schritt.

Schlägt ein Schritt fehl, läuft die Daily weiter. ADBHelper schreibt den Fehler ins Log, geht zurück zum Hauptbildschirm des Spiels und macht mit dem nächsten Schritt weiter. Am Ende zählt es die fehlgeschlagenen Schritte auf. Ein Schritt nach einem unklaren Schritt (zum Beispiel **Collect Affinity** nach einem unklaren Zug in der **Noble Tavern**) läuft trotzdem; nur der unklare Schritt selbst gilt als fehlgeschlagen.

Ganz anhalten tut die Daily weiterhin, wenn du **Stop** drückst, wenn das Gerät nach den Wiederverbindungsversuchen nicht erreichbar bleibt oder wenn sich das Spiel nicht neu starten lässt.

Du kannst die Daily auch vom Handy aus starten und stoppen. Siehe [Fernsteuerung](Fernsteuerung).

## Eigene Routinen

Neben der Daily kannst du eigene Routinen anlegen, zum Beispiel eine kurze für den Abend. Sie stehen in der Kachel **Meine Routinen** auf dem Dashboard.

1. Klicke auf **Neue Routine**. Sie heißt zuerst **Routine 1**.
2. Gib im Fenster **Eigene Routine** einen **Namen** ein und füge Schritte aus **Belohnungen**, **Helden** und **Shop** hinzu, genau wie bei der Daily. Jeden Schritt gibt es nur einmal.
3. Schließe das Fenster. Die Routine wird automatisch gespeichert.
4. Klicke neben der Routine auf **Starten**.

![Das Fenster Eigene Routine](images/custom-routine-de.png)

- Kämpfe können nicht Teil einer eigenen Routine sein; sie bleiben in der Daily-Routine.
- **Diamanten-Sanduhren** und **Emporium-Einkäufe** haben in jeder Routine ihr eigenes Budget.
- Du kannst bis zu 10 Routinen anlegen. Das **Zahnrad** neben einer Routine öffnet sie wieder; **Routine löschen** entfernt sie nach einer Rückfrage.
- Während eine eigene Routine läuft, zeigt die Kachel ihren Namen und den Schritt, zum Beispiel **Abend · Schritt 2/4**.
- Mit eingeschalteter [Fernsteuerung](Fernsteuerung) kannst du eigene Routinen auch vom Handy aus starten, ändern und anlegen.
