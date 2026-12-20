# Skylight-Linked Bathroom Vent Fan — Purchase List

**Version:** 2.1
**Date:** August 2026
**Companion Document:** `skylight_vent_fan_guide.md`

> **v2.1 changelog** — Added **§3b, louver position sensing**: keep the louver manual and add a switch that reports whether it's open. It's the recommended starting point (guide §12) — about a sixth the cost of motorizing, no linkage coupling to solve, and as a fan interlock it makes the no-ductwork Path A defensible. §3 (actuator) is now presented as the later upgrade rather than the default. Budget table reworked around three build tiers.

> **v2.0 changelog** — Rebuilt for the actual hardware: a fixed-glass roof ventilator with a chain-operated side louver. **Removed:** rain sensor, roof cap and flashing, chain actuators, DPDT relay logic, timer relays, skylight replacement options. **Added:** spring-return damper actuator, 24VAC transformer, wall cap. Budget drops roughly $250–400 and the roofer line item disappears.

> **On prices:** figures below are indicative ranges to help you budget, not quotes. Only items marked ✓ had a price confirmed at research time. Verify everything at purchase.

> **Order nothing until you've done §10 steps 1–3 of the guide** — get up there, photograph the louver shaft/linkage, measure the shaft diameter, and free up the mechanism by hand. The actuator line item depends entirely on what you find.

---

## Contents

