# Post-roadmap — the big station (opened 2026-10-21)

**Status: Step 1 MEASURED (2026-10-21, §3a).** The 200 m² station is CO₂-starved, as predicted; its
crop grows half as much per m², and CO₂ is the whole cause (measured). One inert plumbing change landed
for it (§3b); nothing else changes the reference. **Step 2a MEASURED (§5a):** the crew's CO₂ stored and
injected in lit hours (after CEEF) brings the crop back to 99.4 % per m². **Step 2b MEASURED (§6a):** the
harvest feeds 30 % of the crew; the O₂ the station still buys is exactly the CO₂ left in the tank. **Step 2c
MEASURED (§7a):** nitrogen goes round through grain, crew and urine; the grain gets 86 % of
USDA's nitrogen; the books close, but the 20 t soil hides the loop. **Step 3a MEASURED (§8a):** with a
soil of real size (grams of nitrogen per m², after Soltani & Sinclair Ch. 18) the crop is never short;
the imported food's nitrogen fills the soil solution to ~5 300 mg/L at drained-full in four years (~7 800
at the driest end of a watering cycle), and of [F]'s three losses only ammonia from urine can run here,
taking at most a tenth of it. **Step 3c MEASURED (§9a):** a 700 m² farm with imported food as a
reserve and urine dosed from a tank; the farm fills by about a fifth of the gap a crop (the crop fed
56 % over 1220 days, 84 % by crop 8), and the imported nitrogen piles in the soil, not the tank.
**Step 4 (§10, the user's choices). (a) MEASURED:** 3c run to day 3000 fills to 89 % per m², the
imports never stop, soil solution 54 g N/m². **4a MEASURED (§10.2):** gas tanks charged at the start —
crop 1 at 97.5 %, no O₂ bought, imports 18 300 mol C — make the farm nitrogen-limited. Next: a top-up
dose with a fertilizer store (4b), then drainage and a marsh (4c); ammonia dropped as a loss.
**4b MEASURED (§10.4):** a top-up with fertilizer lifts protein 53 → 94 g per person-day, the crop's own
ceiling; urine piles up and the CO₂ tank empties on day 1534. **4b-2 MEASURED (§10.6):** urine allowed
after day 93 cuts the fertilizer 43.7 → 13.2 kg over 3000 days, not to zero; the crop is unchanged.
The station's own urine is all used; the books show the rest pays for what the soil and the uneaten food
hold back. Next (the user's order): carbon, then the marsh.

## 1. Why this exists

The user's statement of the whole project (2026-10-21): component models as close to reality as is
reasonable, at reasonable speed, combined at different scales, to simulate relatively big closed and
open biospheres. On learning that the reference station's 1 m² wheat bed carries well under 1 % of its
four crew's air (`docs/plans/post-roadmap-intraday-gas-exchange.md` §6: 0.030 % over 4 years), the
user set the floor: *"4 people and 200 square meters of crops will be the lower limit that we work on.
we aim for a whole ecosystem, bigger than biosphere-2"*.

How the station came to be 1 m²: Phase 6 wired the per-m² crop to the crew as "a direction +
conservation demo, not a self-sufficient loop" and deferred crew-vs-plant sizing to its Step 9
(`docs/plans/phase-6-station-integration.md`, the harvest step's "Honest scope" note). Step 9 calibrated the crew to
BVAD and did not resize the farm; the station froze as "illustrative". The mismatch was recorded
again on 2026-08-09 (`docs/plans/post-roadmap-chamber-scale.md`) as a fact about the rig, never as a
reason to change direction, and post-roadmap work kept refining the rig.

**What carries over:** the crop model works per m², so its science (night stomata, watering trigger,
evaporation, soil layers, lamp heat) holds at any bed size. **What will not:** every room-level number
(air buffers, humidity, heat, CO₂ pools) is measured on a 1 m² room and must be measured again.

**Scope decisions (user, 2026-10-21):**
- Open biospheres (an outdoor farm, a greenhouse trading air with outside, a natural landscape) are
  **future spin-offs** building on this science — not built here.
- Light and power are **choices**, in this order: (1) outside electricity (a research facility on
  Earth — power is not a limit, only metered) for the first test; (2) sunlight through glass (the
  Biosphere 2 path: glazing, overheating, seasons); (3) lamps on solar panels and lamps on a fission
  reactor. (A radioisotope generator gives ~100 W; 40 kW would take hundreds, so "nuclear" means a
  fission reactor.)
- **One adoption, not many** (advisor, 2026-10-21): build the big station as a lab scenario and adopt
  it in ONE unfreeze. The approved 98 % water recycler (NASA 2023, already cited in
  `water_recovery.yaml`) is folded into that adoption instead of moving the goldens twice.

## 2. What is sized for 1 m² today (read from the code, 2026-10-21)

| Part | Today | At 200 m², if left alone |
|---|---|---|
| Lamp | `lamp_power_w` 200 W (PAR = efficacy·power/area) | PAR ÷ 200: the crop is in the dark |
| Chamber cooler / heater | `chamber.yaml` 200 W / 200 W, DESIGN, "sized to the installed power" | 40 kW of lamp heat against 200 W: overheats |
| Chamber heat capacity, walls | 1.5e5 J/K (root-zone water of 1 m²), 5.12 m² of wall | wrong by ~200× |
| Power | solar 1 kW peak, battery 2e10 J | lamps (~27 kW average) empty the battery in ~9 days |
| Room air | shared room 9 500 mol ≈ 230 m³ (crew + bed) | 1.15 m³ per m² of crop — BVAD's flight-chamber density, not a Biosphere 2 room (~16 m³/m²) |
| CO₂ | scrubber removes everything above 0.13 kPa to `boundary.co2_removed` | the night's CO₂ is thrown away; the day's crop can draw only what the crew breathes out |
| O₂ | `O2Makeup` is two-sided (gain·(setpoint − amount)): removes a surplus to the supply | holds — a plant surplus goes back to the tank |
| Food | `Harvest` exists, off in the sealed build (`with_harvest`, `close_feces` default off) | the crew eats a 500 kg store; nothing returns |
| Water reserve | working level 103.28 kg per m² of bed | 20.7 t — more than the crew's whole 20 t store |
| Soil | 1.5 m deep | 300 m³ of soil — a design question (Biosphere 2's farm; NASA used hydroponics) |
| Crew stores | food 500 kg, water 20 t | unchanged by area |

The existing scaling helper, `examples/intraday_exchange.rs::scale_area`, scales the crop's starting
amounts and optionally the chamber's air, and nothing in this table's lamp / thermal / power / reserve
rows.

## 3. Step 1 — measure a 200 m² station (a lab, no reference change)

One new example: the sealed station at 200 m² and 4 crew, outside electricity, everything in §2 that
is a per-m² sizing scaled with area (lamp, cooler, heater, heat capacity, wall area, reserve level,
crop starts), and the rest left as today (crew, stores, CO₂ target, room air as one choice to vary).
"Outside electricity" for the lab = a battery large enough never to bind, reported as energy drawn
(a stand-in, recorded as such; a real grid source is a build item if adopted).

**Run speed is not a question here**: area is one number on scalar stocks, so 200 m² costs what 1 m²
costs. Speed is measured when rooms are composed (Step 4).

**Predictions (written before any run):**
- **B1.** Crew output: 4 × 24.654 = 98.6 mol CO₂ per day; O₂ use 4 × 27.97 = 111.9 mol per day (BVAD
  Table 3-31, by construction).
- **B2.** An unstarved crop at today's per-m² rate (~48 mol C per ~136-day crop, ~0.35 mol C per m² per
  day) would fix ~70 mol C per day at 200 m² — ~70 % of B1 averaged over a crop, far above 100 % at
  peak, near 0 for the seedling.
- **B3.** It will be starved instead: the scrubber's pool at 0.13 kPa holds a few mol, the lit crop at
  peak asks several times the crew's hourly output, so in lit hours uptake is capped near the crew's
  exhalation rate, and the night's CO₂ is scrubbed away. Closure share over the run **20–50 %**, crop
  carbon per m² **below** the 1 m² crop's.
- **B4.** O₂ never climbs without bound: the regulator returns any surplus to the supply tank.
- **B5.** Water through the plants ~200× the 1 m² run (~209 kg per crop per m² → ~42 t per crop, ~300
  kg per day); the room's condensers carry it; the crew's store does not run dry over 1220 days.
- **B6.** Lamp energy ~640 kWh per day; the room holds its setpoint with the cooler scaled; rationing
  counts reported, not used as the verdict (`rationed == 0` cannot measure starvation).

**Readouts:** closure share (plant net carbon draw ÷ crew exhalation), daily and per crop; crop carbon
per m² against the 1 m² run; CO₂ and O₂ in the room (min/max); scrubbed and made-up totals; water
through plants, crew store, reserve top-ups; lamp energy and room temperature range; rationing.

## 3a. Step 1 — MEASURED (2026-10-21)

The lab: `rust/crates/station/examples/big_station.rs` (1 m² and 200 m² side by side, 1220 days, four
crew). Everything sized per m² of crop is ×a: crop and soil starts, the plants' tank (it starts empty
at both sizes: the reference's tank starts at 0, so the advisor's feared tank-vs-store mismatch does
not arise), the lamp, the chamber's heat capacity, cooler and heater, its walls by `chamber.yaml`'s box
rule (`2a + 4·0.78·√a`: 444 m² at 200 m², not ×200's 1 024). The room's air (9 500 mol), its CO₂ and
O₂ targets, the crew and their stores are the reference's. **Control:** the sizing at a = 1, through the
reference driver, reproduces `sealed_station_state.json` byte for byte (`--control`).

**Two stand-ins, neither bound.** Outside electricity is a lab flow that tops the battery back up each
minute from `boundary.grid`; heat rejection is the radiator and the structure's heat capacity ×a. The
structure ran at 100–129 K (1 m²: 162–176 K), so the cooler was **never** blocked by a warmer
structure; cooler-at-cap and heater-at-cap minutes are the same at both sizes (~1 770 and ~2 030 — the
setpoint's jumps at each re-sow and cold-period end), and the chamber held 4.00–22.07 °C (1 m²:
4.00–22.06). Rationed: 0 and 0 at both sizes — so the starvation below is the crop's kinetics, not the
arbitration backstop.

**The predictions:**

| | Predicted | Measured | |
|---|---|---|---|
| B1 | crew 98.6 mol CO₂/day | 98.62 mol/day | held (by construction) |
| B2 | an unstarved crop would fix ~70 mol C/day | did not occur — the crop is starved (B3) | — |
| B3 | CO₂-starved; closure share 20–50 %; crop/m² below 1 m² | starved: room CO₂ falls to **158 ppm** in lit hours (1 m²: never below 1 290). Grain 9.6–11.6 mol C/m² per crop (1 m²: 22.4), peak crop C 21.6–26.4 (48.2) — **43–55 %**. Closure share: crop 1 **36.7 %**, then 19.2, 9.9, 6.0, 4.4, 3.6, 3.2, 2.9 %; whole run **8.4 %** | starvation and crop held; the share held for crop 1 only — **missed** over the run (below) |
| B4 | O₂ never climbs without bound | 20.96–21.01 % | held |
| B5 | ~300 kg/day through the plants (~42 t per crop); the crew store does not run dry | **466 kg/day** (2.33 kg/m²/day — the same per m² as the 1 m² crop's 2.33, though it grows half as much); ~65 t per crop. Crew store 20 → 16.2 t (1 m²: → 17.8 t — the reference itself loses ~2.2 t to brine over 1220 days); reserve top-ups 1.5 t in all | store held; throughput **missed, 1.55× low** |
| B6 | lamp ~640 kWh/day; the room holds its setpoint | lamp 640 kWh/day in the warm phase (40 kW × 16 h, by construction); **430 kWh/day** averaged over the run (the cold period's dim lamp, 56 days of each crop); setpoint held | held |

**Why the closure share falls (measured, not asserted).** The lab books every crop cycle's carbon: the
ecosystem's net draw = the crop's change + the soil's change (litter, microbes, humus, consumers, the
litter sink), with a residual of 0.000 mol in every cycle. At each re-sow the old crop goes into the
soil (crop −4 372, soil +4 073 at the first), and the soil breathes it back out: soil carbon climbs
1 300 → 7 482 mol, its gain per crop falling 2 099 → 366. With the harvest off, nothing leaves, so in
the long run everything the crop fixes comes back and the net draw tends to zero — at 1 m² the same
(0.4 % → 0.0 %). **The share of the crew's CO₂ the crop holds at its peak is 31–38 % per crop and does
not fall** — that is the crop's capacity; turning it into closure needs the harvest to leave the room
(the food loop, §4 item 2).

**Is it the CO₂? (the attribution check, `--crew 800`).** 200 m² with 800 crew — every m² gets the 1 m²
run's CO₂ — over the first crop: grain **24.1** mol C/m², peak crop C **52.7** — back at (above) the 1 m²
run's 22.4 and 48.2. The room's CO₂ ran 2 733–3 883 ppm (the 9 500 mol room's scrubber cannot keep 800
crew at its target), hence the overshoot. So the half-sized crop at four crew is the CO₂ and nothing else
the sizing moved.

**An engine limit met on the way.** The first stand-in for outside electricity was a battery of 1e14 J.
Both runs (1 m² too) failed the every-step conservation check on day one: the check allows 1e-9 of the
step's largest transfer (`simcore::conservation`, `tol = atol + rtol·scale`), and a stock that large
rounds by ~0.016 J. The same bound applies to every stock that keeps a running total, the boundaries
included: at 200 m² the heat sent to space reaches ~1.9e12 J over 1220 days (ULP ~2e-4 J against a
minute's tolerance of ~1e-3 J) — inside the bound for this run, near it for a bigger or longer one. A
station "bigger than Biosphere 2" running for decades will meet it; not a change for this step, a
finding for Step 4.

**The crew's water store drains in the reference too** (20 → 17.8 t at 1 m² over 1220 days): the
recycler's losses. The approved 98 % recycler is folded into the adoption (§1).

## 3b. The plumbing Step 1 needed (landed, inert)

The sealed build read `chamber.yaml` inside itself at seven places, and its scrubber and O₂ makeup took
their targets on a `const` room size beside a second copy in the scenario, so no lab could size the
chamber. Now `SealedStationScenario::chamber` carries the chamber's coefficients (defaulting to the
file's) and the regulators read the scenario's `chamber_air_capacity_mol`. All 20 goldens identical;
`tests/chamber_sizing.rs` checks that a distinctive value reaches every reader (each reverted reader
turns a test red — measured). The user's rule from this step: parameters are inputs, not files re-read
inside a build (`CLAUDE.md`, invariants).

**Step 2 is the user's choice** (§4). What Step 1 says about the order: the crop can hold a third of
the crew's carbon but is starved to half its growth, and what it fixes comes back because nothing
leaves. Item 1 (CO₂ to the plants) and item 2 (the food loop) are both needed for closure; neither
alone reaches it.

## 4. After Step 1 (each its own choice, ordered by what Step 1 shows)

1. **CO₂ to the plants** (if B3 holds): keep the crew's CO₂ for the crop — store the scrubbed CO₂ and
   release it in lit hours, and/or a plant-aware target. Cited designs only.
2. **The food loop**: the harvest feeds the crew (turn on and re-measure `Harvest`), inedible biomass
   to compost, urine and waste to the plants' nutrients. Then the crew's food store becomes a buffer,
   not the diet.
3. **Room design at scale**: room air per m², soil depth vs hydroponics, chamber geometry — each a
   sourced choice for the user.
4. **Rooms as connectable units**: several farm rooms, a crew habitat, a wastewater marsh, linked by
   air and water — the shape a station "bigger than Biosphere 2" needs. Run speed is measured here.
5. **Sunlight through glass**, then solar and fission power, as choices.
6. **Adopt** the big station in one unfreeze (with the 98 % recycler); the 1 m² station stays as a
   test rig if anything still needs it.

## 5. Step 2a — the crew's CO₂ kept for the plants (the user's choice, 2026-10-21)

The user chose §4 items 1 then 2: *"Send the crew's CO₂ to the plants. Store what the air scrubber
removes and release it when the lights are on, using published designs. This fixes the half-size
crop."* — then the food loop. Both are built in the lab (`examples/big_station.rs`) first, item 1
measured and recorded before item 2 starts (advisor, 2026-10-21). Nothing in the reference changes.

**The published designs.**
- **CEEF, Rokkasho (Japan), 2005–07** — two crew, two goats and 150 m² of crops in sealed modules:
  *"Increased carbon dioxide (CO2) in the AHM [crew] atmosphere by respiration of crew and goats was
  separated and supplied back to the air in the PCM [plants]"*. Fig. 1, read off the rendered page:
  the CO₂ line runs separator → reservoir → reservoir → mass-flow controller → plant module; the
  waste processors' CO₂ joins the same reservoir. Tako, Y., Masuda, T., Tsuga, S. et al., *Major
  achievements of material circulation — closed habitation experiments using Closed Ecology
  Experiment Facilities*, JAXA Space Utilization Symposium (JAXA repository SA6000061006, 2017).
  A companion SAE paper (2006-01-2076, abstract only) says the recovered CO₂ held the growth
  chambers' CO₂ *"at a constant level during light periods"*. This is the design built.
- **NASA's Biomass Production Chamber** (contrast only): CO₂ held at 1000–1200 ppm in the light
  and *"allowed to accumulate from plant respiration during the dark cycles"* — the room as its
  own store. With crew in the same air that raises their CO₂ at night, so it is not built. Wheeler,
  R.M., *NASA's Controlled Environment Agriculture Testing for Space Habitats* (NTRS 20140017323).
  The same paper's sizing, for the readouts: *"about 20-25 m2 of crops could supply the O2 for one
  human, while about 50 m2 would be required for food"*.

**The build (lab).** The scrubber's outlet becomes a CO₂ store (a tank, starting empty, no size
limit on the first run so that its peak says what tank is needed) instead of `boundary.co2_removed`;
an injector moves CO₂ from the store into the room while the lamp is on, `k · (target − room CO₂)`,
no more than the store holds. Target and gain are the scrubber's own (0.13 kPa; 1e-2 /s), so the
scrubber acts only above the target and the injector only below it. The gain is DESIGN, like the
scrubber's: CEEF's mass-flow controller is not published as a rate.

**Predictions (written before the run; 200 m², four crew, 1220 days, harvest still off):**
- **C1 — "this fixes the half-size crop" (the user's claim, tested).** The crew's 98.6 mol/day
  exceeds what an unstarved crop fixes on average (~70 mol C/day, B2), and the cold period (56 days
  of a seedling under a dim lamp) banks ~5 000 mol before the crop's peak asks for more than the
  crew breathes out. So the store does not run dry: grain and peak crop per m² come back to ≥ 90 %
  of the 1 m² crop's (≥ 20 and ≥ 43 mol C/m²), every crop.
- **C2.** In lit hours the room holds near the target (no lit minute below 1 000 ppm, against
  158 ppm in Step 1) except while the store is empty, which C1 says does not happen.
- **C3 — the store keeps growing.** Nothing leaves (vented 0) and the harvest is still off, so
  the soil breathes each crop back (§3a) and the crew's carbon, imported from the food store,
  piles up in the tank: tens of thousands of mol by day 1220 (~100 mol/day less what the soil keeps).
  This is not closure — closure needs the food loop (item 2).
- **C4 — oxygen.** The crop's net O₂ over the run tends to zero for the same reason, so the O₂ tank
  supplies roughly the crew's whole need, as in Step 1 (within 10 %).

## 5a. Step 2a — MEASURED (2026-10-21)

`examples/big_station.rs -- --co2-store` (200 m², four crew, 1220 days; the 1 m² reference beside it
as the yardstick). Rationed 0 and 0. `--control` still reproduces `sealed_station_state.json` byte
for byte. The readouts now book the crew's exhalation from the crew's own flow, not from the food
store's fall (which a harvest would refill), and count the store's change as not a draw.

| | Predicted | Measured | |
|---|---|---|---|
| C1 | crop per m² back to ≥ 90 % of 1 m²'s; the store never runs dry | grain **22.30–22.32** mol C/m² per crop (1 m²: 22.44), peak crop **47.96–47.99** (48.24) — **99.4 %**, every crop; lit minutes the store ran short: **0** | **held — the half-size crop is fixed** |
| C2 | no lit minute below 1 000 ppm | lit-hour room CO₂ **1 255–1 596 ppm, mean 1 284** (Step 1: down to 158); 0 minutes below 1 000 | held |
| C3 | nothing leaves; the store piles up tens of thousands of mol | vented **0**; store **101 948 mol** at its peak (4.5 t of CO₂ — ~6 m³ as liquid), growing ~13 000 mol per crop from the third crop on; 84.3 % of everything the crew breathed out is in the tank at the end | held |
| C4 | O₂ tank supplies the crew's whole need within 10 % | the tank gave **101 457 mol** against 120 216 at 1 m² — **84 %** | **missed**: the soil keeps carbon (below) |

**What the crop does with the CO₂.** The share of the crew's carbon the crop holds at its peak rose
from 31–38 % (Step 1) to **69.5 %**, every crop; on its best days the crop drew twice the crew's
output (best day 200.8 % in crop 1, 130 % later — the store paying out). Closure share over the
run **15.7 %** (Step 1: 8.4 %), and the cycle books still close to 0.000 mol.

**Why C4 missed.** I predicted the crop's net draw would tend to zero, as at 1 m². It does — the crop
change per cycle is ±3 mol after crop 1 — but the **soil** keeps a share of each crop: soil carbon
2 765 → 14 306 mol, gaining ~700–900 mol per crop by the end. That carbon is O₂ the crew did not
have to buy: the O₂ tank's saving (16 %) equals the closure share (15.7 %). The soil's gain is
falling crop to crop, so this saving shrinks toward zero over decades without a harvest.

**Water through the plants is unchanged by the crop's size:** 465 kg/day, 2.33 kg/m²/day, the same
as at half the crop (Step 1) and at 1 m². So transpiration here is set by the lamp and the air, not
by the leaf mass — B5's miss (1.55× low) was not about growth.

**What it leaves.** The CO₂ loop is closed in the sense that nothing is thrown away, but the carbon
ends in a tank, not in food: the crop is re-sown into the soil and the crew still eats the imported
store. That is item 2 (the food loop, §6).

## 6. Step 2b — the food loop (lab, on top of the CO₂ store)

**The build (lab, `--food-loop`, which turns the CO₂ store on too).**
- **A batch harvest at maturity.** When the crop matures, the grain minus the next crop's seed goes
  to the crew's food store, then the usual re-sow runs. Not the existing `Harvest` flow: its own
  param file calls its continuous draw (τ ≈ 1.16 days) the wrong form, and draining the grain would
  leave the re-sow no seed. Real crops are harvested once, at maturity (BVAD Table 4-89: wheat 75–90
  days after planting; NASA's BPC wheat *"harvested at physiological maturity"*, Wheeler).
- **Inedible parts to the soil** — straw, leaves and roots. Already what the re-sow does
  (`reset_crop` puts everything but the seed into the litter); recorded, not rebuilt. The soil's
  decomposers are the compost; CEEF burned its inedible parts and feces and recovered the CO₂
  instead, a faster path to the same tank.
- **Feces to the soil** (`close_feces`, an existing switch: the crew's fecal carbon goes into the
  litter instead of a waste boundary).
- **Urine and nitrogen: a gap, not built.** The crew have no nitrogen books and the grain carries
  none, so harvesting removes no nitrogen and urine has none to give back. (Corrected after the run:
  the sealed station adds no fertilizer — its rate is 0; the crop's nitrogen comes from a soil pool of
  100 kg N per m², recorded as non-physical in `post-roadmap-nitrogen-cycle-form.md` — real soils hold
  ~0.3.) Closing nitrogen needs nitrogen in the food and the crew first.

**Predictions (written before the run; 200 m², four crew, 1220 days, store on):**
- **D1 — food share ~30 %.** Grain 22.3 mol C/m² less ~0.16 of seed, × 200 m² ≈ 4 430 mol per
  140-day crop ≈ 32 mol C/day, against the crew's 103.9 (98.6 ÷ 0.949). So the crop feeds **~30 %** of
  the crew and the food store falls ~72 mol/day instead of 104. A sizing limit, not a bug: this soil
  wheat under this lamp grows ~22 mol C of grain per m² per 140 days; NASA's estimate is ~50 m² of
  crops per person for food (Wheeler), CEEF fed 2 crew ~90 % from 150 m² of 23 crops.
- **D2 — closure share rises to ~45 %** (2a: 15.7 %): the harvested grain is carbon the plants fixed
  and the crew eat instead of imported food; the O₂ tank's supply falls with it, to **~55 %** of the
  1 m² run's.
- **D3 — the tank grows slower**, ~8 000–9 500 mol per crop instead of ~13 000: the imported food
  falls by the harvest.
- **D4 — the crop is unchanged** (grain and peak crop per m² within 1 % of 2a's): the seed is kept
  and the soil still gets the straw and roots.

## 6a. Step 2b — MEASURED (2026-10-21)

`examples/big_station.rs -- --food-loop` (200 m², four crew, 1220 days, the CO₂ store on). Rationed 0
and 0. Each cycle's carbon books — crop, soil, harvest leaving, feces arriving — close to 0.000 mol.

| | Predicted | Measured | |
|---|---|---|---|
| D1 | the crop feeds ~30 % of the crew; the food store falls ~72 mol/day | **30.4 %** of the crew's food per crop (4 429 mol C per 140-day crop, 22.15 mol C/m²); **28.0 %** over the run (the last, unfinished crop is not harvested); the store falls **74.9** mol/day (104 without the loop) | held |
| D2 | closure share ~45 %; the O₂ tank ~55 % of the 1 m² run's | closure share **36.4 %** over the run, settling to ~30 % per crop; the O₂ tank gave **76 475 mol — 64 %** of the 1 m² run's 120 216 | **missed** (below) |
| D3 | the CO₂ tank grows ~8 000–9 500 mol per crop | 7 052, 8 841, 9 338, 9 485, then **9 550, 9 594, 9 630** — still rising; peak **77 403 mol** (3.4 t CO₂; 2a: 101 948) | inside the range for crops 2–4, **above it** from crop 5, still rising |
| D4 | the crop is unchanged | grain 22.30–22.31, peak crop 47.96–47.98 mol C/m² (2a: 22.30–22.32, 47.96–47.99) | held |

**Why D2 missed.** I added the harvest's share to Step 2a's 15.7 %, but the two are not additive: in
2a, most of the closure was the **soil** keeping part of the grain it was given. Eaten grain is grain
the soil never gets, so the soil now gains less — soil carbon ends at 10 320 mol (2a: 14 306), its
gain per crop falling 3 068 → 488. What is left is the harvest itself: 4 429 mol per crop is 32 % of
the crew's 13 806 mol of exhaled CO₂, and the closure share settles there.

**The O₂ the station buys is the CO₂ in the tank.** The O₂ tank's supply over the run (76 474.6 mol)
equals the CO₂ store's final contents (76 475.4 mol) to within 1 mol: every CO₂ molecule the plants
do not take back holds the O₂ the crew breathed into it. So the remaining open part of the loop is
one number — the tank's growth, ~68 mol/day (= the imported food) — and closing it needs either more
food from the plants (more crop, more light, more productive crops) or turning that CO₂ back into O₂
(a CO₂ reduction system, as ISS's Sabatier path does, or more plants than food needs).

**Sizing, against the real world.** NASA's estimate is ~20–25 m² of crops per person for O₂ and ~50 m²
for food (Wheeler, NTRS 20140017323); CEEF fed two crew ~90 % from 150 m² of 23 crops. Here 200 m²
of this soil wheat feeds 1.2 crew-equivalents (30 % of four) — ~165 m² per person. Whether to close
the gap with area, light, crops or CO₂ reduction is the user's choice; nothing here was tuned.

**Nitrogen.** The inedible parts already return their nitrogen: the re-sow moves the old plants'
nitrogen into the soil's litter, which the soil mineralizes back. The grain, the crew and urine carry
none, so the harvest takes no nitrogen out. No fertilizer is added (the sealed station's rate is 0):
the crop draws on a soil pool of **100 kg N per m²** (20 t at 200 m²), already recorded as non-physical
(`post-roadmap-nitrogen-cycle-form.md`; real soils ~0.3 kg N/m² in all). Closing it means nitrogen in
the grain and food, crew nitrogen books, and urine back to the soil — and a soil small enough for the
loop to matter (§7).

**Water through the plants** is unchanged (465 kg/day, 2.33 kg/m²/day): the crop is the same crop.

## 7. Step 2c — nitrogen through the food (approved by the user, 2026-10-21)

The user, on hearing the food loop closes carbon but not nitrogen: *"the food should have a nitrogen
content. as well as other elements and microelements, that is the final goal - fullest cycle
simulation of energy, elements, nutrients"*; then *"ok i agree"* to nitrogen first. Phosphorus,
potassium and trace elements are a later choice: each is a new quantity in the frozen core.

**What the model has (read 2026-10-21).** Nitrogen already cycles inside the soil and plants: the
plant's one nitrogen pool (`plant_n`, held against the leaves', stems' and roots' carbon — not the
grain's), shedding to litter, the decomposers mineralizing it back to `soil_n` (the plant-available
pool). Nothing leaves: no leaching, denitrification or volatilization, and the sealed station adds no
fertilizer (rate 0). The soil starts at 100 kg N per m² — non-physical, recorded; real soils hold
grams of available nitrogen per m². The crew and the grain carry no nitrogen.

**The build (lab, `--nitrogen`, on top of `--food-loop`).**
- **Food nitrogen**, a stock beside the food store. The imported food carries BVAD's menu nitrogen:
  Table 4-61 (resupplied menus at 12.71 MJ/CM-d) gives 122–125 g protein per crew-day; 122 g ÷ 6.25 =
  **19.5 g N per crew-day**, over the model's own 25.97 mol C per crew-day. (BVAD's caveat: the table
  compares menus and is not absolute values.)
- **Grain nitrogen at harvest**: wheat grain is **2.49 % N of dry mass** — USDA FoodData Central
  168890, *Wheat, hard red winter*: 12.61 g protein and 13.1 g water per 100 g, protein = N × 5.83.
  Taken from the plant's nitrogen, but never below what the straw keeps: the cited residual 0.5 % of
  its dry mass (`nitrogen.yaml` `n_residual`) plus the seed's share. The model's nitrogen target leaves
  the grain out, so this cap may bind: a finding if it does, not a thing to tune.
- **The crew** eat nitrogen with their carbon at the food store's average N:C and pass it all (an adult
  is in balance): **88 % in urine** to the soil's available nitrogen, **12 % in feces** with the fecal
  carbon to the litter — Jönsson & Vinnerås 2004, as tabulated in EcoSanRes Fact Sheet 6 (2005):
  urine 85–90 % of excreted N in every country listed. Contrast: BVAD Table 4-34's feces protein
  (4.5 g/CM-d ≈ 0.7 g N) would be ~4 %. The urine's water still goes to water recovery; separating its
  nitrogen to the soil is a simplification (EcoSanRes applies the urine itself).

**Predictions (written before the run; 200 m², four crew, 1220 days, store and food loop on):**
- **N1.** The crew eat **78.1 g N/day** (4 × 19.5) while the store is all imported food.
- **N2 — the cap binds.** Unrestricted, the grain would take 4 429 mol C × 0.0267 kg DM/mol C ×
  2.49 % = **2.94 kg N per crop**. The plant holds its nitrogen against its vegetative carbon only, so
  at maturity I expect it to hold less than grain + straw residual: the grain gets **50–70 %** of
  USDA's nitrogen (1.5–2.0 kg per crop).
- **N3.** So the harvest covers **15–20 %** of the crew's nitrogen (27 % uncapped), below its 30 %
  share of their carbon.
- **N4 — nitrogen piles up in the soil**, as CO₂ in the tank: the imported food's nitrogen arrives
  in urine and feces and nothing removes it — ~60–65 g/day, **~75 kg over the run**, against a soil
  pool of 20 t. The crop cannot feel it.
- **N5.** Carbon: grain and peak crop within 1 % of Step 2b's (the soil's nitrogen is ~10⁴× what the
  crop needs); the nitrogen books close to 0 every crop.

## 7a. Step 2c — MEASURED (2026-10-21)

`examples/big_station.rs -- --nitrogen` (200 m², four crew, 1220 days, store and food loop on).
Rationed 0 and 0. Each cycle's nitrogen books — plant, soil (mineral, litter, microbes, humus) and
food — sum to 0 within 3·10⁻⁷ kg. Run 2026-10-21, ~13 min.

| | Predicted | Measured | |
|---|---|---|---|
| N1 | the crew eat 78.1 g N/day | **78.1** in crop 1, falling to **76.7** by the last: the store's mix now holds grain, with less nitrogen per carbon than the menu (0.57 against 0.75 g N per mol C) | held |
| N2 | the cap binds; the grain gets 50–70 % of USDA's 2.94 kg N per crop | the cap binds, but at **85.8 %**: 2.52 kg of 2.94, every crop. The plant holds **3.21 kg N** at maturity (≈2.3 % of its leaf, stem and root dry mass); the straw keeps its 0.5 % (0.69 kg) and the grain gets the rest | **missed** (high) |
| N3 | the harvest covers 15–20 % of the crew's nitrogen | **23 %** per crop (2.52 of ~10.9 kg); **21 %** over the run (20.2 of 94.4 kg) | **missed** (follows N2) |
| N4 | ~75 kg of nitrogen piles up in the soil | **71.0 kg** into the soil (8.2–8.4 kg per crop), 3.2 kg in the growing crop at the end, the food store down 74.2 kg; 20 t of soil nitrogen does not notice it | held |
| N5 | carbon within 1 % of 2b; nitrogen books close | carbon **identical** to 2b to the printed digit (harvests, CO₂ store 76 475.4 mol, O₂ bought 76 474.6); nitrogen books close every crop | held |

**Why N2 missed.** I guessed the plant would hold its nitrogen thinly because its target leaves the
grain out. It does not: at maturity the leaves, stems and roots hold ~2.3 % N, so the straw can give
up most of it and still keep its cited 0.5 %. What binds is that residual, not a shortage. Here 2.52
of 3.21 kg is 79 % of the plant's nitrogen in the grain, roots included. Field wheat: 57–83 % of the
plant's nitrogen in the grain across 15 durum cultivars (Desai & Bhatia 1978, *Euphytica* 27:561–566,
doi 10.1007/BF00043182 — abstract only, read via a search summary of the Indian Academy of
Sciences repository record; full text not read), and roots hold 10–20 % of a spring wheat's nitrogen
at maturity (Andersson & Johansson 2006, *J. Agron. Crop Sci.* 192:121–131, abstract). The model's
79 % counts the roots; most field figures count only the plant above ground, and on that basis the
model's share would be higher — at or above the top of the field range. It follows from the straw
keeping only its cited 0.5 %; not tuned.

**What the books show, and what they cannot.** Nitrogen now goes round the whole loop: soil → plant →
grain → food → crew → urine (88 %) and feces (12 %) → soil, and the inedible parts → litter → soil.
Nothing is lost, so the imported food's nitrogen piles up in the soil, as its carbon piles up as CO₂
in the tank. But the soil starts at 100 kg N per m² (20 t; non-physical, recorded): the 71 kg moved is
0.35 % of it, so the crop cannot feel the loop. Making nitrogen limit the crop needs a soil of real
size (grams of available N per m²) and real loss paths (leaching, denitrification, ammonia from urine)
— each a sourced choice, not made here. Phosphorus, potassium and trace elements each need a new
quantity in the frozen core.

## 8. Step 3 — a soil of real size, and its nitrogen losses (the user's choice, 2026-10-21)

The user chose "A" from the list after Step 2c: a soil holding grams of available nitrogen per m², and
the real ways nitrogen leaves a soil. Lab only (`big_station.rs`), as 2a–2c.

**The source: [F] Chapter 18, "Soil Nitrogen Balance"** (Soltani & Sinclair, *Modeling Physiology of
Crop Development, Growth and Yield*, pp. 239–252; PDF in `sources\`) — the same book the model's soil
water already follows (Ch. 13–14). It gives the soil's starting nitrogen from routine soil data (Eqns
18.19–18.24, with a worked example), what the roots can reach (Eqn 18.5), and three losses:
ammonia gas (18.13, Table 18.1), leaching with drained water (18.14) and denitrification (18.16–18.18).
Its mineralization (Stanford & Smith, 18.6–18.11) is **not** taken: the model already mineralizes
through its litter → microbes → humus chain, and two forms for one process would double-count.

**Read before designing (2026-10-21).**
- *The surplus.* The crew's urine brings ~0.34 g N per m² per day to the soil (88 % of 78 g/day over
  200 m²); the crop takes ~0.115 (3.2 kg per 140-day crop). Most of the crew's nitrogen comes from the
  imported food, so a soil of real size will **fill**, not starve: Step 2c put 71 kg into the soil,
  ~350 g N/m², against [F]'s example soil of 3.9 g N/m² in solution. The question is whether the
  losses keep up, not whether the crop runs short.
- *Which losses can run here.* A 300-day run (200 m², `--nitrogen`): the root zone **never drains** —
  `biosphere.drainage` moves 0 kg; the station waters up to the drained-full level and no higher. The
  only water leaving the soil is the overflow from below the roots, 39.7 kg/day, into the plants' tank,
  which waters the plants again. So, by [F]'s own rules: **leaching** (from the top layer, with its
  drainage) is 0, and what leaves below the roots comes back with the watering — a loop, not a loss;
  **denitrification** needs the top layer wetter than drained (FTSW1 > 1), which never happens. Neither
  is built. The one loss that runs is **ammonia from urine**.
- *Where the gas goes.* The room's air has no nitrogen stock. Ammonia in a station is removed by the
  air's trace-contaminant control; a loss to a boundary is an open leak in the books, and is shown as one.

**Step 3a — the soil of real size, no losses (`--real-soil`, on top of `--nitrogen`).**
- *The soil*: [F] Table 13.1's **silt loam** (bulk density 1.37 g/cm³; water at the lower limit 0.086,
  drained upper limit 0.218, extractable 0.132 m³/m³ — the model's 0.13 is the same soil). Nitrogen in
  the model's reference layer, 0.30 m (`soil_layer_depth`): 411 kg of soil per m² (Eqn 18.19). Solution
  nitrogen at [F]'s worked-example concentrations, 15 mg/kg nitrate and 1.8 mg/kg ammonium ([F]: "little
  error results from general estimates"): **1.97 g N/m²** (Eqns 18.22–18.23), **0.39 kg** at 200 m²,
  replacing 20 t.
- *What the roots can reach*, replacing the availability band (1 and 50 kg/m², design values sized for
  the 100 kg soil, which would switch uptake off at grams): Eqn 18.5, the nitrogen dissolved in the
  layer's plant-available water, `(NCON − 1 mg/L) × ATSW1 × FROOT1`, with NCON the layer's nitrogen over
  all its water (lower limit + available, Eqn 18.24). Uptake per day is capped at it ([F] Ch. 17:
  "if NUP is calculated to be greater than SNAVL, it is adjusted at SNAVL"), applied per step as a
  daily amount × dt. FROOT1 is the model's existing root-zone fraction (Eqn 18.4, already built). The
  model's one root-zone water store has no layers: the 0.30 m layer is taken to be as wet as the root
  zone (recorded; [F] notes its own top-layer choice "is not required").
- *Left out, on purpose*: the soil's organic matter. A silt loam holds 1.07 % carbon and 0.110 %
  nitrogen ([F] Table 18.2): ~450 g of organic N and ~4.4 kg of carbon per m² in the 0.30 m layer — at
  200 m², ~73 000 mol C, which breathes out CO₂ as it decays (in a sealed room that is Biosphere 2's
  story). Adding it is its own choice, with its own carbon prediction; 3a keeps the carbon books equal
  to 2c's so that the nitrogen change is read alone.

**Predictions (written before the run; 200 m², four crew, 1220 days, store, food loop and nitrogen on):**
- **R1 — the soil fills.** Solution nitrogen rises by ~0.25–0.30 g/m² per day after the first weeks
  (Step 2c's ~60 g/day into the soil, less what sits in litter): ~35–45 g/m² by the first harvest,
  **~250–350 g/m² by day 1220**. As a concentration in the layer's water at drained-full (65 mm),
  ~30 mg/L at the start, **~600 mg/L by the first harvest and thousands by the end** — past both
  reference points [F] uses (200 mg/L stops its mineralization; 400 mg/L caps its denitrification).
  The model has no salt damage, so the crop cannot show what that would do.
- **R2 — the crop is not short of nitrogen, except perhaps in the first crop's first weeks.** At sowing
  the roots reach ~0.6 g N/m² per day (half the layer, at 30 mg/L), above the crop's average need.
  Grain and peak crop within 1 % of 2c; plant nitrogen at maturity 3.21 kg ± 1 % from the second crop.
- **R3.** Carbon identical to 2c to the printed digit, unless R2's early weeks bind (then within 1 %).
  Nitrogen books close every crop.

**Step 3b — ammonia from urine (after 3a, measured).** [F] Eqn 18.13: a share VOLF of each application
leaves as ammonia. Urine is mostly urea (the first constituent of BVAD's urine ersatz; BVAD: urine was
vented on Shuttle "to avoid the breakdown of urea to ammonia"), so Table 18.1's **urea** row; the
chamber's 75 % humidity is its **humid** column. Read off the page (p. 245, Delgado
et al. 2010 after Meisinger & Randall 1991), urea, humid: **10 % surface-applied, 2 % incorporated**
(sub-humid 15 / 3, dry 25 / 5). EcoSanRes advises incorporating urine "to avoid … the loss of ammonia".
Which one is the user's choice, and so is where the ammonia goes (removed from the air = lost; or
scrubbed back into the plants' water).

## 8a. Step 3a — MEASURED (2026-10-21)

`examples/big_station.rs -- --real-soil` (200 m², four crew, 1220 days, store, food loop and nitrogen
on). Rationed 0 and 0. Nitrogen books close every crop (within 5·10⁻⁹ kg). Run 2026-10-21, ~13 min.

**The cap is shown to fire.** A throwaway run with the floor raised from 1 to 1 000 mg/L (250 days,
not kept) starves the first crop — grain 0.39 mol C/m² instead of 22.3, the uptake capped in 1 328
plant steps, 22 kg of nitrogen held back — so R2's 0 counts a live cap, not a dead one. With the real
floor, the closest the cap came: the roots could reach at least **9.2×** what the crop wanted (first
crop), 24× in the second, 162× in the last. Outputs: `sources\temp-evidence\real-soil\` (`n300.txt` the
2c run §8's drainage figures come from, `rs1220b.txt` this run, `floor1e-3.txt` the throwaway).

| | Predicted | Measured | |
|---|---|---|---|
| R1 | solution N ~35–45 g/m² by the first harvest, ~250–350 g/m² by day 1220; ~600 mg/L by the first harvest, thousands by the end (both at drained-full, 65 mm) | **34.8 g/m²** at the first harvest (from 1.97), rising ~0.29 g/m² per day every crop after; **341.9 g/m²** (68.4 kg) at day 1220. At drained-full (64.8 kg of water per m²): **536 mg/L** at the first harvest, **5 276 mg/L** at the end. The highest at any day's end, at the dry end of a watering cycle (the same nitrogen in less water): 777 and 7 809 mg/L | held |
| R2 | not short of nitrogen, except perhaps in the first crop's first weeks | the roots' reach **never** capped the uptake — 0 plant steps in all nine cycles. The first crop spends its first 8 weeks in the cold, needing almost nothing, while urine fills the soil | held (the "perhaps" did not happen) |
| R3 | carbon identical to 2c to the printed digit | **identical**: harvests, CO₂ store 76 475.4 mol, O₂ bought 76 474.6, plant nitrogen at maturity 3.213 kg | held |

**What it shows.** With a soil of real size, the nitrogen the crew bring in from imported food has
nowhere to go. The crop takes about a third of what urine delivers, so the soil solution climbs past
every reference point [F] uses — 200 mg/L, where its mineralization stops, in the first crop; 400
mg/L, where its denitrification is capped, soon after — to ~5 300 mg/L at drained-full by the fourth
year (~7 800 at the dry end of a watering cycle). The model
has no salt damage, so the crop grows as if nothing were wrong; a real crop would not. The nitrogen
that 2c hid in a 20 t soil is now in plain sight.

**What 3b can and cannot do.** The one loss that runs here, ammonia from urine, takes 2 % or 10 % of
it (Table 18.1, humid; incorporated or surface-applied): 1.4 or 6.9 g N/day of the ~69 in urine. The
soil would still gain ~0.26–0.29 g/m² per day. [F]'s other two losses are closed by the station's own
watering (no drainage from the root zone, never waterlogged). So **none of [F] Ch. 18's three losses
balances this loop** under this station's watering (2026-10-21) — losses outside that chapter, such as
denitrification in soil that is not saturated, were not looked for. What would: less imported nitrogen (more of the crew's food grown here), nitrogen taken
out on purpose (urine kept back or its nitrogen stored, as the CO₂ is), or watering that drains — each
a design choice for the user, not a soil property.

## 9. Step 3c — a farm that feeds the crew, the diet's switch, and a urine store (the user's choice, 2026-10-21)

The user, on 3a's finding, chose this ahead of 3b (ammonia, §8): *"The solution is - a bigger "soil" -
bigger crop, a marsh with enough size. The crew initially starts eating imported food. nitrogen goes
into the soil (or to the marsh and then transported manually to the soil by the crew). the crew starts
eating grown food - nitrogen reaches e relative balans"*. A store for the surplus came from a side
note (the nitrogen already piled up never leaves a sealed station on its own; watering, rain and
scrubbing move it in a circle) and was approved: *"yes"*. Also approved, for later steps: watering and
artificial spray or rain (*"yes, absolutely"*), and a marsh that holds the wastewater. Lab only
(`big_station.rs`), on top of `--real-soil` so that a nitrogen shortage can show.

**Why the pile should shrink.** An adult keeps no nitrogen, so a crew eating grown food returns to the
soil what the crop took: the loop is closed. Only imported food brings new nitrogen. In 3a the crew ate
~70 % imported food for all 1 220 days (the crop fed 30 %), and the store's mix kept them on it: the
crew eat at the store's average, and a 5·10⁵ mol store (~13 years of food) dilutes each harvest.

**The build (lab, `--feed-crew`, on top of `--real-soil`).**
- **The farm: 700 m²**, the round area above what feeds four crew. 2b measured 22.15 mol C of grain
  per m² per 140-day crop and the crew eat 103.9 mol C/day, so 658 m² feeds them exactly; 700 m² gives
  ~107 % (15 500 against 14 550 mol C per crop). Everything else sized per m² scales as in §3a.
- **Grown food first, imported food as a reserve.** The harvest goes to the crew's food store, as in
  2b. The imported food becomes its own reserve stock (the reference's 5·10⁵ mol C, with its
  nitrogen at BVAD's menu ratio), moved into the food store **only when the store would run short** —
  carbon and nitrogen together, at the imported ratio, so the crew's average reads the mix truly. The
  crew start on the reserve: there is no harvest before day ~140.
- **Urine to a tank, not the soil.** The crew's urine nitrogen (88 %) goes to a urine store; feces still
  go to the litter (12 %). EcoSanRes Fact Sheet 6 (read in full): urine *"should be stored for between
  one and six months"* before use (hygiene; the store's age is not modelled — after the first month
  the tank always holds more than a month's urine, a readout).
- **Dosed to replace what the roots take, in the cited window.** Each step, while the tank holds it,
  the dose equals the roots' uptake that step (the soil's solution nitrogen held at its level), but
  only from sowing to two-thirds of the season: EcoSanRes, urine is *"best utilized if … applied prior
  to sowing and up until two-thirds of the period between sowing and harvest"*, *"the last application
  … at least one month prior to harvesting"*. Two-thirds of the 140-day cycle is day 93 after sowing,
  47 days before harvest. Outside the window the crop draws on the soil alone. This is "on demand"
  as approved; the guideline's own dose is a fixed rate (below), kept as the cross-check.
- **The cited cross-check and limit.** EcoSanRes' rule of thumb: *"apply the urine produced by one
  person during one day … to one square metre of land per growing season"*, and *"the maximum
  application rate before risking toxic effects is at least four times the dose above"*. Here one
  person-day of urine holds **17.2 g N** on the imported menu (19.5 × 0.88) and **~13.0 g N** on an
  all-wheat diet (2c's grain, 0.569 g N per mol C × 25.97 mol C per crew-day × 0.88). So the rule's dose
  is **13–17 g N/m² per crop**, its toxic limit **~52–69 g N/m² per crop**. This replaces 3a's bare
  mg/L as the readout for "too salty". (3a's urine landed ~0.34 g/m²/day, ~48 g/m² per crop — near that
  limit before counting what had piled up.)
- **Not built here:** ammonia (3b; incorporating the urine, as EcoSanRes advises, is the 2 % case),
  the marsh, draining or spray watering — each its own later step.

**Carbon decides the nitrogen (advisor, 2026-10-21).** A sealed station can hold only the carbon it is
given. At 700 m² a crop at its peak holds ~33 600 mol C (48 per m², §6a), and the soil gains carbon
every crop (2b: 3 068 falling to 488 mol per crop at 200 m², ~26 000 over the run at 700 m²). The crew
breathe out ~13 800 mol per crop. That extra carbon can come only from imported food the crew eat —
and each mol of it brings 0.75 g of nitrogen. So the imports do not stop when the first harvest could
cover the diet; they stop when the crop and the soil have filled with carbon.
**The alternative, named, not built:** CEEF bought CO₂ from outside (*"CO2 addition from external
source"*, 23.5 mol C/day in its 2007 run; Tako et al., Fig. 2b, read in full). That builds the farm's
carbon with no nitrogen attached — a lever on the pile's size, and the user's choice if this run shows
the imports are large.

**Predictions (written before the run; 700 m², four crew, 1220 days, CO₂ store, food loop, nitrogen
and real soil on):**
- **F1 — the first crops are short of carbon.** Before the first harvest only the crew's ~13 800 mol and
  the soil's breath feed the crop. Grain per m²: crop 1 **40–65 %** of 2b's 22.15 mol C/m², crop 2
  **70–95 %**, from crop 3 or 4 within **5 %**.
- **F2 — imports are the carbon the farm fills with.** Imported food eaten: all of the first ~140 days,
  then each crop's shortfall — **40 000–70 000 mol C** over the run (about 100–170 days of the whole
  crew's food), most of it before day ~420. From crop 4 on, imported food is **under 10 %** of the diet;
  over the run the crop feeds **65–85 %** (2b: 28 %).
- **F3 — the imported nitrogen: 30–53 kg** (F2 × 0.75 g/mol; 3a: ~74 kg eaten). Where it ends: the
  standing crop (up to ~11 kg at maturity), the soil's litter and humus (a few kg), the soil solution
  (held near its 1.4 kg start), and **the rest in the urine tank, 15–35 kg at day 1220**, flat or nearly
  so after the ramp. The tank holds the pile; the soil does not.
- **F4 — the soil stays a soil.** Solution nitrogen between **0.5× and 2×** its 1.97 g/m² start all run
  (3a: to 342 g/m²). Doses per crop **8–14 g N/m²** — the same size as EcoSanRes' person-day rule
  (13–17), and far under its toxic limit (52–69).
- **F5 — late-season nitrogen may bind.** With no dose in the last 47 days, the roots' reach may cap
  uptake in some steps during grain fill (3a: never). If it does, grain within 3 % of F1's carbon-limited
  value; the count is reported, not tuned.
- **F6.** Rationed 0 and 0; carbon and nitrogen books close every crop.

**Readouts.** Per crop: grain per m² and as a share of the crew's food; imported food eaten (mol C,
kg N); the urine tank's contents and inflow; doses per m² against the person-day rule and its 4×
limit; solution nitrogen min/max (g/m², and mg/L at drained-full); capped uptake steps; carbon in crop,
soil, food store and CO₂ tank. Over the run: where the imported nitrogen ended.

**The documented ways to send ammonia back to the crops** (asked by the user; for 3b, not built here).
Read in full: EcoSanRes (incorporate urine to avoid ammonia loss) and Tako (CEEF). The rest from
search summaries, **full text not read**:
- *Wet scrubbers.* Livestock barns spray slightly acidic water. Melse & Ogink (2005, *Trans. ASAE*): acid
  scrubbers removed 40–100 % of ammonia, 96 % on average; with sulfuric acid the result is an
  ammonium-sulfate solution used as fertilizer. A 2016 study of slightly acidic spray scrubbers
  (*Front. Environ. Sci. Eng.* 10(6)): the captured ammonium *"should be an excellent fertilizer"*.
- *Condensate.* The ISS removes ammonia partly by its dissolving in the humidity condensate (NASA
  NTRS 20180004945; ISS condensate 20–42 mg/L as N, National Academies). This model's chamber condensate
  already returns to the plants' water.
- *Leaves.* Above a small compensation point leaves take up ammonia from the air (Farquhar et al. 1980,
  *Plant Physiol.* 66:710–714).
- *Never forming it.* MELiSSA's nitrifying compartment turns urine ammonium into nitrate for the plants;
  Lunar Palace 1 recovered ~20.5 % of urine nitrogen in its 105-day run; Biosphere 2 sent its wastewater
  through a constructed marsh into the crop irrigation (Nelson et al. 1999, *Ecol. Eng.*).

## 9a. Step 3c — MEASURED (2026-10-21)

`examples/big_station.rs -- --feed-crew` (700 m², four crew, 1220 days; CO₂ store, food loop, nitrogen
and real soil on). Rationed 0 and 0; carbon books close to 0.000 mol and nitrogen books to ~1e-10 kg
every crop. `--control` still reproduces `sealed_station_state.json` byte for byte, and `--real-soil`
reproduces 3a's first crop to the printed digit (the refactor moved nothing). Outputs:
`sources\temp-evidence\feed-crew\` (`fc1220.txt` this run; `d160c.txt` its first 160 days with the
dose-rule counter; `twin700.txt` 160 days at 700 m² with urine straight to the soil, as 3a; `rs160.txt`
the 3a check; `rich700.txt` 160 days at 700 m² on the reference's 100 kg N/m² soil, never capped).

Per crop: harvest per m² (share of 2b's 22.15), the harvest's share of the crew's food, imported food
eaten, the soil solution at the crop's end:

| crop | harvest mol C/m² | of 2b | feeds the crew | imported mol C | soil solution g N/m² |
|---|---|---|---|---|---|
| 1 | 5.96 | 27 % | 28.7 % | 14 548 | 0.31 (lowest 0.06) |
| 2 | 8.46 | 38 % | 40.7 % | 10 378 | 3.92 |
| 3 | 10.60 | 48 % | 51.0 % | 8 626 | 9.31 |
| 4 | 12.45 | 56 % | 59.9 % | 7 128 | 15.45 |
| 5 | 14.20 | 64 % | 68.3 % | 5 837 | 21.19 |
| 6 | 15.66 | 71 % | 75.3 % | 4 609 | 25.99 |
| 7 | 16.74 | 76 % | 80.6 % | 3 587 | 29.88 |
| 8 | 17.48 | 79 % | 84.1 % | 2 829 | 32.93 |
| (9, day 100 of 140) | — | — | — | 0 | 34.77 |

| | Predicted | Measured | |
|---|---|---|---|
| F1 | crop 1 at 40–65 % of 2b, crop 2 at 70–95 %, within 5 % from crop 3 or 4 | **27 %, 38 %**, then a slow climb: **79 %** at crop 8, still rising | **missed** |
| F2 | imports 40 000–70 000 mol C, most before day ~420; under 10 % of the diet from crop 4; the crop feeds 65–85 % over the run | **57 541 mol C** (554 crew-days of food), 58 % of it in the first three crops; **49 %** of the diet at crop 4, 19 % at crop 8; the crop fed **56 %** over the run | total held; the timing **missed** |
| F3 | imported N 30–53 kg: standing crop ≤ ~11, litter and humus a few, solution near its 1.4 kg start, **15–35 kg in the tank** | **43.2 kg**: plant +11.3, litter/microbes/humus +7.4, food store +1.2, **soil solution +23.0** (1.38 → 24.34), **tank 0.41** | total held; where it went **missed** |
| F4 | solution 0.5×–2× its start all run; doses 8–14 g N/m² per crop, far under the 52–69 toxic limit | solution **0.03× to 17.6×** (0.06 to 34.8 g/m²); doses **9.2–13.3 g/m²**, under the limit | doses held; the soil **missed** |
| F5 | late-season nitrogen may bind; if so, grain within 3 % of the carbon-limited value | crop 1: capped in **621** plant steps (soil drawn to 0.06 g/m² after dosing stops at day 93); crop 2: 12; then **0**. Crop 1's grain is **identical** to the urine-to-soil twin and to a run on the reference's nitrogen-rich soil, which is never capped (6.117 mol C/m² all three): carbon, not nitrogen, set it | held |
| F6 | rationed 0 and 0; books close every crop | held | held |

**"Capped" is not "stressed" (a side agent asked, 2026-10-21, whether a nitrogen shortage can slow
this crop at all).** It can: 3a's floor test (§8a) cut crop 1's grain from 22.3 to 0.39 mol C/m². The
stress (`nitrogen_stress_factor`) scales photosynthesis only below the critical concentration, 4.0·10⁻⁴
kg N per mol C (~1.5 % of dry mass); the cap counter instead compares the uptake with what the roots
ask for, the higher dilution-curve target. Crop 1 ended at 7.687 kg N in ~11 500 mol C — **1.66× the
critical** — because a carbon-starved crop is small. The grain is identical across 7.7, 8.5 and 8.8 kg
of plant nitrogen, so the stress was 1 in all three runs: the shortage fell inside the range where the
model's crop does not feel it. A per-step stress readout was not added.

**Why F1 and F2 missed: the farm fills by a fixed share of what is missing, not all at once.** Each
crop's extra carbon is only the imported food the crew ate to cover the gap, and the soil keeps more of
it than the crop gains (1.1× the crop's gain in crop 2, 2.4× by crop 8; soil carbon +5 487 mol in crop 2, falling to +2 001 in crop 8; 30 146 by
day 1120). So the gap in the diet shrinks by about a fifth per crop — 71 → 59 → 49 → 40 → 32 → 25 → 19 %,
ratio 0.78–0.83 — a slow exponential, not a fill. I had budgeted the carbon right (the imports' total
held) but assumed the crop would take it first. At that ratio, ~95 % takes about six more crops
(~2.3 years). The crop is still short of CO₂: the tank ran dry in **19 %** of lit minutes (194 808 of
1 045 440), room CO₂ down to the 100 ppm floor, mean 1 059 ppm. The O₂ bought (10 893 mol) is again the
CO₂ left in the tank at the end (~10 950 mol, 9.1 % of the crew's breath), as in 2b.

**Why F3 and F4 missed: the dose rule ignores the soil's own supply.** The dose equals what the roots
take, but the soil solution also gains nitrogen from everything else (the "rest" column — all but doses
and uptake, consistent with the old crop's straw, shed leaves and feces breaking down: **+4 to +8 kg per
crop** after crop 1). The roots take most of their nitrogen inside the dosing window,
so the dose empties the tank every window (lowest 4 g); the soil's own release plus all the urine is
more than the crop takes, and the excess — the imported nitrogen — lands in the soil solution, not the
tank. The side agent (2026-10-21) warned that holding the soil by dosing would make F4 pass by
construction; it failed instead, through exactly the term it said to watch. The soil's gain per crop
follows the imports down (+3.8, +4.3, +4.0, +3.4, +2.7, +2.1 kg from crop 3), so it would level off
when the imports stop. That is the user's "relative balance", reached slowly; the pile is 34.8 g/m²
(**537 mg/L** at drained-full, 864 at the dry end of a watering cycle) where 3a reached 342 g/m² and
5 300 mg/L — a tenth, but still past [F]'s 200 mg/L (mineralization stops) and 400 mg/L reference points.

**The dose rule's own flaw, measured.** Dosing "what the roots took" holds the soil where it is and can
never raise it. In crop 1 the tank could have covered the shortfall in **28** of the 621 capped steps
(12 in crop 2, then none); the rest of the cap came after day 93, when EcoSanRes says to stop. It cost
no grain (the twin and the never-capped run). Not changed: the rule is the one approved.

**Unpredicted: the urine is not stored a month.** EcoSanRes advises storing urine one to six months.
The tank is emptied every window, so the urine made inside a window reaches the soil within days; only
the ~47 days made after each window (~3.2 kg) waits for the next sowing.

**Next (the user's choice):** (a) let the run go on — the farm is still filling and the imports still
falling; (b) CEEF's bought CO₂ (§9) to fill the farm's carbon without imported nitrogen; (c) a dose rule
that tops the soil solution up to a set level from the tank, which would keep the surplus in the tank as
F3 expected (⚠ not "the uptake less the soil's release": that holds the soil flat in the window and lets
it fall after day 93 — ~3.7 kg taken and ~1.9 kg released over crop 7's last 47 days, −1.7 kg a season
against a 1.38 kg start — so it would starve the crop; advisor, 2026-10-21); (d) 3b's ammonia, the marsh, or draining.

## 10. Step 4 — gas tanks charged at the start, a top-up dose, then drainage and a marsh (the user's choices, 2026-10-21)

The user, on §9a's four options: *"a) your choice b) the station can have gas tanks to store gases
initially and refill them from the inside atmosphere if it is technologicaly feasible. c)ok d)wastewaer
marsh and soil draining ok - ammonia with artificial rain should go to the soil again i think"*.

**Order (advisor, 2026-10-21): one change at a time, each measured before the next** — all three move
the same carbon and nitrogen books, and built together no one could say which did what. (a) runs now;
then (b) Step 4a; then (c) Step 4b; then (d) Step 4c, sized by what 4a and 4b leave.

- **(a), my choice: run 3c on to day 3000** (`--feed-crew --days 3000`, no code;
  `sources\temp-evidence\feed-crew\fc3000.txt`). At the measured ~0.8 per crop the diet's gap falls to
  ~5 % in about six more crops, and enough crops follow to see whether the soil's nitrogen levels off
  once imports fade. It is the baseline 4a and 4b are read against.
- **Ammonia (the old 3b) is dropped as a loss — the user's call, recorded.** In sealed air ammonia does not
  leave; it dissolves back into water the plants get (the chamber's condensate already returns to the
  plants' water here, §9; the ISS loses ammonia partly into its condensate, NTRS 20180004945), so it is a
  delay, not a sink. 3b measured it at 2–10 % of the urine's nitrogen. Not built as a zero-net loop;
  revisit only if the cabin's ammonia level matters for the crew's health.

**(a) MEASURED (2026-10-21): the farm fills toward a ceiling it does not reach in eight years.**
`fc3000.txt` (3c unchanged, 3000 days, 21 crops; rationed 0 and 0). The harvest climbs 27 → 79 % of
2b's per m² by crop 8 (as 3c), 86 % by crop 9, **89 %** by crop 20 (19.73 mol C/m²), still rising by
~0.4 % a crop. It fed **95 %** of the crew in crop 20; ~95 % took **12 more crops**, not the six §9a's
ratio implied — the gap's ratio per crop drifts from ~0.8 to ~0.93 as the soil's carbon gain slows
(+5 487 mol in crop 2, +721 in crop 20; soil carbon 49 250 mol at the end). The CO₂ tank is empty at
every crop's end (~60 mol) and ran short in 10 % of lit minutes: the farm is carbon-limited all run.
Imports never stop: 74 693 mol C in all (719 crew-days), still 793 mol in crop 20. Their 56 kg of
nitrogen: soil solution **53.6 g/m²** at the end (1 221 mg/L at a dry day's end), still gaining ~0.8
g/m² a crop; litter and humus 9.0 kg; the urine tank 6.1 kg. The baseline for 4a and 4b.

### 10.1 Step 4a — gas tanks charged at the start, refilled from the air (lab, `--co2-charge`, `--o2-charge`)

**Feasible, and done:** CEEF separated both gases from its rooms' air and kept them in reservoirs —
*"The oxygen (O2) added to the air in the PCM by photosynthesis of crops was separated and supplied to
the air in the AHM. Increased carbon dioxide (CO2) in the AHM atmosphere … was separated and supplied
back to the air in the PCM"* (Tako et al., p. 1; Fig. 1 draws the CO₂ line through two reservoirs and a
mass-flow controller). Size: 2a's CO₂ tank peaked at 4.5 t, ~6 m³ as liquid.

**What is there today.** The CO₂ tank (2a) already refills from the air and starts **empty**. The
oxygen side is **not a tank**: `boundary.o2_supply` is an outside source with no floor (it starts at 0
and goes negative — 3c "bought" 10 893 mol). Its regulator is two-sided (it returns surplus O₂ above the
setpoint), so a tank needs only a starting charge and a floor.

**The build (lab, on top of `--feed-crew`).**
- **CO₂: the existing tank starts charged** — `--co2-charge MOL` (an input; no default).
- **O₂: a real tank**, `lab.o2_tank`, starting at `--o2-charge MOL` (an input; no default). A lab flow
  replaces the reference's makeup on this run: the same law (gain × (setpoint − room O₂), both ways, the
  reference's gain and setpoint) but it never gives more than the tank holds. Nothing from outside.
- **The charges counted as starting stock**, so the books close against them as they stand.
- **Charges for this run, from 3c's measurements:** CO₂ **60 000 mol** (3c's imported food was 57 541 mol
  C — the carbon the farm filled with — rounded up; ~2.6 t, ~2.3 m³ as liquid); O₂ **11 000 mol** (3c
  bought 10 893; ~0.35 t).
- **Readouts added:** each tank's lowest point and when; lit minutes the CO₂ tank ran short (already
  there); steps where the crop's nitrogen stress factor is below 1, and its lowest value (3c showed
  "capped" is not "stressed", §9a — now the difference matters).

**Predictions (written before the run; 700 m², four crew, 3000 days, everything in 3c on):**
- **G1 — the carbon shortage of 3c's first crops is gone.** Crop 1 grain **≥ 90 %** of 2b's 22.15 mol
  C/m² (3c: 27 %), unless nitrogen stops it (G5).
- **G2 — imports shrink to the first crop.** The crew must eat the reserve until the first harvest
  (~14 500 mol C, as in 3c). After that a crop at ≥ 89 % of 2b covers the diet (700 m² gives 107 %), so
  imports are near **0 from crop 2 on** while the CO₂ tank lasts. Imported nitrogen **11–15 kg** in all,
  against 3c's 43 kg by day 1220.
- **G3 — the soil drains the CO₂ tank slowly.** The tank falls by the crop's standing carbon at each peak
  (~33 600 mol at full size), refills as the crop is eaten and rots, and loses for good whatever the soil
  keeps (3c: +2 000 to +5 500 mol per crop, more with a bigger crop). 60 000 plus crop 1's imports is
  roughly what the crop's peak and ~3 years of soil gain take together, so the tank **runs short at a
  crop peak somewhere in crops 4–10** (day ~560–1400). When it does the crop is CO₂-short again and
  imports come back, smaller than in 3c. A one-off charge is not a steady state while the soil still
  gains; CEEF covered its own shortfall from waste processing (Tako et al.), the cited next lever.
- **G4 — the O₂ tank mirrors the CO₂ tank.** Every mol of carbon the crop fixes from the CO₂ tank frees a
  mol of O₂, and every mol the crew burn takes one (2b and 3c: O₂ bought = CO₂ left in the tank, within
  0.5 %). So the O₂ tank's change is minus the CO₂ tank's change, **within 2 %**. Its low point comes in
  crop 1's cold weeks, when the crew breathe imported food and the seedling fixes little: ~**4 000–7 000
  mol** drawn of 11 000. It **never runs dry**, and ends above its start by about what the CO₂ tank lost.
- **G5 — nitrogen may bind in crop 1 (the side agent's point, 2026-10-21, carried into 4a).** A full-size
  crop holds ~11.2 kg N at maturity (2c: 3.21 kg per 200 m²). Crop 1 has the soil's 1.38 kg plus the
  urine of crop 1's imports (10.9 kg in 3c, of which the tank doses only what the roots take inside the
  window). So the cap binds **far more than 3c's 621 steps**, and the stress factor may drop below 1; if it
  does, grain falls short of G1 by the shortage, not the carbon. From crop 2 on the crew eat grown grain,
  so its nitrogen comes back as urine and the loop runs closed: the soil solution **stops climbing**
  (3c: to 34.8 g/m²).
- **G6.** Rationed 0 and 0; carbon, oxygen and nitrogen books close every crop; `--control` still
  reproduces `sealed_station_state.json` byte for byte.

### 10.2 Step 4a — MEASURED (2026-10-21)

`examples/big_station.rs -- --co2-charge 60000 --o2-charge 11000 --days 3000` (700 m², four crew, 21
crops; everything in 3c on). Rationed 0 and 0; carbon residual 0.000 every crop, nitrogen books to
~1e-11 kg; `--control` reproduces `sealed_station_state.json` byte for byte; the 1 m² yardstick in the
same output is identical to (a)'s. Output: `sources\temp-evidence\gas-tanks\g3000.txt` (three printed
lines later lost a run of stray spaces; no number changed).

| | Predicted | Measured | |
|---|---|---|---|
| G1 | crop 1 grain ≥ 90 % of 2b | grain **21.60** mol C/m² (97.5 %), harvest 21.44/m² — **103 %** of the crew's food (3c: 27 %) | held |
| G2 | imports only in crop 1, ~0 after; imported N 11–15 kg | crop 1's **14 548** mol C, **0** in crops 2–4, then small imports return (0.6–4.6 % of the diet, crops 5–20): **18 300** mol C in all, **13.75 kg N** (a: 74 693 and 56.1) | held — but the imports return because of nitrogen (G5), not carbon |
| G3 | the soil drains the CO₂ tank; it runs short at a crop peak in crops 4–10 | **never short** (0 lit minutes; room CO₂ never below 1 160 ppm). The tank ends each crop at 33 518, 22 702, 19 680 … 2 433 mol; lowest **2 364 on day 2939**, still losing ~500 mol a crop | **missed** |
| G4 | O₂ tank change = −(CO₂ tank change) within 2 %; low point in crop 1's cold weeks, 4 000–7 000 drawn; never empty | ratio **1.0000** every crop; lowest **4 265** on day 65 (6 735 drawn); never empty; ends **48 850** (+37 850, the charge's carbon now in crop, soil and food) | held |
| G5 | nitrogen may bind in crop 1; from crop 2 the soil stops climbing | crop 1 barely (stress in 273 plant steps, factor ≥ 0.96); **from crop 3, every crop**: uptake capped in ~1 000–1 070 plant steps, stress in **~480–560** steps, factor ≥ **0.88** in the growing weeks (a 3000-day run's lowest, 0.003, is the re-sow's — below); soil solution pinned at **0.12 g/m²** (1.97 at the start); plant N at maturity **6.9 kg**; the grain gets **48 %** of USDA's nitrogen; grain 20.0–20.8 mol C/m² (90–94 %) | held: the farm is now **nitrogen-limited** — mildly in growth, strongly in protein |
| G6 | rationed 0 and 0; books close; control byte for byte | held | held |

**Why G3 missed: my sum over-counted the soil.** At each peak the tank must hold out the standing crop
(~31 700 mol) and everything the soil has kept. I took ~3 years of soil gain to be about 60 000 + the
imports less the crop. It was less: the soil kept 9 924 mol by crop 1's end, 28 071 by crop 5's, then
~500–1 500 a crop (45 755 by crop 20's) — about what (a)'s soil kept, the same carbon arriving early
instead of late. At the last crops' falling rate the tank runs short around five crops after day 3000;
the soil still gains, so a single charge only delays this. Not run on.

**What the charge did, against (a) over the same 3000 days.** The crop fed **96.8 %** of the crew
(a: 78.5 %); imported food 18 300 mol C (74 693); imported nitrogen 13.75 kg (56.1); soil solution at the
end 2.1 kg (37.5) — 0.12 g/m² for most of the run where (a) reached 53.6. No O₂ bought (3c: 10 893 mol);
the O₂ tank holds the oxygen the charge's carbon gave up.

**How hard the shortage bites, checked (advisor, 2026-10-21).** The 3000-day run printed a lowest
stress factor of 0.003 every crop, which would mean photosynthesis nearly stopped. Two four-crop twins
with the stressed steps split into the seedling's cold weeks and the rest (`stress-a560.txt`,
`stress-g560.txt`): (a) shows **no** stress in any crop; 4a shows 25–35 stressed steps in the cold
weeks from crop 2 on — a re-sown seedling keeps its parent's nitrogen concentration
(`reset_crop`), which after a harvest is the straw's residual, the stress curve's zero — and from crop
3 on **~500 in the growing weeks, at a factor no lower than 0.88**: photosynthesis cut by at most 12 %,
consistent with the grain's 6–10 % fall. Crop 2 has none in its growing weeks. So nitrogen costs this
farm a little growth and half its grain protein. ⚠ The 11.2 kg "full crop" figure below is 2c's plant
on a 100 kg N/m² soil, which took up more than it needed (§9a: a crop can sit well above the critical
concentration unstressed) — not a requirement. 4b is sized on the grain's nitrogen asked against given
(~9.5 against ~4.6 kg a crop) and on the grain carbon lost (97.5 % in crop 1, 90–94 % after); 4b must
say which it aims at — full grain protein, or no cut to photosynthesis.

**The new limit: too little nitrogen goes round.** Nothing leaves the station, but nitrogen parks. Of
the 15.4 kg in the system at the end: soil litter, microbes and humus **7.4 kg** (built from straw and
feces), the urine tank 2.9 kg, the food store 2.7 kg, the soil solution 2.1 kg (this is mid-crop 21, at
day 60). 2c's crop held ~11 kg at maturity (on a soil far richer than it needed); this one holds ~6.9. The dose rule makes it worse (§9a's
flaw, now biting): uptake was capped with the window open and the tank able to cover the shortfall in
**53–78 plant steps a crop**, and most of the rest of the capping falls after day 93, when the window
shuts. The crew's nitrogen falls with the grain's: **34 g N/day** for four (the imported menu: 78 g), about
53 g of protein per person-day against BVAD's menu of 122 — a readout, not a verdict on diet.
**⚠ "Feeds the crew" counts carbon — calories, not protein (a side agent, 2026-10-21).** Every "feeds
X %" in this plan is the harvest's carbon over the crew's; it says nothing about nutrients. Here the
calories are 97 % home-grown while the protein is about half the menu's, near the usual adult minimum
(0.8 g per kg body weight a day, the US Dietary Reference Intake — ~56 g at 70 kg; quoted from general
knowledge, not read here). From 4b on, protein (grain nitrogen) is reported beside calories, and
"feeds the crew" needs both.

**What it leaves.** The gas tanks work and do what the user asked: carbon filled the farm in one crop
instead of eight years, the O₂ side needs nothing from outside, and the nitrogen pile of 3c and (a) is
gone. Nitrogen now limits the farm. That is 4b's subject — a top-up dose with the user's fertilizer
store behind the urine tank — and 4a sizes it: the grain asks ~9.5 kg of nitrogen a crop and gets ~4.6.
The top-up will dose: the soil's own release (the "rest", ~+3.8 kg a crop here, +4.7 in (a)) stays
below the roots' uptake (~8 kg here, 12.5 in (a)), so the precondition §10 named is met.

**Step 4b (c) and Step 4c (d) are planned after 4a is measured.** **The user, 2026-10-21, on where
nitrogen comes from when imports stop: "Both, store first"** — a fertilizer store now (in 4b, so that
4a measured the shortage first), a nitrogen-fixing crop (a legume, as CEEF grew soybean) later as its
own step. 4b: dose the soil solution up to a set
level from the urine tank (the level an input; anchor: the soil's 1.38 kg start), first checking against
3c's numbers whether the soil's own release ever exceeds the uptake (then a top-up doses nothing and the
soil still climbs). 4c: watering that drains (a cited leaching fraction) into a wastewater marsh whose
denitrification turns nitrate into N₂ (a cited wetland rate; the books need an N₂ stock); §4 item 4's
connectable rooms, with run speed measured.

### 10.3 Step 4b — a top-up dose with a fertilizer store behind the urine tank (lab, `--fertilizer`, `--soil-n-level`)

**The user, 2026-10-21: aim at full grain protein** (my recommendation, over "no cut to growth only").

**⚠ "Full" cannot mean 100 % here (advisor and a side agent, 2026-10-21).** The harvest gives the grain
the plant's nitrogen less the straw's cited residual (`harvest_at_maturity`), and the plant's nitrogen
is set by the frozen uptake rule, whose target counts leaves, stems and roots but not the grain. On 2c's
soil of 100 kg N/m², never short, the grain got **85.8 %** of USDA's nitrogen every crop. No dose
pushes past what the crop itself asks; going further is a change to frozen science, not in scope. So
the aim is **the crop's own ceiling**, measured first (P1), and even there an all-wheat diet stays under
BVAD's 122 g of protein — a known gap, not a failure of 4b. "About 9.5 kg a crop" (§10.2) is what
USDA's content asks of 4a's grain, not what this crop can take up.

**The rule.** Each plant step the soil's solution nitrogen is topped up to a set level, `--soil-n-level
G` g N/m² (an input, no default; anchor: the soil's start, 1.97 g/m², [F]'s silt loam). The deficit is
filled from the urine tank first, inside EcoSanRes' window (sowing to day 93, as §9 — a hygiene rule
for urine), and from a fertilizer store for the rest, **at any time from sowing to maturity**: the
cutoff is about urine on food, not mineral nitrogen. Late fertilizer raising grain protein is cited:
Linquist, Cassman, Fulton & Jackson (1992), *Late-season nitrogen may be efficient way to increase
winter wheat protein*, California Agriculture 46(2):13–16 (read on the page,
`sources/Linquist_1992_late_N_wheat_protein_CalAg46-2.pdf`): *"late-season nitrogen (N) applications
coupled with irrigation can lead to efficient fertilizer N uptake and partitioning to grain, and
increased grain protein"* — 40 lb N/ac (4.5 g/m²) at flowering raised grain N from 2.43 to 2.59 % over
ten on-farm sites (Table 2); recovery was poor where soil nitrogen was already high. Also Giordano,
Sadras & Lollato (2022), Field Crops Research 290, 108740 (title and the abstract's opening only):
nitrogen after flag-leaf emergence raises grain protein, neutral for yield.
- **The store** `lab.fertilizer_n` (kg N) starts at `--fertilizer KG` (an input, no default), counted as
  starting stock and in the books' "held back". Charged generously for these runs so it never binds:
  its draw per crop is the readout that would size a real store.
- 4b builds on 4a (both tank charges required); without its two flags 4a's dose runs unchanged.
- **Readouts added:** fertilizer drawn per crop, inside and after the urine window; the urine tank at
  each crop's end; protein per person-day beside calories (grain and menu nitrogen × 6.25, the factor
  the menu's nitrogen was derived with from BVAD's 122 g); the soil solution's highest mg/L against
  [F]'s 200; the soil's own turnover now net of both doses.

**Two runs, four crops each (560 days, 700 m², four crew, 4a's charges):** the anchor level, 1.97 g/m²;
and a ceiling run at **10 g/m²** (~150 mg/L at a wet day's end, scaled from 3c's 34.8 g/m² → 537 mg/L —
under [F]'s 200), fertilizer 100 kg.

**Predictions (written before the runs):**
- **P1 — the ceiling.** At 10 g/m² the grain gets **80–90 %** of USDA's nitrogen from crop 2 on (2c:
  85.8 %), about **8 kg** a crop; the crew eat **85–95 g protein per person-day** (4a: 53; BVAD 122).
- **P2 — the anchor.** At 1.97 g/m² the reach still caps late in grain fill on a drier day; grain
  **65–85 %** of USDA's nitrogen, stress in the growing weeks mostly gone (factor ≥ 0.97).
- **P3 — carbon.** Grain carbon back to crop 1's 97.5 % (±2 %) in every crop of both runs; 4a's 6–10 %
  growth loss was the nitrogen.
- **P4 — fertilizer, and the urine left over (advisor).** Crop 1 draws the most (filling the soil
  solution to its level — 5.6 kg at 10 g/m² — and a bigger crop). After it the draw falls but **does not
  reach zero**: after day 93 only fertilizer may go on, so urine made in and after the window waits, and
  the urine tank's end-of-crop level **rises crop on crop**. Nitrogen in the station grows each crop. How
  to stop that (urine turned into nitrate usable any time, as MELiSSA does, or urine allowed late) is the
  user's call, not patched here.
- **P5 — carbon tank.** A bigger crop takes more from the CO₂ tank at its peak; in four crops it does not
  run short (4a's lowest was 2 364 mol on day 2939).
- **P6.** Rationed 0 and 0; nitrogen books close every crop with the store in them; `--control` byte for
  byte; 4a without the flags reproduces `stress-g560.txt`'s first crops.

### 10.4 Step 4b — MEASURED (2026-10-21)

Runs (`sources\temp-evidence\top-up\`): `t10-560.txt` (10 g/m²) and `t197-560.txt` (1.97 g/m²), four
crops each; `t197-3000.txt`, the anchor to day 3000; `g560-recheck.txt`, 4a without the flags.
Fertilizer 100 kg, 4a's charges, 700 m², four crew. Rationed 0 and 0 in all; ~4 min per 560 days.

| | Predicted | Measured | |
|---|---|---|---|
| P1 | at 10 g/m² the grain gets 80–90 % of USDA's N; 85–95 g protein per person-day | **87.0 %** every crop (8.79 of 10.1 kg; plant 11.16 kg at maturity); **94 g** | held |
| P2 | at 1.97 g/m² the grain gets 65–85 %; stress in the growing weeks mostly gone | **87.0 %** — the same crop as at 10 g/m² to every printed digit; no stress after the cold weeks | **missed** (high) |
| P3 | grain carbon 97.5 % of 2b (±2) every crop | **98.0 %** (21.71–21.75 mol C/m²) in crops 1–10 of both runs | held |
| P4 | crop 1 draws most; then the draw falls but not to zero, all after day 93; the urine tank rises crop on crop | crop 1: **11.2 kg** at 10 g/m², **5.6** at 1.97; then **1.99 → 1.89 kg** a crop, all after the window, to day 3000; urine tank 3.2 → **39.5 kg** (+~2.3 a crop, 679 days of inflow) | held |
| P5 | the CO₂ tank does not run short in four crops | held (lowest 14 298 mol, day 559; 4a: 17 806) — but it **empties on day 1534** (crop 11) | held, then see below |
| P6 | rationed 0 and 0; books close; control; 4a unchanged without the flags | all held (books to ~1e-10 kg; 4a's twin differs only by the new lines) | held |

**Why P2 missed: the cap is caught up.** At 1.97 g/m² the roots' reach still capped uptake in 42 plant
steps of crop 1 (0.23 kg held back) and 3–45 a crop after, but the demand-deficit uptake takes the
shortfall in the next steps: the plant reaches the same 11.16 kg at maturity, no step is stressed after
the cold weeks, and grain carbon and nitrogen match the 10 g/m² run to the printed digit. So the
anchor is enough; 10 g/m² only parks 5.6 kg more in the soil solution and runs it at **237–308 mg/L**
at a dry day's end, past [F]'s 200 (my ~150 scaled a wet-day figure). The anchor runs at 53–142.

**The ceiling is the crop's, as §10.3 said.** 87 % of USDA's nitrogen — 2c's 85.8 % on the 100 kg/m²
soil, with a bigger crop. Protein **94 g per person-day** in crops 2–10 (4a: 53; BVAD's menu 122). In
crops 11–21, carbon-short (below), the grain is smaller but gets the same nitrogen, so its share of
USDA's figure rises to 96–98 % and protein to **~104–106 g**: dilution by yield, the effect Linquist et
al. measured in reverse (their Experiment 2, *"protein dilution by the higher yields"*).

**The new limit is carbon again: the tank empties on day 1534.** With no imports after crop 1, the
tank's fall each crop is the soil's carbon gain plus the food store's growth, read off the books (the
crop's own change is the few mol left): crop 4 **2 724 ≈ 2 051 + 671**, crop 9 **2 044 ≈ 1 369 + 674**. The soil keeps gaining (+7 800 mol in crop 1,
+10 100 in crop 2, falling to ~+1 400 by crop 10 and ~+620 by crop 20 — as 4a's soil did), and the farm
grows **104.6 %** of the crew's food, so ~670 mol C a crop piles up uneaten in the food store (6 794 by
crop 10; ~670 m² would grow the diet exactly, 700 ÷ 1.046). 4a's books differ in both terms: it imported
18 300 mol C, ~3 800 of it after crop 1, which offset part of its soil gain, and it stored no surplus;
its tank's lowest was 2 364 mol. From crop 11 the farm is carbon-limited: lit minutes the tank ran short 48 394, room CO₂
down to 119 ppm; grain 19.4–20.0 mol C/m² (88–90 % of 2b, where (a) sat); the crew eat the stored
surplus down by crop 18, then imports return (1 672 mol C to day 3000). A charge only delays the soil's
pull, as §10.2 said of 4a; a lasting fix needs a carbon source or a smaller sink (CEEF processed its
wastes back to CO₂ — Tako et al.), the user's call.

**The nitrogen does not close: fertilizer in, urine piles up (P4, the advisor's warning).** After crop
1 every crop takes ~1.9 kg of fertilizer, all after day 93, when urine may not go on; the urine made in
and after the window outruns what the window can use, so the tank gains ~2.3 kg a crop. Over 3000 days:
fertilizer 43.7 kg in, urine tank 39.5 kg — the station imports nitrogen to store its own. Two ways
out, both the user's: let urine go on after day 93 too (EcoSanRes' cutoff is hygiene for crops eaten
raw or soon; wheat grain is threshed and cooked — a reading, not a citation), or turn urine into nitrate
in a treatment step that can dose any time (MELiSSA's nitrifying compartment). Either would stop the
fertilizer draw after the soil's first fill and empty the pile.

**Where 4b leaves the station (day 3000, 1.97 g/m²).** Nitrogen: soil solution 4.4 kg, litter and humus
8.4, food store 4.9, urine tank 39.5, fertilizer left 56.3 of 100. Carbon: soil 50 600 mol, CO₂ tank
empty since day 1534. Calories 95 % home-grown in the last crops, protein ~104 g.

### 10.5 Step 4b-2 — urine allowed after day 93 (lab, `--urine-any-time`)

**The user, 2026-11-10: nitrogen first, urine allowed at any time** (my recommendation, over the
nitrification step; then carbon, then the marsh — a marsh stores carbon in its soil, so built before a
carbon fix it would deepen the CO₂ shortage).

**The rule.** 4b's top-up unchanged — the soil's solution nitrogen filled to `--soil-n-level` each plant
step, urine first, fertilizer for the rest — except that urine may go on **at any time from sowing to
maturity**, not only to day 93. `--urine-any-time` needs `--fertilizer` and `--soil-n-level`; without
it 4b runs unchanged. The fertilizer store stays as the backstop: its draw per crop is the readout.
- **⚠ What this sets aside.** EcoSanRes Fact Sheet 6 asks for urine *"up until two-thirds of the period
  between sowing and harvest"* and *"the last application … at least one month prior to harvesting"*.
  Both are hygiene rules for crops eaten raw or soon; wheat grain is threshed, dried and cooked. That is
  my reading, not a citation, and the run is lab only.
- **Readouts.** Day 93 stays the label every readout splits on (fertilizer and now urine, "in the
  window" and "after it"), so the run reads against 4b line for line. New: urine dosed after day 93.

**Predictions (written before the runs; from 4b's books, `t197-3000.txt`).** In 4b each crop from crop 2
on the crew made ~7.40 kg of urine nitrogen and the top-up put on ~8.1 kg (urine ~6.2 + fertilizer ~1.9):
crop 2 9.69, crop 3 8.53, crop 4 8.22, crop 10 7.99. The top-up is more than the urine, because ~0.6–0.7
kg a crop goes into the soil's growing litter and humus and the uneaten food surplus. So letting urine on
late **should not stop the fertilizer** — I said it would (to the user, 2026-11-10); the books say not.
- **Q1 — crop 1.** Fertilizer inside the window as 4b (~3.4 kg; the tank starts empty); after day 93
  urine instead of 4b's 2.18 kg of fertilizer, so the tank ends crop 1 at **~1.0 kg** (4b: 3.21).
- **Q2 — the tank does not pile up.** From crop 2 the tank is emptied within each crop and ends every
  crop under **1.5 kg** (4b: 2.9 → 39.5 kg by day 3000).
- **Q3 — fertilizer falls, not to zero.** After crop 1 it comes back once the tank runs dry: **~1.3 kg**
  in crop 2, falling to **0.5–0.8 kg** a crop by crop 10 (4b: 1.90–1.99). To day 3000 **10–20 kg** in all
  (4b: 43.7). Crops 11–21 are a guess: carbon-short, the crew eat the food surplus down and imports
  return (urine in rose to 7.9–8.2 kg in 4b), which may cut the draw further.
- **Q4 — the crop is 4b's.** The top-up fills the same deficit whatever the source while the fertilizer
  store lasts, so the soil solution, the plant, the grain, the crew's diet and the carbon books match 4b
  to every printed digit (the split of a deficit into urine and fertilizer may move a last bit); the CO₂
  tank still empties on **day 1534**.
- **Q5.** Rationed 0 and 0; nitrogen books close every crop; `--control` byte for byte; 4b without the
  new flag reproduces `t197-560.txt` but for the new lines.

**Runs (`sources\temp-evidence\urine-any-time\`):** `u197-3000.txt` (700 m², four crew, 4a's charges,
fertilizer 100 kg, 1.97 g/m², `--urine-any-time`, 3000 days); `t197-560-recheck.txt`, 4b without it.

### 10.6 Step 4b-2 — MEASURED (2026-11-10)

Runs (`sources\temp-evidence\urine-any-time\`): `u197-3000.txt` (`--urine-any-time`, 3000 days, 21
crops) and `t197-560-recheck.txt` (4b without the flag). Rationed 0 and 0; ~20 min for 3000 days.

| | Predicted | Measured | |
|---|---|---|---|
| Q1 | crop 1: fertilizer in the window ~3.4 kg; after day 93 urine instead; tank ends ~1.0 kg | in the window **3.430 kg** (as 4b); after it **1.320 kg** of fertilizer still (4b 2.181) beside 0.861 of urine; tank ends **2.347 kg** | missed (high) |
| Q2 | from crop 2 the tank ends every crop under 1.5 kg; no pile | **1.810–1.811 kg** at every crop's end, crops 2–11 (34 days of inflow); from crop 12 it climbs again, **+0.4 kg a crop** to 5.55 by crop 21, 9.04 at day 3000 | missed (high), then see below |
| Q3 | fertilizer ~1.3 kg in crop 2, 0.5–0.8 by crop 10; 10–20 kg to day 3000 | crop 2 **1.739**, crop 6 0.690, crop 10 **0.613**, crop 11 0.599, crop 12 0.223, **0 from crop 13 on**; **13.23 kg** in all (4b 43.7) | crop 2 high; rest held |
| Q4 | the crop, diet and carbon books as 4b to every printed digit; CO₂ tank empties day 1534 | every line but the urine and fertilizer ones identical to `t197-3000.txt`, bar the books' ~1e-11 kg residual; CO₂ tank empty on **day 1534** | held |
| Q5 | rationed 0 and 0; books close; `--control`; 4b unchanged without the flag | all held; the twin is **byte for byte** `t197-560.txt` | held |

**Why Q1 and Q2 missed: the soil ends every crop above its level.** The soil solution closes each crop
at **3.0–3.3 g/m²** against the 1.97 top-up level (its own turnover, +4.4 kg a crop, outruns the
late-season uptake), so late in the crop no dose is drawn and urine collects: the tank ends every crop
at the same 1.81 kg, 34 days of inflow (the run does not print when the last draw falls). Inside the
season the tank does run dry after day 93 — fertilizer is drawn only when it is empty — and the
fertilizer covers that gap. I took the end-of-crop tank as what the season had left; it is what
collected after the dose stopped drawing.

**What the fertilizer still pays for (the books, not a new measurement — advisor, 2026-11-10).** The
station's own urine is now all used: urine in = urine dosed in crops 3–11 (7.398 / 7.397 kg in crop 4),
the tank flat at 1.81 kg, nothing imported. With those three fixed, the nitrogen books leave the
fertilizer no other place to go than the two stocks still growing, so it equals their gain by
construction: crop 6 soil **+0.302** and food store **+0.388** against **0.690** of fertilizer, crop 10
+0.224 and +0.389 against 0.613. What the books do show is which two stocks those are: the soil's
litter and humus, still building, and the 4.6 % of the grain the crew do not eat, piling up with its
nitrogen in the food store (4b's carbon finding, §10.4). The station buys what those two hold back.

**Then carbon decides nitrogen too.** From crop 11 the CO₂ tank is empty, the crop is smaller, and the
crew eat the food surplus down (food store nitrogen −0.13 to −0.62 kg a crop, crops 12–18): that
nitrogen comes back through their urine (in: 7.4 → 8.2–8.3 kg a crop), the fertilizer stops (0 from
crop 13), and the tank climbs again. From crop 19 imports return (calories 95–98 % home-grown) and bring their own nitrogen.
So the loop closes only while the food store neither grows nor shrinks — the nitrogen books follow the
carbon books, and the carbon fix (next) decides where the nitrogen settles.

**Hygiene, as set aside.** Urine now goes on up to maturity. How long it is stored was not measured:
the tank holds 34 days' inflow at each crop's end, and the next crop's first weeks draw nothing (the
soil starts each crop at 3.0–3.3 g/m², above its level; the run's last 60 days, crop 22's cold weeks,
dosed 0), so late urine may wait into the next crop's growing weeks — nearer EcoSanRes' one to six
months than the in-window dosing of 3c (§9a), not further. A per-batch age is not modelled. Lab only.

**Where 4b-2 leaves the station (day 3000).** Nitrogen: fertilizer left **86.8 of 100 kg** (4b 56.3),
urine tank **9.0 kg** (4b 39.5); soil solution 4.4, litter and humus 8.4, food store 4.9 — as 4b. Carbon
as 4b: CO₂ tank empty since day 1534, soil 50 600 mol. Protein 94 g per person-day, then ~104.

**Next (the user's choice): the carbon fix, and what each option does to the nitrogen just closed.**
- **(a) A smaller farm, ~670 m²** (700 ÷ 1.046, §10.4): grows the diet exactly, so no surplus piles up
  in the food store — that sink leaves both the carbon and the nitrogen books. The soil's build-up
  stays, so the CO₂ tank still falls, only more slowly, and some fertilizer still pays for the soil.
- **(b) Wastes back to CO₂, as CEEF did.** Tako et al. (read on the page, 2026-11-10): CEEF processed
  *"feces and urine of crew and goats and inedible part of crops"* by *"carbonization and
  incineration"*, recovering 245 mol C of CO₂ in ten days (877 supplied to the plants), and its Fig. 1
  draws an *"Additive nutrient solution"* into the crops' nutrients. The paper reports no nitrogen
  figure for the processors. Burning organic matter generally sends much of its nitrogen off as gas
  (general knowledge, not from this paper — to be cited before it is built), so (b) may reopen the
  nitrogen books unless that nitrogen is caught.

### 10.7 Step 4c — wastes burned back to CO₂, a year's food kept, a bigger CO₂ charge (lab, `--burn-wastes`)

**The user, 2026-11-15: (b), then, on the food pile, "bigger carbon reserve + burn, but longer than
90 days store — grain and most food, when well preserved, can be stored longer"** — clarified: a
bigger CO₂ charge, and a food reserve of **one year**, grain above it to the burner. ⚠ I told the
user (b) "deals with both leaks"; a side agent caught it: CEEF burned wastes and inedible crop parts,
never surplus food, so the food pile needed its own rule — this one.

**What CEEF's processor did, read on the page (Tako et al., Fig. 2(b), the 4-week 2007 run).** In:
feces 19.3 + 5.9, urine 2.9 + 1.3, and waste crop biomass 33.3 mol C/day of which **10.8 stayed as
"Residue in planting medium"** (so 22.5 went in) — 51.9 mol C/day processed. Out: CO₂ recovered
**25.1**, CO₂ leak **23.5**, deposition **3.3** — 51.9, the books close on the figure. The leak was a
fault (*"CO2 from external source will substantially decrease, if CO2 leak from the waste processing
system is suppressed"*); the deposition, **6.4 %** of what went in, is carbon left in the processor
(Fig. 1 draws the carbonizer's *"Carbon with minerals"* on to the incinerator, so whether the 3.3 is a
lasting sink or ten days' inventory the figure does not say). The O₂ the burning uses is the model's
own decomposer ratio, one O₂ per carbon (`Decomposition`'s legs) — BVAD's Eq. 4-1 for feces asks 1.26
(52.75 O₂ per 42 C), the hydrogen's share, which the model's CH₂O carbon books do not carry.

**Where the nitrogen goes: BVAD Eq. 4-1** (*"A stoichiometric approach to oxidation of feces"*,
p. 96): C₄₂H₆₉O₁₃N₅ + 52.75 O₂ → 42 CO₂ + 34.5 H₂O + **2.5 N₂** — the burned nitrogen leaves as
N₂, which no plant here can use (no legume yet, §10.2). A stoichiometric assumption, not a measured
processor; a real one also makes some NOx, which a catalyst would turn back to N₂ or a scrubber to
nitrate. So the share lost is an **input**, run at BVAD's 1.0; the rest, if any, would be caught into
the urine tank as nitrate.

**The build (lab, on top of 4b-2: all of `--co2-charge --o2-charge --fertilizer --soil-n-level
--urine-any-time` required).**
- **Straw**: at harvest the leaves, stems and stem reserve go to a feed stock, `lab.burner_feed` (mol
  C), with their share of the plant's nitrogen (by carbon, so the seedling keeps the parent's
  concentration as `reset_crop` gives it). **The roots stay in the soil**, as CEEF's residue stayed in
  its planting medium; leaves shed during the season stay where they fell.
- **Feces**: the crew's fecal carbon, today to the soil's litter, goes to the feed; their nitrogen
  (12 % of what they eat, [`URINE_N_SHARE`]) with it. **Urine is not burned** — it stays on 4b-2's
  dose (CEEF burned theirs; here it carries 88 % of the nitrogen the soil needs).
- **The burner** turns the whole feed over each step (DESIGN: it keeps up; the CO₂ goes to a tank, so
  its timing moves nothing the crop reads): carbon × (1 − char) to the CO₂ tank, carbon × char to a
  `lab.char` stock, O₂ from the O₂ tank one for one with the CO₂ made. Nitrogen × lost to `lab.n2_gas`,
  the rest to the urine tank. `--burn-char-share F` (CEEF: **0.064**) and `--burn-n-lost F` (BVAD:
  **1.0**) are inputs, no default.
- **The food reserve**: at each harvest, before the new grain goes in, the food store above
  `--food-reserve-days D` of the crew's food (the model's intake rate × D; an input, no default) goes
  to the feed with its nitrogen. Only the old carryover — a continuous rule would burn the fresh
  harvest the crew need for the next 140 days (advisor, 2026-11-15).
- **Charges**: CO₂ **98 000 mol** (4a's 60 000 + one year of the crew's food, 103.9 × 365 = 37 900);
  O₂ 11 000 as before; fertilizer **300 kg** so it cannot bind (4b's rule: its draw sizes a store).
- **Readouts added**: per crop the feed's carbon by source (straw, feces, food), the CO₂ returned, the
  char, the nitrogen to gas and caught; the soil's carbon change; the CO₂ tank's lowest and when.

**Runs**: `b-3000.txt` — 700 m², four crew, 3000 days, everything in 4b-2 on, char 0.064, lost 1.0,
reserve 365 days. `b-char0-3000.txt` — the same at char 0 (is the char a sink that matters?).
`b-res30-560.txt` — reserve 30 days, four crops: the food rule fires (it cannot in the main run, B4).

**Predictions (written before the runs; from 4b-2's books, `u197-3000.txt`).** A crop holds ~33 000
mol C at its peak (47.2 mol C/m²); the grain is ~15 200, so ~17 800 is straw and roots; feces 742 a
crop; the soil gained 1 841 in crop 5, 623 in crop 20, against far larger yearly inputs.
- **B1 — the soil stops being the sink.** Fed only roots and shed leaves, the soil's carbon ends crop 1
  well below 4b-2's and **falls or holds flat** from there; it ends the run at **under a third** of
  4b-2's 46 400 mol. Its nitrogen turnover (4b-2: +4.35 kg a crop) falls with it, to **+1 to +2.5 kg**.
- **B2 — the CO₂ tank does not empty on day 1534**, and does not empty in 3000 days. Its fall per crop
  is the char (~0.064 × ~16 000–18 000 ≈ **1 000–1 150 mol**) plus the food pile (~670) less whatever the
  soil gives back — so with char on it **still falls, ~1 500 mol a crop** once the soil settles: the
  char is a sink about the size of the soil's gain it replaces. At char 0 the tank falls only by the
  food pile, ~670 a crop.
- **B3 — oxygen**: the O₂ tank's change is minus the CO₂ tank's within 0.1 % every crop (4a's 1.0000):
  the burner's O₂ and CO₂ legs are one for one.
- **B4 — the food pile.** In the main run the store never reaches a year (it grows ~670 a crop to
  ~14 000 by day 3000), so **no food is burned**. At 30 days (3 117 mol) the rule fires from the crop
  where the carryover passes it, burns ~the surplus each harvest after, imports stay 0, books close.
- **B5 — nitrogen.** Burned to N₂ each crop: the straw's ~2.0 kg (the 2.38 kg not in the grain, less
  the roots' share) + feces ~1.0 → **~3 kg a crop to gas**. The fertilizer comes back: **2.5–4.5 kg a
  crop** (4b-2: 0 from crop 13), **60–90 kg** to day 3000. The crop, its grain nitrogen (87 % of
  USDA's) and the protein (94 g) as 4b-2 while the store lasts — the top-up fills the same deficit.
  At lost 0 the nitrogen would close as 4b-2's did; not run (BVAD says 1.0).
- **B6.** Rationed 0 and 0; carbon, oxygen and nitrogen books close every crop; `--control` byte for
  byte; 4b-2 without the flag reproduces `u197-3000.txt`'s first crops (`u197-560-recheck.txt`).

### 10.8 Step 4c — MEASURED (2026-11-15)

Runs (`sources\temp-evidence\burn-wastes\`): `b-3000.txt` (char 0.064), `b-char0-3000.txt` (char 0),
`b-res30-560.txt` and `b-res5-560.txt` (the food rule), `u197-560-recheck.txt` (4b-2, no flag). 98 000
mol CO₂, 11 000 O₂, fertilizer 300 kg, 1.97 g/m², N lost 1.0, 700 m², four crew. Rationed 0 and 0 in
all; ~20 min for 3000 days.

| | Predicted | Measured | |
|---|---|---|---|
| B1 | the soil stops being the sink; ends under a third of 4b-2's 46 400 mol; its N turnover +1 to +2.5 kg a crop | still a sink, a smaller one: +7 345 in crop 1, +5 116, +2 176, … **+344** in crop 20 (4b-2: +7 800, +10 100, … +623); ends **29 071 mol** (63 %); turnover **+1.4 → +2.06 kg** a crop | **missed** (sink), held (N) |
| B2 | the tank does not empty; with char it still falls ~1 500 a crop; at char 0 ~670 | never empty, never short (0 lit minutes; grain 21.89 mol C/m² every crop, 98.9 % of 2b, where 4b-2 fell to 88–90 % from crop 11). Lowest **22 012 mol on day 2939** (char 0: **38 693**). Crop 20 fall **1 842** = soil 344 + char 832 + food pile 666 (char 0: **1 010**) | held; the falls ~20–50 % high (the soil still gains) |
| B3 | O₂ tank change = −(CO₂ tank change) within 0.1 % | **1.0000** every crop after crop 1 (1.0001) | held |
| B4 | main run burns no food; a 30-day reserve fires | main: **0** burned (the carryover reached 13 380 of the 37 900 reserve by crop 20). 30 days did **not** fire in four crops (carryover 2 074 < 3 117): my reserve was too big for the twin. **5 days** (520 mol): burns 234 at crop 3's re-sow, then **661** a crop — the surplus — and the store holds at ~1 180; imports 0; books close | held (the twin re-run at 5 days) |
| B5 | ~3 kg N a crop to N₂; fertilizer 2.5–4.5 kg a crop, 60–90 kg in all; crop, grain N and protein as 4b-2 | N₂ **2.57 kg** a crop (straw 1.56, feces 1.01), 54.7 kg in all; fertilizer **3.0–3.3 kg** a crop, **66.5 kg** in all; grain 87.0 % of USDA's N, protein **93.8 g** | held (straw N low: the roots keep their share) |
| B6 | rationed 0; books close; control; 4b-2 unchanged | all held: carbon residual 0.000 every crop, nitrogen ~1e-11 kg; control byte for byte; `u197-560-recheck.txt`'s crops 1–4 equal `u197-3000.txt`'s line for line but crop 4's own harvest, after day 560 | held |

**Why B1 missed: the burner takes the straw, not all the plant.** The crop holds ~33 000 mol C at its
peak; the grain is ~15 200 and the straw burned **12 250**, so ~5 500 a crop still reaches the soil —
the roots and the leaves shed during the season — on a soil that starts nearly empty. It is the soil
filling to a lower level, not giving back: its gain falls ~7 % a crop late in the run (697 in crop 10, 344 in crop 20).

**The carbon fix works, and the charge was needed.** The tank never ran short in eight years and the
crop stayed at full size; 4b-2's ran dry on day 1534. The bigger charge mattered only with the char:
the old 60 000 is 38 000 lower, and the injector was never short, so a smaller charge only shifts the
tank down — at char 0.064 it would first have run dry at **crop 13's** peak (days 1680–1820; its low
here 37 565 < 38 000); at char 0 it would have just held (38 693 − 38 000 = 693, about a week of the
crew's breath at the low point).

**⚠ The burner here is leak-free, CEEF's was not (a side agent, 2026-11-15). ⚠ CORRECTED in §10.9: the 45 % is an estimated remainder (Fig. 2(b), in parentheses); Fig. 3 measured ~86 % back.** Of the 51.9 mol C/day
CEEF processed, 25.1 came back as CO₂ (**48 %**), 23.5 leaked (**45 %**) and 3.3 stayed (6.4 %). I set
the leak aside as a fault, on the paper's own words (*"will substantially decrease, if CO2 leak from
the waste processing system is suppressed"*), without putting it to the user. At 45 % of ~13 000 mol
C a crop, a leak would lose ~5 800 a crop — three times this run's fall — and the 98 000 charge would
last about eight crops more, three years (a sum from the books, not run). Whether to model a leak (an input share, lost to outside) is the
user's call; not built.

**What still drains the tank, crop 20 (char 0.064): char 832 (45 %), the food pile 666 (36 %), the
soil 344 (19 %).** The soil's share is still shrinking; the food pile stops when the store reaches its
year (37 900 mol — ~37 more crops at 666); **the char never stops**. So the one leak left for good is
the 6.4 % CEEF's processor kept. ⚠ Whether that is real is unread: Fig. 1 draws the carbonizer's
*"Carbon with minerals"* on into the incinerator, so the 3.3 mol C/day "Deposition" may be ten days'
inventory rather than a lasting sink. At char 0 the tank's fall is soil + food pile alone, 1 010 a crop
and falling.

**Nitrogen is open again: ~2.6 kg a crop leaves as N₂.** BVAD's stoichiometry sends all the burned
nitrogen to N₂, so the straw's 1.56 kg and the feces' 1.01 kg leave every crop, and the fertilizer
pays: ~3.0 kg a crop, 66.5 kg over eight years (4b-2: 13.2, and 0 after crop 13). The soil's own
turnover covers less than in 4b-2 (+2.06 against +4.35 kg a crop) because it no longer gets the straw
and feces. Burning the food above a reserve would add its nitrogen too (the 5-day twin: +0.38 kg a
crop). The carbon loop closed by opening the nitrogen one — the trade the plan named in §10.6 (b).

**Where 4c leaves the station (day 3000, char 0.064).** Carbon: CO₂ tank 47 300 mol (lowest 22 012),
char 17 485, soil 27 500, food store 22 358 (13 380 before crop 20's harvest went in). Nitrogen: N₂
54.7 kg, fertilizer left 233.5 of 300, urine tank 5.0, food store 12.9, soil 6.2. Calories 100 %
home-grown from crop 2, protein 94 g.

**Next (the user's choice).**
- **The char**: read whether CEEF's deposition is a lasting sink, or run at 0 as the incinerator's
  end state (Fig. 1). At 0 the only lasting carbon leak left is the food pile, which stops at its year.
- **The nitrogen the burner sends to N₂ (2.6 kg a crop)**: catch it (a processor that keeps nitrogen in
  solution — wet oxidation, as BIOS-3 used — or NOx scrubbed to nitrate; `--burn-n-lost` is ready
  for a cited share), or grow a nitrogen-fixing crop (a legume, as CEEF grew soybean; the user's
  "later" of §10.2), or keep buying ~8 kg a year.
- **The marsh** (§10's (d)), last of the user's order: it removes nitrogen too, so it is best placed
  after the nitrogen choice.

### 10.9 Step 4c-2 — what CEEF measured, read again; a leak put in as an input (lab, `--burn-co2-leak`)

**The user, 2026-11-15: "work on those"** — the three items §10.8 left: the leak, the char, the
burned nitrogen. My recommendation, which the user's message carried, was to run CEEF's 45 % leak once
to show its cost while keeping leak-free as the design.

**⚠ Correction to §10.8 and commit `2f3c047`: "CEEF's burner leaked 45 %" overstates the page (the
advisor, 2026-11-15, checked against Figs. 2(b) and 3).**
- In Fig. 2(b) the caption marks values *in parentheses* as **estimated**. "CO₂ leak (23.5 mol C d⁻¹)"
  is in parentheses, and so are the inputs (feces 19.3 and 5.9, urine 2.9, waste crop biomass 33.3).
  The two outputs that are *not* — CO₂ back 25.1, deposition 3.3 — are the measured ones. The text calls
  the leak *"Estimated leak amount"* and finds it *"comparable to"* the outside CO₂ addition (23.5
  against 23.5). So the 45 % is the gap between estimated inputs and measured outputs: a remainder, which
  is why §10.7's sum "closed on the figure".
- Fig. 3 covers the same trouble-free days (Dec 2–11) with measured curves: *"Carbon in processed waste"*
  ends at **~285 mol**, *"CO₂ recovered from the waste"* at **245** (the text's number). So **~86 %** of
  the carbon the processor measured came back as CO₂; the ~40 mol gap is the deposition (3.3 × ~10 days)
  and matches the **38 mol** *"released out of the system during cleaning of the carbonization system"*
  on Dec 6. On the measured stream almost nothing leaked beyond the char.
- What reached the processor (~28.4 mol C d⁻¹) is about the excreta alone (19.3 + 5.9 + 2.9 + 1.3 =
  29.4); the estimated "leak" is about the size of the crop waste, which Fig. 1 sends to a *second*
  carbonizer on the plant side. The missing carbon may belong to that line or to the estimates, not to
  a burner like ours.
- The text's whole-station check over the same days: CO₂ to the crops 877 mol, from the crew's room 543,
  from the waste 245 — *"approximately 90 % … recovered"*; the 89 mol missing is ~10 % of the crops'
  CO₂, *"nearly half"* of it the cleaning release.

**The char, read (item 2).** Fig. 1 draws both carbonizers' *"Carbon with minerals"* into the
**incinerator**, whose outputs are ash and gas: by design the char is burned. In the 2007 run it built
up in the carbonizer and was **dumped outside at cleaning** (the 38 mol). So the page supports both:
**0** (the station as drawn) and **0.064** (what the experiment did; on the measured stream it is
3.3 / 28.4 = **0.116** of what the processor received). The two runs of §10.8 bracket it; no new run.

**The build.** `--burn-co2-leak F` (optional; absent = leak-free, the §10.7 DESIGN, building exactly as
before): carbon × F of the burned carbon goes as CO₂ to an outside stock, `boundary.burner_co2_leak`,
taken from the tank's share; its O₂ is still drawn (it was burned). Must have F ≤ 1 − char share.

**Run**: `l45-3000.txt` — §10.8's `b-3000.txt` (char 0.064) with F = **0.45**, labelled an **upper bound
from an estimated remainder**, not CEEF's leak. And `b-3000-recheck.txt`: the new build without the flag.

**Predictions (written before the runs; from `b-3000.txt`'s books).** The burner takes ~13 000 mol C a
crop (straw ~12 250, feces ~740).
- **L1 — the leak**: ~0.45 × 13 000 ≈ **5 850 mol C a crop** out; the tank falls by that much more than
  in `b-3000.txt` (1 842 at crop 20) — **~7 000–9 000 a crop**.
- **L2 — the tank runs dry** between **crop 8 and crop 12** (days ~1100–1700), against never in
  `b-3000.txt`; after that the injector is short and the crop shrinks as 4b-2's did (grain to ~88–90 %
  of full, falling further as the leak keeps draining what the crew breathe out).
- **L3 — oxygen**: until the tank runs short the O₂ tank follows `b-3000.txt` (the burner draws the same
  O₂; the crop fixes the same carbon); its change = −(CO₂ tank change + leaked) within 0.1 % each crop.
  B3's equality (O₂ change = −CO₂ change) **fails by design**.
- **L4** — rationed 0 and 0; carbon, oxygen and nitrogen books close (the leak in the carbon residual);
  nitrogen as `b-3000.txt` until the crop shrinks; `b-3000-recheck.txt` equals `b-3000.txt` byte for byte.

**The burned nitrogen (item 3) — the user, 2026-11-15: "1, 2 in the future"**: run the catalyst share now,
a legume (a nitrogen-fixing species, as CEEF's soybean) as a later step of its own. **The source:
Takahashi & Ohya 1986, *Wet-oxidation waste management system for CELSS*** (NASA CELSS conference,
NTRS 19860010442; `sources\Takahashi_Ohya_1986_wet_oxidation_CELSS_NTRS_19860010442.pdf`), read on the
page: without a catalyst the nitrogen stays in the liquid as **ammonia** (Fig. 2; it falls only above
260 °C, *"due to either the denitrification or NOx formation"*) and the carbon does not burn out (acetic
acid remains); with catalysts, *"When a Pt or Pd catalyst is used, nitrogen in the liquid is denitrified
at 100 per cent. When a Ru or Rh catalyst is used, a half of nitrogen in the liquid is denitrified. The
rest remains in the liquid as a nitrate when Ru is used and as ammonia when Rh is."* So **Ru: lost
0.5**, the rest as nitrate, the form the paper calls plant-usable. ⚠ A wet oxidizer is not CEEF's dry
burner; the run keeps the burner's carbon side (char 0.064, no leak) and changes only the nitrogen —
a lab mix of two machines, stated, not a design.

**Run**: `n50-3000.txt` — `b-3000.txt` with `--burn-n-lost 0.5`.

**Predictions (written before the run).**
- **N1** — to N₂ **~1.29 kg a crop** (half of 2.57), the other ~1.29 caught into the urine tank.
- **N2** — the fertilizer draw falls by about the caught amount: **~1.7–2.0 kg a crop** (b-3000: 3.0–3.3),
  **~35–42 kg** in all (b-3000: 66.5). Not to 0: the soil and the uneaten-food sinks of 4b-2 remain.
- **N3** — the crop, grain N (87 % of USDA's) and protein (~94 g) as `b-3000.txt` (the top-up fills the
  same deficit from a different store); carbon lines equal `b-3000.txt`'s to the printed digit or close.
- **N4** — rationed 0 and 0; books close.

### 10.10 Step 4c-2 — MEASURED (2026-11-15)

Runs (`sources\temp-evidence\burn-wastes\`), all `b-3000.txt`'s settings (98 000 mol CO₂, 11 000 O₂,
fertilizer 300 kg, 1.97 g/m², reserve 365 days, 700 m², four crew, 3000 days) with one change each:
`l45-3000.txt` (leak 0.45), `b-char116-3000.txt` (char 0.116), `n50-3000.txt` (N lost 0.5), and
`b-3000-recheck.txt` (the new build, no leak flag).

| | Predicted | Measured | |
|---|---|---|---|
| L1 | ~5 850 mol C a crop leaks; the tank falls ~7 000–9 000 a crop | **5 840–5 849** a crop while the crop is full; the tank fell 12 464, 9 522, 8 702 … **8 206** (crop 7) | held |
| L2 | the tank runs dry crop 8–12; the crop then shrinks to ~88–90 % | dry on **day 1257** (crop 8); grain 21.9 → 14.4 (crop 9) → **12.7 mol C/m²**, **58 %** of full; calories home-grown 100 → **~61 %**, imported food back (20.5 % of all eaten, 63 816 mol C) | held (date); **missed** (size: 58 %, not 88–90 %) |
| L3 | O₂ tank follows `b-3000.txt` until the CO₂ tank is short; O₂ change = −(CO₂ change + leaked) | equal to the printed digit every crop while both tanks have gas (crop 2: +3 677.2 = −(−9 522.4 + 5 845.2)). Then the **O₂ tank drains ~4 700 a crop and empties: within days from crop 18, for good on day 2443**; the crew's room falls to **0.00 % O₂** | held, and **a loss not predicted** |
| L4 | rationed 0; books close; recheck byte for byte | recheck **byte for byte** ✓. Rationed **(3 192, 207 732)** steps; the printed carbon residual is 0.000 to crop 17, then **+1 197, +3 096, +4 690, +5 124** — once the O₂ tank empties within the day. **Timed (advisor's check): `l45-2380.txt` (crops 0–16) and `l45-1250.txt` are rationed (0, 0)** — the rationing and the residual begin only once the O₂ tank empties, after the station has failed; the 58 % crop is the science, not the backstop. The engine's own conservation check held (the run finished); the printed books' gap under rationing is **not traced** | **missed** (only after failure) |
| N1 | ~1.29 kg N a crop to N₂ | **27.3 kg** over the run (half of 54.7) | held |
| N2 | fertilizer ~1.7–2.0 kg a crop, 35–42 kg in all | **40.3 kg** in all (~1.9 a crop; `b-3000.txt` 66.5); the urine tank ends 6.1 kg (4.97) | held |
| N3 | crop, grain N, protein as `b-3000.txt`; carbon lines equal | every carbon line equal to `b-3000.txt`'s; protein **93.8 g**, grain 87 % of USDA's N | held |
| N4 | rationed 0; books close | 0 and 0; residuals 0.000 | held |

**The leak takes oxygen, not only carbon — the finding the predictions missed.** Every carbon that
leaves as CO₂ takes its two oxygen atoms. While the CO₂ tank has gas, the O₂ the burner draws is made
back by the crop fixing that CO₂, so the O₂ tank holds. Once the CO₂ tank is dry the crop fixes only
what the crew breathe and the burner returns, but the burner still draws one O₂ for every carbon it
burns, and 45 % of that leaves. The O₂ tank had grown to ~62 000 mol by crop 8; it drained ~4 700 a
crop and emptied, and the crew's room went to no oxygen. A leak of this size is not a slower carbon
loss; **it ends the station in about seven years** (98 000 mol CO₂ and 11 000 O₂ charged). Whether CEEF
had a leak this large is doubtful (§10.9's correction); the run is the upper bound.

**Why L2 missed: the crop is not short by a margin, it is short by the leak.** 4b-2's tank ran dry with
the farm needing a little more than the crew breathe; here 45 % of the straw's carbon leaves for good,
so the crop gets the crew's breath plus ~5 100 a crop back from the burner — about 58 % of a full crop.

**The char at 0.116 (CEEF's measured stream).** The tank never ran short (0 lit minutes), the crop full
size, every nitrogen and crop line as `b-3000.txt`. Lowest **8 460 mol on day 2939** (0.064: 22 012;
0: 38 693); fall at crop 20 **2 518** (0.064: 1 842; 0: 1 010). So at 0.116 the 98 000 charge lasts the
eight years with ~3 crops to spare; at 0 it would hold indefinitely once the food store reaches its
year.

**The nitrogen at Takahashi's Ru catalyst (lost 0.5).** Exactly the predicted half: 27.3 kg to N₂, the
fertilizer down to 40.3 kg over eight years (~5 kg a year), the urine tank catching the rest; the crop,
diet and carbon untouched. Not zero: the soil and the uneaten food still hold nitrogen back (4b-2's two
sinks), and half still goes to gas. The legume (the user's "2 in the future") would replace the rest.

**Where this leaves the choices (the user's).**
- **Leak**: keep leak-free as the design (the user's standing choice); the 0.45 run is the upper bound
  and its lesson is the oxygen. A measured leak, if one is wanted, is ≤ ~15 % of the waste carbon on
  Fig. 3's days (the 51 unexplained mol of 89, against ~336 processed), not run.
- **Char**: 0 (incinerated, as Fig. 1 draws it) or 0.116 (dumped at cleaning, as CEEF's 2007 run did,
  measured on what reached the processor). 0.064 is neither: it divided by an estimated input.
- **Nitrogen**: the catalyst share is ready (`--burn-n-lost 0.5`); the legume is a future step.
- **Not traced**: the printed carbon residual under heavy rationing (L4).

**The user's choices, 2026-11-15.** **Char: 0.116, dumped** — what CEEF's 2007 run did (the
measured stream; ⚠ that stream was the crew-and-goat waste line, and ~94 % of this burner's feed is
straw, which CEEF burned in a separate carbonizer whose char was never measured — so 0.116 on straw is
borrowed, not measured). **Nitrogen: the Ru catalyst's half caught (`--burn-n-lost 0.5`) stays on**
for later steps, until a legume. **Leak**: leak-free stays the design. So the next steps run on
`--burn-char-share 0.116 --burn-n-lost 0.5`, not `b-3000.txt`'s settings.

## 10.11 Step 4d — the wastewater marsh: urine through a marsh, nitrogen in the drained water, the drained water through the marsh (lab)

**The user, 2026-11-15**, after `/clear` and "what is next": the marsh (§10's (d), last of the user's
order). Asked *what the marsh treats*: **"Both"** — the crew's urine and the farm's drained water. Asked
*whether it keeps nitrogen for the farm or cleans the water* (a side note had flagged that the user's
October words, *"to the marsh and then transported manually to the soil by the crew"*, describe a marsh
that HOLDS nitrogen): **"Measure both"** — a switch for where the cut marsh plants go, both runs.
Settings for every run: the user's choices of §10.10 (`--burn-char-share 0.116 --burn-n-lost 0.5`,
leak-free), with `b-3000.txt`'s others (98 000 / 11 000 mol, 300 kg, 1.97 g/m², 365 days, 700 m², four
crew, 3000 days). The new baseline is `m0-3000.txt` (no marsh); none of §10.10's runs had 0.116 and
0.5 together.

**⚠ Correction to how the question was put.** Both questions said a treatment marsh *"mostly loses
nitrogen to the air"*. The two sources read below say it depends on the FORM the nitrogen arrives in:
- **Ammonium** (urine, after its urea hydrolyses) in a bed with little oxygen **stays ammonium**: the
  bacteria that make N₂ need nitrate, and nitrate needs oxygen to form. Biosphere 2 measured this
  (Nelson et al. 1999, §3.3: *"N was predominantly present as ammonium in the anaerobic holding tanks
  and wetlands, and was oxidized to nitrate in the crop irrigation tanks"*; dissolved oxygen *"typically
  measured around 1 mg/l"*), and the EPA manual says it of submerged beds (EPA 2000, §3.4.3: *"there
  will be insufficient oxygen to promote reliable nitrification in all but the most lowly loaded
  systems"*).
- **Nitrate** (what drained farm water carries) **is denitrified quickly** in the same bed, limited by
  organic carbon (EPA 2000, §3.4.3: such beds *"would seem to be well suited for denitrification of
  nitrified influents"*; §5.2.1.4: minimum *"2.3 g-COD/g-NO3-N"*; Gersberg et al. 1983, as quoted
  there: *"nitrate removal improved from 30% to 80% when mulched biomass … was applied"*).
So the urine marsh should mostly KEEP nitrogen (its plants take some, the rest flows on), and the
drainage marsh should LOSE most of the nitrate sent to it. The user's two choices stand; this is
recorded so the record does not carry the wrong framing.

**Sources** (`sources\temp-evidence\marsh\README.md` lists the URLs).
- **Nelson et al. 1999**, *Ecol. Eng.* 13:189–197 (`sources\Nelson_1999_Biosphere2_constructed_wetland_EcolEng13.pdf`,
  read in full). Biosphere 2's marsh, 1991–93: **41.1 m²**, 0.4 m deep, gravel + soil, fed from below
  (submerged flow), **~4 days** residence; it took the habitat's wastewater (0.76–0.95 m³/day), the goats'
  and the labs'; the hydraulic loading is *"estimated"* (§2.1: extrapolated from a 3-month log). **Harvest
  measured** (§2.1: *"weighing all cut material"*): **723 kg dry emergent + 493 kg dry floating = 1 216
  kg over two years → 40.5 g DM/m²/day**, light-limited, under glass at 40–50 % of outside light with six
  1000 W sodium lamps added six months in (**146 W/m²**). Cut plants fed to the animals, the rest
  composted (Fig. 2c caption); the outflow went to the crop irrigation. Its nitrogen analyses were
  *"single analyses, so must be interpreted as only suggestive"* — the marsh's nitrogen balance was
  never measured.
- **US EPA 2000**, *Constructed Wetlands Treatment of Municipal Wastewaters*, EPA/625/R-99/010
  (`sources\EPA_2000_constructed_wetlands_manual_625R99010.pdf`; the nitrogen sections read in full).
  Submerged beds: plant nitrogen uptake *"(0.03 to 0.3 g/m²/d) … is low compared to typical nitrogen
  loading"* (§3.4.3); fully vegetated surface marshes remove ~28 % of TKN, mostly by settling (§4.1.5.3).
- **Reddy, Hueston & McKim 1985**, *J. Solar Energy Eng.* 107(2) — ⚠ **abstract only** (OSTI record):
  water hyacinth on primary sewage effluent **3.7 % N** of dry mass (2.8 % on secondary); ~16 g DM/m²/day
  outdoors in Florida; 1 176–1 193 kg N/ha/yr (**0.32 g N/m²/day**).
- **Soltani & Sinclair** (`[F]`, on the shelf), Ch. 18, **Eqn 18.14**: *"NLEACH = NSOL × (DRAIN1 / (WAT1
  + DRAIN1))"* — leached nitrogen is the soil's soluble nitrogen times the share of the water that
  leaves; *"set to 0 if N concentration in the top layer is very low, i.e. less than 0.000001 g N g-1
  water (1 mg N l-1)"*.

**Three slices, each its own flag, each measured before the next** (the advisor's order of §10 holds:
one change at a time). Without the flags the build is byte for byte the old one
(`m0-recheck-3000.txt` against `m0-3000.txt`).

### Slice 4d-1 — the urine marsh (`--marsh-area A --marsh-growth G --marsh-plant-n F --marsh-residence-days D --marsh-plants-to soil|burner`)

- **The urine goes to a marsh, not straight to the tank.** The crew's urine nitrogen (88 %, as now)
  goes to the marsh's water (`lab.marsh_n`); the marsh's outflow, its water nitrogen ÷ `D` per day
  (Biosphere 2's **4 days**), goes on to the urine tank, which doses the soil as before — as Biosphere 2
  sent its outflow to the crop irrigation. The burner's caught nitrogen still goes to the tank directly.
- **The marsh plants grow at Biosphere 2's measured rate, harvested as they grow.** `G` = **40.5 g
  DM/m²/day** (Nelson et al.; one source of truth — the EPA's 0.03–0.3 g N/m²/day is for a different
  kind of bed, and Reddy's outdoor 0.32 is the cross-check this will exceed by ~5×). Carbon = DM × the
  crop's own carbon fraction **0.45** (a reading: wheat's, source `[B]` of `nitrogen.yaml`, applied to marsh
  plants), drawn from the room's CO₂ with one O₂ back (the model's photosynthesis ratio), spread evenly
  over the day (the lamp's hours are not modelled). Nitrogen = DM × `F` = **0.037** (Reddy, abstract),
  from the marsh's water; if the water holds less, growth falls to what the nitrogen allows. No standing
  marsh crop is kept: Biosphere 2 cut continuously, so the standing biomass is taken as steady.
- **Where the cut plants go — the user's switch.** `soil`: to the farm soil's litter (carbon and
  nitrogen), the crew carrying the compost over (Biosphere 2 composted what the animals did not eat; the
  user's October picture). `burner`: to the burner's feed, CO₂ back to the tank less the char, half the
  nitrogen to N₂ (the catalyst), half to the urine tank.
- **`A` = 20 m²** — Biosphere 2's 41.1 m² ÷ 8 crew × 4: ⚠ a reading, not a citation; that marsh also took
  the animals' and the labs' water.
- **Named gaps, not built**: the marsh's lamp (146 W/m² × 20 m² = 2.9 kW, ~70 kWh/day, ~4.7 % of the
  station's 1 500) — reported, not drawn from the grid nor heating the room; the marsh's water (its
  transpiration, ~2.4 kg/m²/day if it matches the crop, ~50 kg/day into the room's air) — not modelled;
  the marsh's own sediment carbon (the cut plants carry all of it).

**Predictions (written before the runs; from `b-char116-3000.txt`'s books, whose carbon `m0-3000.txt`
should repeat).** At 20 m²: carbon **1.52 mol C/m²/day → 30.4 mol/day, ~4 250 mol a crop**; nitrogen
**1.50 g/m²/day → 30.0 g/day, 4.20 kg a crop** (the urine brings 52.8 g/day, so the marsh is not short).
- **M1 — the urine tank**: inflow from the urine falls **7.40 → ~3.2 kg a crop** (the marsh's outflow,
  52.8 − 30.0 g/day); the marsh's water holds a steady **~90 g** (22.8 g/day × 4 days).
- **M2 (`soil`) — nitrogen**: the 4.2 kg a crop reaches the soil as litter instead of as urine, so the
  fertilizer draw moves little once the litter turns over: **+0 to +1.5 kg a crop** in the first crops
  (nitrogen settling into the humus), back within **~0.5 kg** of `m0-3000.txt`'s draw by the last crops.
- **M3 (`soil`) — carbon, the risk**: ~4 250 mol a crop into the litter. The soil breathes most of it back,
  but its slow pools keep a share; if **≥ ~2 %** of what goes in stays each crop the tank's 8 460 mol of
  spare runs out. Prediction: **the CO₂ tank runs dry, between crop 8 and crop 18**; after that the crop
  shrinks (the leak run of §10.10: to ~58 %).
- **M4 (`burner`) — nitrogen**: half of 4.2 kg to N₂ — **+~2.1 kg a crop of fertilizer, +~40–45 kg over
  the run** against `m0-3000.txt`.
- **M5 (`burner`) — carbon**: char **+~490 mol a crop**, ~10 300 over the run against the 8 460 spare:
  **the tank runs dry in the last crops (day ~2400–2939), or ends within ~2 000 mol of empty**.
- **M6** — rationed 0 and 0 while the tank holds; carbon, oxygen and nitrogen books close every crop;
  the marsh's uptake per m² is **~5×** Reddy's outdoor 0.32 and **~5–50×** the EPA's 0.03–0.3.

### Slice 4d-2 — nitrogen leaves with the drained water (`--leaching`)

- **The rule** ([F] Eqn 18.14): when a watering event sends water past the roots, it carries the root
  zone's dissolved nitrogen × percolated ÷ (root-zone water + percolated). ⚠ The book applies it to the
  **top layer's drainage**; here that drainage is inert (the watering stops at field capacity), and the
  water that passes the roots is the watering's own percolation share (FAO's application efficiency) —
  applying the equation to that share is a **reading**, stated. The concentration comes from the same
  function the roots' uptake reads (one copy, so they cannot drift); the book's 1 mg/L floor is kept.
- **The nitrogen follows the water everywhere the water goes below the roots**: a subsoil nitrogen stock;
  the roots' capture of subsoil water carries its share back up into the soil's solution; the subsoil's
  overflow carries its share to the plants' water tank (a tank nitrogen stock), which returns it with each
  watering in proportion to the water drawn; the tank's drain to the crew's recycler sends its share to
  the urine tank (the recycler's brine — a reading). Without a marsh the loop is closed: a delay, not a
  sink.
- **Predictions are written before its run**, after 4d-1 is measured. The scale, for orientation:
  percolation ~174 kg/day at ~50 mg/L ≈ **~9 g N/day, ~1.2 kg a crop** leached; the roots recapture most
  of it (root capture 625 kg/day against overflow 96).

### Slice 4d-3 — the drained water through the marsh (`--drain-to-marsh --marsh-denitrified F`)

- The subsoil overflow's nitrogen goes to the marsh's water instead of the plants' tank (the water
  itself still to the tank: the marsh's water is not modelled). Of it, **`F` is denitrified to N₂ on
  entry** (Gersberg et al. 1983 via EPA 2000: **0.3** without added plant matter, **0.8** with) — run at
  both ends; the rest joins the marsh's water as in 4d-1. The bacteria's carbon (2.3 g COD per g nitrate
  N, EPA 2000) is checked against the marsh's plant production, not drawn (a readout).
- **Predictions are written before its run.** The scale: the overflow carries ~13 % of what the subsoil
  turns over, so **~0.1–0.3 kg N a crop** reaches the marsh and **~0.05–0.25 kg** goes to N₂ — small,
  because the watering only refills what the soil lost.

## 10.12 Step 4d-1 — MEASURED: the urine marsh, plants to the soil and plants to the burner

Runs (git-ignored, `sources/temp-evidence/marsh/`): `m0-3000.txt` (no marsh; byte-identical to
`m0-recheck-3000.txt`, so the flags-off build changes nothing), `ms-3000.txt` (`--marsh-plants-to soil`),
`mb-3000.txt` (`--marsh-plants-to burner`). All: §10.10's settings (char 0.116, half the burned nitrogen to
N₂, no leak), `--marsh-area 20 --marsh-growth 40.5 --marsh-plant-n 0.037 --marsh-residence-days 4`.

| per crop (700 m² run) | no marsh | plants → soil | plants → burner |
|---|---|---|---|
| urine tank inflow, crops 2–20 | 7.40 kg | 3.20 kg | 3.20 kg |
| marsh plants: carbon / nitrogen | — | 4 249 mol / 4.20 kg | 4 249 mol / 4.20 kg |
| fertilizer, crop 0 / 1 / 20 | 4.51 / 2.03 / 1.72 kg | 7.00 / 3.29 / 1.80 kg | 6.25 / 4.06 / 3.81 kg |
| N₂ from the burner, crops 1–20 | 1.28 kg | 1.28 kg | 3.38 kg |
| char added, crops 1–20 | ~1 507 mol | ~1 507 mol | ~1 999 mol |
| CO₂ tank lowest, crop 19 / 20 | 10 978 / 8 460 | 3 597 / 994 | 1 387 / **0.0 (day 2935)** |
| soil carbon at crop 20's end | 29 071 mol | 36 657 mol | 29 047 mol |

Over the run (start → end, kg N): fertilizer 300 → 259.70 (no marsh), → 252.19 (soil), → 216.20 (burner);
N₂ 27.33 / 27.33 / 72.28; soil organic nitrogen 3.65 / 11.18 / 3.63; soil solution 2.60 / 5.36 / 2.59;
urine tank 6.09 / 3.27 / 4.83. Rationed (0, 0) in all three. Carbon, oxygen and nitrogen books closed every
step (the run asserts it).

**The predictions, scored.**
- **M1 — held.** Tank inflow 7.40 → **3.20 kg a crop**. The marsh water held **91.5–92 g** from crop 1 on; crop 0
  ended at **155 g** (that crop's imported food brings more nitrogen), outside the "steady ~90 g".
- **M2 (`soil`) — missed in crop 0, held after.** Extra fertilizer +2.49 kg in crop 0 (outside +0 to +1.5),
  +1.26 in crop 1, within 0.5 kg from crop 2 on, **+0.08 kg by crop 20** and still shrinking. Over the run
  +7.5 kg — not lost: the soil's organic matter holds +7.5 kg more and its solution +2.8 kg; the urine tank
  ends 2.8 kg lower (the sum closes to ~0.1 kg, the rest the marsh water and the food store).
- **M3 (`soil`) — WRONG.** The tank did not run dry: lowest **994 mol on day 2939**. The prediction took a
  steady ≥ 2 % share of the litter kept each crop; in fact the soil fills toward a steady level, so the
  extra soil carbon over `m0` grew **+2 811 mol in crop 0 and ~+90 mol by crop 20**, ~7 590 in all — and the
  tank's low fell by the same amount (7 466). The cost is a one-time fill, not a leak.
- **M4 (`burner`) — held.** +2.09 kg fertilizer a crop, **+43.5 kg** over the run (predicted 40–45); N₂ +45 kg.
- **M5 (`burner`) — held.** Char **+492 mol a crop**, +10 513 over the run; the tank ran dry on **day 2935**.
- **M6 — held** within its claim (rationed 0 while the tank holds; books closed). The marsh's uptake,
  1.50 g N/m²/day, is an input: 4.7× Reddy's outdoor 0.32, 5–50× the EPA's 0.03–0.3.

**What the choice is, read from the late crops (not the run totals).** The station without a marsh already
spends ~2 520 mol of CO₂ margin a crop (char) and would run dry ~3–4 crops after day 3000. On top of that:
- **Plants to the soil**: ~+85 mol of CO₂ margin and ~+0.08 kg of fertilizer a crop, both still shrinking —
  a **one-time cost**, paid by banking nitrogen and carbon in the soil's organic matter.
- **Plants to the burner**: ~+490 mol, ~+2.1 kg of fertilizer and ~+2.1 kg of nitrogen to the air **every
  crop, for good** — a permanent leak.

**New named gap — the marsh does not feel the room's CO₂.** The marsh draws carbon at a fixed rate. After the
burner run's tank emptied (day 2935) the room fell to **120 ppm**, the store ran short for 3 368 lit minutes,
and crop 20's harvest fell to 95.9 % of the crew's food — while rationing still reads 0, because the marsh
never asks for more than the room holds. Its crop 20 is distorted (its 95.2 % grain-nitrogen share is the
smaller crop's side effect, not a gain). It matters only once a tank is empty; recorded with the marsh's lamp,
water and sediment as gaps, not built.

**The user's choice (2026-11-15): plants to the soil.** Slices 4d-2 and 4d-3 run with `--marsh-plants-to soil`
only.

## 10.13 Step 4d-2 — nitrogen in the drained water: the build, and predictions (written before the run)

**The build (`--leaching`, needs `--marsh-area`; run with `--marsh-plants-to soil`, the user's choice).** Two
new nitrogen stocks: `lab.subsoil_n` (dissolved in the water below the roots) and `lab.plant_tank_n` (in the
plants' water tank). The water flows themselves are wrapped so their nitrogen moves with their own legs, in
the same step — no second copy of a water rule:
- **The watering** (`biosphere.recycling`, and the crew-store top-up, inert at 700 m²): its share past the
  roots carries [F] Eqn 18.14's `NSOL × DRAIN ÷ (WAT1 + DRAIN)` from the soil solution to the subsoil, set to
  0 at or below 1 mg/L (the book's BASIC listing: `If NCON <= 0.000001 Then NLEACH = 0`). NSOL, WAT1 and the
  concentration are the roots' own (`SolutionUptake`). The water drawn from the plants' tank carries the
  tank's nitrogen at its concentration, split as the water splits (soil solution / subsoil).
- **The drainage below the roots** (`biosphere.drainage`, inert): the same Eqn 18.14 on its water.
- **The roots' capture of subsoil water** and **the subsoil's overflow to the plants' tank**: the subsoil's
  nitrogen at its concentration, to the soil solution and to the tank.
- **The tank's drain to the crew's recycler** (minute step; inert at 700 m², the tank stays below its
  working level): the tank's nitrogen at its concentration, to the urine tank (the recycler's brine — a reading).
- **Not moved**: the re-sow returns the abandoned root zone's water to the subsoil, but the soil solution is
  the top layer's ([F]'s NSOL, the layer the roots' concentration reads), which stays in the root zone.
  Transpiration and evaporation carry no nitrogen.

**Predictions, against `ms-3000.txt` (same settings, no `--leaching`).** Scale: the percolation share is
~175 kg/day; the top layer (0.30 m) holds ~25 000 kg of water at ~40–60 mg/L.
- **L1 — leached**: **~1.2 kg a crop** (0.8–1.8), ~9 g/day.
- **L2 — where it goes**: nearly all comes back — the roots' capture (630 kg/day against the overflow's 97)
  returns most to the soil solution, the overflow sends the rest to the plants' tank, which waters it back.
  The subsoil holds **0.1–1.5 kg** at a crop's end, the tank **under 0.05 kg**. Nothing leaves the station.
- **L3 — fertilizer**: **+0.2 to +1.5 kg in crop 0** (filling the subsoil), then **within ±0.2 kg a crop** of
  `ms`; **+0.3 to +2 kg** over the run.
- **L4 — nothing else moves**: CO₂ tank low within ±300 mol of `ms`, grain nitrogen 87 %, rationed 0 and 0,
  nitrogen stress 4 plant steps a crop (the cold weeks); the books close every step.

## 10.14 Step 4d-2 — MEASURED: the drained water's nitrogen comes back, and thins the soil's surplus

**Runs** (git-ignored, `sources/temp-evidence/marsh/`): `ml-recheck-3000.txt` (`--leaching`, the committed
build) against `ms-recheck-3000.txt` (same build, no `--leaching`). `ms-recheck` matches §10.12's `ms-3000.txt`
line for line apart from the whitespace fix in the marsh strings (`diff -w` empty), so the new plumbing is
inert when off. `ml-recheck` matches the first `--leaching` run `ml-3000.txt` the same way (only the run-level
line's spacing was fixed between them). The full command (`big_station` example, release build):
`--co2-charge 98000 --o2-charge 11000 --fertilizer 300 --soil-n-level 1.97 --urine-any-time --burn-wastes
--burn-char-share 0.116 --burn-n-lost 0.5 --food-reserve-days 365 --days 3000 --marsh-area 20
--marsh-growth 40.5 --marsh-plant-n 0.037 --marsh-residence-days 4 --marsh-plants-to soil [--leaching]`.

| per crop (crops 1–20) | no leaching | leaching |
|---|---|---|
| leached past the roots | — | 0.97–1.71 kg (mean 1.35; 9.4 g/day over the run) |
| the roots took back from below them | — | 0.18 (crop 0), then 0.93–1.13 kg |
| overflow to the plants' tank / watered back | — | 0.31–0.45 / 0.17–0.47 kg |
| N below the roots at a crop's end | — | 0.49–0.95 kg |
| N in the plants' tank at a crop's end | — | 0.07–0.21 kg |
| soil solution N at a crop's end | 2.58–2.84 kg | 2.17–2.52 kg (about 18 % lower) |
| fertilizer, crop 0 / crop 20 | 6.998 / 1.803 kg | 7.187 / 1.952 kg |
| fertilizer store at the end | 252.188 kg | 251.723 kg (+0.465 kg used) |
| CO₂ tank low, N₂, grain N, stress, rationed | 994.2 mol, 27.33 kg, 87 %, 4 steps, (0, 0) | identical |

Over the run: leached 28.284 kg; the roots took back 20.589; the overflow sent 7.757 to the plants' tank, the
watering brought 7.682 back; nothing reached the urine tank; at the end 0.706 kg below the roots and 0.075 kg
in the plants' tank.

**The balance (crop 20's end, leaching − no leaching).** Held below the roots + in the plants' tank:
0.946 + 0.075 = **1.021 kg**. Paid for by: extra fertilizer **0.465 kg** + a lower soil solution
(2.841 → 2.286) **0.555 kg** = 1.020 kg. Crop 0 the same way: 0.489 + 0.146 = 0.635 kg held, paid by
fertilizer 0.190 + soil solution 0.371 + a lower urine tank 0.075 = 0.636 kg. **The drained water mostly
draws down the soil's standing surplus above the dosing floor — about half of what it parks — rather than
costing fertilizer.** The other organic and food pools are unchanged.

**The predictions:**
- **L1 — leached ~1.2 kg a crop (0.8–1.8): HELD.** 0.97–1.71, mean 1.35.
- **L2 — where it goes: HALF HELD.** Nearly all comes back (73 % by the roots, the rest via the plants'
  tank and its watering); the subsoil held 0.49–0.95 kg (in the 0.1–1.5 band); nothing left. **The tank
  figure was WRONG**: predicted under 0.05 kg, measured 0.07–0.21 kg at crop ends, 1.4–4× over. The
  run-average estimate (2.6 g/day in × ~8 days' water residence: 14 632 kg held at the end ÷ 1 748 kg/day
  watered; the 14 632 kg is the run's last reading, after the 60-day stub with almost no crop, not a
  typical crop end) gives ~0.02 kg, which is what the prediction assumed, and the run's in and out totals balance
  (7.757 / 7.682). So the crop-end readings sit above the run's average. **Cause not measured.** A candidate
  — the watering pausing while the ripe crop stops drinking, the overflow still arriving — is unconfirmed;
  the dips at crops 8, 15, 20 (0.103, 0.085, 0.075) are not explained either.
- **L3 — fertilizer: MOSTLY HELD.** Crop 0 **+0.189 kg — just under the +0.2 floor, a miss**: the
  prediction assumed the subsoil's fill would be bought as fertilizer, and the soil's surplus paid for more
  than half of it. After crop 0 every crop is within ±0.2 kg (−0.12 to +0.15); the run **+0.465 kg** (in
  +0.3 to +2).
- **L4 — nothing else moves: HELD, identically.** CO₂ low 994.2 mol in both, N₂ 27.329 kg, grain 87.0 %,
  rationed (0, 0), stress 4 plant steps a crop, the books close (sums ~1e-10, as before).

**Two things the run shows that were not predicted:**
- **A two-crop rhythm.** Leaching, fertilizer and the N below the roots alternate crop to crop (leaching
  1.52/1.59/1.62/1.68 on crops 2/4/6/8 against 1.18/1.16/1.11/1.09 on 3/5/7/9), with phase slips at crops
  10 and 17 (1.25 each). A similar alternation is already in the run without leaching — in the steps the
  roots' reach caps uptake (36/19/15 on crops 2/4/6 against 3/1/0 on 3/5/7) — slipping within a crop or
  two of the leaching's (around crops 9–10 and 15–16). So it is the crop and soil's own; the leaching makes it visible in the fertilizer. Its cause is not measured. Judge the cost by the
  run's total, not one crop.
- **The roots hit their reach limit more often** (crop 2: 36 → 41 steps, crop 4: 19 → 34), because the soil
  solution is lower. Held-back N rises a little (crop 4: 0.120 → 0.153 kg); grain N stays 87.0 %. The first
  sign the thinner surplus touches the crop — and no harm yet.

**What this run did not test.** Three wrapped paths carried nothing because their water never moved at
700 m²: the drainage below the roots, the crew-store top-up, and the plants' tank drain to the recycler.
"Nothing leaves the station" held because the one exit path never ran. Their nitrogen legs are built but
unexercised. Step 4d-3 sends drained water out to the marsh — the first run with an exit — so it must either
reuse one of these paths (and so test it) or say that it does not.

**In plain words.** Washing nitrogen out with the drained water costs about half a kilogram of fertilizer
over eight years: the roots reach below and take most of it back, and the plants' tank waters the rest back
in. What it changes is where the station's spare nitrogen sits — less in the topsoil, about a kilogram
held below the roots and in the tank. In a closed loop the wash-out is a slow circulation, not a loss.

**Open before Step 4d-3 — which water goes to the marsh? (the user's call; not yet asked).** At 700 m² no
water leaves the farm's own loop: the water below the roots goes back to the roots or to the plants' tank,
and the tank's drain to the recycler waits for a level (72 294 kg) it never reaches. So "drained water
through the marsh" carries nothing unless the build names a stream. The candidates, with this run's flows:
(a) the subsoil's overflow (97 kg/day, ~0.37 kg N a crop) sent to the marsh instead of the plants' tank;
(b) the whole watering stream (1 748 kg/day) passed through the marsh before it reaches the soil — about
7 000 kg held at a 4-day residence; (c) a lower drain level on the plants' tank, so the existing drain path
(to the recycler, built and unexercised) runs and its water goes via the marsh. Each is a different station;
the denitrified share F then sets what is lost. Ask before building.

**The user's choice (2026-12-23): (a)** — the subsoil's overflow goes to the marsh.

## 10.15 Step 4d-3 — the drained water through the marsh: the build, and predictions (written before the runs)

**The build (`--drain-to-marsh --marsh-denitrified F`, needs `--leaching`).** The overflow below the roots
(`biosphere.subsoil_overflow`, already wrapped in 4d-2) sends its nitrogen to the marsh's water instead of the
plants' tank; the share `F` of it goes to N₂ on entry, in the same step. `F` is run at both ends of Gersberg et
al. 1983 as quoted by EPA 2000 (§10.11): **0.3** without added plant matter, **0.8** with. The marsh itself is
4d-1's, unchanged: the rest of the nitrogen joins its water, its plants take what they already take, and its
outflow goes to the urine tank.
- **The overflow's water still goes to the plants' tank** (the marsh's water is not modelled), so that tank
  now holds water with no nitrogen in it.
- **Paths still not exercised**: the drainage below the roots, the crew-store top-up and the tank's drain to
  the recycler. (a) uses none of them; their nitrogen legs stay built and untested.
- **Readout, not drawn**: the organic matter the bacteria need (2.3 g COD per g nitrate N) against what the
  marsh plants make (32 g COD per mol C, plant matter as CH₂O).

**Predictions, against the 4d-2 run (`--leaching`, no `--drain-to-marsh`).** Scale: that run's overflow carried
7.757 kg N in 3000 days, 0.31–0.45 kg a crop, and the watering brought it straight back to the soil.
- **D1 — nitrogen into the marsh**: **0.28–0.45 kg a crop, 6.5–7.8 kg over the run**, a little under 4d-2's
  overflow, since the soil no longer gets the tank's nitrogen back.
- **D2 — to N₂**: `F` of it: **2.0–2.4 kg over the run at 0.3, 5.2–6.3 kg at 0.8**.
- **D3 — fertilizer**: the N₂ must be bought back, less what the soil's surplus and the emptied plants' tank
  pay: **60–110 % of D2** over the run (+1.2 to +2.6 kg at 0.3; +3.1 to +6.9 kg at 0.8).
- **D4 — the marsh**: its plants already grow at their full rate, so uptake stays 4.20 kg a crop; its water
  holds ~92 g + 2–10 g; what is not lost reaches the urine tank.
- **D5 — nothing else moves**: CO₂ tank low within ±50 mol, grain nitrogen 87 %, rationed (0, 0), the burner's
  N₂ within ±0.1 kg, the plants' tank nitrogen exactly 0, the books close every step.
- **D6 — organic matter is no limit**: the bacteria need **under 1 %** of the marsh plants' COD.

## 10.16 Step 4d-3 — MEASURED: the drained water through the marsh only costs nitrogen

**Runs** (3000 days, §10.14's command; the outputs are not in git; the commands reproduce them):
4d-2 as it was (`--leaching`), and with `--drain-to-marsh --marsh-denitrified` **0.3**, **0.8** and **0** (a
control: the nitrogen re-routed, none lost). The 4d-2 run reproduces §10.14's figures, and the new build with
the flags off is byte-identical to the old one over the full 3000 days.

| over the run (kg N) | 4d-2 | F = 0 | F = 0.3 | F = 0.8 |
|---|---|---|---|---|
| overflow's nitrogen (→ plants' tank in 4d-2, → marsh after) | 7.757 | 7.533 | 7.533 | 7.533 |
| turned to N₂ in the marsh | — | 0 | 2.260 | 6.026 |
| fertilizer used | 48.277 | 48.240 | 50.407 | 54.018 |
| extra fertilizer against 4d-2 | — | −0.037 | **+2.130** | **+5.741** |
| extra per crop, crops 1–20 | — | −0.05 to +0.05 | 0.07–0.16 | 0.24–0.34 |
| soil solution / urine tank at the end | 5.047 / 3.273 | 4.805 / 3.583 | 4.805 / 3.490 | 4.805 / 3.335 |
| marsh water at a crop's end, crops 1–20 (g) | 91.5–92.0 | 108–195 | 103–164 | 95–112 |

Harvests, the CO₂ tank's low (994.2 mol), the burner's N₂ (27.329 kg) and rationing (0, 0) are the same in all four.

**The balance (F = 0.8 − 4d-2):** N₂ 6.026 = fertilizer 5.741 + a lower soil solution 0.242 + less below the
roots 0.031 + the emptied plants' tank 0.075 − a fuller urine tank 0.062 (6.027). F = 0.3: 2.260 against 2.261.

**The predictions:**
- **D1 — into the marsh: HELD.** 0.30–0.44 kg a crop, 7.533 kg in all.
- **D2 — to N₂: HELD.** 2.260 and 6.026 kg.
- **D3 — fertilizer 60–110 % of D2: HELD.** 94 % and 95 %; against the F = 0 control, 96 % at both.
- **D4 — the marsh: HALF HELD.** Uptake is the same 4.196 kg a crop and the rest reaches the urine tank. **Its water
  was WRONG**: +2 to +10 g predicted, +11 to +72 g (F = 0.3) and +3 to +21 g (F = 0.8) at crop ends.
- **D5 — nothing else moves: HELD.** The plants' tank holds exactly 0; the roots' reach caps uptake a few
  steps more (crop 9: 26 → 30, crop 16: 29 → 33), with no change in the harvest.
- **D6 — organic matter is no limit: HELD.** At most 0.8 kg COD a crop needed, 136 kg made (0.6 %).

**What D4's miss says.** It is the same miss as 4d-2's L2: a run average compared with a crop-end reading. At F = 0
the marsh holds up to ~100 g above its 91.5 g at a crop's end; at a 4-day residence that is ~25 g/day arriving,
against a run average of 2.5 g/day. So the overflow's nitrogen comes in a **pulse near the crop's end**, which
supports §10.14's unconfirmed candidate (the overflow going on while the ripe crop stops drinking). Inferred
from the stocks; the daily flow was not printed. Crop-end readings are not averages — predict them separately.

**The share F touches only two stocks.** Soil solution, leaching and capture are identical at 0, 0.3 and 0.8: the
dose holds the soil at its level whether the nitrogen comes as urine or as fertilizer, so what the marsh loses
is bought, nearly one for one, in every crop.

**Not exercised**: the drainage below the roots, the crew-store top-up, the plants' tank drain (§10.15).

**In plain words.** Sending the drained water through the marsh turns a loop that lost nothing into a permanent
leak of 0.1–0.3 kg of nitrogen a crop, up to ~18 % more fertilizer in a crop. In this model it buys nothing back:
nothing the marsh might clean out of the water is modelled. The urine marsh with its plants sent to the soil
(4d-1) plus the drained water returned straight to the plants (4d-2) is the better station of those measured.

**The user's answer (2026-12-23)**, asked whether to keep the drained water out of the marsh and whether to take
the CO₂ margin next: *"Water should cycle and spread, be redistributed, with storage tanks available. But work
will continue in a next session"*.

## 10.17 Where the next session starts (nothing planned or built yet)

- **The direction is the user's: water that cycles, is spread and redistributed, with storage tanks.** It names
  no form. What exists to build on: one plants' tank (14 632 kg at the 4d-2 run's end; its drain to the crew's
  recycler waits for 72 294 kg and has never run), the crew's store, the subsoil's overflow (97 kg/day) and the
  watering (1 748 kg/day). Spray watering / rain was already approved for a later step (§9).
- **To settle with the user before building**: which places the water is spread between (one farm bed today);
  which tanks, and what each is for; whether the marsh is one of the stops. The last matters because every
  pass of drained water through it loses nitrogen (§10.16) — the answer did not say yes or no to it.
- **Three water paths are built with nitrogen legs and never exercised** (§10.15): a redistribution step is the
  natural place to run them.
- **Not answered: the CO₂ margin.** The tank's low is 994 mol on day 2939 and falls each crop, mostly to char.
