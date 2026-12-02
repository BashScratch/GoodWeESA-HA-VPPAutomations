# AGL Battery Rewards - Strategy Guide & Automations

This folder covers managing a GoodWe ESA hybrid inverter on the **AGL Battery Rewards** plan. Two methods are provided: [Method 1 (App-only)](./method1_app_only/) with no Home Assistant required, and [Method 4 (Hybrid)](./method4_hybrid/) using SEMS+ TOU schedules plus HA export-limit control (recommended for HA users).

> **First-week status (December 2026):** The reference install cut over to AGL Battery Rewards on 2 December 2026 and week one is still running. These points are not yet verified from live data and are stated below as expected behaviour only:
> - Whether the SEMS+ in-TOU Discharge SOC limit reliably holds at 10% on this firmware <!-- TBC week 1: confirm in-TOU Discharge SOC limit holds at 10% on this firmware -->.
> - Whether the battery cleanly covers house load from 16:00-17:00 and again after HA stops export until 21:00 without 45c grid import <!-- TBC week 1: confirm zero 45c grid import 16:00-17:00 and after HA stops export through to 21:00 -->.
> - Typical evening export kWh and nightly revenue (model expectations only until week one completes) <!-- TBC week 1: verify typical evening export kWh and nightly revenue from live meter data -->.
> - For Method 1 (App-only), how often a 20% in-TOU stop leaves a typical household importing at 45c before 21:00 <!-- TBC week 1: check how often a 20% in-TOU stop leaves the house importing before 21:00 -->.

---

## The plan, in two sentences

AGL Battery Rewards gives you a five-hour **off-peak window** (11:00-16:00) at 6.633c/kWh to fill the battery alongside daytime solar, followed by a four-hour **evening feed-in window** (17:00-21:00) paying an uncapped 27c/kWh for exports while peak grid import (16:00-21:00) costs 45.386c/kWh. There is no zero-import daily credit to protect, so the goal is simpler than Zero Hero: fill up by 16:00, cover the house from 16:00, export hard from 17:00 down to your overnight buffer, and keep covering the house through to 21:00.

## Tariff windows and rates

Energex (QLD) rates quoted November 2026, incl GST - check your own Energy Price Fact Sheet; rates differ by distributor and change <!-- TODO source link -->.

| Charge / credit | Window | Rate (incl GST) | Notes |
|---|---|---|---|
| Supply charge | Daily | 168.96c/day | Fixed daily charge |
| Off-peak import | 11:00-16:00 | 6.633c/kWh | Battery + EV refill window |
| Peak import | 16:00-21:00 | 45.386c/kWh | Avoid importing here |
| Shoulder import | 21:00-11:00 | 24.024c/kWh | Overnight + morning buffer |
| Evening FiT | 17:00-21:00 | 27c/kWh | Uncapped; variable on 5 business days' notice |
| FiT (all other times) | 21:00-17:00 | 3c/kWh | Daytime PV surplus outside evening |

## Daily shape

1. **11:00-16:00 (off-peak, 6.633c/kWh):** The SEMS+ TOU charge slot fills the battery to 100% from grid and solar by 15:55. EV charging runs inside this window too.
2. **16:00-17:00 (peak import 45.386c, FiT 3c):** No export slot is active. The battery is expected to cover household load from 100% SOC without pulling peak grid power <!-- TBC week 1: confirm battery covers house 16:00-17:00 with no 45c import -->.
3. **17:00-21:00 (evening FiT 27c, peak import 45.386c):** The SEMS+ TOU discharge slot opens at 100% inverter power, exporting at up to your site approval limit (e.g. 10 kW) while covering house load first. Based on modelling for a 48 kWh pack, evening export is expected to be around 27-32 kWh/night (roughly $7.30-$8.60 at 27c) <!-- TBC week 1: verify typical evening export kWh and revenue from live meter data -->.
4. **21:00-11:00 (shoulder, 24.024c/kWh):** The battery runs the house overnight down to the 10% blackout reserve until 11:00 restarts the cycle.

