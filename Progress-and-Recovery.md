# Progress and recovery

**[Deutsch → Fortschritt und Neustart](Fortschritt-und-Neustart)**

## Activity

The **Activity** area shows the **CURRENT GAME MODE** and its counters, for example **ATTEMPTS**, **WINS**, **CLEARED**, **COLLECTED** or **PURCHASES**. Dura's Trials also counts **SWEEPS**, Forge Equipment counts **ITEMS FORGED**. After the run it shows the **LAST GAME MODE**.

## Statistics

| Value | Meaning |
| --- | --- |
| **ELAPSED TIME** | How long the current run takes, including the way into the game mode. |
| **SUCCESS RATE** | Wins divided by battles with a confirmed result. |
| **AVG. ATTEMPTS / WIN** | How many tries one win takes on average. |
| **AVG. ATTEMPTS / STAGE** | Attempts up to the last clear, divided by cleared stages. Tries on a stage that is not cleared yet do not count. |

The charts show wins and stages over time and compare the game modes. Move the mouse over a point to see the numbers.

Battles with an unclear result count neither as a win nor as a loss.

Counters start from zero with each new run.

## Wait times

ADBHelper measures how fast your emulator delivers screenshots and adjusts its wait times. The current factor is shown as **Wait times ×1.0**, for example. A slow emulator gets longer waits automatically. There is nothing to set.

## When something goes wrong

ADBHelper tries to fix common problems by itself:

| Problem | What ADBHelper does |
| --- | --- |
| ADB connection lost | Reconnects and opens the current game mode again. After three tries without progress it stops. |
| No battle result after 100 seconds | Opens the game mode again, if attempts are left. |
| Game closed or stuck | Restarts AFK Journey and continues the action. At most three restarts per action. |

While it recovers, the card shows **RECOVERING**.

If it cannot recover, the action stops with a message. In the Daily routine, only that step fails and the Daily continues with the next one (see [Daily routine](Daily-Routine#during-the-run)). See [Troubleshooting](Troubleshooting).
