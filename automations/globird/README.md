# GloBird Zero Hero - Strategy Guide & Automations

This folder contains four methods for managing a GoodWe ESA hybrid inverter on the **GloBird Zero Hero** plan. Method 1 is app-only (no Home Assistant required). Methods 2, 3, and 4 add HA on top in different ways.

> **Last verified on a live install: November 2026.** The reference install this guide was built and tested on moved from GloBird to AGL Battery Rewards in December 2026. Everything here was checked against it up to then, but later changes to the Zero Hero plan or the GoodWe apps won't be picked up first-hand. If you're on Zero Hero and something has drifted, an issue or PR is welcome.

Start here before copying any YAML. The wrong method for your setup will either break your SEMS+ schedules or, in the worst case, miss the peak window entirely and quietly cost you money.

---

## The plan, in two sentences

Zero Hero has a **free window** (12:00-15:00 on the current offer, 11:00-14:00 on older plans) where importing costs nothing, and a **peak window** (18:00-20:00 or 18:00-21:00 depending on when you signed up) where exporting pays you a premium rate on the first 10-15 kWh, plus a flat daily credit if you import nothing during the window.

The goal of the automations is to maximise what you earn in the peak window without cooking your battery or missing the free charge.

---

## How the windows work

### Free window (12:00 PM - 3:00 PM on the current offer)

Power from the grid is free. The automation force-charges the battery to 100% from grid power if solar isn't keeping up.

