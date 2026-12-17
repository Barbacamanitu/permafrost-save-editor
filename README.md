# Permafrost Save Repair & Editor (`.pfs`)

A free, 100% client-side browser tool for inspecting and repairing broken savegames (`.pfs`) from the survival game **Permafrost**.

**Live Web App:** https://barbacamanitu.github.io/permafrost-save-editor/

> Everything runs locally inside your browser — your save file is **never** uploaded anywhere. You can also download `index.html` from this repository and open it offline anytime.

---

## Features

- **Quests & Objectives (`@AllQuests` / `@ActiveQuests`)**
  - Preloaded with full English titles, step descriptions, objective checkboxes, and state graphs for all **92 Early Access quests**.
  - **Graph-aware "Rewind to this step":** Roll any quest back to an earlier step — automatically trims later visited states, resets only downstream objective counters (keeping earlier steps intact), and re-tracks the quest's `QuestID` on your HUD.
  - Toggle individual objective checkboxes (`✓`) or edit progress counters (`current / required`), or remove a quest completely so an NPC/trigger re-offers it fresh.
  - Highlights `Retroactive` objectives (which check `@TaskList` on load) and links directly to matching flags/rewards.
- **Stuck Reward Box Fixer (`#QuestRewards`)**
  - Fixes NPC reward containers (such as Sean's supplies for Anna, Skinwalker's Tailoring Bench crate, or Robyn's village crate) that appear empty or unlootable after a quest bug.
  - One-click **Unclaim Reward** or **Clear Entire Pool** automatically clears both `#QuestRewards` and the paired `item_collectreward_*` entry in `@TaskList`.
- **Task & Dialogue Flag Cleaner (`@TaskList`)**
  - Categorizes all tracked flags into **NPC Dialogues**, **Locations & Doors**, **Collected Rewards**, **Items/Recipes/Build**, and **Other**.
  - Auto-detects NPC names from your save (e.g., `anna`, `sean`, `skinwalker`, `robyn`, `mule`) for one-click filtering and bulk cleanup so NPCs replay bugged quest dialogues cleanly.
- **Player, Position & Inventory Editor**
  - Edit vitals (`health`, `stamina`, `energy`, `hunger`, `BodyWarmth`), skill points, and companion name, with one-click **Restore Vitals to Max**.
  - **Unstuck tools:** Edit coordinates, **Raise Z +200**, or **Teleport to Bed (+50 Z)** if stuck in terrain.
  - Edit all 16 skill levels/XP, hotbar items (`BaseInvSlots`), equipped gear, and backpack contents (`Equipment`), with **Repair Durability**.
- **Built-in Safety & Verification**
  - Supports multi-step **Undo** and co-op/multiplayer player selection.
  - Automatically updates all **three synchronized copies** of player/quest data inside `.pfs` and runs a full re-parse verification check before downloading.

---

## How to Use Safely

1. **Close Permafrost completely.**
   - If the game is currently running, exit first (or use **Alt+F4** if you don't want the game to auto-save over your file on exit).
2. **Locate and back up your save file.**
   - Typical Steam path:
     ```text
     <SteamLibrary>\steamapps\common\Permafrost\Permafrost\SaveGame\World#1.pfs
     ```
   - Copy `World#1.pfs` somewhere safe (e.g. `World#1.pfs.bak`) before making changes.
3. **Open the editor:** Go to https://barbacamanitu.github.io/permafrost-save-editor/ (or open `index.html` locally) and drag-and-drop your `.pfs` file.
4. **Make your repairs:**
   - **Stuck or bugged quest step:** Expand the quest → click **Rewind to this step** on the step you want to replay.
   - **Objective marked `Retroactive` or NPC won't repeat quest dialogue:** Click the inline **Flags** button (or open **Task & Dialogue Flags**), filter by that NPC/location, and delete the old dialogue/location flags.
   - **NPC reward crate is empty / supplies can't be picked up:** Click the inline **Unclaim** button on the objective (or open **Reward Boxes**) and unclaim that reward.
5. **Click "Verify & Download Patched .pfs"** and replace your original `.pfs` in the `SaveGame` folder.
6. **Launch Permafrost** and load your world. *(If Steam Cloud asks about a conflict, choose **Upload Local Files**.)*

---

## Updating Quest Names for Future Game Patches

When future Permafrost updates add new quests, you can load their English names and state graphs directly via the **Import Quest JSON** button (no code changes needed):

1. Generate a UE5 `Mappings.usmap` file for Permafrost (for example, using [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) `zDEV` → **Dumpers → Generate .usmap file** at the main menu).
2. Open `Permafrost\Content\Paks` in [FModel](https://fmodel.app) (no AES key needed — the archives are unencrypted), configure **Settings → General → Local Mapping File** to your `.usmap`.
3. Browse to `Permafrost/Content/Permafrost/Blueprints/QuestSystem/Quests/`, right-click any `BP_Quest_*.uasset` (or folder) → **Save Properties (.json)**.
4. Click **Import Quest JSON** in the editor and select the exported `.json` file(s).

---

## Technical Overview: Permafrost `.pfs` Save Format

Permafrost `.pfs` files are plain printable ASCII streams (`?Key>Value`) with no encryption or checksums, split into three sections:

1. **Header & Binary Blobs**
   - Plain metadata (`PlayMode`, `CreatedAt`, `LastUpdatedAt`, `TotalPlayTime`, `[Date`, `[LevelName`, `[SlotName`).
   - Three **URL-safe Base64** (`-`, `_`, `=` padding) blobs containing little-endian Unreal `FArchive` binary maps (`int32` counts + length-prefixed NUL-terminated `FString`s):
     - `?[LevelStreamingData###>` — World Partition actor states (`TMap<FString, TMap<FGuid, TMap<FString, FString>>>`).
     - `?[PlayerSaveData###>` — Per-player key/value maps (`TMap<FString PlayerUUID, TMap<FString, FString>>`).
     - `?[HostSaveData###>` — Host player key/value map (`TMap<FString, FString>`).
   - Removed actor GUIDs (`?[rGUID>...`).
2. **Object Save Blocks (`?[BEGIN_OBJECT_SAVE` … `?END_OBJECT_SAVE`)**
   - Block #0 (`?xYzz69#w2?UUID>...`) stores a **third, plain-text copy** of the host player's key/value pairs (empty values omit `>`).
   - Remaining blocks store placed world objects, discoverable zones, triggers, and companion data.
3. **Runtime Data Blocks (`?[BEGIN_RUNTIME_DATA_SAVE` … `?[END_RUNTIME_DATA_SAVE`)**
   - Spawners, containers, traders, weather, fast-travel locks, and fog-of-war.

Inside `QuestSystem` (`Narrative_v1`), `#`-delimited sections store `#Journal`, `#Quests` (`@BlockedQuests`, `@TaskList`, `@AllQuests`, `@ActiveQuests`), `#QuestRewards`, `#TimeEvents`, and `#OtherData`. Because `QuestSystem` (and all player fields) live in **all three places** (`PlayerSaveData###`, `HostSaveData###`, and the plain-text player block), this editor keeps all three synchronized and recalculates `FString` length prefixes automatically.

---

## Disclaimer & License

This is an unofficial community tool not affiliated with SpaceRocket Games or Toplitz Productions. Always keep a backup of your original `.pfs` saves before editing.

Released under the [MIT License](LICENSE).