**Charging to 100% on LFP:** GoodWe ESA batteries use LFP (Lithium Iron Phosphate) chemistry, and GoodWe ships a small built-in buffer above usable capacity (about 48 kWh usable on ~49 kWh actual cells, so "100%" in HA is slightly below 100% at the cell level). On AGL the battery reaches full just before 16:00 and starts discharging at 16:00-17:00, so it does not sit at 100% for long. See the [GloBird strategy guide](../globird/README.md#how-the-windows-work) for the full GoodWe warranty and LFP breakdown.

---

## Which method should I pick?

We only provide **Method 1 (App-only)** and **Method 4 (Hybrid)** for AGL Battery Rewards. We recommend **Method 4** for Home Assistant users, and **Method 1** if you do not want to run Home Assistant at all.

**Why Methods 2 and 3 are not ported:** on AGL there is no reason for HA to own battery charging. A five-hour TOU slot handles the 11:00-16:00 charge cleanly, and Methods 2/3 would either overwrite `select.goodwe_inverter_operation_mode` - which deletes your SEMS+ TOU schedule, as documented by user **jcorney** in the Whirlpool thread ["GoodWe ESA - Setting export TOU with SOC limit"](https://forums.whirlpool.net.au/thread/9n111qlk) - or depend on experimental EMS RAM registers without any dynamic-tariff benefit on AGL's fixed windows. If you want a dynamic wholesale optimiser (Amber, etc.), look at Method 3 or Predbat/EMHASS in the GloBird guide instead.

### Why Method 4 wins on AGL (different reason to GloBird)

On GloBird Zero Hero, the headline case for Method 4 is charging throughput (13.5kW AC+DC blending in a 3-hour window). On AGL, that throughput argument mostly falls away: the cheap window is **5 hours** long, and 10kW x 5h = 50 kWh already exceeds what a 48 kWh pack needs unless you are short on time. (For reference on the 13.5kW AC+DC blending mechanism itself, see Whirlpool thread "Goodwe ESA maximum charge rate?", explanation by user **nutttr** with confirmation from **Zerosignal** at [thread link](https://forums.whirlpool.net.au/thread/9kppp8k2); three-phase and AC-coupled ESA models have no DC blending headroom on either plan - see the [GloBird model compatibility section](../globird/README.md#model-and-firmware-compatibility).)

Instead, the headline reason for Method 4 on AGL is: **HA owns the export stop while the SEMS+ TOU slot keeps covering the house.**

Here is why that split matters between 17:00 and 21:00:

- If you rely on the SEMS+ in-TOU Discharge SOC limit alone (Method 1) set to 20%, once the battery hits 20% the TOU discharge slot is designed to stop completely - leaving the house importing at **45.386c/kWh** until 21:00.
- In Method 4, you set the SEMS+ in-TOU Discharge SOC limit low at **10%** (your blackout reserve, expected to hold at 10% on current firmware <!-- TBC week 1: confirm in-TOU Discharge SOC limit holds at 10% on this firmware -->) and let HA drop `number.goodwe_grid_export_limit` to `0` at a **20%** floor. Setting the grid export limit to `0` stops exports to the grid while allowing the TOU slot to keep covering house loads down to 21:00 with no 45c import <!-- TBC week 1: confirm house stays covered after HA stops export through to 21:00 without 45c import -->.
- **Nights that vary:** HA adds a one-tap **storm hold** (45% export floor, auto-clears at 00:01), **Away Mode** (10% export floor when the house is empty, or 20% if storm hold is also on), a one-night **skip toggle**, and **restart recovery** if HA reboots during or after the evening window.

---

## Key design choices on AGL

### Blackout reserve (DoD 90% = 10% reserve)

Set `number.goodwe_depth_of_discharge_on_grid` (or the on-grid depth-of-discharge setting in SEMS+) to **90**, leaving a **10%** blackout reserve. Raise this if your feeder sees frequent long outages; lower reserve gives more usable overnight and export capacity.

### Storm hold is export-only

Flipping `input_boolean.agl_storm_hold` on raises tonight's HA export stop from 20% to **45%** (or 20% while in Away Mode) and auto-clears at 00:01. **Be clear on what this does and does not do:** storm hold only stops grid export at 45%. Below 45%, the TOU slot and house self-consumption continue running the house down toward the 10% blackout reserve overnight. It is designed to preserve a buffer heading into the evening, not to lock 45% in the battery until morning.

### Away floor (10%)

When `input_boolean.away_mode` is on, HA lowers the export stop to **10%** (`agl_away_floor_soc`), or 20% if storm hold is also active (`agl_away_storm_floor_soc`). An empty house overnight only runs baseline loads such as a fridge and freezer, so it does not need a 20% overnight buffer. The 10% DoD reserve still applies underneath. Away Mode is an optional helper: if you never create or enable it, your normal 20% floor applies every night.

### Why default the home floor to 20% instead of 10% (illustrative)

Exporting at 17:00-21:00 earns **27c/kWh**. Any energy you export that the house then needs overnight gets bought back at the **24.024c/kWh** shoulder rate before the battery refills at 11:00. So once you export past what the house needs overnight, the margin is only about **3c/kWh** - and the round trip through the battery and inverter loses several percent of the energy, which eats most of that. Exporting down to 10% every night chases close to nothing, and leaves no buffer for a hot night or a late start to the cheap window. That is why the default home floor is **20%**. The numbers are illustrative; your overnight load sets the right floor. Adjust `input_number.agl_floor_guard_soc` to match your own overnight load.

---

## What is in this folder and related files

- **[Method 1 (App-only)](./method1_app_only/)** - two SEMS+ TOU slots, no Home Assistant.
- **[Method 4 (Hybrid - recommended)](./method4_hybrid/)** - SEMS+ TOU slots + [`agl_battery_rewards.yaml`](./method4_hybrid/agl_battery_rewards.yaml) for HA export-limit floors, storm hold, Away Mode, and restart recovery.
- **[`agl_export_revenue.yaml`](./agl_export_revenue.yaml)** - optional nightly export-revenue calculator (00:00 / 17:00 / 21:00 meter snapshots with stale-snapshot guard and 21:00 summary notification).
- **[Template price sensors](../../sensors/agl_battery_rewards_sensors.yaml)** - `sensor.agl_import_price` and `sensor.agl_export_price` for the Home Assistant Energy dashboard.
- **[Tesla AGL automations](../tesla/agl/)** - optional Teslemetry charge orchestrator, outside-window blocker, 10:45 cheap-window reminder, and 16:05 window summary targeting the 11:00-16:00 6.6c window (use instead of the GloBird Tesla files, not alongside them).
- **[Generic EV reminder](../ev_free_window_reminder.yaml)** - adjust its trigger time to `10:45` if you charge a non-Tesla EV in the 11:00-16:00 window.
