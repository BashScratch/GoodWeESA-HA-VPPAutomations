# GoodWe ESA - Home Assistant VPP Automations

Home Assistant YAML, template sensors, and strategy guides for GoodWe ESA-series inverters connected to Virtual Power Plants or dynamic wholesale energy plans.

Current coverage: **GloBird Zero Hero** and **AGL Battery Rewards**. The repo is structured so other providers (Amber Electric, Energy Locals, and friends) can slot in cleanly when guides for them are written.

This is a work in progress. Things will change. Read the disclaimer at the bottom before wiring any of this into a live inverter.

**On a different VPP plan?** This repo covers **GloBird Zero Hero** (what the reference install ran on until December 2026) and **AGL Battery Rewards** (what the reference install cut over to in December 2026; week-one behaviour is marked TBC where live verification is still running). The structure is built to take more providers (Amber, Energy Locals, OVO, whatever). If you've worked out the windows/rates/quirks for another plan and want to write it up in this style, PRs are welcome. See [Contributing](#contributing-issues-suggestions) below for how a new provider folder should be shaped.

---

## Not using Home Assistant?

If you just want to set up your Time of Use schedule in the GoodWe app and be done with it, skip the rest of this introduction and go straight to **[GloBird Method 1: App-Only Baseline](./automations/globird/method1_app_only/)** or **[AGL Method 1: App-Only Baseline](./automations/agl/method1_app_only/)**. Both are complete standalone guides. No HA, no HACS, no YAML.

## Why this exists

Automating a GoodWe ESA needs a bit of structural planning. The method you use to send commands to the inverter dictates how it behaves, and getting it wrong can silently overwrite the SEMS+ schedule you painstakingly set up, or quietly throttle your charging capacity.

