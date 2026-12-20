# Weapon Save States

A utility mod for **Grand Theft Auto: San Andreas** that stores your weapon inventory in dynamic memory. It features automatic mission-start snapshots, post-mission tampering detection, an interactive two-page restoration menu, configurable key combinations, and individual slot restoration cheats.

---

## Features

- **Mission Auto-Save:** Takes an automatic snapshot of your entire weapon loadout and records your baseline "Bullets Fired" stat (`126`) the moment any mission starts (`$ONMISSION <> 0`).
- **Post-Mission Tampering Detection:** Waits 3.5 seconds after a mission ends so cleanup scripts finish, then checks if the mission swapped your weapon ID, stripped a weapon, or drained ammo beyond what you actually fired (plus a 50-round buffer). Plays an alert sound and shows a warning prompt if anything was altered.
- **Interactive Menu:** Two-page in-game panel (`Primary & Firearms` / `Heavy & Special`) listing saved ammo counts for all 13 slots, highlighting altered slots with `[!] [ALTERED]`. Allows restoring single slots (clearing that slot's alert), restoring all weapons, saving the current loadout, re-scanning for tampering, or clearing alerts. Unchanged slots can still be restored at any time.
- **Configurable Hotkeys:** Save, load, and open the menu on the fly via INI-configured key combinations (default: `L + Num 8` to save, `L + Num 7` to load, `L + Num 9` for menu). Missing or out-of-range INI values automatically fall back to defaults.
- **Cheat Code Commands:** Save, restore all weapons, or open the menu using typed commands (`STATESAVE`, `STATELOAD`, `STATEALL`, `STATEMENU`, `WEPMENU`).
- **Targeted Slot Restores:** Restore specific weapon categories without altering the rest of your current loadout (e.g. `STATEPISTOL`, `STATEHEAVY`, `STATETOOL`).
- **Model Streaming Validation:** Preloads 3D weapon models into RAM before giving them to the player to prevent crashes or invisible weapons.
- **Exact Ammo Tracking:** Accurately saves and restores exact ammo counts for all slots.

---

## Controls & Command Reference

### Default Hotkeys
Configured in `cleo\weaponsavestates.ini`:
- **Save State:** `L + Num 8`
- **Load State:** `L + Num 7`
- **Open Menu:** `L + Num 9`

### Menu Controls
- **Switch Page:** `Q` (Previous Page) / `E` (Next Page)
- **Select / Restore:** `SPACE`
- **Close Menu:** `ENTER`

### Global Typed Commands
Type these directly during gameplay:
- `STATESAVE` - Snapshot current loadout across all 13 slots.
- `STATELOAD` / `STATEALL` - Restore all 13 saved weapon slots.
- `STATEMENU` / `WEPMENU` - Open the two-page Saved Weapon States menu.

### Per-Slot Typed Commands
Restore only the weapon saved in a specific category:

| Cheat Code | Engine Slot | Weapon Types Covered |
| :--- | :--- | :--- |
| `STATEFIST` | Slot 1 | Unarmed, Brass Knuckles |
| `STATEMELEE` | Slot 2 | Knife, Shovel, Katana, Baseball Bat, Golf Club, etc. |
| `STATEPISTOL` | Slot 3 | 9mm, Silenced 9mm, Desert Eagle |
| `STATESHOTGUN` | Slot 4 | Pump Shotgun, Sawn-Off Shotgun, SPAS-12 |
| `STATESMG` | Slot 5 | Tec-9, Micro-Uzi, MP5 |
| `STATEAUTO` | Slot 6 | AK-47, M4 |
| `STATERIFLE` | Slot 7 | Country Rifle, Sniper Rifle |
| `STATEHEAVY` | Slot 8 | Rocket Launcher, Heat-Seeking RPG, Flamethrower, Minigun |
| `STATETHROW` | Slot 9 | Grenades, Molotov Cocktails, Satchel Charges, Tear Gas |
| `STATETOOL` | Slot 10 | Spray Can, Fire Extinguisher, Camera |
| `STATEGIFT` | Slot 11 | Flowers, Cane, Dildo |
| `STATEGEAR` | Slot 12 | Parachute, Night Vision Goggles, Thermal Goggles |
| `STATEDET` | Slot 13 | Satchel Bomb Detonator |

---

## Requirements

- **GTA San Andreas** (v1.0 US recommended)
- [CLEO 4.4+ or CLEO 5+](https://cleo.li/)
- [ModLoader](https://github.com/thelink2012/modloader) (recommended)

---

## Installation

### Method 1: ModLoader (Recommended)
Place the entire `Weapon Save States` folder into your game's `modloader\` directory:
```
GTA San Andreas/
└── modloader/
    └── Weapon Save States/
        └── cleo/
            ├── weaponsavestates.cs
            ├── weaponsavestates.ini
            └── weaponsavestates.txt
```

### Method 2: Direct CLEO
Copy the contents of `Weapon Save States\cleo\` into your game's root `cleo\` directory.

---

## Configuration (`weaponsavestates.ini`)

Virtual key codes are defined in the INI file:

```ini
[Settings]
MainKey=76   // L
LoadKey=103  // Num 7
SaveKey=104  // Num 8
MenuKey=105  // Num 9
```

---

## Technical Details

- **Memory Layout:**
  - Allocates a contiguous 156-byte buffer (`0AC8: 30@ = allocate_memory_size 156`) for 13 weapon records. Each record consists of three 4-byte integers (12 bytes total per slot):
    1. `WeaponID` (4 bytes)
    2. `AmmoCount` (4 bytes)
    3. `ModelID` (4 bytes)
  - Allocates a 64-byte text scratch buffer (`0AC8: 27@ = allocate_memory_size 64`) for formatting dynamic menu rows.
- **Mission Tracking & Tampering Detection:**
  - Uses a 3-state tracker (`31@`): `0` (free roam), `1` (active mission), `2` (3,500 ms post-mission delay). If another mission starts during the delay window, the pending check is cancelled and a fresh snapshot is taken.
  - Snapshots integer stat `126` (Bullets Fired) at mission start and computes `fired + 50` (safety buffer) after the mission ends.
  - Flags a slot bit in `26@` (bits `1..13`) when:
    - The live weapon ID changed to a different weapon (`1@ != 24@` and `24@ > 0`).
    - The slot became empty (`24@ == 0`) for non-depleting slots (`1`, `2`, `11`, `13`) or saved ammo exceeded `fired + 50`.
    - The weapon ID stayed the same, but ammo lost exceeded `fired + 50`.
- **Weapon Restoration:** When loading a slot, the script validates the weapon ID (`1 <= ID <= 46`), loads the required DFF model with `0247: request_model` and `038B: load_requested_models`, equips the weapon with `01B2`, enforces exact ammo with `017B`, and marks the model as unneeded (`0249`).