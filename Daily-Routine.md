# Daily routine

**[Deutsch → Routine einrichten](Routine-einrichten)**

The **Daily** card runs a list of steps from top to bottom with one click. Each battle step uses the settings from its own action card.

## Set up the routine

1. Stop any running action. The routine can only be changed while nothing runs.
2. Click the **gear button** on the **Daily** card.
3. Pick a tab: **Rewards**, **Battles**, **Heroes**, or **Shop**. Each tab shows the **Available actions**.
4. Drag an action into **Run in this order**, or click its **+** button (**Add to end**).
5. Change the order by dragging, or with **Up**, **Down** and **To end**. **Remove** takes a step out.
6. Close the window. The routine is saved automatically.
7. Click **Start** on the **Daily** card.

![The Daily routine window](images/daily-editor-en.png)

A new routine contains **AFK rewards** and **Free hourglasses**. New actions from updates are not added by themselves.

## Available steps

### Rewards

| Step | What it does |
| --- | --- |
| **AFK rewards** | Opens the AFK chest twice. |
| **Free hourglasses** | Takes up to three free hourglasses. |
| **Diamond hourglasses** | Buys hourglasses with diamonds. Off until you add it. See [Daily purchases](#daily-purchases). |
| **AFK stage rewards** | Collects stage rewards. |
| **Season Phase Ranking rewards** | Collects the Season phase ranking rewards for District, Server and Guild. |
| **Friend rewards** | **Send & Receive** for friendship points. |
| **Mail rewards** | **Read All** in the mailbox. |
| **Battle Pass rewards** | **Quick Claim**, including Noble Path. |
| **Daily Quest rewards** | Collects the daily quest rewards. |
| **Guild Quest rewards** | **Quick Claim** for guild quests. |

### Battles

All battle actions from [Actions](Actions) can be steps: AFK Stages, Season Legend Trial, Union Campaign, Dura's Trials, Dream Realm, Arena, Supreme Arena.

### Heroes

| Step | What it does |
| --- | --- |
| **Collect Affinity** | Taps every hero twice to collect affinity. |
| **Level Up All Heroes** | Levels up in the Resonating Hall, up to 30 levels per run. |
| **Equip New Equipment** | Uses **Quick Equip** for all six classes. |

### Shop

| Step | What it does |
| --- | --- |
| **Emporium purchases** | Buys items within your budgets. |
| **Noble Tavern · Single Pull** | Does one single recruit in the Noble Tavern. |
| **Essence Swap** | Swaps essences. Put it after **Emporium purchases** to swap essences bought in the same run. |

## Daily purchases

Two steps can spend currency. Their limits appear right on the step in **Run in this order** once you have added it.

**Diamond hourglasses**

| Field | Meaning |
| --- | --- |
| **Daily purchases** | How many hourglasses may be bought per day (1 to 10). Default: 1. |
| **Daily diamond budget** | How many diamonds may be spent on them per day. Default: 50. |

Purchases made earlier today count toward both limits. Put **Free hourglasses** before this step, so the free ones are used first.

**Emporium purchases**

| Field | Meaning |
| --- | --- |
| **Invite Letter · Diamond budget** | Diamonds for Invite Letters. A 210-diamond Invite Letter needs a budget of at least 210. |
| **Pal-Coins · Affinity** | Pal-Coins for affinity items. **Include full-price affinity items** also allows items without a discount. |
| **Dream Fragments · Essences** | Dream Fragments for essences. |

![Budgets for Diamond hourglasses and Emporium purchases](images/daily-shop-en.png)

Each budget is the most that currency may cost per run. A budget of **0** skips that purchase.

If ADBHelper cannot confirm a price, it buys nothing. Sometimes the game asks **Confirm to use Diamonds?** or **Use 💎x50 to get 120 minutes worth of AFK Rewards?**. ADBHelper confirms only when the amount shown is the price it planned to pay. Any other amount is cancelled and the offer is skipped.

## During the run

The Daily card shows **Step 2/7 · Arena** and so on. **Stop** ends the whole routine, not only the current step.

If a step fails, the Daily does not stop. ADBHelper writes the error to the log, goes back to the game's main screen and continues with the next step. At the end it lists the steps that failed. A step that depends on an unclear step before it (for example **Collect Affinity** after an unclear **Noble Tavern** pull) still runs; only the unclear step itself is marked as failed.

The Daily still stops completely when you press **Stop**, when the device cannot be reached again after the reconnect attempts, or when the game cannot be restarted.

You can also start and stop the Daily from your phone. See [Remote control](Remote-Control).

## Custom routines

Besides Daily you can build your own routines, for example a short one for the evening. They live in the **My routines** card on the dashboard.

1. Click **New routine**. The routine is called **Routine 1** at first.
2. In the **Custom routine** window, enter a **Name** and add steps from **Rewards**, **Heroes** and **Shop**, just like in the Daily routine. Each step can be added only once.
3. Close the window. The routine is saved automatically.
4. Click **Start** next to the routine.

![The Custom routine window](images/custom-routine-en.png)

- Battles cannot be part of a custom routine; they stay in the Daily.
- **Diamond hourglasses** and **Emporium purchases** have their own budgets in each routine.
- You can keep up to 10 routines. The **gear** next to a routine opens it again; **Delete routine** removes it after a question.
- While a custom routine runs, the card shows its name and the step, for example **Evening · step 2/4**.
- With [remote control](Remote-Control) on, you can start, change and create custom routines from your phone.
