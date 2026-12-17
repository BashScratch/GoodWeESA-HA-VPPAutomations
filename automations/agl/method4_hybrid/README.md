# Method 4: Hybrid General Mode (AGL Battery Rewards - Recommended)

> Before you copy anything: read the [AGL strategy guide](../README.md) to understand the tariff windows and why Method 4 splits control between SEMS+ and Home Assistant. For GoodWe/HA terminology, see the [Glossary](../../../GLOSSARY.md).

This is the recommended setup for AGL Battery Rewards. The GoodWe SEMS+ app runs the two native TOU slots (charge 11:00-15:55 to 100%; discharge 17:00-20:59 at 100% power with a 10% Discharge SOC limit). Home Assistant manages `number.goodwe_grid_export_limit` during the 16:58-21:00 window so HA owns the real export stop while the TOU slot keeps covering household loads until 21:00.

HA never touches `select.goodwe_inverter_operation_mode`, so your SEMS+ TOU schedule is never overwritten.

## What it does

1. **SEMS+ TOU charge (11:00-15:55):** Charges the battery to 100% from grid (6.633c/kWh off-peak) and solar, ending 5 minutes early so the inverter's ~30-second ramp-down stays inside off-peak.
2. **16:00-17:00:** No export slot is active. The battery covers house load without pulling 45.386c/kWh peak power (0.0 kWh imported in this hour on every day of the reference install's first 16 days).
3. **16:59 arm:** HA verifies `switch.goodwe_grid_export_limit_switch` is on, checks SoC, skip, storm hold, and Away Mode, and sets `number.goodwe_grid_export_limit` to `input_number.agl_max_export` (or `0` if skipped, below tonight's floor, or SoC is unavailable).
4. **17:00-20:59 TOU discharge + HA floor guard:** The TOU slot pushes house load first and exports the remainder at up to `agl_max_export` (27c/kWh evening FiT). The moment SoC drops below tonight's floor (20% normally, 45% storm hold, 10% Away Mode, 20% Away Mode + storm hold), HA drops `number.goodwe_grid_export_limit` to `0`. Because the TOU slot has a 10% Discharge SOC limit, the battery keeps covering house load through to 21:00 instead of importing at 45.386c/kWh. On the reference install the stop fired between 20:28 and 20:50 on normal nights, and 17:00-21:00 grid import was zero on every night.
5. **21:01 restore:** HA restores `number.goodwe_grid_export_limit` to `agl_max_export` so daytime solar can export at 3c/kWh the next day.
6. **00:01 reset:** Turns off `switch.goodwe_fast_charging_switch` as a safety net (experimental HACS only; wrapped in `continue_on_error: true` so native-only installs no-op cleanly) and clears `agl_skip_export` and `agl_storm_hold`. `input_boolean.away_mode` is left alone.

## Required helpers

Create these in **Settings > Devices & services > Helpers** (see [prereq 04](../../../prerequisites/04_create_helpers.md#agl-battery-rewards-helpers) for the step-by-step walkthrough and the optional revenue/rate helpers).

| Name | Entity ID | Type | Range / step | Unit | Default |
|---|---|---|---|---|---|
| AGL Enabled | `input_boolean.agl_enabled` | Toggle | - | - | `off` (flip `on` when ready) |
| AGL Skip Export | `input_boolean.agl_skip_export` | Toggle | - | - | `off` |
| AGL Storm Hold | `input_boolean.agl_storm_hold` | Toggle | - | - | `off` |
| AGL Max Export | `input_number.agl_max_export` | Number (box) | 0-30000, step 100 | `W` | Site limit (e.g. `10000`) |
| AGL Floor Guard SoC | `input_number.agl_floor_guard_soc` | Number (box) | 10-50, step 1 | `%` | `20` |
| AGL Storm Floor SoC | `input_number.agl_storm_floor_soc` | Number (slider) | 10-80, step 5 | `%` | `45` |
| AGL Away Floor SoC | `input_number.agl_away_floor_soc` | Number (box) | 10-50, step 1 | `%` | `10` |
| AGL Away Storm Floor SoC | `input_number.agl_away_storm_floor_soc` | Number (slider) | 10-80, step 5 | `%` | `20` |

**Optional helper:** `input_boolean.away_mode` (Toggle). If you never create it or never turn it on, `is_state('input_boolean.away_mode', 'on')` evaluates false and your normal floors apply every night. You can also remove its trigger if you want an unused-entity-free trace.

## Install steps

1. **Enable Modbus TCP and check entities:** Follow [prereq 01](../../../prerequisites/01_enable_modbus_on_inverter.md) and [prereq 05](../../../prerequisites/05_find_your_entities.md) to confirm your GoodWe entity IDs (`sensor.goodwe_battery_state_of_charge`, `number.goodwe_grid_export_limit`, `switch.goodwe_grid_export_limit_switch`, `number.goodwe_depth_of_discharge_on_grid`). Check for `_2` suffixes if you ever reinstalled the integration.
2. **Set the DoD floors:** Set `number.goodwe_depth_of_discharge_on_grid` (or the on-grid depth-of-discharge setting in SEMS+) to `90` (a 10% overnight floor), and `number.goodwe_depth_of_discharge_backup` a few points higher (e.g. `95`) so something is left for an outage - see [the strategy guide](../README.md#overnight-floor-and-outage-reserve-two-dod-settings).
3. **Create the helpers** in the table above (see [prereq 04](../../../prerequisites/04_create_helpers.md#agl-battery-rewards-helpers)).
4. **Configure SEMS+ TOU slots:** Follow [prereq 08](../../../prerequisites/08_sems_tou_schedule.md#agl-battery-rewards-tou-schedule) to set the 11:00-15:55 charge slot (100%) and 17:00-20:59 discharge slot (100% power, 10% Discharge SOC limit).
5. **Paste the automation:** Copy [`agl_battery_rewards.yaml`](./agl_battery_rewards.yaml) into a new HA automation via **Edit in YAML**, replace every `# EDIT:` marker BEFORE saving (HA strips comments on save), save, and flip `input_boolean.agl_enabled` on.
6. **Verify first run:** Watch the first cycle per [prereq 09](../../../prerequisites/09_first_run_checklist.md). Optionally install [`../agl_export_revenue.yaml`](../agl_export_revenue.yaml) and [`../../../sensors/agl_battery_rewards_sensors.yaml`](../../../sensors/agl_battery_rewards_sensors.yaml) for nightly revenue notifications and Energy dashboard pricing.

## What you will see each evening

Notifications only fire at 16:59 (`arm`) or when the target export limit actually changes (so mid-window restarts or SoC re-checks that do not change the limit stay quiet):

- **`AGL Armed (10.0 kW)`** (at 16:59) or **`AGL Re-armed (10.0 kW)`** (e.g. if you turn skip off mid-evening or turn Away Mode on): states current SoC, export cap, and tonight's floor (with `(storm hold)`, `(Away Mode)`, or `(Away Mode, storm hold)` noted when active).
- **`AGL: Export Skipped`**: export held at `0` for tonight; battery covers house load only; skip clears at 00:01.
- **`AGL: Export Stopped at Floor`**: SoC crossed below tonight's floor; export limit set to `0` while the battery keeps covering the house.
- **`AGL: Export Held (fail-safe)`**: SoC sensor was still unavailable after the 2-minute wait; export limit set to `0` so the inverter cannot dump blindly.
- **`AGL: Export Limit Switch Off`**: `switch.goodwe_grid_export_limit_switch` could not be turned on, so HA aborted and warned you that the inverter ignores `number.goodwe_grid_export_limit` and will export down to the TOU discharge SoC limit.

If you also install [`../agl_export_revenue.yaml`](../agl_export_revenue.yaml), a **`Tonight's Export Revenue`** notification lands at 21:00 with the evening and daytime kWh and dollar breakdown. On the reference install (48 kWh pack, 10 kW export) that has been 28-33 kWh on normal nights (about $7.70-$8.90 at 27c) and 18-21 kWh on storm-hold nights. It's export revenue only - imports and the supply charge aren't in it.

## Watch out for

- **Export-limit master switch gotcha (`switch.goodwe_grid_export_limit_switch`):** `number.goodwe_grid_export_limit` is only enforced by the inverter when `switch.goodwe_grid_export_limit_switch` is **on**. If that switch is off, the inverter ignores whatever value HA writes to the number entity and exports at full AC power regardless. The YAML turns this switch on and waits up to 60 seconds to verify it before arming or clamping export, aborting with `AGL: Export Limit Switch Off` if it stays off. Also check your entity IDs in Developer Tools > States: on dual native+HACS installs, `number.goodwe_grid_export_limit` often carries a `_2` suffix while the switch usually does not.
- **`select.goodwe_inverter_operation_mode` may still read `general` during evening discharge:** On many firmware/integration builds, the TOU schedule runs underneath `general` mode without flipping that entity to `eco`. Judge whether TOU is working by watching battery SoC drop and grid export rise, not from `select.goodwe_inverter_operation_mode`.
- **Never write `select.goodwe_inverter_operation_mode` from another automation:** Changing operation mode from HA deletes your SEMS+ TOU slots, as documented by user **jcorney** in the Whirlpool thread ["GoodWe ESA - Setting export TOU with SOC limit"](https://forums.whirlpool.net.au/thread/9n111qlk). Do not run Method 2 or any operation-mode automation alongside Method 4.
- **Restart behaviour:**
  - If HA restarts **during 16:58-21:00** (`ha_start`), or if the SoC sensor recovers from `unavailable`/`unknown` (`soc_back`), the evaluate branch runs immediately and sets the right limit for current state.
  - If HA restarts **outside 16:58-21:00** (for example, HA was down across 21:01), the restore branch runs on `ha_start` and puts `number.goodwe_grid_export_limit` back to `agl_max_export` so daytime solar is not stuck at `0`.
- **How to tune floors:**
  - GoodWe SoC sensors report whole integers, so `below: 20` fires when the reading hits `19%` and export stops around `19-20%`.
  - A `10%` Away Mode floor (`agl_away_floor_soc`) sits at the 10% on-grid DoD floor, so the TOU 10% limit or the DoD floor normally stops discharge first; that is expected.
  - If you routinely arrive at 11:00 with leftover charge on normal nights, you can edge `agl_floor_guard_soc` down a couple of points; if you routinely hit the DoD floor well before morning, raise it.
  - Remember **storm hold is export-only**: raising `agl_storm_floor_soc` to 45% stops grid export at 45%, but overnight house loads still draw down toward the on-grid DoD floor unless you adjust DoD separately.
- **HA-down failure mode:** Because `agl_max_export` stays armed all day until HA writes `0`, if HA is offline for the entire 17:00-21:00 evening, the inverter continues exporting down to the TOU slot's **10%** Discharge SOC limit (27c/kWh out vs 24c/kWh back, leaving the battery on its 10% floor for the night). Check that you are comfortable with that fallback before setting the in-TOU Discharge SOC limit to 10%.
