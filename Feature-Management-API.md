# Feature Management API

This guide details the usage of the feature management functions provided by the Daggerheart Adversary Manager. These tools allow GMs to tag items for automation and bulk import content from compendiums.

---

## `AM.UpdateFeatures()`

This function opens the **Feature Flag Updater** interface. It is used to manually assign metadata (Tier, Adversary Type, and Tags) to existing Item documents in the World. This metadata is required for the Live Manager to recognize the item as a valid suggestion during scaling.

### Usage

1.  **Execute the Command:**
    Run the function via a macro or the developer console:
    ```js
    AM.UpdateFeatures();
    ```

2.  **Drag and Drop:**
    * Locate a Feature (Item) in your Items Directory or on an Actor.
    * Drag the item and drop it into the designated "Drop Feature Here" zone within the window.
    * The system will load the item's current data. If the item already has flags, the form fields will auto-populate with existing values.

3.  **Configure Flags:**
    * **Target Tier:** Select the Tier (1-4) associated with this version of the feature.
    * **Adversary Type:** Select the archetype (e.g., Bruiser, Skulk, Leader) that typically uses this feature. This determines which filter category the feature appears under in the Live Manager.
    * **Custom Tag:** Enter a text tag (e.g., "Homebrew", "Core", "MyCampaign"). This tag is displayed in the UI to identify the source.

4.  **Apply Changes:**
    Click the **Update Feature Flags** button. The system updates the item's `flags.importedFrom` data structure.

---

## `AM.ImportFeatures()`

This function performs a bulk import operation. It scans a specified Actor Compendium, extracts all features (Actions, Reactions, Passives) from the adversaries within, and organizes them into folders in the World's Item Directory.

### Parameters

```js
AM.ImportFeatures(compendiumId, rootFolderName, customTag);
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `compendiumId` | String | The collection ID of the source compendium (e.g., `"daggerheart.adversaries"`). |
| `rootFolderName` | String | The name of the top-level folder to create or use in the Items Directory. |
| `customTag` | String | A string tag applied to the `customTag` flag of every imported item. |

### Usage Example

To import features from the core system compendium into a folder named "Core Features":

```js
AM.ImportFeatures("daggerheart.adversaries", "Core Features", "Core Rulebook");
```

### Import Logic

1.  **Folder Structure:**
    The function automatically creates a folder hierarchy:
    * `rootFolderName`
        * `Adversary Type` (e.g., Bruiser, Skulk)
            * `Feature Category` (Action, Reaction, Passive)

2.  **Duplicate Handling:**
    * The system checks if an item with the same **Name** and **Type** already exists in the destination folder.
    * If a duplicate exists, it is **skipped** to prevent clutter.
    * **Exceptions:** Specific items hardcoded in the module (e.g., "Scapegoat", "Trample") are always imported, regardless of duplicates, to ensure unique instances for modification.

3.  **Metadata Tagging:**
    Every imported item is automatically flagged with:
    * **Source Adversary:** The name of the actor it came from.
    * **Tier:** The tier of the source adversary.
    * **Type:** The adversary type (Bruiser, etc.).
    * **Compendium Origin:** The ID of the source compendium.
