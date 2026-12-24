# Avonside — notes and to-do

Precision Landscape Regeneration, worked at 845 Avonside Benboulder (46.3 ha,
888–1197 m, Snowy Monaro NSW). Last updated 28 November 2026.

Code lives in seven MIT-licensed repos under
[github.com/jborevitz](https://github.com/jborevitz). Six are single-purpose packages —
`pylidarterrain`, `pyterrainsol`, `pyterrainwind`, `pychannelform`, `pylandstore`,
`pylandgraze` — and the seventh, `terrasim-avonside`, is the site study: the forcing,
the TOPMODEL step and the figures for this one farm. Each README leads with findings
and links its methods page; results and methods are kept apart on purpose.

**Data directories are not MIT.** `data/slga` in pychannelform and every `data/`
subdirectory in terrasim-avonside carry TERN or Bureau terms, each stated in its own
README.

**Which repo holds what, because this has been got wrong in a handover.** The TOPMODEL
step is `terrasim-avonside/src/terrasim_avonside/step_topmodel.py` — *not* in
pychannelform, which holds only catchments, channels and long profiles. pylandstore
owns the geometry of intervention and stops at the edited DEM; whether the earthwork
changes the water belongs with the model. `terrasim-avonside` still has no
`pyproject.toml`, so run it with `PYTHONPATH=<repo>/src`.

---

## Handoff, 24 December 2026: front doors and housekeeping

**Done**
- `CLAUDE.md` merged into 13 active repos: push often, warn at 50, 75 and 90%, hand off through `STATUS.md`.
- This README is now the front door to all of Justin's projects, with one page per field site in [sites](sites/README.md).
- The One Health genomics idea is drafted in [ideas](ideas/onehealth-ecogenomics.md).

**Decisions**
- Two front doors: this one for Justin's own projects, and one for the whole lab.
- The lab's internal registry stays private. A public lab page uses public papers, data and code only.
- A site page goes public only once the landholder agrees.

**Next**
- EucBeetle: rename `claude/project-thread-fqpipj` to `main`, delete `add-mit-licence`, then check the website publishes from `main` and `/docs`.
- Create the `onehealth-ecogenomics` repo and move the draft there. Link the genomics class.
- Run `archive-old-lab-repos.sh` (Justin has the file) after checking which old lab repos are still in use.
- Lab front door: Justin has the draft. Leads check their rows, then decide where it lives.
- `pysoilwater` is missing from the repo list below.

**Open questions**
- Which field sites should have pages, and who agrees for each one?
- Where does the genomics class live?

---

## Next up

**The event water balance for the earthworks.** The design is settled — four
structures, nine contours, 32 spillway crossings, 5,792 m of swale, 1,738 m³ cut
against 2,004 m³ fill. What is not settled is whether it does anything, and an annual
average cannot say: each metre of line holds 300 L and empties in five to seven hours
while one storm delivers 325 L/m on wettable soil and 1,213 on repellent litter.
So the run is at the event: Bureau design rainfall as alternating-block hyetographs at
five minutes, infiltration-excess against a measured Ksat as well as saturation excess,
runoff routed on the 1 m cut surface, swales filling and spilling at their fixed
crests. In `terrasim-avonside`, next to the TOPMODEL step.

Then two things that follow it: **summer-high and winter-low pond settings** (the
outlet standpipe is a control variable, so there are two surfaces and two water tables,
and the winter-low case tests the dieback mechanism directly), and **the house pad**,
which the 2026 drone scan cannot give — it domes in elevation and reads a 1.3 m cut
where 4 m was built, so either ground control points on the next flight or the pad goes
in as designed geometry off the plan view, which is reliable.

---

## Open work

### Modelling
- **Branch the demand model** so a user picks Priestley-Taylor (no wind) or
  Penman-Monteith (wind × VPD). SILO supplies the humidity; mind the VPD trap
  below.
- **Calibrate Sx to a wind multiplier.** This is the missing physical link —
  Sx is geometry, and nothing converts degrees of arc to m/s without
  measurement. Cheapest honest route: two anemometers, one on the west ridge of
  the top farm (Sx −1.7°) and one in the upper forest (+25.6°), and a measured
  ratio. The Sx map says exactly where to put them to span the range.
- **Test lee spill against channelling on real days** rather than arguing from
  maps: if spill is operating, gale hours should carry a warm, dry anomaly
  relative to the upstream air. BARRA temperature and SILO humidity can settle
  it.
- **Daily water balance** — the per-cell PET field drops into TerraSim2's
  `pet` argument unchanged, since it is already a `(rows, cols)` ndarray. The TOPMODEL
  side of the comparison is written and its mass balance is asserted in test; what it
  does not yet have is sub-daily behaviour, infiltration-excess runoff, or any
  representation of the earthworks. That is what the event scheme adds.
- **The 2025 daily ET movie at 3 m, with wind** — reference ET for every day of 2025 on
  the 3 m grid with the aerodynamic term switched on, as a 365-frame mp4 with wind
  speed and direction alongside. Deferred from November rather than dropped: a farm
  300 m tall and four parts wide cannot be shown by a centroid, and one map cannot show
  the seasonal reversal. Every input is already in place — the Sx field, BARRA at
  20 minutes, SILO daily, and the animation pipeline from the solar and ET movies.

### Terrain
- **Eastern crest boundary** — the fitted line carries an 87 m rms residual
  because the ridge is sharp at both ends and broad in the middle. Deferred by
  decision: revisit alongside a close look at the TWI map, not as a standalone
  boundary fit.
- **Canopy height model** — deferred until it can be an *editable management
  layer* rather than a fixed 2018 snapshot. It would also supply the tree/grass
  mask for per-cell root depth (1 m under trees, 0.3 m under grass).
- **Change detection** — separate the shed excavation from post-construction
  sand movement; package the code as `pydemchange`.
- **Ground control points** for future drone flights. The 2018 LiDAR resolves
  gully *depth* but not *width*; a 1 m gully in a 3 m cell averages to about
  0.3 m apparent, so the drone at ~300 pts/m² is the right instrument.

### Design and management
- **Contour steps as management and hiking trails**, spreading water east into
  Granda's orchard area. No longer a sketch: nine levels are selected and scored, three
  of them priority (981, 1002, 1178.5 m), with 32 spillway crossings fixed 10 cm below
  their crests. What is still open is which of the secondary lines double as trails.
- ~~**Fraction of annual rain arriving in events under ~15 mm**~~ — **settled, and it
  went the other way.** Interception, not event size, is what decides the litter
  question: of 537 mm/yr, only **49% reaches the soil under a 3 mm forest canopy** and
  64% under 1 mm of grass. Justin's reframing — he has *less* usable rain than the
  gauge says, not more.
- **Management-layer switches**: litter (low-density-thin now, high-density-
  thick later) and soil structure (gypsum/lime to aggregate; overgrazing and
  tilling to destroy).

### People and admin
- Tell **Yasar** that TerraSim2 and DownscalingMoistureModel have no LICENSE
  file; three deliverables offered (`step_bucket_routed`, the per-cell PET field
  in `ModelInputs` form, and the TOPMODEL groundwater store) and awaiting his
  pick.
- Tell **John Burley** that the PaddockTS LICENSE is an HTML page.
- **Licence settled: MIT across all repos** (Nov 2026, agreed with Chris Bradley so the
  group's packages can share code in both directions). Two follow-ups: check **ANU IP
  policy**, since university employment usually vests IP in the institution; and note
  that `pylidarterrain` depends on **richdem, which is GPLv3** — an MIT package with a
  GPL runtime dependency is a known grey area, so either make richdem optional or
  replace it.
- **Lab-facing summary document**, and the farm-to-globe microclimate-to-
  macroclimate cartoons.

---

## Notes for whoever comes next, human or AI

Each of these cost real time to find.

**Forcing data**
- **BARRA timestamps are UTC.** Shift to AEST before any diurnal analysis or the
  afternoon wind maximum lands at dawn.
- **SILO's `vp_deficit` is not the FAO-56 VPD.** FAO uses
  *(es(Tmax)+es(Tmin))/2 − ea*, which averages 0.614 kPa here against SILO's
  published 0.836. Feed SILO's column straight into Penman-Monteith and ET0
  comes out 17% high (1219 against 1065 mm/yr).
- **SILO's `et_short_crop` assumes a fixed wind.** Solving for the wind that
  reproduces its 20-year mean gives u2 = 1.93 m/s, essentially the FAO-56
  default of 2. It cannot see a windy day.
- **SILO's grid point sits at 861 m** against a farm mean near 1040 m, so it
  runs warm and its ET high. Lapse-correct at 6.5 °C/km before driving anything
  farm-scale.
- **Never average directions** — average the components, and check
  `directional_constancy` before quoting a mean direction at all.
- **Do not calibrate a wind climatology on one year.** 2025 ranks 1st of 20 on
  both R² and annual amplitude. Fit the pool; use single years for spread.
- **Weibull k is scale-free.** Doubling every speed moves c and leaves k alone,
  so a low k is never an artefact of a low background.

**Rain, radar and design storms**
- **BARRA-C2 is 73% wetter than SILO here** — 930.5 mm/yr against 536.9 at the farm
  point. Use it for the *shape* of sub-daily rain and never for magnitude. The
  correction to SILO totals is ×0.577, and it is an average: the annual ratio runs
  1.14 to 2.29 across the twenty years.
- **SILO's day ends at 9am.** Align BARRA from 23:00 UTC with a two-day label shift and
  daily correlation is r = 0.73; align naively to UTC midnight and it collapses to 0.22.
- **A daily calibration factor does not transfer to a burst.** The radar's ×1.91 gauge
  factor was fitted on daily depths; applied to the convective hour of 5 Jan 2015 it
  gives 88 mm in an hour, above the 1-in-2000 IFD depth of 74.8. Carry that storm at
  raw Marshall-Palmer and say so.
- **For anything sub-daily, the source is IFD**, not reanalysis and not radar: it is
  built from tipping buckets, on a ~1.4 km grid fine enough that the farm's four parts
  fall in three cells. Only the Top farm cell is committed, in
  `terrasim-avonside/data/`.
- **An alternating-block storm is self-checking.** Built from the IFD curve it must
  reproduce the table depth at every duration — compare the 1-hour block sum against
  the published 1-hour depth before using the hyetograph for anything.

**Water and earthworks**
- **Stamping a fixed elevation on contour cells does nothing.** Mean lateral
  displacement 0.0 m. A one-cell flat strip is not a barrier, because steepest descent
  out of a flat cell is still downslope. Banks and cuts work by *difference from
  neighbours*, not by absolute level.
- **A dead-level crest is unbuildable on steep ground** — a median 1.25 m of fill on a
  53% slope, and 574 m³ short. The spec that works is a 1 m cut 0.30 m below *local*
  ground with the spoil 0.30 m above local ground: balanced by construction, holds
  under 60%.
- **Ridgelines are sub-catchment boundaries,** not an accumulation threshold on a
  negated DEM. The latter gives fragments; the former gives closed divides.
- **Dead-level contours are bidirectional** and a steady-state router cannot show it.
  Grade the model both ways and carry the pair.
- **Impose the design structure, never average it down.** The same earthwork offset 0,
  1 and 2 m from a 3 m grid keeps 0.93, 0.40 and 0.53 m of its 1.10 m relief. And the
  1 m surface exists to carry the design, not because the lidar resolves anything at
  1 m — **63% of its cells carry no ground return**.
- **A wetness index cannot answer a soil-water question.** The `a` in ln(a/tanβ) is
  *surface* contributing area, so intercepting runoff removes it from the cells below
  and the index reads a working intervention as drying. This is why the earthworks
  needed a water balance and not a before-and-after TWI map.

**Terrain code**
- **D8 codes here are row-major** `OFFSETS=[(-1,-1),(-1,0),(-1,1),(0,-1),(0,1),(1,-1),(1,0),(1,1)]`,
  not clockwise from north.
- **Affine transforms index cell corners; array interpolation indexes cell
  centres.** Subtract 0.5 or every profile is displaced half a cell.
- **Sx rays must start at the adjacent cell,** not at the step size. Starting at
  `step` changed the Avonside field by up to 21° on gully walls — far more than
  coarsening the step further out. Sx is dominated by the nearest terrain.
- **Terrain shading is not cloud.** Feeding a shaded cell's own low radiation
  into the longwave cloudiness factor treats a hillside as an overcast sky.
  Pass a spatially uniform clearness index instead.
- **richdem's epsilon depression fill needs float64.** In float32 the tiny
  gradient it adds across a flat lake is lost to rounding and every downstream
  trace stalls.
- **Write the common-sense test early.** A synthetic-signal test caught a
  coefficient-ordering bug in `harmonic_summary` that had silently swapped the
  annual and daily cycles, and two separate Sx sampling bugs. Neither was
  visible by eye in a finished figure.

**This sandbox**
- `ProcessPoolExecutor` fails on POSIX semaphores; use N shell-launched worker
  processes with `wait`. Threads are fine.
- netCDF4/HDF5 is not thread-safe over OPeNDAP.
- `nohup ... &` does not outlive a bash cell — use a background cell instead.
- Git pushes emit benign `failed to get/store: -50` keychain noise with exit 0.

---

## Numbers worth not re-deriving

| quantity | value |
|---|---|
| farm | 46.3 ha, 51,467 cells at 3 m, 887.9–1197.0 m AHD |
| rainfall, 2006–2025 | 537 mm/yr (range 320–784) |
| reference ET | 1043 mm/yr (SILO), 1065 computed — deficit ≈ 506 mm |
| ET by part | top farm 899, upper forest 653, northerly woodland 1018, lower forest flats 809 mm/yr |
| Sx by part, 500 m fetch | +5.2, +25.6, +10.5, +19.3° (same order) |
| wind | mean 10.56 km/h, max 70.2; 89% of steps >36 km/h from WNW–NW |
| wind's worth in ET | +15 mm/yr in the mean, −8% to +18% across wind deciles, 61% of demand in midwinter |
| Main Range | 2226 m, 41.5 km away on bearing 268° — subtends 1.6° |
| shelter | all of it comes from within 1 km; beyond 25 km contributes 1.4° |
| rain reaching soil | 49% under a 3 mm forest canopy, 64% under 1 mm grass |
| BARRA → SILO | ×0.577 on depth; BARRA is also ~1.5× too extreme on intensity |
| IFD 1-hour depth, Top farm | 14.6 mm at 1 EY, 23.7 at 1 in 5, 46.5 at 1 in 100 |
| the works | 5,792 m of swale in title, 1,738 m³ cut against 2,004 m³ fill, 0.28 ha new pond |
| swale sizing | 300 L per metre, empties in 5.0–7.4 h at Ksat 60.6 and 40.6 mm/h |
| swale catchment | median 34 m² per metre of line, p95 353 |
| 1 m design surface | 63% of cells carry no ground return |
