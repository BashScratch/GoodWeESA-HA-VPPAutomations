# Tesla Charge Orchestration - AGL Battery Rewards Variants

AGL Battery Rewards variants of the four window-dependent Tesla automations. **Use these four instead of the GloBird four in the parent folder, not alongside them.**

Before starting here, read the parent [Tesla Charge Orchestration README](../README.md) for the Teslemetry requirement, `yourcar` slug find-and-replace, `sensor.house_consumption_excl_ev`, live `max` clamping, and the `stopped` + 15-second settle guard. Those shared rules all apply here unchanged.

## What differs from the GloBird suite

| Area | GloBird Zero Hero | AGL Battery Rewards |
|---|---|---|
| Cheap / free window | 12:00-15:00 (or 11:00-14:00) free | **11:00-16:00** at 6.6c/kWh off-peak |
| Hourly amp re-evals | 13:00, 14:00 | **12:00, 13:00, 14:00, 15:00** |
| House battery window target | `tesla_house_batt_window_target` (`55%`) | **`input_number.agl_batt_window_target` (`100%`)** by 16:00 |
| Optional car priority | Not present | **`input_boolean.tesla_car_first_today`** (forces max amps, clears 16:00) |
| Overnight trickle | 23:00-11:45 behind two floors + morning floor | **Removed** (24c overnight shoulder; battery hits its DoD floor by morning) |
| Charge blocker | Hard block 17:56-21:01; info notify 16:00-17:56 & 21:01-23:00 | **Hard block outside 11:00-16:00** (45c peak message 16-21; 24c shoulder message 21-11) |
| Override auto-clear | 23:00 or unplug | **11:00** (next cheap window) or unplug |
| Plan master gate | `input_boolean.zero_hero_enabled` | **`input_boolean.agl_enabled`** (orchestrator and blocker both check it) |
| Reminder | 11:45 "Free Window in 15min" | **10:45** "Cheap window in 15 min - 6.6c until 4pm" |
| Summary | 15:05 value at shoulder rate | **16:05** cost at 6.6c and saving vs 24c shoulder |

**Why `agl_batt_window_target` defaults to 100%:** on AGL, every kWh the house battery misses by 16:00 forfeits roughly 20c of evening export margin (27c FiT minus 6.6c charge), whereas a missed car kWh can usually wait until tomorrow's 11:00-16:00 window. If you genuinely need the car filled today instead, flip `input_boolean.tesla_car_first_today` on.

## Files in this folder (replace the GloBird four)

| AGL file | Replaces (in `../`) |
|---|---|
| [`tesla_charge_orchestrator_agl.yaml`](./tesla_charge_orchestrator_agl.yaml) | `tesla_charge_orchestrator.yaml` |
| [`tesla_charge_blocker_agl.yaml`](./tesla_charge_blocker_agl.yaml) | `tesla_peak_charge_blocker.yaml` |
| [`tesla_cheap_window_reminder_agl.yaml`](./tesla_cheap_window_reminder_agl.yaml) | `tesla_free_window_reminder.yaml` |
| [`tesla_window_summary_agl.yaml`](./tesla_window_summary_agl.yaml) | `tesla_window_summary.yaml` |

## Shared files from the parent folder (still used)

Install these unchanged from `../` alongside the four AGL files above:

- [`../tesla_override_handler.yaml`](../tesla_override_handler.yaml) - handles the `TESLA_CHARGE_ANYWAY` button from `tesla_charge_blocker_agl.yaml`. Optionally update its confirmation message text from "until 23:00" / "$1 credit" to "until 11:00 tomorrow (or unplug) - 45c peak until 9pm, 24c overnight".
- [`../tesla_charge_complete.yaml`](../tesla_charge_complete.yaml) - charging-finished notification.
- [`../tesla_night_closure_check.yaml`](../tesla_night_closure_check.yaml) - 22:00 lock/doors/windows check.
- [`../tesla_guest_car_detection.yaml`](../tesla_guest_car_detection.yaml) - unknown-car alert on the Wall Connector.
- [`../ev_savings_sensors.yaml`](../ev_savings_sensors.yaml) - provides `sensor.ev_charge_daily` (required by `tesla_window_summary_agl.yaml`). Update its savings template to value AGL charging at `agl_import_shoulder - agl_import_offpeak` (~17.4c/kWh saved over overnight shoulder) rather than the full GloBird shoulder rate, since 11:00-16:00 power costs 6.6c/kWh rather than $0.00.

## Helpers for the AGL Tesla suite

**New / AGL-specific helpers:**

| Helper | Entity ID | Type / range | Start |
|---|---|---|---|
| AGL House Batt Window Target | `input_number.agl_batt_window_target` | Number: 30-100, step 5, % | `100` |
| Tesla Car First Today (optional) | `input_boolean.tesla_car_first_today` | Toggle | `off` |

**Shared helpers still needed** (from the parent [Tesla README](../README.md#required-helpers) and [prereq 04](../../../prerequisites/04_create_helpers.md#agl-battery-rewards-helpers)):

- `input_boolean.agl_enabled`, `input_number.agl_import_peak`, `input_number.agl_import_shoulder`, `input_number.agl_import_offpeak`
- `input_boolean.tesla_orchestrator_enabled` (create `off`), `input_boolean.tesla_charge_override` (`off`)
- `input_number.tesla_charge_limit_target` (`90`), `input_number.tesla_freewindow_max_amps` (`32`), `input_number.tesla_reminder_soc_threshold` (`60`), `input_number.tesla_efficiency_kwh_100km` (`13`)
- `input_number.ice_fuel_consumption` (`5.0`) and `input_number.ulp_price_per_litre` (`1.85`) if using `ev_savings_sensors.yaml`

**Not needed on AGL:** `tesla_house_batt_window_target`, `tesla_trickle_soc_target`, `tesla_trickle_batt_floor`, `tesla_morning_batt_floor`, `tesla_trickle_amps`, and `tesla_overnight_house_kwh`.
