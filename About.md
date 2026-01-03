# Daggerheart Adversary Toolkit for Foundry VTT

Streamline your GM prep with dynamic scaling and smarter encounter building.

## ⚔️ From the Trenches
I started building a Daggerheart adventure and hit a wall: I needed a "Bladed Guard" at Tier 2, but manual conversion was a slog. I realized I needed three things to keep the game flowing:
1. **Instant Tier Swapping:** Scale enemies up or down on the fly.
2. **Custom Creation:** A fast pipeline for homebrew adversaries.
3. **Benchmark Access:** Quick reference to official stats.

## 🛠️ Under the Hood
Initially, I used custom AI to balance homebrew against official material. However, I discovered that community-driven data tables (links below) were faster and more reliable.

This module is built on those tables to perform rapid Tier conversions with minor adjustments. I am also exploring a "Strict Mode" that adheres 100% to official adversary benchmarks as a toggleable option.

---

## 👹 Adversary Manager

### Core Values
Basic stats use the benchmark tables for instant, balanced Tier swapping.

### Suggested Features
When you change an adversary's Tier, the module suggests a list of **generic, utility-based features** (excluding raw damage output). These are designed to be universally compatible, ensuring the enemy remains functional regardless of its specific archetype.

### Experiences
Experience amounts and modifiers serve as the narrative backbone of an NPC. I analyzed the official roster to create a scaling rule that adjusts these values naturally as Tiers increase.

### ⚠️ A Note on Special Features
Scaling damage-specific features (e.g., "Deal 1d10 damage") is tricky. Currently, I am experimenting with doubling the die count and stepping up the die type (e.g., d6 → d8), but this is still a work in progress.

---

## ⚖️ Smart Encounter Builder

Battle Points (BP) are useful, but they don't tell the whole story. This builder calculates a **"Real Difficulty"** rating by analyzing mechanical synergies and action economy.

### The Math of War
Base difficulty is determined by the gap between your BP Limit and your Current Cost:

* **Very Easy:** 5+ points under budget.
* **Easy:** 2 to 4 points under budget.
* **Balanced:** Within 1 point of the budget.
* **Challenging:** 2 to 3 points over budget.
* **Hard:** 4 to 5 points over budget.
* **Deadly:** 6 or more points over budget.

*Note: Estimates are currently unavailable if the Party Tier differs from the Adversary Tier.*

### Dynamic Modifiers
The script adjusts the estimated difficulty level based on tactical factors:

* **+1 Difficulty Level:** If enemies possess both *(Momentum OR Terrifying)* **AND** *Relentless*.
* **+1 Difficulty Level:** If enemies can *Summon* reinforcements **AND** place allies in the *Spotlight*.
* **-1 Difficulty Level:** If the GM Fear usage plan is low (0-1 Fear).
* **+1 Difficulty Level:** If the GM Fear usage plan is high (4-8 or 6-12 Fear).

---

## 🔗 Credits & Resources
Built using data from these excellent community resources:
* [Adversary Benchmarks by Callmepartario](https://callmepartario.github.io/og-dhsrd/#adversary-benchmarks)
* [Daggerheart Balancing Docs](https://docs.google.com/document/d/12g-obIkdGJ_iLL19bS0oKPDDvPbPI9pWUiFqGw8ED88/edit?tab=t.0#heading=h.mdjo15f06zjv)