1. [Ventilation — the core](#1-ventilation--the-core)
2. [The clear ceiling panel](#2-the-clear-ceiling-panel)
3. [Louver automation — Option 1: motorize it](#3-louver-automation--option-1-motorize-it)
3b. [Louver position sensing — Option 2: sense it](#3b-louver-position-sensing--option-2-sense-it) ⭐ *start here*
4. [Optional smart controls](#4-optional-smart-controls)
5. [Consumables & hardware](#5-consumables--hardware)
6. [Tools](#6-tools)
7. [Suppliers worth knowing](#7-suppliers-worth-knowing)
8. [Budget summary](#8-budget-summary)
9. [Ordering sequence](#9-ordering-sequence)

---

## 1. Ventilation — the core

| Item | Why | Approx. | Link |
|---|---|---|---|
| **Panasonic VTX600L Atmosphere Vortex inline fan, 6" duct** (~257 CFM @ 0.2" SP) | Remote-mount, so nothing bulky sits in the clear panel. Panasonic's suggested replacement for the WhisperLine FV-20NLF1, which was discontinued in June 2024. Speed-controllable, and you'll want to turn it down because it's well over the 80–160 CFM target. The WhisperLine had an insulated housing; check the VTX submittal sheet for this one, and if it isn't insulated, keep the duct insulated and mount the fan where any condensate can drain | $210–240 | [Panasonic](https://iaq.na.panasonic.com/ventilation/atmosphere-inline-fans/vtx600l-6-inch) · [F.W. Webb](https://www.fwwebb.com/product/Panasonic/Fan-Blower/VTX600L/1211236) · [Ferguson](https://www.ferguson.com/product/panasonic-atmosphere-vortex-powerfan-l-series-6-in.-278-cfm-in-line-ventilation-duct-fan-panvtx600l/10216871.html) |
| *Alternative:* **Panasonic VTX400**, 4" duct | Same VTX family, sold as the replacement for the discontinued FV-10NLF1. Goes with a 4" wall cap without a reducer, but you'd need the 4" grille kit (FV-NLF04G) instead of the 6" one | $180–230 | [Panasonic Atmosphere fans](https://iaq.na.panasonic.com/ventilation/atmosphere-inline-fans) |
| **Panasonic FV-NLF06G single-inlet install kit** (now sold as the "Atmosphere Accessory Kit, 6\" Duct") | The ceiling grille + metal plate + 6" duct adapter that terminates the fan at your clear panel | $38–50 | [Panasonic](https://iaq.na.panasonic.com/ventilation/accessories/atmosphere-accessory-kit-6-inch-duct) · [SupplyHouse](https://www.supplyhouse.com/Panasonic-FV-NLF06G-Panasonic-Installation-Kit-for-In-line-Fans-ERVs-6-Duct-Single-Inlet-with-Grille-FV-NLF06G) |
| **⭐ Wall cap w/ backdraft damper, 4"** — metal hooded | **The item that replaces the whole roof-penetration scope.** Cuts into a non-louvered face of the metal box. Metal over plastic here — it's an exposed rooftop location | $20–45 | [Lambro 344S aluminum, spring damper](https://www.supplyhouse.com/Lambro-Industries-344S-4-Aluminum-Preferred-Hood-Wall-Vent) · [Lambro 4" galvanized w/ damper + screen](https://www.tractorsupply.com/tsc/product/lambro-4-in-26-gauge-galvanized-steel-wall-exhaust-hood-bath-fan-vent-with-damper-wire-mesh-screen-and-11-in-pipe-6041050) · [FAMCO wall vents](https://www.famcomfg.com/products/wall-vents/) · [Lambro wall caps](https://www.lambro.net/hvac-components/wall-caps/) |
| *If you keep the run at 6":* **6" wall cap w/ damper** | Better airflow, no reducer. Check you have the flat wall area for the flange | $30–55 | [FAMCO](https://www.famcomfg.com/products/wall-vents/) · [Lambro](https://www.lambro.net/hvac-components/wall-caps/) |
| **Insulated flexible duct, 6" (and/or 4"), R-6 or better** | Required through unconditioned space; prevents drip-from-the-ceiling | $30–60 | Home Depot / Lowe's HVAC aisle |
| **Rigid metal duct + elbows, 6"** | Better than flex on the straight runs — less static pressure, less noise | $30–60 | Home Depot / Lowe's |
| **6"→4" reducer** | Only if terminating at a 4" cap | $8–15 | Home Depot |

**Sizing:** 50 CFM is the code minimum for intermittent bathroom exhaust; ~1 CFM per sq ft of floor is the working rule. The light well adds volume the rule doesn't count — target **80–160 CFM**.

**Not needed anymore:** roof cap (Broan 636 / RVK1A / 634M), roofing sealant for a roof cut, and roofer labor. The wall cap replaces all of it.

---

## 2. The clear ceiling panel

| Item | Why | Approx. | Link |
|---|---|---|---|
| **⭐ Clear polycarbonate (Lexan), ¼", 24" × 36"** | **Recommended.** Won't sag across a 32" span, and does incidental duty catching anything that comes down the well (guide §8) | $70–110 | [Amazon](https://www.amazon.com/Clear-Polycarbonate-Lexan-Sheet-24/dp/B06XH5T1G3) |
| *Budget option:* **Lexan 24" × 36" × 0.093", UV-coated** | Cheapest path, but thin for this span — only viable with a mid-frame or extra edge support | **$49.98** ✓ | [Home Depot](https://www.homedepot.com/p/LEXAN-24-in-x-36-in-x-0-093-in-Shatter-Resistant-Clear-UV-Coated-Polycarbonate-Sheet-11N43101/333295898) |
| *Bigger blank:* **Lexan 36" × 48" × 0.093" UV-stable** | Cut-to-fit stock if your opening is oversized or you want spares | $80–120 | [Home Depot](https://www.homedepot.com/p/LEXAN-36-in-x-48-in-x-0-093-in-Clear-UV-Stable-Polycarbonate-Sheet-GE-38/202038065) |
| **1× poplar or ¾" birch ply** for frame + stop bead | Removable frame — you *will* need to get back in there | $25–45 | Home Depot / Lowe's |
| **Closed-cell foam weatherstrip tape** | Seals panel to ceiling so the fan pulls through the grille, not around the edges | $8–15 | Home Depot |
| **Trim ring for the grille** | Cosmetic — makes the grille read as a fixture, not a hole | $10–20 | Home Depot |
| **Rubber grommet / escutcheon for the chain slot** | Don't forget the chains have to pass through the panel. Plan it, don't discover it | $5–10 | Home Depot |

> Get the **UV-coated** grade — this sheet sits under open sky all day and uncoated polycarbonate yellows.
>
> **Polycarbonate over acrylic** — acrylic is brittle, crazes, and behaves worse in a fire.

---

## 3. Louver automation — Option 1: motorize it

The whole control system is two parts. **Do not order the actuator until you've measured the louver shaft and freed the mechanism by hand** — see guide §6.

> **Consider §3b first.** Guide §12 recommends starting with the sensor: ~$40 instead of $200–330, no linkage coupling to solve, and nothing stranded if you upgrade to the actuator later.

| Item | Why | Approx. | Link |
|---|---|---|---|
| **⭐ Belimo LF24-S US spring-return damper actuator** | **The heart of the design.** 24VAC/DC, 35 in-lb, 95° rotation, clamps to a 3/8"–1/2" shaft. Powered = open, power off = **spring closes it mechanically**. Exactly the requested behavior in one part, failing in the safe direction. The **-S** adds an SPDT aux switch so you get real confirmation the louver reached open | $130–190 | [Belimo official](https://www.belimo.com/us/shop/en_US/p?code=LF24+US) · [F.W. Webb (LF24-S)](https://www.fwwebb.com/product/Belimo/LF-Damper-Actuator/LF24-SUS/256371) · [Kele](https://www.kele.com/product/actuators-and-dampers/spring-return/belimo/lf24) · [Jackson Systems](https://jacksonsystems.com/product/belimo-lf24-us-2-position-actuator-spring-return/) |
| *Without the aux switch:* **Belimo LF24 US** | Saves ~$25. I'd pay the difference for the position feedback | $110–160 | [Amazon](https://www.amazon.com/Spring-Return-Damper-Actuator-24VAC/dp/B005HQHKBY) · [Ruskin](https://www.ruskin.com/model/LF24) · [e-controls](https://e-controls.net/products/belimo-lf24-us-spring-return-damper-actuator) |
| *If the louver is stiff or oversized:* **Belimo AF24 US** | Same family, ~180 in-lb. Only if 35 in-lb proves marginal **after** you've serviced the pivots | $250–350 | [Belimo](https://www.belimo.com/us/shop/en_US/) · [Kele](https://www.kele.com/) |
| **Crank arm / linkage kit** (Belimo ZG-series or equivalent) | **Needed if your louver has a flat crank arm rather than a round shaft.** Spec this with a supplier from your photos — don't guess | $25–60 | [Kele](https://www.kele.com/) · [Jackson Systems](https://jacksonsystems.com/) |
| **24VAC transformer, 40VA, Class 2** | Powers the actuator off the fan's switched hot. That's the entire interlock | $20–35 | Home Depot / Amazon / any HVAC supply |
| **Mounting bracket stock** (angle aluminum or steel) | The actuator needs a solid mount inside the metal box. Likely shop-fabricated to fit | $10–25 | Home Depot |
| **Indicator LED + 24V pilot lamp** *(optional)* | Wired to the LF24-S aux switch — at-a-glance confirmation the louver actually opened | $10–20 | Amazon |
| **Penetrox / anti-seize + light machine oil** | For freeing and lubricating hundred-year-old louver pivots before motorizing | $10–20 | Home Depot |

**Not needed anymore:** rain sensor (~$30–60), 24V chain actuators (~$70–200), 24V DC power supply, DPDT relay + socket, delay-on-make timer, off-delay timer. The spring-return actuator makes every one of those redundant.

---

## 3b. Louver position sensing — Option 2: sense it

**The recommended starting point** (guide §7 and §12). Keep the louver manual; add a switch that reports whether it's open. Under Path B it drives reminders and left-open alerts; under Path A it's a hard fan interlock that makes the no-ductwork build defensible.

**Buy one sensor from the first group.** Go **wired, not wireless** — battery chemistry does badly in a cold rooftop box, and RF struggles to escape a soldered sheet-metal enclosure.

| Item | Why | Approx. | Link |
|---|---|---|---|
| **⭐ IP67 sealed roller-lever limit switch, SPDT snap action** | **My pick.** Mechanical and unambiguous, immune to the surrounding steel, no field to distort. SPDT gives you an NO contact for the interlock and an NC for an indicator. Position it to trip at *full* travel | $8–25 | [Amazon (SJZBIN IP67)](https://www.amazon.com/SJZBIN-Switch-Waterproof-Sealed-Roller/dp/B0CHYC695J) · [Amazon (heavy-duty metal housing)](https://www.amazon.com/Explosion-Industrial-Waterproof-Automation-Equipment/dp/B0GYW44K8Y) |
| **Seco-Larm SM-226L-3Q wide-gap magnetic contact** | No contact to wear. **IP66 epoxy-sealed, armored leads, 2¾" gap, 12–24 VDC** — built for steel overhead doors, so it behaves on ferrous metal where an ordinary reed switch won't. NO and NC in one unit | $20–35 | [Seco-Larm](https://www.seco-larm.com/product/sm-226l-3q/) |
| **Seco-Larm SM-4601-L3Q industrial wide-gap contact** | 3" gap, rugged aluminum housing, IP54, 3-wire open/closed loop. Bigger gap tolerance if your louver's travel is sloppy | $30–50 | [Seco-Larm](https://www.seco-larm.com/product/sm-4601-l3q/) · [Amazon](https://www.amazon.com/Seco-Larm-SM-4601-L3Q-Industrial-Wide-Gap-Operation/dp/B0C5NY6GXY) |
| **Konnected heavy-duty wired magnetic sensor** | Same idea, hobbyist-friendly packaging. Normally open, closes when the magnet is within ~1" | $15–25 | [Konnected](https://konnected.io/products/garage-door-or-gate-heavy-duty-wired-magnetic-contact-sensor) |
| ~~Battery Zigbee/Z-Wave door sensor~~ | **Avoid** — cold kills the battery, metal box kills the radio | — | — |

**Plus, depending on how you use the signal:**

| Item | Why | Approx. | Link |
|---|---|---|---|
| **18/2 thermostat wire** (18/4 if using both SPDT contacts) | Sensor on the roof, electronics indoors. Run it down the shaft | $12–20 | Home Depot |
| **Shelly i4 Gen3** (or **i4 DC Gen3** for 5–24V DC power) | Four dry-contact inputs, WiFi, native Home Assistant integration. Covers the louver sensor with three inputs to spare. Replaces the Shelly Plus i4, which Shelly has discontinued | $25–35 | [Shelly](https://www.shelly.com/products/shelly-i4-gen3) · [Docs](https://us.shelly.com/blogs/documentation/shelly-i4-gen3) |
| **24V pilot lamp / indicator LED** | The no-software version — a light by the switch telling you the louver is open | $10–20 | Amazon / Home Depot |
| **24VAC or 24VDC transformer, Class 2** | Only if you're driving a pilot lamp or interlock relay without a Shelly | $20–35 | Home Depot / HVAC supply |
| **⚠ 24V relay, contacts rated for the fan load** | **Required on Path A.** Do not switch 120V fan current through a magnetic reed contact — they're rated for small signal loads. Let the sensor drive the relay and the relay carry the fan | $15–30 | Amazon / any electrical supply |
| **Manual bypass switch** *(Path A)* | For the night the sensor fails and you want a shower. Label it; don't make it convenient enough to become the default | $10–20 | Home Depot |
| **Bracket stock + fasteners** | Small angle bracket to position the switch against the louver arm | $10–20 | Home Depot |

> **Wire it fail-safe.** Use a **normally-open contact that closes only at full louver travel**. Then a broken wire, corroded terminal, dead switch, or dropped magnet all block the fan rather than permitting it. Never wire it so a failed sensor lets the fan run — that reproduces the exact problem the sensor exists to prevent.

> **Nothing here is stranded by a later §3 upgrade.** Add the actuator and the sensor becomes its position confirmation — or drop it and use the LF24-S's built-in aux switch instead.

---

## 4. Optional smart controls

Not required — §3 fully meets the stated requirement. Worth it only if you already run Home Assistant.

| Item | Why | Approx. | Link |
|---|---|---|---|
| **Shelly 1 / 1PM Gen3** (successors to the Plus 1 / 1PM) | On the fan circuit. Switches line voltage, which is what it's designed for | $20–30 | [Shelly 1PM Gen3](https://www.shelly.com/products/shelly-1pm-gen3) · [HA integration](https://www.home-assistant.io/integrations/shelly/) |
| **Humidity sensor** (Shelly H&T, Aqara, or Zigbee equivalent) | Auto-run on humidity rather than only the wall switch — the upgrade you'd actually notice daily | $20–40 | Various |
| **Home Assistant host** (Green, Yellow, or a Pi) | Only if you don't already run it | $0–130 | [home-assistant.io](https://www.home-assistant.io/) |

Gets you: humidity triggering, a 10-minute run-on after the shower, a cold-weather skip that runs the fan without opening the louver, and (paired with the LF24-S aux switch) an alert when the louver doesn't reach open.

> **No Shelly 2PM, no cover mode, no dry-contact wrangling.** That was all v1.0 scaffolding for reversing a DC actuator. A spring-return unit needs one switched circuit.

---

## 5. Consumables & hardware

| Item | Approx. |
|---|---|
| Foil duct tape (UL 181) — not cloth "duct tape" | $10–15 |
| Duct straps / hangers | $10–20 |
| EPDM gasket / butyl tape for the wall cap flange | $10–20 |
| Exterior sealant (polyurethane or high-grade siliconized) for the wall-cap perimeter | $10–15 |
| Cold galvanizing spray — seal the cut edge of the metal box | $12–18 |
| 14/2 NM-B cable as needed | $25–60 |
| 18/2 thermostat wire for the actuator (and 18/4 if wiring the aux switch) | $15–25 |
| Wire nuts, cable clamps, staples, junction box | $20–35 |
| Stainless screws + finish washers (**oversize every hole in the polycarbonate**) | $10–20 |
| Fire-block / air-seal caulk at ceiling penetrations | $10–15 |

---

## 6. Tools

| Tool | Note |
|---|---|
| **Hole saw set incl. 4" or 6" bi-metal** | For the wall cap through sheet metal and the grille through polycarbonate. **Slow speed, light pressure** in both |
| Step drill bit | Pilot holes in sheet metal |
| Metal file / deburring tool | Dress the cut edge in the box before fitting the cap |
| Jigsaw, fine-tooth blade | Cutting the panel — leave the protective film on |
| Drill/driver | |
| **Multimeter** | Verify the transformer and interlock before closing up |
| Calipers or a good ruler | Measuring the louver shaft diameter — this drives the actuator spec |
| Stud finder | |
| Caulk gun | |
| Ladder + roof-safe footwear | Row-house roof work — take it seriously even without a roof cut |

---

## 7. Suppliers worth knowing

| Resource | Use |
|---|---|
| [Kele](https://www.kele.com/product/actuators-and-dampers/spring-return/belimo/lf24) | Building-controls specialist. Best place to spec the actuator + linkage kit from your photos |
| [Jackson Systems](https://jacksonsystems.com/product/belimo-lf24-us-2-position-actuator-spring-return/) | Same, often better on small-quantity pricing |
| [F.W. Webb](https://www.fwwebb.com/product/Belimo/LF-Damper-Actuator/LF24-SUS/256371) | Northeast HVAC distributor with branches near Philadelphia — worth a counter visit with the parts in hand |
| [Belimo US](https://www.belimo.com/us/shop/en_US/p?code=LF24+US) | Official spec sheets, torque tables, retrofit kit documentation |
| [FAMCO](https://www.famcomfg.com/products/wall-vents/) · [Lambro](https://www.lambro.net/hvac-components/wall-caps/) | Wall caps and exhaust terminations in metal and plastic, all common sizes |
| A local sheet-metal shop | If the metal box needs repair, or you want a fabricated cap flange to match its profile. These boxes were shop-made originally, and shops still do this work |
| [Philadelphia Rowhouse Manual](https://www.phila.gov/media/20190521124726/Philadelphia_Rowhouse_Manual.pdf) | City-published homeowner reference on this housing stock, including roof assemblies |

---

## 8. Budget summary

### By component

| Scope | Range |
|---|---|
| Ventilation core (§1) | $330 – $450 |
| Clear panel (§2) | $120 – $200 |
| Louver **motorization** (§3) | $200 – $330 |
| Louver **sensing** (§3b) | $35 – $75 |
| Consumables (§5) | $130 – $240 |

### By build tier

| Build | Parts total |
|---|---|
| **Path A + §3b sensor interlock** — no duct, no wall cap. Cheapest complete build | **$240 – $350** |
| **⭐ Path B + §3b sensor** — recommended starting point | **$330 – $500** |
| **Path B + §3 actuator** — the original ask, fully automatic | **$480 – $750** |
| *Later upgrade from §3b to §3* | +$200 – $330 |
| *Add optional smart controls (§4)* | +$40 – $200 |
| *Add a stiffer actuator + linkage kit if the louver needs it* | +$150 – $250 |
| *Add an electrician for the branch circuit, if you'd rather not* | +$300 – $600 |

**No roofer line item in any tier.** That's the single biggest change from v1.0 — the wall cap in the metal box replaces a roof penetration, which was carrying $400–1,000 of contractor scope and most of the project's risk.

**The §3b tier isn't a downgrade, it's a staging decision.** Guide §12 lays out the reasoning: it costs a sixth as much, installs in an hour, removes the project's one genuinely uncertain component, and tells you over a season whether manual chain operation actually bothers you — with nothing wasted if you later decide it does.

---

## 9. Ordering sequence

1. **Nothing until you've been up there.** Photograph the louver shaft or crank arm, measure the shaft diameter with calipers, identify a free wall face for the cap, and check the box's metal condition.
2. **Free the louver mechanism by hand.** Clean and lubricate the pivots, work it through its full travel. This is the step that decides the whole project: if it moves sweetly, manual operation is a non-issue and **§3b is clearly enough**. If it's stiff and awkward even after servicing, that argues for motorizing — and also warns that 35 in-lb may not be enough.
3. **Order the fan, duct, and wall cap** (§1) — longest lead on the physical work, and needed under every tier.
4. **Order the sensor and wire** (§3b). Cheap, fast, and it doesn't depend on anything you haven't already measured.
5. **Order the polycarbonate**, after the grille location, duct drop, and chain path are physically established.
6. **Smart controls (§4) whenever** — easiest thing to change your mind about, and entirely additive.
7. **Only if and when you decide to motorize:** take your photos to Kele, Jackson Systems, or an F.W. Webb counter and have them spec the LF24-S plus any linkage kit (§3). This is the one item worth a human's eyes on rather than a guess from a web page — and the one you can defer indefinitely without stranding anything you've already bought.
