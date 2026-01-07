# How to Import Features from an Adversary Compendium

Follow these steps to import features into your world using the Adversary Manager (AM) script.

---

### 1. Identify the Compendium Key
1. Press **F12** to open the developer console.
2. Type `game.packs;` and press **Enter**.
3. A list of all available compendiums in the world will appear.
4. Find the compendium you want to import from and copy its **"key"** (e.g., `"daggerheart.adversaries"`).

### 2. Create the Macro
Create a new **Script Macro** and paste the following function:

```javascript
AM.ImportFeatures(compendiumId, rootFolderName, customTag);
```

### 3. Configure the Parameters
Replace the placeholders in the code with your specific information:

* **`compendiumId`**: The **key** you copied in Step 1 (must be in quotes).
* **`rootFolderName`**: The name of the folder where the imported features will be stored in your world.
* **`customTag`**: A tag that will be displayed when you open the Manager.

**Example:**
```javascript
AM.ImportFeatures("daggerheart.adversaries", "My Features Folder", "My Features");
```

### 4. Execute and Results
1. **Run the macro.**
2. Once the process is complete, a new folder will be created in your world containing all the imported features, organized and ready for use.