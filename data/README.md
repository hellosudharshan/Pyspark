# 🗃️ Project Doomsday Dataset

`TVA_Project_Doomsday.zip` holds the synthetic data for [notebook 03](../notebooks/03_Project_Doomsday_Student_Challenge.ipynb). Unzip it into the same folder as the notebook (or `/content/` on Colab) before running.

```bash
unzip TVA_Project_Doomsday.zip -d ../notebooks/
```

All records are synthetic and generated for teaching. The data is **intentionally messy**: spotting the traps is part of the exercise.

---

## 📡 Timeline Logs: `TVA_Timeline_Logs_Sector_1..4.xlsx`

1,000 rows per sector. Each workbook has two tabs:

| Sheet | Description |
| :--- | :--- |
| `Raw_Logs` | The real telemetry, which is the one to ingest |
| `Corrupted_Archive` | A single-row decoy tab. Ignore it |

| Column | Description | Sectors |
| :--- | :--- | :-: |
| `sector` | Sector number | all |
| `event_id` | Event identifier | all |
| `timestamp` | Event time | all |
| `universe_id` | Universe (e.g. `Earth-616`) | all |
| `timeline_branch` | Description of the timeline branch | all |
| `location_zone` | Where the signal was detected | all |
| `signal_type` | Signal category | all |
| `resonance_hz` | Detected frequency | all |
| `doom_bots_detected` | Doombot count (may be null or negative) | all |
| `temporal_radiation_msv` | Radiation reading | all |
| `tva_monitor_agent` | Monitoring agent | all |
| `nexus_alert_level` | Alert severity | all |
| `sensor_temp_c` | Sensor temperature | 1–2 only |
| `quantum_flux_index` | Flux reading | 1–2 only |

> ⚠️ **Schema drift:** Sectors 1–2 have 14 columns in a different order; Sectors 3–4 have 12.

## ⚔️ Armory: `TVA_Armory_Weapons.xlsx` (sheet `Armory_Catalog`)

| Column | Description |
| :--- | :--- |
| `weapon_id` | Canonical ID, `WPN-###` |
| `weapon_name` | Weapon name |
| `energy_type` | Energy category |
| `origin_universe` | Universe of origin |
| `forged_by` | Creator |
| `core_material` | Primary material |
| `energy_output_mw` | Output in megawatts |
| `clearance_status` | e.g. `ACTIVE` |

## 🎯 Combat Simulations: `TVA_Combat_Simulations.xlsx` (sheet `Combat_Simulations`)

| Column | Description |
| :--- | :--- |
| `sim_id` | Simulation ID |
| `hero_id` | Hero who ran the trial |
| `weapon_id` | ⚠️ Dirty key: mixed case, trailing spaces, `_` vs `-`, missing `WPN-` prefix |
| `target_type` | e.g. `DOOM_PRIME_ARMOR`, `DOOMBOT_LEGION` |
| `battle_arena` | Arena name |
| `combo_tags` | ⚠️ JSON array stored as a string, e.g. `'["Mystic","Vibranium"]'` |
| `energy_charge` | Charge level |
| `shield_breach_dmg` | Damage dealt to the shield |
| `simulation_outcome` | Result |

## 🦸 Hero Registry: `TVA_Hero_Registry.xlsx` (sheet `Hero_Registry`)

| Column | Description |
| :--- | :--- |
| `hero_id` | Hero ID, `H-###` (⚠️ may repeat; see `updated_at`) |
| `civilian_name` / `hero_alias` | Names |
| `universe_origin` | Home universe |
| `team_affiliation` | Team |
| `power_class` | e.g. `Mystic`, `Cosmic-Tech`, `Telepathy` |
| `combat_rating` | Rating out of 100 |
| `deployment_cost` | Cost in TVA credits |
| `status` | `ACTIVE`, `INJURED`, … |
| `updated_at` | Record timestamp; keep the latest per hero (CDC) |
