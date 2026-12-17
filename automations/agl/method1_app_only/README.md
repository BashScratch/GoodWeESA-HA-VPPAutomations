# Method 1: App-only (AGL Battery Rewards, no Home Assistant)

> Before you start: read the [AGL strategy guide](../README.md) for the tariff overview and why Method 4 is recommended if you run Home Assistant. For app terminology, see the [Glossary](../../../GLOSSARY.md).

This is the standalone GoodWe **SEMS+** setup for AGL Battery Rewards. No Home Assistant, no HACS, no helpers, no YAML. SolarGo also works for everything here, though GoodWe is migrating consumer features into SEMS+ so we use SEMS+ as the primary path (note that SolarGo and SEMS+ do not share installer passwords - see [prereq 08](../../../prerequisites/08_sems_tou_schedule.md)).

## What this method does

Set the inverter's working mode to **TOU** (called "Economic Mode" on older app versions) and create two schedule slots:

### 1. Charge slot (11:00-15:55)

| Field | Value |
|---|---|
| **Start Time** | `11:00` |
| **End Time** | `15:55` (five minutes before 16:00 peak) |
| **Action / Mode** | **Charge** |
| **Charge Cut-off SOC** | `100%` |
| **Grid Import Charging Power** | `100%` |
| **Repeat** | All months, all days (Mon-Sun) |

**Why end at 15:55 instead of 16:00?** The inverter takes roughly 30 seconds to wind down a full-rate grid charge after the slot ends. Ending on the hour pushes that ramp-down tail past 16:00 onto 45.386c/kWh peak rates every day. Ending five minutes early keeps the wind-down inside the 6.633c/kWh off-peak window while losing next to nothing on a normal day (see [prereq 08](../../../prerequisites/08_sems_tou_schedule.md) for the full explanation).

### 2. Discharge slot (17:00-20:59)

| Field | Value |
|---|---|
| **Start Time** | `17:00` |
| **End Time** | `20:59` |
| **Action / Mode** | **Discharge** |
| **Discharge Power** | `100%` (see below) |
| **Discharge SOC limit** | `20%` (tune to your overnight load) |
| **Repeat** | All months, all days (Mon-Sun) |

### 3. Overnight floor and outage reserve (depth of discharge)

In the app's battery settings (separate from the TOU dialog - the exact menu name varies between app versions), set your on-grid depth of discharge to **90%** (a **10%** overnight floor). This sits underneath the 20% TOU Discharge SOC limit so the battery can still cover overnight shoulder loads down to 10% after 21:00.

Set the backup (off-grid) depth of discharge a few points higher, for example **95%**. Only the gap between the two is kept for a blackout: if both match, a grid drop at 3am finds the battery on its floor with nothing left to carry the house. See the [strategy guide](../README.md#overnight-floor-and-outage-reserve-two-dod-settings) for more.

## Important concepts and trade-offs

- **The 20% gap before 21:00:** With an app-only 20% Discharge SOC limit, once the battery hits 20% during 17:00-20:59 the TOU discharge slot is expected to stop discharging completely, leaving the house importing from the grid at **45.386c/kWh** until 21:00. We haven't run Method 1 on the reference install, but its Method 4 data shows how often this would bite: the battery reached 20% between 20:28 and 20:50 on every normal night of its first fortnight. With a similar pack and evening load, expect the last 10-30 minutes of most evenings on 45c grid power. (This is the main reason [Method 4 (Hybrid)](../method4_hybrid/) exists: HA drops only the grid export limit to `0` at 20% while keeping the TOU slot at 10%, so the battery keeps covering the house through to 21:00.)
- **"Discharge power" means total inverter output, not grid export.** Setting Discharge Power to 100% lets the inverter cover household load first and send the remainder to the grid up to your inverter rating or site export limit.
- **Export limits in SEMS+:** Your site export limit (configured at install or via installer Soft Power Limit in SolarGo) still caps grid export. SEMS+ has an in-TOU **Export Power Limit** field that is rolling out unevenly across accounts and firmware revisions - if yours shows it and you want to cap export below your site approval, test one evening before relying on it (see [Method 1 GloBird](../../globird/method1_app_only/) for the full Soft Power Limit notes).
- **No dynamic nights:** No one-tap skip, no 45% storm hold, no Away Mode floor, and no nightly revenue notification.

If you decide later that you want HA to hold the 20% floor without importing at 45c before 21:00, move to **[Method 4 (Hybrid)](../method4_hybrid/)** - you keep the charge slot as-is and only lower the discharge slot's Discharge SOC limit from 20% to 10%.
