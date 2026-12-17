# AGL Battery Rewards - Strategy Guide & Automations

This folder covers managing a GoodWe ESA hybrid inverter on the **AGL Battery Rewards** plan. Two methods are provided: [Method 1 (App-only)](./method1_app_only/) with no Home Assistant required, and [Method 4 (Hybrid)](./method4_hybrid/) using SEMS+ TOU schedules plus HA export-limit control (recommended for HA users).

> **Live status (December 2026):** The reference install cut over to AGL Battery Rewards on 2 December 2026 and has run Method 4 every night since. Over the first 16 days (2-17 December 2026):
> - Grid import was **0.0 kWh** in both 16:00-17:00 and 17:00-21:00 on every day. The battery covered the house from 16:00, and kept covering it after HA stopped export, through to 21:00.
> - HA stopped export at a 19% reading between 20:28 and 20:50 on normal nights (44% on the three storm-hold nights) and restored the 10 kW limit at 21:01.
> - Evening export was 28.4-33.1 kWh on normal nights (about $7.70-$8.90 at 27c) and 18-21 kWh on storm-hold nights.
> - The battery never reached the TOU slot's 10% Discharge SOC limit inside the evening window, so that limit has been a backstop that was never tested at its edge.
> - Method 1 (App-only) hasn't been run on the reference install. Its figures below are worked out from the Method 4 data.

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
2. **16:00-17:00 (peak import 45.386c, FiT 3c):** No export slot is active. The battery covers household load from 100% SOC without pulling peak grid power (0.0 kWh imported in this hour on every day of the reference install's first 16 days).
3. **17:00-21:00 (evening FiT 27c, peak import 45.386c):** The SEMS+ TOU discharge slot opens at 100% inverter power, exporting at up to your site approval limit (e.g. 10 kW) while covering house load first. On the reference install (48 kWh pack, 10 kW export) evening export has been 28-33 kWh on normal nights, about $7.70-$8.90 at 27c. That is export revenue, not the day's result: off-peak charging, overnight shoulder import and the daily supply charge all come out of it.
4. **21:00-11:00 (shoulder, 24.024c/kWh):** The battery runs the house overnight down to its on-grid depth-of-discharge floor (10% at the default DoD of 90) until 11:00 restarts the cycle.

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
- In Method 4, you set the SEMS+ in-TOU Discharge SOC limit low at **10%** (a backstop under HA's stop) and let HA drop `number.goodwe_grid_export_limit` to `0` at a **20%** floor. Setting the grid export limit to `0` stops exports to the grid while allowing the TOU slot to keep covering house loads down to 21:00 with no 45c import. On the reference install that has held every night since cutover: zero 17:00-21:00 grid import on all 16 nights to 17 December 2026.
- **Nights that vary:** HA adds a one-tap **storm hold** (45% export floor, auto-clears at 00:01), **Away Mode** (10% export floor when the house is empty, or 20% if storm hold is also on), a one-night **skip toggle**, and **restart recovery** if HA reboots during or after the evening window.

---

## Key design choices on AGL

### Overnight floor and outage reserve (two DoD settings)

GoodWe has two depth-of-discharge (DoD) settings, and the outage reserve is the gap between them:

- **On-grid DoD** (`number.goodwe_depth_of_discharge_on_grid`) sets how low the battery runs the house while the grid is up. `90` stops it at 10%. This is your overnight floor, not a blackout reserve: most mornings the battery is sitting on it.
- **Backup DoD** (`number.goodwe_depth_of_discharge_backup`, the off-grid setting in the app) sets how low it can go during an outage. Only the gap above the on-grid floor is held for a blackout. If the two match, the reserve is **0%**.

The reference install found this out the hard way. With both set to 95, the battery was on its 5% floor when the grid dropped for a few seconds at 1am, and the house went dark for 2.5 minutes while the inverter waited to reconnect. It now runs on-grid 95 / backup 98, a 3% (about 1.4 kWh) outage reserve. Set backup DoD at least a few points above on-grid DoD, and more if your feeder sees long outages.

Two gotchas: the GoodWe integration caches these registers, so after changing either one run `homeassistant.update_entity` on it before trusting HA's value. And the app's battery page can lag behind a value HA wrote - if it shows the old number, don't save that page, or it writes the old value back.

### Storm hold is export-only

Flipping `input_boolean.agl_storm_hold` on raises tonight's HA export stop from 20% to **45%** (or 20% while in Away Mode) and auto-clears at 00:01. **Be clear on what this does and does not do:** storm hold only stops grid export at 45%. Below 45%, the TOU slot and house self-consumption continue running the house down toward your on-grid DoD floor overnight. It is designed to preserve a buffer heading into the evening, not to lock 45% in the battery until morning.

### Away floor (10%)

When `input_boolean.away_mode` is on, HA lowers the export stop to **10%** (`agl_away_floor_soc`), or 20% if storm hold is also active (`agl_away_storm_floor_soc`). An empty house overnight only runs baseline loads such as a fridge and freezer, so it does not need a 20% overnight buffer. The on-grid DoD floor still applies underneath. Away Mode is an optional helper: if you never create or enable it, your normal 20% floor applies every night.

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
