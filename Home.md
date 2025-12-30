# 📖 User Guide: Adversary Manager

Welcome to the **Adversary Manager** wiki! This guide covers the two main tools for managing adversaries in Daggerheart: the **Live Manager** (for scaling existing actors) and the **Encounter Builder** (for creating balanced fights from scratch).

---

## 💀 Live Manager (Adversary Scaling)

The Live Manager is designed to instantly scale any adversary token or actor to a different Tier while strictly adhering to the system's mathematical benchmarks.

### 1. Accessing the Manager
* **Single Token:** Select a token on the canvas. The tool will automatically focus on that actor.
* **Multiple Tokens:** Select multiple tokens to open the "Batch Manager" view.
* **Menu Button:** Click **"Manage Adversaries"** in the Daggerheart System Menu (left sidebar).

### 2. The Interface
When a single actor is selected, you see the **Live Preview** dashboard:

* **Left Column (Current):** Shows the actor's current stats (HP, Stress, Difficulty, Damage, etc.).
* **Right Column (Preview):** Shows what the actor *will* look like at the target Tier.
* **Tier Tabs:** Click **Tier 1, 2, 3, or 4** at the top to instantly recalculate stats based on Daggerheart benchmarks for that adversary type (e.g., Bruiser, Skulk).

### 3. Customizing & Overrides
You aren't stuck with the automatic values!
* **Manual Edits:** In the Preview column, type directly into the input boxes (HP, Difficulty, etc.) to override the calculated value.
* **Feature Renaming:** If a feature name changes (e.g., "Minion (3)" becomes "Minion (5)"), you can edit the text directly.
* **Damage Selection:** If an adversary type has multiple damage options (e.g., a standard sword vs. a 2-handed club), use the dropdowns or text inputs to select the preferred damage formula.

### 4. Applying Changes
* Click the **"Apply Tier X"** button at the bottom.
* The actor (or token) will be instantly updated. A chat message will be sent to the GM (if enabled in settings) logging the changes.

---

## ⚔️ Encounter Builder

The Encounter Builder helps you design balanced combat encounters using a "shopping cart" style interface with automatic **Budget Point (BP)** calculations.

### 1. Library & Search (Left Column)
* **Search Bar:** Filter adversaries by name.
* **Filters:** Use the dropdowns to filter by **Source** (World vs. Compendium), **Type** (Solo, Leader, etc.), and **Tier**.
* **Add Unit:** Click the **Square Plus (+)** button on any row to add that unit to your encounter list.
* **Edit Unit:** Click the **Slider Icon** to open that specific adversary in the Live Manager for quick tweaks before adding.

### 2. Building the Encounter (Right Column)
* **Party Configuration:** Set the number of **PCs** and the **Party Tier**. This sets the "Budget Limit".
* **Budget Points (BP):**
    * **Budget Limit:** The maximum points you should spend for a standard fight.
    * **Current Cost:** The total cost of all units added.
    * **Difficulty Meter:** A dynamic skull icon and text label (e.g., *Balanced*, *Deadly*) update in real-time based on the difference between Cost and Limit.

### 3. Modifiers
You can toggle special modifiers that affect the Budget Limit:
* **Easier/Harder:** Manually adjust the difficulty target.
* **Damage Boost:** Click the **Fire Icon** on any unit in your list to give them a damage boost (+1d4/d6/etc based on tier). This *lowers* the budget limit (making the fight "cheaper" math-wise because the monsters hit harder).

### 4. Deploying the Encounter
Once your list is ready, you have two options at the bottom:

1.  **Create Encounter (Folder Icon):**
    * Creates a folder in the Actor Directory (e.g., `My Encounters / [Date] BP12/T2`).
    * Copies all selected adversaries into that folder. Best for prepping future sessions.

2.  **Place on Scene (Token Icon):**
    * Automatically creates the folder/actors (as above).
    * **Immediately places tokens** for all adversaries onto the current scene.
    * Tokens are placed **Invisible (Hidden)** by default so you can arrange them before revealing.