For example, a single-phase 10kW hybrid ESA can charge at up to 13.5kW by blending AC and DC power simultaneously (per GoodWe's own [ESA Series single-phase datasheet, V2.1 June 2026](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-3-10kW_Datasheet-AU.pdf), "Max. Charging Power" row for the GW9.999K-EHA-G20). Some automation approaches will silently cap this at 10kW because they only command the AC side. Note that this throughput advantage applies only to single-phase **hybrid** models: three-phase ESAs (ETA-G20) are limited to their nominal AC rating, and the newer AC-coupled ranges (BHA/BTA-G20) have no PV input to blend at all - see the strategy guide's [model compatibility section](./automations/globird/README.md#model-and-firmware-compatibility).

To navigate these hardware quirks we've mapped out four approaches. The first is the app-only baseline above. The other three rely on Home Assistant, with different trade-offs between charging throughput, system complexity, and how much you trust an experimental HACS integration to survive the next firmware update. Pick the one that aligns with your tolerance for fiddling.

## Why use HA at all?

A fair question. GoodWe is actively shipping firmware and app updates - the 13.5kW combined AC+DC charging capability has been rolling out via firmware from around April 2026, although availability is uneven (some users have it on the standard OTA, others have had to ask Level 2 support for a standalone firmware push, and some recent firmware releases have shipped without it - it's a mishmash). Their L2 support is responsive when contacted directly. They've also been gradually migrating consumer features from the older **SolarGo** app into the newer **SEMS+** app, so we recommend SEMS+ for new setups (SolarGo still works for everything covered in this guide if you're already comfortable there). A lot of what HA adds here (precise grid-export control during peak, conditional SOC guards, profit notifications keyed to your tariff structure) is reasonably likely to land in SEMS+ itself eventually. That's already happening in pieces: the TOU dialog's per-slot Discharge SOC limit went live for most installs in mid-2026, and GoodWe's **AI mode for SEMS+** ("AI-Optimized. Every kWh, Every Moment") has started shipping. SEMS+ v2.8.0 (August 2026) launched it as Cloud EMS for EU ESA installs, and Australian accounts are now seeing an **intelligent mode** that builds scenes and changes inverter settings for you - PV forecasting from weather data and history, load forecasting learned from your household's habits, and re-optimisation of the charge/discharge strategy against tariff curves. We haven't tested it against the methods here yet, and the marketing is aimed squarely at dynamic-tariff plans, so how much it offers a fixed-window plan like Zero Hero remains to be seen. One caution in the meantime: because it changes inverter settings on its own, don't run it alongside any method in this repo - it could rewrite the TOU schedule Methods 1 and 4 depend on, or fight HA's writes, much like Method 2's operation-mode changes do. We'll test it and report back honestly. This repo is filling a gap that exists today, not staking out a permanent moat. If GoodWe ships those features in the app, by all means use them - the goal is the energy-bill outcome plus the niceties (notifications, profit reporting, dashboards), not the HA setup as an end in itself.

Until then, the smart layer this repo provides (read live SOC, decide whether to arm peak export, set a precise grid-export wattage, calculate nightly profit, fire notifications you can act on) adds to what SolarGo and SEMS+ already do. That's the case for HA in this specific project.

---

## The four methods, at a glance

| Method | Approach | Needs HA? | Free-window charge rate | SEMS+ schedules | Recommended for |
|---|---|---|---|---|---|
| **Method 1: App-only** | Two TOU slots in SEMS+, nothing else | No | Up to 13.5kW (single-phase 10kW model) | Created in app, owned by app | Simplest possible setup, or first-time users learning TOU |
| **Method 2: Standard Eco Mode** | HA toggles Eco Mode on/off | Yes (HACS) | ~10kW (AC only) | **Overwritten** | People who want HA in charge and don't care about SEMS+ schedules |
| **Method 3: EMS RAM Commands** | HA pokes EMS RAM registers | Yes (HACS) | ~10kW (AC only) | Preserved | Users wanting full HA-driven control, especially as a stepping stone to dynamic-pricing plans (Amber etc) |
| **Method 4: Hybrid General Mode** | SEMS+ TOU + HA enforces limits | Yes (HACS optional) | **~13.5kW (AC + DC blended, single-phase 10kW model)** | Preserved | **Most people on Zero Hero. The rounded approach - this is what we recommend on balance.** |

Full explanation of each, and why Method 4 is the rounded recommendation on balance: see **[automations/globird/](./automations/globird/)**.

---

## What's in this repo

```
.
├── README.md                                 <- you are here
├── LICENSE                                   <- MIT
├── GLOSSARY.md                               <- terminology mapping (GoodWe/SolarGo/HA/GloBird)
├── automations/
│   ├── ev_free_window_reminder.yaml          <- nudge yourself to plug in the EV
│   ├── goodwe_battery_fault_alert.yaml       <- critical BMS alerts on your phone
│   ├── goodwe_time_sync.yaml                 <- keeps the inverter clock honest
│   ├── agl/                                  <- AGL Battery Rewards strategy + automations
│   │   ├── README.md                         <- strategy guide + helpers overview
│   │   ├── method1_app_only/                 <- Method 1 (app-only baseline)
│   │   ├── method4_hybrid/                   <- Method 4 (Hybrid, recommended)
│   │   └── agl_export_revenue.yaml           <- optional nightly export-revenue calculator
│   ├── globird/                              <- GloBird Zero Hero strategy + automations
│   │   ├── README.md                         <- strategy guide + helpers setup
│   │   ├── method1_app_only/                 <- Method 1 (app-only baseline)
│   │   ├── method2_standard/                 <- Method 2 (HA, standard Eco Mode)
│   │   ├── method3_ems/                      <- Method 3 (HA, EMS RAM commands)
│   │   ├── method4_hybrid/                   <- Method 4 (Hybrid, recommended)
│   │   └── zero_grid_credit_watchdog.yaml    <- daily-credit protection automation
│   ├── tesla/                                <- optional Tesla charge orchestration (Teslemetry)
│   │   └── agl/                              <- AGL Battery Rewards variants
│   └── advanced/                             <- optional advanced layer
│       ├── README.md
│       ├── battery_soc_cap_manager.yaml      <- SOC cap + fortnightly calibration charge
│       ├── battery_set_soc_cap_script.yaml   <- its verify-the-write script
│       ├── grid_outage_response.yaml         <- load shedding when the grid drops
│       ├── grid_voltage_sag_alert.yaml
│       ├── grid_voltage_soak.yaml
│       ├── inverter_thermal_management.yaml
│       └── lfp_calibration_charge.yaml
├── prerequisites/                            <- start-here guides for first-time setup
│   ├── README.md
│   └── 01-09 numbered guides
└── sensors/
    ├── README.md
    ├── agl_battery_rewards_sensors.yaml      <- AGL import/export price sensors
    ├── globird_zero_hero_sensors.yaml        <- live profit + export-price tracking
    ├── globird_cost_tracking.yaml            <- optional $/h actual-cost sensors
    └── goodwe_polarity_fix.yaml              <- corrects sign convention on affected firmware
```

### General automations (only if you're on Methods 2-4 - Method 1 is app-only and has no HA automations)
- **[EV Free Window Reminder](./automations/ev_free_window_reminder.yaml)** - pings you 15 minutes before the free window opens if the EV isn't plugged in yet, so you don't miss it.
- **[GoodWe Time Sync](./automations/goodwe_time_sync.yaml)** - syncs the inverter clock to HA once a day. If the inverter's clock drifts away from HA's (and the rest of the world's), TOU schedules start firing at the wrong times and HA's triggers stop matching the inverter's behaviour. Drift is the quiet killer of TOU schedules.
- **[GoodWe Battery Fault Alert](./automations/goodwe_battery_fault_alert.yaml)** - fires a critical notification if the BMS reports an error or warning. Your battery failing quietly is not the vibe.

### Provider-specific
- **[GloBird Zero Hero strategy + automations](./automations/globird/)** - the four methods (one app-only, three HA-driven) and when to use which.
- **[AGL Battery Rewards strategy + automations](./automations/agl/)** - Method 1 (app-only) and Method 4 (Hybrid) for AGL's 11:00-16:00 off-peak and 17:00-21:00 evening FiT windows.

### Optional advanced automations
- **[Advanced automations](./automations/advanced/)** - protective and quality-of-life additions (battery SOC cap with fortnightly calibration charge, grid-outage load shedding, grid-voltage soaking and sag alerts, inverter thermal management, LFP calibration tracker, polarity-fix template sensor). Optional layer on top of any of the four methods.
- **[Tesla charge orchestration](./automations/tesla/)** - for households charging a Tesla at home, via the Teslemetry integration. Aims the car at the free window with dynamic amps (throttled so the house battery still hits its own charge target), blocks charging during peak with a one-tap override, trickles from the house battery overnight behind two reserve floors, and tracks the savings in dollars and petrol-equivalent terms. If you install this, its SOC-aware reminder replaces the generic EV reminder above.

### Dashboard sensors
- **[Zero Hero live sensors](./sensors/)** - template sensors for "how much have I exported in the current peak window", "how much have I made tonight", and "what does a kWh of export earn right now" ($0.00 for 17 hours of the day, which surprises people). Plus an optional actual-hourly-cost pair that prices imports, exports, the supply charge, and the daily credit into one live $/h figure.

---

## How to use this

1. Read the [GloBird strategy guide](./automations/globird/) and pick a method.
2. Create the required helpers (detailed in the strategy guide).
3. Copy the YAML from the method folder you picked.
4. In Home Assistant, go to **Settings > Automations & Scenes**, create a new automation, click the three dots, choose **Edit in YAML**, and paste.
5. Use `Ctrl+F` to find every `# EDIT:` comment in the pasted code. Replace the placeholder entity IDs with the real ones from your own HA setup. This step is not optional. Skipping it means the automation will do nothing, or worse, do something unexpected to an entity that happens to share a name.
6. **Do the EDIT replacements BEFORE you save.** Home Assistant strips all comments (anything after a `#`) when it saves an automation. So once you save, the `# EDIT:` markers are gone and you've lost your "here's the line I need to come back to" landmarks. If you save first and then try to come back, you'll be scanning the whole YAML by eye looking for placeholders. Make every replacement in one pass while the comments are still visible.
7. Save, enable, and watch the first few days of runs to make sure it behaves.

---

## About entity naming

There are two GoodWe integrations for Home Assistant: the **native** one bundled with HA (read sensors, basic mode control), and the **experimental HACS** one by [mletenay](https://github.com/mletenay/home-assistant-goodwe-inverter). The HACS integration is a **layer over the native one**, not a replacement - it adds the active-control entities the native integration doesn't expose (Eco Mode power, EMS, fast-charging switch) while leaving the native sensors and entities in place. Per mletenay's README, you can uninstall HACS at any time and the native integration takes over seamlessly with your existing entity history preserved. The mletenay integration is well-maintained and ships fast updates when GoodWe firmware shifts; treat it as production-quality with the standard "experimental" caveat that it pokes registers GoodWe doesn't officially document.

Your actual entities may also be suffixed with `_2` (or `_3`, `_4`...) if you've installed and removed an integration before. HA reserves the original entity ID for the deleted instance and appends a number to the fresh one. So if the YAML examples reference `sensor.goodwe_battery_state_of_charge` and your install shows `sensor.goodwe_battery_state_of_charge_2`, that's the cause.

Every `# EDIT:` marker in the YAML is a place where you should double-check the entity exists in your setup before trusting it. Go to **Developer Tools > States** in HA and search for `goodwe` to see what your install exposes.

**The active-control entities live in the HACS integration, not the native one.** Specifically:

- `number.goodwe_eco_mode_power` - the magnitude for forced charge/discharge in Eco Mode. **Method 2 needs this.**
- `switch.goodwe_fast_charging_switch` - force-charge from grid right now. **Method 4's midnight reset uses this** as a safety net (wrapped in `continue_on_error: true`, so Method 4 itself runs fine native-only - the line just no-ops if the entity isn't there).
- `select.goodwe_ems_mode` and `number.goodwe_ems_power_limit` - direct RAM-level mode and power. **Method 3 needs both.**

So Methods 2 and 3 require HACS. Method 1 (app-only) doesn't use HA at all so HACS doesn't apply. Method 4 will run on the native integration alone, but installing HACS too is recommended (no harm, and you get the safety-net line working).

## A concept worth understanding before you start: "discharge power" vs "grid export"

In SEMS+ (and SolarGo) TOU settings, **"discharge power" is total inverter output**, not grid-export specifically. A 10% setting on a 10kW inverter means 1kW total (house load + grid combined), not 1kW to the grid. This trips up a lot of people setting up VPP automations.

This is why Method 4 splits responsibility the way it does: the SEMS+ TOU discharge slot is set to 100% (give the inverter full headroom), and HA's `number.goodwe_grid_export_limit` is the precise lever for grid export. Method 1 with the app-only baseline TOU inherits the imprecision, but Andrew Palmer's Soft Power Limit setup (covered in the Method 1 README) gets around this for users who don't want HA at all. Method 2 also uses "total discharge" semantics and inherits the imprecision; Method 3 uses EMS-mode export semantics which behave similarly.

---

## Contributing, issues, suggestions

Open an issue on GitHub for bugs, corrections, or "this entity doesn't exist any more" reports.

**Adding a new VPP provider?** PRs welcome. The repo is deliberately structured so a new plan slots in without touching GloBird's files:

- **New automations** go in their own folder: `automations/{provider}/` (e.g. `automations/amber/`), mirroring how `automations/globird/` and `automations/tesla/` are laid out - a strategy README explaining the plan's windows and rates, then per-method subfolders if the plan needs more than one approach.
- **New template sensors** go in `sensors/`, named after the plan (`amber_shift_sensors.yaml` or similar) - see the note in [sensors/README.md](./sensors/README.md#adding-support-for-other-providers).
- **Match the existing voice**: practical over academic, plain about trade-offs, every `# EDIT:` marker pointing at a real entity (not an invented one). The [GLOSSARY](./GLOSSARY.md) and any of the GloBird docs are the style reference.
- **Cite your sources.** If a rate, window, or inverter behaviour claim comes from your welcome pack, a forum thread, or a manufacturer datasheet, link it - this repo tries to back its numbers rather than assert them.
- Doesn't need to be perfect or complete on the first pass - a Method-1-equivalent app-only baseline for a new provider is a useful contribution on its own, same as this repo started with GloBird.

If you're not sure whether something fits, open an issue first and we can figure out the shape together before you write a folder's worth of YAML.

---

## Disclaimer

These automations are provided as-is under the MIT [LICENSE](./LICENSE). They're designed to be sensible, but they send commands to expensive hardware that sits on your grid connection. Always test while watching what happens. I'm not liable for surprise grid charges, confused batteries, hardware wear, or your inverter developing an attitude.

Test it on a day you're home. Watch the first cycle. Read the logs. If something feels wrong, disable the automation and work out why before re-enabling.