**Which window do you have?** GloBird reissued Zero Hero for new sign-ups with a fact sheet effective 17 September 2026 ([Energex fact sheet](https://www.globirdenergy.com.au/shared-assets/Energy_Fact_Sheets/GLO1171782MRE1_QLD_CZ2.pdf)). It moved the free window to **12:00-15:00** and made only the **first 50 kWh** imported in it each day free (27.5c/kWh after that). Plans signed before then - including the reference install this guide is built on - run **11:00-14:00**. Your bill's tariff header spells out the "Offpeak Usage" hours. Everything in this repo defaults to the current offer, and every time that depends on the window carries an `# EDIT:` marker giving the older 11:00-14:00 value.

**The 50 kWh cap** won't trouble most homes, but it can bite the setups this guide attracts: a 10kW ESA charging flat-out from the grid takes 30 kWh in the window before the house and an EV get a share, and a 7kW car charger adds 21 kWh on its own. If your battery plus EV plus house use routinely tops 50 kWh in the window, check the off-peak line on your first bill under the new offer.

**Charging LFP to 100% - generally fine.** GoodWe ESA batteries use LFP (Lithium Iron Phosphate) chemistry, which is well known to tolerate high state-of-charge significantly better than older NMC or Li-ion packs. LFP also benefits from periodic full charges because its flat discharge curve makes voltage-based SOC estimates drift over time; a full charge resets the BMS coulomb counter and keeps the SOC reading honest. (If you want to read deeper on the cycle-life difference between LFP and NMC chemistries, [this Sandia / J. Electrochem. Soc. study](https://iopscience.iop.org/article/10.1149/1945-7111/abae37) is one of the more cited references - though their specific test conditions don't perfectly mirror the Zero Hero usage pattern, so treat it as background reading rather than a direct number we're claiming applies here.)

What the warranty actually says (and doesn't): we audited the current [GoodWe Australia/NZ residential battery warranty document](https://www.goodwe.com.au/Ftp/EN/Downloads/ZUO/GW_BAT-5-8_Warranty-AU.pdf) (Rev 1.0, July 2025 - covers GW5.1-BAT-D and GW8.3-BAT-D in both G20 and G21 revisions; these are the Lynx D modules most ESA installs stack to make their usable capacity) and the commercial-ESA warranty document (Rev 1.2, October 2025, covers the GW125/261-ESA-LCN-G10 industrial cabinet). **Neither document specifies a recommended SOC operating range** - there is no "stay between 10% and 90%" rule. Earlier drafts of this guide stated one; we've corrected that. What the residential warranty does specify:

- **10 years to 70% of Usable Energy retained, OR** the Minimum Through Output Energy (3 MWh per kWh of usable capacity), whichever comes first.
- *"This Warranty covers a capacity equivalent to one full cycle per day."* So the warranty is designed around households that cycle the battery roughly once a day. The document doesn't say more than one cycle a day voids coverage; it says coverage is sized at that rate.
- **Capacity expansion is warranty-supported, with no production-date matching requirement** ("Support capacity expansion, unlimited production time"). If you're eyeing a row of the sizing table below and wondering whether you can start smaller and add modules later - the warranty explicitly allows it, with the throughput tally accumulated on actual capacity. The one procedural ask: run a full charge/discharge cycle with the inverter after expanding, to recalibrate.
- The battery's "Usable Energy" sits inside a slightly larger physical-cell capacity (e.g. 8 kWh usable vs 8.32 kWh rated on the GW8.3-BAT-D-G20), so the "100%" you see in SEMS+ or HA is approximately 96-98% of the cell range. The buffer is small (a few percent), not huge.
- Cell voltage range 2.85V-3.6V, conservative on both ends versus LFP's broader 2.5V-3.65V envelope.
- Housekeeping fine print worth knowing: faults must be reported within two weeks of appearing and claimed within a month, and batteries must be installed within 6 months of production (with storage-condition rules if not).

The newer 6.0/9.0kWh modules from the June 2026 datasheets are **not** listed in that warranty document, and as of August 2026 no separate AU warranty for them has appeared on GoodWe's download centre - so if you're quoted those modules, ask the installer for their warranty terms in writing before applying any of the throughput math below.

The inverter side, for completeness: every current ESA model - single- and three-phase, hybrid and AC-coupled (EHA/ETA/BHA/BTA-G20) - carries a **10-year inverter warranty** per the [AU/NZ inverter system warranty](https://www.goodwe.com.au/Ftp/EN/Downloads/ZUO/GW_ESA-5-30kW_Warranty-AU-C.pdf) (Rev 5.8, December 2025). The discontinued ESA 5048 sits on the older 5-year tier, if you're buying second-hand.

How does Zero Hero compare to that 1-cycle-per-day design rate? It depends on your battery size and which Zero Hero strategy you're running:

- **Self-consume focus.** Battery covers household load that solar and the free window don't pick up. No (or minimal) Super Export. Makes sense when the battery is too small to do both. Critically, self-consumption is more valuable per kWh than Super Export: covering peak load avoids ~$0.50/kWh of imports (QLD ZEROHERO peak rate), covering shoulder load avoids ~$0.37/kWh, vs Super Export earning $0.10/kWh. So a small-battery user who runs out covering household and then has to buy peak imports loses more than they would have earned by exporting. Per [AER residential consumption benchmarks (December 2020, the most recent published before the program was discontinued in 2023)](https://www.aer.gov.au/industry/registers/resources/guidelines/electricity-and-gas-consumption-benchmarks-residential-customers-2020), Australian households average ~15 kWh/day nationally, climbing to ~19 kWh/day for a three-person household, ~21 kWh/day for four, and ~25 kWh/day for five or more. Once solar and the free-window grid coverage subtract their share, the battery typically picks up somewhere in the range of ~6-15 kWh/day. Adjust the self-consume column in the table if your household is significantly heavier or lighter.
- **Self-consume + Super Export.** Battery covers household *and* pushes the Super Export cap (15 kWh on the current GloBird plan; 10 kWh on older grandfathered plans) to grid during peak. The economically right pattern when the battery has enough headroom to do both. On a battery smaller than your household discharge demand, prioritising export over self-consume is a net loss because exported kWh earn less than self-consumed kWh save.

For a smaller battery, the strategies converge because total daily discharge is capped at your usable kWh anyway. For a larger battery, the two paths diverge: self-consume floors out around your household's discharge demand (~12 kWh/day typical), while export-plus-self-consume can push to ~27 kWh/day.

| Usable | Typical stack | Self-consume focus (kWh/day discharge) | Self-consume + Super Export (kWh/day discharge) | Years to throughput cap (self-consume to export+) |
|---|---|---|---|---|
| 5 kWh | 1 × GW5.1-BAT-D | 5 (battery-cap, all to household) | 5 (battery-cap, no headroom to also export) | 8.2 to 8.2 |
| 8 kWh | 1 × GW8.3-BAT-D | 8 (battery-cap, all to household) | 8 (battery-cap, no headroom to also export) | 8.2 to 8.2 |
| 16 kWh | 2 × GW8.3-BAT-D | 12-14 (household demand) | 16 (battery-cap, household + small export) | 9.4 to 8.2 |
| 24 kWh | 3 × GW8.3-BAT-D | 12-14 | 22 (near-cap, full household + most of Super Export) | 14.1 to 9.0 |
| 32 kWh | 4 × GW8.3-BAT-D | 12-14 | 27 (household + full Super Export) | 18.8 to 9.7 |
| 40 kWh | 5 × GW8.3-BAT-D | 12-14 | 27 | 23.5 to 12.2 |
| 48 kWh | 6 × GW8.3-BAT-D | 12-14 | 27 | 28.2 to 14.6 |

(GW5.1-BAT-D stacks of 1-6 modules give 5, 10, 15, 20, 25, 30 kWh usable. Same math applies - the 5.1 modules are also rated at 3 MWh/kWh throughput.)

Read: **small batteries (≤16 kWh) on either strategy cycle at or near the warranty's design rate of 1/day**, so the throughput cap fires around year 8 just inside the 10-year time trigger. **Medium-to-large batteries (24 kWh+) on the self-consume strategy sit well below the design rate** and the throughput cap stretches way past 10 years - time and the 70% capacity floor will bind first. **The same batteries on the export-plus-self-consume strategy** push the throughput cap back down toward year 9-15 depending on size. To estimate your own runway: pull your average daily battery discharge from HA over a couple of months, then divide your battery's lifetime throughput budget (3 MWh × your usable kWh) by your annual discharge.

If you'd rather stay deliberately conservative on any battery size, set your TOU charge target to 90% instead of 100%. The LFP wear difference between 90% and 100% top-of-charge is small but the daily throughput drops a touch, which extends your runway. You'll miss a little Super Export headroom in the peak window in exchange.

### Peak window (6:00 PM - 9:00 PM)

Grid import is expensive. GloBird offers two stacked rewards during this window: a **Super Export top-up** that pays $0.10/kWh total for the first 15 kWh exported (current cap; older plan grandparents will see a 10 kWh cap with an 8pm end time instead of 9pm), and a daily **Zero-Grid credit** of $1.00 if your imports during the peak window stay below the threshold (0.03 kWh per clock hour, per the current GloBird key-conditions document - note it's a per-hour cap assessed from meter interval data, so one bad hour forfeits the credit even if the other two were clean. It's a tolerance for inverter standby and brief loads, not a zero-import requirement). All rates quoted here are from the QLD (Energex) ZEROHERO fact sheet effective 17 September 2026; plans signed earlier carry the 1 July 2026 review's figures (50.6c peak, 38.5c shoulder, $1.738/day supply) until GloBird moves them. **Rates and thresholds vary by state and plan version** - GloBird reviews existing customers' rates on 1 Jan and 1 Jul each year and publishes new plan versions for new sign-ups in between - so check your own welcome pack or bill for what applies to you. The July 2026 review is a good example of why the rates live in helpers: feed-in dropped from $0.15/$0.05 to $0.10/$0.02 while peak import climbed - four number edits in the HA UI, zero YAML changes.

For context on what self-consumption pays vs Super Export, here are the QLD ZEROHERO rates from that same pack:

| What 1 kWh of battery does | Value |
|---|---|
| Cover house at peak (6pm-9pm) - avoids peak grid import | $0.495/kWh |
| Cover house at shoulder (most other times outside the free window) | $0.3685/kWh |
| Export at peak (6pm-9pm, up to 15 kWh) - Super Export | $0.100/kWh |
| Export 4pm-11pm outside peak - standard feed-in | $0.020/kWh |
| Export 11pm-4pm - standard feed-in | $0.000/kWh |

So **the most valuable thing a battery can do at peak is cover household load** ($0.495/kWh saved), not export ($0.10/kWh earned). Super Export pays about a fifth of what avoiding a peak import does. This means the rational priority order for any battery on Zero Hero is:

1. Cover all household load during the peak window (6-9pm).
2. Cover all household load at shoulder rates (mostly evening + overnight + early morning).
3. Export any remaining surplus at peak, up to the 15 kWh Super Export cap.
4. Anything left after that, don't bother - the post-cap rate is $0.02/kWh at best, often $0.00.

**The sweet spot is "cover household first, then hit the Super Export cap exactly with the surplus"**, not dumping the entire battery to grid. At the current 15 kWh cap that's 15 × $0.10 = $1.50 from Super Export plus the $1 Zero-Grid credit = $2.50/day for doing nothing, before the avoided-import savings from covering household. On an older 10 kWh plan it's $1.00 + $1 = $2.00/day.

**Critical Peak events (new on the September 2026 offer).** The fact sheet adds a **Critical Peak-Export Credit** of $1/kWh for anything you export during an event GloBird declares, and a **Critical Peak-Import Credit** of 5c/kWh for imports during an import event. GloBird picks the timing and sends a notice; your meter needs 5-minute interval data. At $1/kWh an export event beats everything else in this guide by an order of magnitude, so when a notice lands, the manual play is: make sure the battery goes in full, and raise `number.goodwe_grid_export_limit` (with its master switch on) for the event window. Nothing in this repo automates events yet - they arrive as a notice, not as a signal HA can read.

---

## A word on what HA can and can't tell the inverter to do

To pick a method, you need to know two things about how the inverter responds when HA sends commands.

**1. HA can only command the AC side.** The GoodWe ESA's 10kW model (GW9.999K-EHA-G20) can charge the battery at up to **13.5kW** when the firmware combines grid AC and solar DC simultaneously. This is published spec - see GoodWe's official ESA Series datasheet, "Max. Charging Power" row ([GoodWe ESA Series single-phase datasheet PDF, V2.1 June 2026](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-3-10kW_Datasheet-AU.pdf)). The inverter's nominal AC power is 9.999kW; the extra ~3.5kW comes from solar DC bypassing the AC stage and going directly to the battery via the MPPTs. The HA-facing API only exposes AC-side controls (Eco Mode, fast-charging switch, EMS power limit), so a HA-driven charge tops out around 10kW. A SEMS+ TOU schedule, by contrast, lets the firmware orchestrate both inputs and gives you the full 13.5kW. Community confirmation of the same effect: Whirlpool thread "Goodwe ESA maximum charge rate?", explanation by user **nutttr** with confirmation from **Zerosignal** ([thread link](https://forums.whirlpool.net.au/thread/9kppp8k2)).

The throughput gap (10kW vs 13.5kW) matters most if you have a large battery (around 48kWh and up) where 30kWh in 3 hours doesn't fill it, or if you're charging an EV during the free window. With concurrent EV charging the architecture detail matters: the battery prefers DC (solar), so AC capacity can be redirected to the EV while the battery still gets full charge from PV. On a smaller battery (say 13.5kWh) with no EV, you'll be at 100% well before the window closes either way, so the gap is largely academic.

**2. Changing operation mode from HA deletes any TOU schedule you set in the app.** When HA writes "Eco mode" or "General mode" to `select.goodwe_inverter_operation_mode`, it overwrites the TOU schedule slot stored in the inverter's persistent storage. Documented by user **jcorney** on Whirlpool ("my idea of switching between eco and general modes was sound in theory but when you got back from eco to general it deletes the TOU config") in the thread ["GoodWe ESA - Setting export TOU with SOC limit"](https://forums.whirlpool.net.au/thread/9n111qlk). This is why a lot of people try a "simple HA automation" and report their SEMS+ schedule mysteriously broke.

There's also a hypothetical wear concern with frequent operation-mode writes. Whether the inverter stores these in EEPROM or flash (community discussion uses both terms - the underlying chip type isn't documented publicly), the typical write-cycle rating is 100,000+ cycles. At the rate HA fires mode changes (a handful per day at most), that's likely more than the inverter's service life. No bricked-inverter cases have surfaced in the community. Treat it as "no upside to writing persistent storage when you don't have to" rather than a concrete risk.

These facts shape Methods 2-4 below. **Method 1** sidesteps both by not using HA at all - the inverter's TOU schedule does everything, no HA mode writes, no HACS. **Method 2** accepts both consequences for the sake of HA simplicity. **Method 3** dodges the schedule-deletion issue by using EMS RAM registers (a separate entity, never touches operation mode), but is still capped at the 10kW AC ceiling because HA still can't ask for DC blending. Only **Method 4** dodges all of it, by leaving operation mode alone *and* delegating the charge to a SEMS+ TOU schedule that the inverter firmware can run at the full 13.5kW.

---

## Model and firmware compatibility

GoodWe publishes two ESA datasheets - one for single-phase, one for three-phase. The two product lines have different architecture, and the throughput rationale for Method 3 lands very differently on each.

### Single-phase ESA - charge rates by model

From the official [ESA Series 3-10kW single-phase datasheet, V2.1 June 2026 AU edition](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-3-10kW_Datasheet-AU.pdf) (charging figures unchanged from the April sheet this guide previously cited; the June revision adds a max-discharge column):

| ESA model | Nominal AC | Max battery charging power | Max battery discharging power |
|---|---|---|---|
| GW3K-EHA-G20 (3kW) | 3.0kW | 4.5kW | 3.3kW |
| GW3.6K-EHA-G20 (3.6kW) | 3.6kW | 5.4kW | 3.96kW |
| GW5K-EHA-G20 (5kW) | 5.0kW | 7.5kW | 5.5kW |
| GW6K-EHA-G20 (6kW) | 6.0kW | 9.0kW | 6.6kW |
| GW8K-EHA-G20 (8kW) | 8.0kW | 12.0kW | 8.8kW |
| **GW9.999K-EHA-G20 (10kW)** | **9.999kW** | **13.5kW** | **11.0kW** |

Note the 1.35x multiplier between nominal AC and max charging power. That gap is the AC+DC blending headroom: the firmware can charge from grid (limited by AC) AND from PV (over the DC bus) simultaneously to reach the higher number. **This is the throughput advantage Method 4 unlocks**, because Method 4 delegates the charge to the native SEMS+ TOU schedule which can orchestrate both inputs. HA-driven charging (Methods 2 and 3) only commands the AC side and tops out at the nominal AC figure.

Firmware on older inverters may need pushing. A few community reports describe the 13.5kW capability not being live on inverters with older firmware. The April 2026 V2.1 datasheet is now the published spec, but if you're on older firmware and don't see combined grid+solar charging during a TOU charge slot, contact GoodWe support and ask for the latest firmware to be pushed. Their Level 2 support has been responsive on this.

### Three-phase ESA - charge rates by model

From the official [ESA Series 5-30kW three-phase datasheet, V2.1 June 2026 AU edition](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-5-30kW_Datasheet-AU.pdf) (the June revision supersedes the April sheet this guide previously cited; charging figures are unchanged and a max-discharge column now appears):

| ESA model | Nominal AC | Max battery charging power | Max battery discharging power |
|---|---|---|---|
| GW5K-ETA-G20 (5kW) | 5.0kW | 5.0kW | 5.5kW |
| GW6K-ETA-G20 (6kW) | 6.0kW | 6.0kW | 6.6kW |
| GW8K-ETA-G20 (8kW) | 8.0kW | 8.0kW | 8.8kW |
| GW9.999K-ETA-G20 (10kW) | 9.999kW | 10.0kW | 11.0kW |
| GW12K-ETA-G20 (12kW) | 12.0kW | 12.0kW | 13.2kW |
| GW15K-ETA-G20 (15kW) | 15.0kW | 15.0kW | 16.5kW |
| GW20K-ETA-G20 (20kW) | 20.0kW | 20.0kW | 22.0kW |
| GW25K-ETA-G20 (25kW) | 25.0kW | 25.0kW | 27.5kW |
| GW29.999K-ETA-G20 (30kW) | 29.999kW | 30.0kW | 33.0kW |

(The EU edition of the same sheet adds GW10K and GW30K variants; they're not in the AU edition, so they're not in this table. If one turns up on an Australian quote anyway, its figures match the 9.999K/29.999K rows.)

**Three-phase ESAs still don't have the AC+DC blending headroom on the charge side.** Max charging equals nominal AC across the entire range, June 2026 revision included. So if you're on a three-phase ESA, **the throughput advantage Method 4 has on single-phase doesn't apply to you** - HA-driven charging and TOU-scheduled charging both top out at the same number.

New in the June sheets - and this applies to **both** phases, not just three-phase: battery-side max **discharge** is now listed at 110% of nominal AC (11kW on either 10kW model, 33kW on the 30kW). Before you get excited about extra peak export - the AC grid port is still capped at nominal, so that 10% doesn't cross your meter. It's DC-side headroom for conversion losses and simultaneous backup-port loads. Grid export maths for Zero Hero are unchanged.

The June sheet also repositions the three-phase ESA as an all-in-one (inverter + stacked battery modules in one enclosure, up to 12 modules / 108kWh), adds G21 variants of the familiar 5.1/8.3kWh Lynx D modules, and introduces new 6.0/9.0kWh modules (5.8/8.7kWh usable, rated at 10,000+ cycles vs the 8,000+ of the D-G20/G21 series). The warranty-throughput table earlier in this guide is built on the D-series modules' 3 MWh-per-kWh terms; if you're quoted the new 6.0/9.0 modules, check their warranty document before applying that math - the cycle rating differs, so the throughput terms may too.

### AC-coupled ESA - a different animal for the throughput story

GoodWe now also sells **AC-coupled** ESA ranges in both phases (July 2026 datasheets: [single-phase 3-10kW](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-3-10kW-AC-Coupled_Datasheet-AU.pdf), [three-phase 5-30kW](https://www.goodwe.com.au/Ftp/EN/Downloads/Datasheet/GW_ESA-5-30kW-AC-Coupled_Datasheet-AU.pdf)) - battery-plus-inverter units with **no PV input**, designed to retrofit alongside an existing solar inverter. You can spot them by the model suffix: **BHA-G20** (single-phase) and **BTA-G20** (three-phase), versus the hybrids' EHA/ETA.

The critical spec: **AC-coupled max charging equals nominal AC on every model, single-phase included** (the 10kW BHA charges at 9.999kW, not 13.5kW). There are no MPPTs, so there is no DC leg to blend - the 13.5kW story physically cannot apply. If you're on (or quoted) an AC-coupled ESA:

- Method 4's throughput advantage doesn't exist for you, on either phase. Pick your method on the other grounds: precise grid-export control, TOU schedule preservation, and the HA smart layer.
- Everything else in this guide works the same - TOU charge slot in the free window, export-limit control at peak, all the helpers and sensors. Your existing PV inverter exports independently of the ESA; the meter still sees the sum, so the profit tracking (which reads the meter) stays honest.

**The per-phase trap.** A "15kW three-phase inverter" is effectively three separate 5kW inverters in a trench coat - one per phase. The 15kW headline number is the sum, not what any single phase can deliver. So during the discharge window, if one of your phases is drawing more than 5kW (e.g. a high-load circuit on phase A while phases B and C are idle), the inverter cannot push the other phases' spare capacity across to make up the difference - it'll start pulling from the grid on the busy phase instead. On Zero Hero that means a brief peak-window grid import, which forfeits the daily $1 Zero-Grid credit.

If you're on a three-phase ESA and finding the credit gets blown despite your battery being well-charged, this is the likely cause. The fix is on the electrician side: get your distribution board rebalanced so peak-time household loads are spread evenly across phases. Aim for none of your phases to draw more than 5kW (or whatever per-phase rating your inverter has) during the peak window. Worth raising with your installer if it's a recurring problem.

Method 4 is still the recommended approach on three-phase, just for different reasons. You still get:

- Precise grid-export control via `number.goodwe_grid_export_limit` (Methods 1 with its app-only baseline TOU, Method 2, and Method 3 all set total discharge, which is imprecise; Method 1 closes the gap via Andrew Palmer's installer-menu Soft Power Limit setup, and SEMS+ has an Export Power Limit field per TOU period that's rolling out unevenly - listed in the July 2026 release notes, but working on some accounts and not others).
- Your SEMS+ TOU schedule isn't deleted by HA mode changes.
- The HA smart layer (SOC guard, profit notifications, helper-tunable rates) is unchanged.

Just don't expect a 35% throughput bump from switching from app-only to Method 4 on a three-phase setup.

### Naming tip

You can spot single-phase vs three-phase by the **middle letter** of the suffix: single-phase ESAs are `E**H**A-G20` (e.g. GW9.999K-EHA-G20), three-phase are `E**T**A-G20` (e.g. GW9.999K-ETA-G20). Same length, same `A-G20` ending - it's the H vs T that tells you which you're looking at. The H is for "Home" (single-phase residential) and the T is for "Three-phase".

The **first** letter of the suffix now matters too: `E` marks the hybrid ranges (PV inputs on board), `B` marks the AC-coupled battery-only ranges - `BHA-G20` single-phase, `BTA-G20` three-phase. One letter is the difference between "can blend to 13.5kW" and "cannot blend at all" (see the AC-coupled section above), so check it on any quote before applying this guide's throughput reasoning.

### Modbus TCP

Off by default on every GoodWe ESA we've seen. You'll need to enable it before any of the HA integration will work. See [prerequisites/01_enable_modbus_on_inverter.md](../../prerequisites/01_enable_modbus_on_inverter.md).

---

## The four methods

### What HA brings to Methods 2-4

Method 1 is app-only. The other three methods all add HA on top, so before the per-method differences, here's what you get from putting HA in front of any of them versus running SEMS+ alone:

- **Pre-peak SOC guard.** HA checks battery SOC at 17:56 and decides how hard to export based on the headroom available (Method 4 scales the export rate through stepped brackets; Methods 2 and 3 arm or block against a single threshold). SEMS+ TOU can set an SOC floor for the discharge slot, but it can't decide "don't discharge at all today, save what's there for overnight load" - it'll discharge to the floor and then start buying grid power at peak rates to cover the rest of demand. HA's arming logic avoids that.
- **Conditional notifications.** "Zero Hero Armed" / "Aborted" / "Complete" messages so you know what happened each day without having to check the app.
- **Profit calculation.** Nightly notification with kWh sold, super-vs-base split, daily credit, and total. Neither SEMS+ nor SolarGo computes this against your tariff structure.
- **Helper-tunable rates.** Tariff changes are a number edit in the HA UI, not a schedule rebuild in the app.
- **Master enable/disable toggle.** One switch pauses peak behaviour without deleting anything (handy when away or when you want to keep the battery full for a known heavy load).

Methods 2-4 inherit this. The differences below are about how each method talks to the inverter, not about whether you get the smart layer.

### [Method 1: App-only (no HA)](./method1_app_only/)

The simplest possible setup. Two TOU schedule slots in SEMS+ (charge during free window, discharge during peak), no Home Assistant.

- Pro: Zero software dependencies. Works as soon as the inverter is online.
- Pro: The inverter's firmware does the orchestration. Charge can hit the full 13.5kW (single-phase 10kW model, AC+DC blended) since it's a native TOU schedule.
- Pro: Nothing to break, nothing to maintain.
- Con: Discharge "power" is total inverter output, not grid-export specifically. Your grid export drifts with house load.
- Con: SOC protection is static only. Recent SEMS+ gives most installs a per-slot Discharge SOC limit in the TOU dialog (a genuine improvement - see the Method 1 README), but it's a fixed floor: on a poorly-charged day the inverter still discharges at full rate until it hits the number, and it can't decide to sit a night out. The HA methods make that call live at 17:56.
- Con: No notifications, no profit reporting.
- Con: Static schedule - doesn't react to anything.

**Pick this if:** you want the simplest possible Zero Hero setup, you don't have HA (or don't want it for this), or you want to learn how TOU works at the inverter level before adding HA on top.

### [Method 2: Standard Eco Mode (HA-driven)](./method2_standard/)

The straightforward approach. Switch the inverter to Eco Mode when the free window opens (to force charge), back to General when it closes, back to Eco at 18:00 (to force discharge), and back to General at the end of peak.

- Pro: Straightforward logic - one automation, one entity to control.
- Pro: Inherits the HA smart-layer benefits above (SOC guard, notifications, profit calc, tunable rates).
- Con: **Requires the experimental HACS integration** because `number.goodwe_eco_mode_power` is only exposed there.
- Con: Charges at ~10kW max (no DC blending - see "what HA can tell the inverter" above).
- Con: **Overwrites your SEMS+ TOU schedule** every time it changes mode.
- Con: The 5kW peak target is *total inverter discharge*, not grid-export specifically - same imprecision as the app-only baseline. If house load drops mid-peak, more goes to the grid; if house load spikes, less does (or nothing does, if house load exceeds the target).

**Pick this if:** you don't use SEMS+ or SolarGo for scheduling, you're happy for HA to own the timing entirely, you're comfortable with HACS, and the ~30% throughput hit during the free window is acceptable. Honest take: this method is dated compared to the other three. It's a carry-over from how earlier-generation GoodWe batteries used to be controlled, before TOU schedules and the EMS RAM register got useful. Still workable, but Methods 1, 3, and 4 are all better choices today.

### [Method 3: EMS RAM Commands](./method3_ems/) - experimental

Use the community-maintained GoodWe Experimental integration (HACS) to send Energy Management System commands directly to the inverter's RAM. Sets mode to `Charge` when the free window opens, back to `Auto` when it closes, to `Discharge` (or `Export AC` depending on firmware) at 18:00, back to `Auto` at the end of peak.

- Pro: Never touches operation mode - preserves any SEMS+ TOU schedule you've set.
- Pro: `Discharge` / `Export AC` mode covers house load first, then exports exactly the target Watts.
- Pro: Watchdog automation included (returns inverter to Auto if HA crashed mid-export).
- Pro: Inherits the HA smart-layer benefits (SOC guard, notifications, profit calc, tunable rates).
- Pro: **Comes into its own on dynamic wholesale plans** (Amber Electric, OVO Charge Anytime forecast tiers, etc.) where you want HA to drive mode changes every few minutes based on live price signals. The EMS register is the right tool for that pattern. For a fixed-window plan like Zero Hero, this advantage doesn't land.
- Con: Requires the experimental HACS integration ([mletenay/home-assistant-goodwe-inverter](https://github.com/mletenay/home-assistant-goodwe-inverter)).
- Con: EMS option strings vary by firmware - needs verification before it works.
- Con: A future GoodWe firmware update could change EMS registers and silently break it.
- Con: Still subject to the 10kW AC charging ceiling (same limitation as Method 2).
- Con (uncertain): If you've also got a SEMS+ TOU schedule active, the precedence between TOU and EMS during a real conflict isn't fully documented. Working hypothesis: EMS RAM commands win while in effect (until inverter restart or until the EMS state is cleared). If confirmed, this is fine. If not, the two could fight at boundaries. Worth verifying on your install before relying on it.

**Pick this if:** you're on a dynamic-pricing VPP that needs frequent mode changes, OR you want a setup where your TOU schedule survives in the app and you accept that the integration could break without notice.

### [Method 4: Hybrid General Mode (recommended)](./method4_hybrid/)

The free charging window is handled natively by a GoodWe **TOU** schedule set directly in the SEMS+ app (12:00-14:55, or 11:00-13:55 on older plans; target 100% SOC, grid priority - the slot ends 5 minutes before the window does so the inverter's wind-down doesn't bill at shoulder rates). The firmware blends grid AC and solar DC to charge at up to 13.5kW and holds at 100% once the target is hit - no HA intervention in the free window.

HA handles the smart layer: at 17:56 it evaluates SOC once and sets a stepped export limit scaled to the battery's headroom (5kW down to 1kW by SOC bracket, or 0 below the bottom bracket), optionally trimmed on hot evenings when air-con will need the battery overnight, a floor guard kills export if SOC craters mid-window, and a nightly profit notification lands at peak end.

> **Terminology note:** What the SEMS+ app calls "TOU" or "Economic Mode" is the same thing the HA integration exposes as "Eco mode" in `select.goodwe_inverter_operation_mode`. Despite sharing the "Eco" name, the HA integration's `fast_charging_switch` is a *different* mechanism - it force-charges via a dedicated register, not via the TOU schedule slot, and only runs the AC side. See [GLOSSARY.md](../../GLOSSARY.md) for the full breakdown.

- Pro: Charges at the full 13.5kW (10 AC + 3.5 DC blended) during the free window, where the inverter and battery support it.
- Pro: Native firmware handles the "charge then hold" behaviour correctly.
- Pro: Never touches operation mode from HA - your TOU schedule is safe.
- Pro: Inherits the HA smart-layer benefits (SOC guard, dynamic export limit, notifications, profit calc, tunable rates).
- Pro: `number.goodwe_grid_export_limit` is precise grid-export control (not "total discharge" like Methods 1, 2, and 3). If house load varies, your grid-export number stays the same (provided the inverter has the headroom to cover both house and grid simultaneously). Method 1 closes this gap via Andrew Palmer's Soft Power Limit installer-menu setup; SEMS+'s in-TOU Export Power Limit field is rolling out unevenly as of October 2026 (in the July release notes, working on some accounts, not others - its sibling, the per-slot Discharge SOC limit, went live for most installs earlier).
- Pro: **Mostly insulated from firmware changes.** Uses the native HA integration's documented entities plus the GoodWe app's own TOU feature, both of which GoodWe maintains. Less exposed to breakage than Method 3's experimental-register approach.
- Caveat: Method 4 still writes to the inverter's persistent storage twice daily via `number.goodwe_grid_export_limit`. Less flash exposure than Method 2 (4 writes/day), but more than Method 3 (zero, since EMS targets RAM). If you specifically want zero flash writes, Method 3 is the right pick. For most users the throughput advantage of Method 4 outweighs this; see Method 4's README for the write-cycle math.
- Pro/Con: One small experimental-only dependency. The midnight reset turns off `switch.goodwe_fast_charging_switch` as a safety net (legacy from when an earlier version of this automation used the fast-charge switch as the primary charging mechanism; now that the charge is owned by TOU, this line just catches the case where someone manually flipped the switch on and forgot). That entity only exists with the HACS integration; on a native-only install the action errors silently and the rest of the automation continues (the YAML uses `continue_on_error: true`). So Method 4 *will* run native-only, you just lose one belt-and-braces line of safety.
- Con: Requires two TOU schedules (charge + discharge) in the SEMS+ app, plus one HA automation. More moving parts than the other methods.

**Pick this if:** you want the thing that works well and keeps working. This is the default recommendation.

---

## Which method should I pick?

Three recommendations cover most cases. Method 2 exists for completeness but isn't recommended over the other three (it has the heaviest flash-write footprint and Method 4 dominates it on every other axis).

- **[Method 1: App-only](./method1_app_only/)** if you don't want to run Home Assistant at all. With Andrew Palmer's Soft Power Limit setup it gets you precise grid export and Zero-Grid credit preservation without any HA. The simplest path; nothing to maintain beyond two TOU slots in SEMS+ plus the one-time Soft Power Limit configuration. A solid choice if HA isn't already in your life - and it got genuinely better in mid-2026: the TOU dialog's per-slot Discharge SOC limit is now editable on most installs, giving app-only users a proper peak-window floor without HA. (The in-TOU Export Power Limit field that replaces the Soft Power Limit detour is rolling out unevenly - test it on your account before dropping the detour.)

- **[Method 4: Hybrid](./method4_hybrid/)** for most people who want the happy middle ground. The things HA is good at (SOC guard, notifications, profit calc, tunable rates) layered on top of the inverter doing the heavy lifting via TOU schedules. Charges at the full 13.5kW (single-phase 10kW model) thanks to firmware-managed AC+DC blending. The default recommendation for most Zero Hero users.

- **[Method 3: EMS RAM Commands](./method3_ems/)** if you want to fully lean into HA-driven inverter control - either because you enjoy the tinkering or because you're planning to move to a dynamic-pricing plan like Amber Electric that needs frequent mode changes. EMS RAM commands are the right tool for fast price-following, and zero flash writes is a bonus. Worth picking even on a fixed-window plan like Zero Hero if you want to learn HA-side inverter control deeply before switching plans.

If none of those quite fit, the per-method READMEs above have the detailed pros/cons.

## Don't mix methods

Pick one method per inverter. Method 2 changes operation mode, which **deletes the SEMS+ TOU schedule** that Methods 1 and 4 rely on ([Whirlpool 9n111qlk](https://forums.whirlpool.net.au/thread/9n111qlk)). Method 3 itself is safe alongside Methods 1 and 4 (it never touches operation mode), but if you mix-and-match while testing it's easy to lose your schedule by accident. Disable old automations before enabling a new method.

---

## Required Home Assistant helpers

The HA methods (2, 3 and 4) use HA "helpers" for configuration and tracking. Before copying any YAML, create these in **Settings > Devices & services > Helpers**.

Six are shared across the HA methods. Methods 2, 3 and 4 each add a few extras - see the per-method lists below. It's a bit annoying, but it means you can tune rates and toggle the whole thing on/off without touching the YAML, which you'll thank yourself for the first time GloBird adjusts prices.

> **About "Starting value to set" below.** Home Assistant's helper-creation UI doesn't have an "Initial value" field - the UI exposes name, min, max, step, and unit only. After you create each helper:
>
> 1. Go to **Settings > Devices & services > Helpers**, click into the helper you just created.
> 2. Use the slider or number-box on the helper's details page to enter the recommended starting value listed below.
> 3. The change saves automatically and persists across HA restarts.
>
> The "Starting value to set" lines below tell you what number to type. See [prereq 04 Step 3](../../prerequisites/04_create_helpers.md#step-3---set-the-starting-value) for the full walkthrough including alternative routes (dashboard card or Developer Tools > Actions).

### 1. Master enable/disable toggle
Gates the **peak window** behaviour - the SOC guard, the export limit changes, and the profit notification. Useful when away, or when you're running heavy loads and want to keep the battery full instead of exporting it.

What this toggle does **not** stop: in Method 2 the free-window force-charge fires regardless (the toggle only gates peak), and in Method 4 the free-window charge is owned by your SEMS+ TOU schedule and runs regardless of HA. To stop the free-window charge, you'd need to disable the automation itself (Method 2) or remove/disable the SEMS+ schedule (Method 4). (Method 3's EMS charge command is gated by the toggle.)

- **Helper type:** Toggle
- **Name:** `Zero Hero Enabled`
- **Icon (optional):** `mdi:flash`
- **Resulting entity ID:** `input_boolean.zero_hero_enabled`

### 2. Export baseline tracker
Stores your total-export-so-far at 18:00 each day, so the automation can calculate exactly how much you exported *during* peak (not including everything you'd already exported earlier in the day). The automation manages this automatically - don't edit it manually.

- **Helper type:** Number
- **Name:** `Zero Hero Export Start`
- **Minimum value:** `0`
- **Maximum value:** `100000`
- **Step size:** `0.1`
- **Resulting entity ID:** `input_number.zero_hero_export_start`

### 3. Super export rate ($/kWh)
The high rate GloBird pays for the first chunk of your peak export. This is the *total* rate you receive per kWh (which GloBird structures internally as base rate + bonus, but you just enter what lands in your account). On the current QLD offer (17 September 2026 fact sheet) this is still $0.10/kWh - check your current plan.

- **Helper type:** Number
- **Name:** `Zero Hero Rate Super`
- **Minimum value:** `0`
- **Maximum value:** `2`
- **Step size:** `0.01`
- **Unit of measurement:** `AUD/kWh`
- **Starting value to set:** `0.10`
- **Resulting entity ID:** `input_number.zero_hero_rate_super`

### 4. Base export rate ($/kWh)
The rate GloBird pays for any export beyond the Super Export cap (and for any export in the 4pm-11pm window that isn't Super Export). On the current QLD ZEROHERO this is $0.02/kWh in the 4pm-11pm window and $0.00/kWh from 11pm-4pm. Other states may differ - check your welcome pack.

- **Helper type:** Number
- **Name:** `Zero Hero Rate Base`
- **Minimum value:** `0`
- **Maximum value:** `1`
- **Step size:** `0.01`
- **Unit of measurement:** `AUD/kWh`
- **Starting value to set:** `0.02`
- **Resulting entity ID:** `input_number.zero_hero_rate_base`

### 5. Daily zero-grid credit ($)
The flat credit GloBird pays if you don't import anything during the peak window. Usually around $1.00.

- **Helper type:** Number
- **Name:** `Zero Hero Rate Credit`
- **Minimum value:** `0`
- **Maximum value:** `10`
- **Step size:** `0.01`
- **Unit of measurement:** `AUD`
- **Starting value to set:** `1.00`
- **Resulting entity ID:** `input_number.zero_hero_rate_credit`

### 6. Super export cap (kWh)
The kWh threshold above which your export drops from the super rate to the base rate. Current GloBird Zero Hero plans cap at 15 kWh (Super Export Threshold per the ZEROHERO key conditions); older grandfathered plans cap at 10 kWh. Check your welcome pack.

- **Helper type:** Number
- **Name:** `Zero Hero Super Cap`
- **Minimum value:** `0`
- **Maximum value:** `30`
- **Step size:** `1`
- **Unit of measurement:** `kWh`
- **Starting value to set:** `15` (or `10` if you're on an older grandfathered plan)
- **Resulting entity ID:** `input_number.zero_hero_super_cap`

If GloBird changes any of these rates, you change the helper value in the HA UI. No YAML edits required.

### Method-specific extras

Method 1 (app-only) doesn't need any HA helpers - the inverter's TOU schedule does the work.

Methods 2-4 use the six shared helpers above plus a few extras depending on which one you pick:

**Method 2 (Standard Eco Mode):**

- `input_number.zero_hero_eco_charge_power` - magnitude for the free-window charge. Read the **UNIT-TRAP** comment block at the top of the YAML to confirm whether your `number.goodwe_eco_mode_power` entity uses percentage or watts mode. Min `0`, max `15000`, step `1`. Set the value to your inverter's AC nameplate maximum in watts (`10000` for the 10kW ESA, `8000` for 8kW, `5000` for 5kW), or `100` if your entity is on percentage mode. HA can only command the AC side, so charging tops out at your AC nameplate regardless of what you set here.
- `input_number.zero_hero_eco_discharge_power` - magnitude for the 18:00 peak export. Same UNIT-TRAP check applies. Min `0`, max `15000`, step `1`. Set the value to `5000` watts (5 kW × 3 h = 15 kWh = current Super Export cap, the same math as Method 3/4's `zero_hero_peak_export`). Or to the equivalent percentage if your entity is on percentage mode (50% on a 10kW, 100% on a 5kW, ~63% on 8kW). If you're on an older 10 kWh-cap plan, set to `3333` watts instead.
- `input_number.zero_hero_min_export_soc` - SOC% floor below which peak export is blocked. Min `0`, max `100`, step `1`, unit `%`. Set the value to `65`.

**Method 3 (EMS RAM Commands):**

- `input_boolean.zero_hero_force_safe` - panic switch. Flip ON to force the watchdog to return the inverter to Auto on the next 5-minute tick. Default off.
- `input_number.zero_hero_min_export_soc` - same as Method 2 above.
- `input_number.zero_hero_ems_charge_power` - free-window charge power in Watts. Default `5000`. Set this to your inverter's AC nameplate (`10000` for the 10kW ESA, `8000` for 8kW, `5000` for 5kW) to charge at full AC rate during the free window. EMS charging is AC-only (no AC+DC blending - that needs Method 4's native TOU), so this caps at nominal AC regardless. Min `0`, max `15000`, step `100`, unit `W`.
- `input_number.zero_hero_peak_export` - target peak export power in Watts. The EMS Discharge command will aim for this number after house load is covered. Default `5000` (5kW). **The math that makes 5000 the sweet spot:** 5 kW × 3 h = 15 kWh, which is exactly the current Super Export cap. Going harder (e.g. 10 kW) on a large battery hits the cap in 90 minutes and then exports the rest at the base feed-in rate ($0.02/kWh) - those kWh would have been worth more covering overnight household load (~$0.37/kWh shoulder rate avoided), so faster isn't better. Going gentler under-fills the cap and leaves Super Export dollars unclaimed. If you have a smaller battery that can't sustain 5 kW for the full 3 hours, set this to `(your planned peak-export budget kWh ÷ 3) × 1000` instead - e.g. `3333` for a 10 kWh budget. If you're on an older 10 kWh-cap plan, set to `3333` to hit that cap exactly. Min `0`, max `15000`, step `100`, unit `W`.

**Method 4 (Hybrid):**

Method 4 no longer uses `zero_hero_min_export_soc` or `zero_hero_peak_export`. Its 17:56 decision is a **stepped bracket table** in the YAML (SOC 80%+ arms 5kW, 70-80% arms 3kW, 65-70% arms 2kW, 60-65% arms 1kW, below 60% holds 0) rather than a single all-or-nothing threshold. The old binary guard had a real failure mode: a battery at 66% would arm the full 5kW, dump 15 kWh across the window, and end the night nearly flat - buying shoulder-rate imports before the free window opens. The brackets scale export to what the battery can actually spare; the design math and per-battery-size tuning guidance live in the comment block inside the YAML. Its helpers:

- `input_number.zero_hero_floor_guard_soc` - the mid-window anomaly catch. If SOC crosses below this during the peak window, export is forced to 0 immediately (the 17:56 brackets are a one-shot decision; this covers evenings that go off-script). Set it *below* where your planned bracket trajectories bottom out - it should only ever fire when something is genuinely wrong, not on a night going to plan. Min `0`, max `100`, step `1`, unit `%`. **Starting value to set:** `40`.
- `input_number.zero_hero_max_export` - inverter's nominal AC export ceiling in Watts. **Set this to your specific inverter's nameplate maximum.** Method 4 restores the export limit to this value at peak end (21:01). Examples: `10000` for the 10kW ESA, `8000` for the 8kW, `5000` for the 5kW. Sending `10000` to a smaller inverter's export limit could throw an out-of-bounds error. Min `0`, max `30000`, step `100`, unit `W`. Set the value to whatever your inverter is rated for.
- `input_boolean.zero_hero_skip_export` - optional one-night skip toggle. Flip ON during the day and tonight's peak export is blocked (export limit set to 0 at 17:56) while the battery is held back - handy when you want to conserve charge for the morning, or for an EV. The zero-import daily credit is still earned (the battery covers the house, nothing is drawn from the grid). The toggle auto-clears at the midnight reset, so it only ever skips a single night. Default off. Helper type: Toggle.
- `input_number.zero_hero_ac_haircut` and `input_number.zero_hero_ac_temp` - optional **air-con haircut**. On a hot evening the battery has to carry hours of air-con after the window closes; if anyone is home and the indoor temperature at 17:56 is above `zero_hero_ac_temp`, Method 4 takes `zero_hero_ac_haircut` watts off the bracket (5kW becomes 3kW, 3kW becomes 1kW, the smaller brackets go to 0 with the reference install's 2000 W). It also leaves inverter headroom so a second air-con plus the oven can't push the house onto the grid and cost the Zero-Grid credit. Haircut: min `0`, max `5000`, step `500`, unit `W`, starting value `0` (off) - the reference install runs `2000`. Temperature: min `15`, max `40`, step `0.5`, unit `C`, starting value `26`. You'll also point the YAML at an indoor temperature sensor. Leave both helpers out and the feature stays off.

---

## Quick sanity check before you start

- Your GoodWe integration is installed and working (you can see `sensor.goodwe_battery_state_of_charge` or similar in HA).
- Your HA Companion App is set up for notifications - you'll want these firing during the first few days.
- If going with Method 2 or Method 3, the experimental HACS integration is installed (Method 2 needs `number.goodwe_eco_mode_power`; Method 3 needs `select.goodwe_ems_mode` and `number.goodwe_ems_power_limit`).
- You've got the six shared helpers above, plus the per-method extras for whichever method you picked (see each method's section). That's nine helpers total for Method 2, ten for Method 3 (it adds a separate free-window charge-power helper), or eight for Method 4 (plus the optional skip-export toggle and air-con haircut pair).
- You've read the strategy, picked a method, and have the right folder open.

Right - you're ready. Go into the method folder you picked and follow the README there.

---

## What about closed-loop optimisation? (Predbat, EMHASS)

The three methods above use **fixed time windows** matched to the GloBird Zero Hero plan. If you outgrow that - say you switch to Amber Electric or any wholesale-spot plan where prices change every 5-30 minutes - you'll want a system that decides each day's charge/discharge schedule from forecast solar, household load history, and live prices, instead of hardcoded windows.

Two community projects already do this and both can drive a GoodWe ESA via the experimental integration:

- **[Predbat](https://github.com/springfall2008/batpred)** - runs a 48-hour optimisation every few minutes, originally built for GivEnergy but extended to other inverters including GoodWe. Reads Solcast forecasts and your tariff windows, decides when to charge and discharge, and drives the inverter through HA entities.
- **[EMHASS](https://github.com/davidusb-geek/emhass)** - linear-programming optimisation for PV/load/price scheduling, more configurable but a heavier setup.

Neither is maintained by this repo and neither has GloBird-specific recipes - for Zero Hero's fixed windows the gain is small, and Method 3 is simpler. But if you find yourself wanting the automation to react to *forecast* rather than *clock time*, that's where to go next.

A third contender has arrived from GoodWe itself: **AI mode for SEMS+**. It forecasts next-day PV from weather APIs and history, learns your household's load pattern, and re-optimises the battery's charge/discharge strategy against your tariff curves - Predbat-shaped functionality with no HA at all, which makes it the natural first stop for Method 1 users who outgrow fixed windows. SEMS+ v2.8.0 (August 2026) launched it as Cloud EMS for EU ESA installs, and Australian accounts are now seeing an **intelligent mode** that builds scenes and changes inverter settings for you. We haven't evaluated it yet. Two cautions until we have: it changes inverter settings on its own, so don't run it alongside any method in this repo (it could rewrite the TOU schedule Methods 1 and 4 depend on); and the same caveat applies as for Predbat and EMHASS - on Zero Hero's fixed windows the ceiling for any optimiser is low, because the windows don't move and there isn't much for a re-planner to out-think.

