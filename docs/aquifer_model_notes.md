# Aquifer Model Notes — BoreholeBrain Internal

**last updated:** sometime in june?? — check git blame, i can't remember
**owner:** me (you know who)
**status:** BLOCKED on Dave (hydrology, ext 2214) — see below, this has been going on since MARCH

---

## Background / Why This Doc Exists

Started writing this after the Tucson incident where our yield estimates were off by ~40% and the municipality ops team called us at 6am on a Saturday. Never again. Needed to document all the assumptions baked into the model so at minimum we know which lever we pulled wrong.

Also Priya asked me to "formalize the model rationale" which is corporate-speak for "write it down before you get hit by a bus" so here we are.

---

## Core Model Assumptions

### 1. Transmissivity Estimation

We're using the Cooper-Jacob straight-line method for T estimation from step-drawdown tests. This is... fine. Mostly fine. Works well for confined aquifers. For unconfined systems (which is like 30% of our municipal dataset), it introduces error we are hand-waving past right now.

Formula we're using:
```
T = 2.303Q / (4π * Δs)
```

Where `Δs` is drawdown per log cycle. Nothing fancy, this is textbook stuff.

**ASSUMPTION #1:** We assume fully penetrating wells. This is almost never true in practice but getting the partial penetration correction factor requires borehole deviation surveys that maybe 1 in 5 municipalities actually have. TODO: figure out how to handle this gracefully — maybe just flag wells with unknown penetration ratio in the UI as "low confidence"? See BB-441.

**ASSUMPTION #2:** Homogeneous and isotropic aquifer. lol. lmao even. But what else are we gonna do without 3D geological models for every single borehole in the country.

---

### 2. Specific Yield vs Specific Storage

For unconfined aquifers: Sy (specific yield) dominates, typically 0.05 – 0.30
For confined: Ss (specific storage), much smaller, 1e-6 to 1e-4 m⁻¹

We're pulling these from lithology classifications when available. When NOT available (which is constant, always, forever), we fall back to a lookup table I built from the USGS NWIS dataset cross-referenced with the Freeze & Cherry textbook values from 1979.

yes, 1979. I know. Dave knows. Dave has opinions. See the BLOCKED section.

---

### 3. Recharge Rate Estimation

This is the one that keeps me up at night (it is currently 2:17am so literally true).

Right now we're using a simplified water balance:

```
R = P - ET - Runoff
```

ET estimated via Thornthwaite method because the data requirements are low (just temperature, basically). More accurate would be Penman-Monteith but we don't have wind speed and relative humidity for like half the wells in the dataset.

**ASSUMPTION #3:** Steady-state recharge. We are treating R as temporally constant which is obviously wrong during drought years. We have a seasonal adjustment factor that Kofi built last November (see `src/recharge/seasonal.py`) but it's not plugged into the main model yet because — you guessed it — BB-389, BLOCKED ON DAVE.

Note to self: Kofi said the seasonal factors need validation against at least 3 years of historical pump test data before we use them in production. Makes sense. Will need to coordinate with the data ingestion team (hi Lena, if you ever read this).

---

### 4. Aquifer Boundary Conditions

We're using image well theory for modeling boundaries. Impermeable boundary = recharge well image. Constant head boundary = discharge image.

The problem: we're inferring boundary locations from geological survey maps that are in some cases 30+ years old. There's a whole thing in the Phoenix basin where the model boundary doesn't match where the clay layer actually is based on more recent drilling logs. We know. It's on the list.

---

## ⛔ BLOCKED — Waiting on Dave (March 2024 → ???)

Okay. Here's the thing.

Dave Hartmann in hydrology has three concerns that he raised on March 14th and has not yet resolved/responded to:

**Issue 1: Dupuit-Forchheimer assumptions in unconfined calcs**

Dave believes our assumption that flow is predominantly horizontal (Dupuit assumption) breaks down for the steeper hydraulic gradient situations we see in mountainous municipality contexts (Colorado, parts of Washington, basically anything near actual mountains). He's right. But he said he'd send me a correction approach "within a few weeks" and it has been — (counting) — approximately 16 months.

sent follow-up emails: march 28, april 11, may 3, june 19, july 7, august 22, november 4, january 2025, march 2025 (the anniversary lol), june 2025.

he has responded twice. once to say he's "almost done with it" (may) and once to ask if I'd seen the new Neuman 1975 reanalysis paper (I had not, it was not useful).

**Issue 2: Heterogeneity correction for alluvial fan deposits**

A significant portion of our western US municipality dataset sits on alluvial fans. These have anisotropic hydraulic conductivity — horizontal K can be 10-100x vertical K. Our model doesn't account for this at all. Dave was going to give us a scaling approach based on his team's work in the San Joaquin Valley.

Still waiting. Ticket: BB-502.

**Issue 3: Temperature effects on viscosity / conductivity**

Groundwater temperature affects viscosity which affects hydraulic conductivity measurements. For deep wells in geothermally active areas this matters. Dave said he had an empirical correction from a 2022 study. I have not seen it.

---

## Validation Results So Far

Tested against 47 wells with known pump test data:

| Aquifer Type | Wells | RMSE (m) | Notes |
|---|---|---|---|
| Confined, sand | 18 | 0.34 | decent |
| Confined, fractured rock | 6 | 1.87 | bad, fracture flow is a mess |
| Unconfined, alluvial | 14 | 0.71 | acceptable |
| Unconfined, alluvial fan | 9 | 2.43 | the Dave problem |

That alluvial fan number is the one that haunts me. If a municipality is making capital infrastructure decisions based on our yield intelligence and we're off by 2+ meters of drawdown that's... not great. Legal has been notified. Priya has been notified. Dave has been notified (repeatedly).

---

## Misc Notes / Things I Keep Forgetting

- The storativity value of 847 we use as a scaling floor — this came from a calibration run against the TransUnion... wait no. wrong project. That number came from the 2023 Q3 calibration run Kofi did against the CDWR dataset. It's in `calibration/logs/2023-Q3-run7.json` if anyone asks.

- Fractured rock aquifers: we basically don't handle these well. Currently flagged as "complex geology — consult hydrogeologist" in the UI. This covers maybe 12% of our dataset. Longer term we need dual-porosity model but that's v2 territory.

- Some municipalities are submitting shapefiles with inverted coordinate systems. Sigh. There's a pre-processing check now but there wasn't before September. If you're looking at weird data from before September 2024 that's probably why.

- 注意：the seasonal recharge factors for monsoon-influenced systems (Arizona, New Mexico) behave differently — Kofi added a special case but I haven't reviewed it fully yet. Don't trust the Aug-Sept numbers for those regions.

---

## Papers I Need To Actually Read

- [ ] Neuman 1974 — unconfined aquifer solution (DAVE MENTIONED THIS TWICE)
- [ ] Theis 1935 — obviously read this but should re-read the assumptions section more carefully
- [ ] Kruseman & de Ridder 2000 — the pump test bible, have the PDF somewhere
- [ ] That 2022 temperature correction paper Dave mentioned, if it exists, if Dave is real

---

## Contact / Who To Ask

- Hydrological model theory: Dave Hartmann (good luck)
- Data ingestion / well log parsing: Lena (she's great, actually responds)
- Seasonal recharge coefficients: Kofi
- "why is the map showing wells in the ocean": front end team, not my problem

---

*this document is not for distribution outside the BB eng/science team. if you found this in a public repo we have bigger problems than aquifer yield accuracy*