# 8. Set up the SEMS+ TOU schedule (Method 4 only)

If you're going with **Method 4 (Hybrid)** - which we recommend - the free-window charging is handled by the inverter's firmware, not by Home Assistant. You set up two schedule slots once in the SEMS+ app (one for the free-window charge, one for the peak-window discharge) and the inverter handles both windows every day without HA needing to lift a finger for the inverter side. HA's only job is the smart layer at peak time: SOC guard, grid-export limit, profit notifications.

This is the bit of Method 4 that makes the throughput case work on **single-phase hybrid ESAs** (model number ending in EHA-G20). The inverter combines grid AC and solar DC together to charge at up to 13.5kW on the 10kW model, which HA can't ask for. The 13.5kW number is from GoodWe's own [ESA Series single-phase datasheet, V2.1 June 2026](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-3-10kW_Datasheet-AU.pdf) - "Max. Charging Power" row for the GW9.999K-EHA-G20. Smaller single-phase models have proportionally lower ceilings (5kW model = 7.5kW, 8kW model = 12kW). Community confirmation: Whirlpool thread "Goodwe ESA maximum charge rate?" by user nutttr with confirmation from Zerosignal (<https://forums.whirlpool.net.au/thread/9kppp8k2>).

**Three-phase ESAs (ETA-G20) don't get the throughput boost, and neither do the AC-coupled ranges (BHA/BTA-G20) on either phase.** Per the [three-phase datasheet, V2.1 June 2026](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-5-30kW_Datasheet-AU.pdf), max charging power equals nominal AC across the whole three-phase range; the AC-coupled units have no PV input to blend at all. You should still set up the TOU schedules below for the other Method 4 benefits (precise grid-export control, your TOU survives, the HA smart-layer at peak), just don't expect a 35% charge-rate bump. See the [strategy guide's model compatibility section](../automations/globird/README.md#model-and-firmware-compatibility) for the full model tables.

If you're using **Method 2 or Method 3**, skip this guide. You don't need TOU schedules because HA's controlling the inverter directly.

## SolarGo vs SEMS+

GoodWe has two apps:

- **SolarGo** - the older consumer app. Still where some low-level functions live (notably, enabling Modbus TCP - see [prereq 01](./01_enable_modbus_on_inverter.md)).
- **SEMS+** - the newer end-user app and installer portal. GoodWe is migrating consumer features into SEMS+ from SolarGo, so this is where TOU setup now lives for most current installs.

**Use SEMS+ for TOU setup.** If you've previously set up TOU in SolarGo, the schedule may still be visible there but SEMS+ is where new features land and where TOU controls have the most polish. If you're on an older version of SEMS+ that doesn't show TOU, update the app first; if it still doesn't appear, fall back to SolarGo.

> **Installer password gotcha:** if you've set a custom installer password in SolarGo, **that password doesn't work in SEMS+**. The two apps don't share installer credentials. Some TOU options may be behind the SEMS+ installer-level login; if your SolarGo password gets rejected, you need a separate one for SEMS+. Contact your installer or set one up directly in SEMS+ if your account permits.

## Step 1 - Open SEMS+ and navigate to your inverter

Open the SEMS+ app, log in, and tap your plant / inverter. You should land on a dashboard showing live PV, battery, grid, and load.

Tap the settings cog / gear icon to enter the inverter's settings.

## Step 2 - Find the TOU section

In SEMS+, look for **"TOU"** or **"Time of Use"** under the inverter settings menu. Older app versions and some firmware revisions used the label "Economic Mode" for the same thing - if your app shows that instead of "TOU", it's the same feature. The Glossary covers the naming history if you're curious.

If you can't find it: the menu may be under "Advanced" or require an installer password (see the gotcha above about installer passwords differing between SolarGo and SEMS+). If TOU isn't there in SEMS+, fall back to SolarGo - some app version combinations still surface TOU there. The official [ESA user manual](https://admin.goodwe.com/Api/downloadFile?id=3105&mid=60&type=2) (July 2026) has a working-modes chapter with app screenshots if you want GoodWe's own walkthrough, and the Whirlpool threads ["Home Assistant setup with GoodWe inverter"](https://forums.whirlpool.net.au/thread/9xv6wp84) and ["GoodWe ESA - Setting export TOU with SOC limit"](https://forums.whirlpool.net.au/thread/9n111qlk) are the best places to ask if you're stuck.

## Step 3 - Make sure the inverter is in TOU mode

Before TOU schedules take effect, the inverter has to be in TOU / Economic mode (the schedule-based operation mode). Some app versions require you to explicitly select it; others let you configure schedules from any mode and apply them when you switch.

Set the active working mode to **TOU** (or **Economic Mode** if your app uses that wording). If the app warns about overwriting other settings, that's expected - this is the only mode that respects TOU schedules.

## Step 4 - Create the charge slot (free window)

Add a new schedule entry:

| Setting | Value |
|---|---|
| **Start time** | `12:00` (`11:00` on older plans - see below) |
| **End time** | `14:55` (`13:55` on older plans - not on the hour, see below) |
| **Action / Mode** | **Charge** |
| **SOC target** | `100%` (charge to full) |
| **Power source** | **Grid** (high priority) - or "Grid + PV" if your version separates them |
| **Days** | All days (Mon-Sun) |
| **Enabled** | Yes |

Save the slot.

> **Why these specific settings?**
> - **12:00-14:55, not 12:00-15:00.** The free window runs to 15:00, but the inverter doesn't stop on a dime - it takes roughly 30 seconds to wind down a full-rate grid charge after the slot ends. End the slot on the hour and that ramp-down tail lands *after* the free window, billed at the shoulder rate (~$0.37/kWh). Pulling at 10kW+, even half a minute of overrun is measurable, and it happens every single day. Ending five minutes early puts the entire wind-down inside the free window. The cost of the missing five minutes is nothing: on any normal day the battery hit 100% long before then, and the slot was just holding.
> - **12:00 start** matches the current GloBird Zero Hero free window (fact sheet effective 17 September 2026). Plans signed before then run 11:00-14:00 - use 11:00-13:55 instead. Your bill's tariff header lists the "Offpeak Usage" hours if you're not sure. On any other free-window plan, adjust both ends to match - keeping the ~5-minute early cut-off before the window closes.
> - **Charge to 100%** because LFP chemistry tolerates regular full charges and the BMS calibrates itself at the top end. Charging to less than 100% leaves money on the table during peak. (See the strategy guide's "Free window" section for detail and citation.)
> - **Grid priority** so the inverter prefers grid power for the charge (which is free during this window) and uses solar as a top-up. The opposite priority would consume your solar first and only top up from grid if solar wasn't enough - fine, but you'd export less.

## Step 5 - Create the discharge slot (peak window)

Add a second schedule entry. This one tells the inverter "during peak, you're allowed to discharge at full inverter output - HA will manage how much actually goes to the grid via the export-limit entity":

| Setting | Value |
|---|---|
| **Start time** | `18:00` |
| **End time** | `21:00` (or `20:00` if you're on the older GloBird plan) |
| **Action / Mode** | **Discharge** |
| **Power** | `100%` of inverter output |
| **SOC target** | A low number such as `10%` (HA's SOC guard at 17:56 is the actual floor) |
| **Days** | All days (Mon-Sun) |
| **Enabled** | Yes |

Save the slot.

> **On the per-slot Discharge SOC limit:** recent SEMS+ made this field genuinely enforce on most installs (it was a non-functional preview through mid-2026). For Method 4, **keep it low anyway** - a high in-app floor would fight HA's stepped brackets and floor guard, which are making a smarter version of the same decision from live SOC. The in-app floor is the right tool for [Method 1 (app-only)](../automations/globird/method1_app_only/) users; here it's just the last line of defence under HA's logic.

> **Critical concept: "discharge power" in SEMS+ TOU means *total inverter output*, not grid-export specifically.** A 10% setting on a 10kW inverter means 1kW total (house load + grid combined), not 1kW to the grid. That's why we set discharge power to 100% here and let HA's `number.goodwe_grid_export_limit` (set by the YAML's stepped SOC brackets - 5kW down to 1kW depending on battery headroom) be the precise grid-export lever. The inverter's full output covers house load *plus* the armed export rate to the grid.

> **Why a discharge slot at all?** Without it, the inverter is in self-consumption during peak. That works - the battery covers house load and the export limit caps grid export - but the inverter's output is then effectively capped at house demand. With the discharge slot at 100%, the inverter is willing to push house-load + 5kW to the grid in parallel, which is what you want during a peak window.

## Step 6 - Confirm timing doesn't collide with HA triggers

Method 4's HA automation has its own time triggers. Here's the full picture across one Zero Hero day:

| Time | What fires | Who runs it |
|---|---|---|
| 00:01 | Midnight reset (export tracker zeroed, fast-charge switch turned off as safety) | HA |
| 12:00 | Charge TOU slot starts (battery charges to 100% from grid + solar blended) - 11:00 on older plans | Inverter firmware |
| 14:55 | Charge TOU slot ends (5 min early so the inverter's ~30s wind-down stays inside the free window) - 13:55 on older plans | Inverter firmware |
| 17:56 | Pre-peak guard check (HA reads SOC, decides to arm export limit or block) | HA |
| 18:00 | Discharge TOU slot starts (inverter willing to discharge at full output) | Inverter firmware |
| 21:00 | Discharge TOU slot ends | Inverter firmware |
| 21:01 | HA peak_end (export limit restored, profit notification fires) | HA |

Tight, no overlaps, each system owns its own time slots. The 4-minute gap between 17:56 (HA arming) and 18:00 (TOU discharge starting) gives the inverter a moment to be ready before HA's export-limit value matters. The 1-minute gap between 21:00 (TOU discharge ends) and 21:01 (HA restores normal export limit) is the inverse - lets the inverter return to self-consumption before HA opens the export limit back up.

If you're on the older 18:00-20:00 plan, change the discharge slot end time to 20:00 *and* the HA `peak_end` trigger time to 20:01 in the YAML.

## Step 7 - Verify it took effect

The next free window (tomorrow, or right now if you're inside one), check the inverter's behaviour:

- Battery SOC should rise toward 100% throughout the window.
- Grid import should be substantial (5-13kW depending on your inverter, battery state, and current solar).
- Once SOC hits 100%, charging stops and the inverter holds - it does **not** drop into self-consumption and start discharging.

The next peak window:

- At 17:56 you should see a "Zero Hero Armed" notification from HA stating the bracket rate (assuming `input_boolean.zero_hero_enabled` is on and SOC is above the bottom export bracket).
- During peak, grid export should sit at the armed bracket rate (5kW on a full battery, less on a partial one); the inverter covers house load on top of that, so total inverter output = armed rate + house load. The armed rate is what crosses your meter to the grid, regardless of how house load moves. SOC should drop steadily.
- At 21:01 you should see a "Zero Hero Complete" notification with the night's profit calculation.

> **Don't be alarmed if `select.goodwe_inverter_operation_mode` reads "general" during peak.** On at least some firmware/integration combinations, that entity continues to report `general` even while a TOU discharge schedule is actively running and exporting to the grid. The TOU schedule operates underneath the headline operation mode; the entity doesn't necessarily flip to `eco` to reflect it. We confirmed this on a working install: operation mode showed `general` for days straight while the battery exported a clean 5kW across every peak window. So if you're debugging and tempted to conclude "my TOU setup isn't working because HA says general", check what actually matters instead - is the battery SOC dropping and is grid export sitting near your limit during peak? If yes, it's working regardless of what the mode entity says.

If the charge slot didn't fire - battery isn't charging during the window - check:

- The inverter's working mode is set to TOU (Step 3).
- The slot is enabled.
- The inverter clock is correct. Run the [`goodwe_time_sync.yaml`](../automations/goodwe_time_sync.yaml) automation manually from HA, or check the time on the inverter's local web interface, to make sure it hasn't drifted.

## Critical: do not run Methods 1 or 2 alongside this

We say this in the strategy README and we'll say it again here. Method 2 (and any operation-mode change in Method 3) **deletes both your TOU slots** ([Whirlpool thread "GoodWe ESA - Setting export TOU with SOC limit"](https://forums.whirlpool.net.au/thread/9n111qlk)). The first time HA writes "Eco mode" or "General mode" to `select.goodwe_inverter_operation_mode`, your carefully-set TOU configuration is gone.

If you're running Method 4, your YAML in HA should never touch the operation mode - and the [Method 4 automation in this repo](../automations/globird/method4_hybrid/globird_zero_hero.yaml) is designed exactly that way. Don't add additional automations that change `select.goodwe_inverter_operation_mode` while you're on Method 4.

## What you should have at the end of this guide

- SEMS+ set to TOU mode.
- A daily 12:00-14:55 (or 11:00-13:55) **charge** slot, target 100% SOC, grid priority.
- A daily 18:00-21:00 (or 18:00-20:00) **discharge** slot at 100% inverter power.
- Verified both slots fire (watch battery SOC climb during free, watch grid export during peak).
- No HA automations touching operation mode.

---

## AGL Battery Rewards TOU schedule

If you are on **AGL Battery Rewards** (QLD, Energex) instead of GloBird Zero Hero, use these two SEMS+ TOU slots (and follow the same SEMS+ navigation steps above, including keeping operation mode untouched by HA):

### Charge slot (off-peak window, 6.633c/kWh)

| Setting | Value |
|---|---|
| **Start time** | `11:00` |
| **End time** | `15:55` (5 min before 16:00 peak so the ~30s ramp-down stays in off-peak) |
| **Action / Mode** | **Charge** |
| **SOC target** | `100%` |
| **Power source** | **Grid** (high priority) / `100%` Grid Import Charging Power |
| **Days / Months** | All days (Mon-Sun), all months |

### Discharge slot (evening FiT window, 27c/kWh)

| Setting | Value |
|---|---|
| **Start time** | `17:00` |
| **End time** | `20:59` |
| **Action / Mode** | **Discharge** |
| **Power** | `100%` of inverter output (covers house first, exports the remainder) |
| **Discharge SOC limit** | `10%` for **Method 4** (blackout reserve - HA stops grid export at 20% while TOU keeps covering the house; expected to hold at 10% on current firmware <!-- TBC week 1: confirm in-TOU Discharge SOC limit holds at 10% on this firmware -->); or `20%` for **Method 1 (App-only)** |
| **Days / Months** | All days (Mon-Sun), all months |

Also set your on-grid depth of discharge (`number.goodwe_depth_of_discharge_on_grid`, or the on-grid depth-of-discharge setting in the app) to **90%** (leaving a **10%** blackout reserve).

### AGL daily timing overview (Method 4)

| Time | What fires | Who runs it |
|---|---|---|
| 00:01 | Midnight reset (clears skip and storm hold; fast-charging switch off) | HA |
| 11:00 | Charge TOU slot starts (battery charges to 100% on 6.6c off-peak + solar) | Inverter firmware |
| 15:55 | Charge TOU slot ends (5 min early for ~30s wind-down) | Inverter firmware |
| 16:59 | Pre-evening arm (HA verifies export-limit switch and sets `agl_max_export` or `0`) | HA |
| 17:00 | Discharge TOU slot starts (house first, remainder exported at 27c) | Inverter firmware |
| SoC &lt; floor | HA drops `number.goodwe_grid_export_limit` to `0`; TOU keeps covering house | HA + Firmware |
| 20:59 | Discharge TOU slot ends | Inverter firmware |
| 21:01 | HA restores `number.goodwe_grid_export_limit` to `agl_max_export` | HA |

Next: [First-run checklist](./09_first_run_checklist.md).
