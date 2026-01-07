# Daggerheart Adversary Manager

A Foundry VTT module designed to manage, scale, and customize adversaries for the Daggerheart system. It provides tools for real-time stat previewing, batch updates, and feature management based on tier benchmarks.

## Core Features

### Live Adversary Manager
The Live Manager interface allows for real-time previewing and modification of adversary statistics before applying them to a token or actor.

* **Tier Scaling:** Automatically calculates stats (HP, Stress, Difficulty, Attack Modifiers, Damage Thresholds) for Tiers 1 through 4 based on adversary type (e.g., Bruiser, Skulk, Leader).
* **Damage Calculation:** Scales damage formulas and dice based on target tiers. Supports standard attacks and halved damage calculations.
* **Adversary Types:** Supports specific scaling logic for various types including Standard, Minion, Horde, Solo, and others.
* **Experience Management:** Automatically suggests and scales experiences based on the adversary type and tier.
* **Feature Suggestions:** Suggests relevant features from compendiums when scaling up tiers.

### Feature Management

#### Feature Flag Updater
A drag-and-drop utility to manually configure feature flags for the scaling system.
* **Usage:** Drag an item from the sidebar or world into the drop zone.
* **Configuration:** Sets the Target Tier, Adversary Type (e.g., Bruiser, Support), and Custom Tags (e.g., Homebrew).
* **Flags:** Updates the `importedFrom` flag structure on the item to ensure correct sorting and scaling during automated updates.

#### Minion and Horde Logic
The system implements specific handling for "Minion (X)" and "Horde (X)" features:
* **Minions:** Automatically updates the numerical value in the name and description based on the Tier benchmark.
* **Hordes:** Updates damage values and description placeholders dynamically.
* **Template Fallback:** Utilizes a custom compendium structure to locate clean templates for these features if the original item is modified.

### Batch Updates
Allows the GM to select multiple tokens and apply a target Tier to all of them simultaneously. The system processes each actor individually according to its type and current stats.

## API Reference

The module exposes the `AM` (Adversary Manager) object globally for macro usage and integration.

### `AM.Manage()`
Scans selected tokens. If tokens are selected, opens the Manager for those actors. If a single token is selected, opens the Live Manager for that specific actor.

### `AM.LiveManager()`
Directly opens the Live Manager interface window.

### `AM.UpdateFeatures()`
Opens the Feature Flag Updater tool. This interface accepts item drops to tag them with metadata (Tier, Type, Custom Tag) required for the module's automation features.

### `AM.ImportFeatures(compendiumId, rootFolderName, customTag)`
Imports features from a specified compendium into the world's Item directory, organizing them into folders by Adversary Type and Feature Type (Action/Reaction/Passive).

* **compendiumId** (String): The key of the source compendium (e.g., `"daggerheart.adversaries"`).
* **rootFolderName** (String): The name of the folder to create in the Items directory.
* **customTag** (String): A tag to apply to the imported items (e.g., `"Core"`).

### `AM.EncounterBuilder()`
Opens the Encounter Builder interface for constructing groups of adversaries.

### `AM.CompendiumStats()`
Opens a statistical analysis tool for the adversary compendiums.

### `AM.DiceProbability()`
Opens the Dice Probability calculator.

## Configuration

The module settings allow for customization of automation behaviors:
* **Auto-Update Experiences:** Toggles the automatic scaling of experience values.
* **Auto-Add Features:** Toggles the suggestion of new features upon Tier increase.
* **Compendium Sources:** Defines which compendiums are queried for adversaries and features.
* **Import Folders:** Specifies default folder names for imports.

## Technical Details
* **API Version:** V13
* **Framework:** ApplicationV2
* **Dependencies:** Requires the Daggerheart system for Foundry VTT.
