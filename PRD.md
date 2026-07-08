# bb_rocket — Product Requirements Document

**Product:** bb_rocket — a browser-based drone light show design bench
**Version:** 1.1 (red-teamed draft)
**Date:** 2026-07-07
**Status:** Awaiting stakeholder confirmation of assumptions (§4)

---

## 1. Overview & Vision

bb_rocket is a single-page browser dashboard for designing and rehearsing drone
light shows. The core loop: upload an image → the app converts it into a 3D
formation of N points, one per drone, each colored from the image → arrange
formations on a timeline with automatically generated, safety-checked
transitions → play the show back in a night-sky 3D viewport → monitor and
command a simulated fleet through a lightweight ground-control-station (GCS)
panel → export the show in an industry-consumable format.

**The gap this fills.** Every surveyed design tool in this market is desktop
software: Skybrush Studio and Vimdrones Designer are Blender add-ons, SPH
Drone Show Creator and USW DroneShowCreator are Windows applications, and
Verge Aero Design Studio is a standalone app coupled to Verge hardware. The
only browser presence in the entire space is Skybrush's share.skybrush.io —
which is playback-only. No product offers image-to-formation design, timeline
editing, safety validation, and a simulated GCS in a browser with zero install
and zero hardware coupling. bb_rocket is deliberately **the experimentation
bench, not the execution stack**: consequence-free iteration on show concepts
in minutes, with a vendor-neutral export so finished work is portable *into*
the professional tools rather than trapped.

**The experience it should deliver.** Opening the app should feel like sitting
down at a mission-design console: a dark, night-sky viewport where the fleet
reads as points of light, a timeline that makes the show's structure legible at
a glance, and telemetry that reads as credible to someone who has used
QGroundControl or Skybrush Live. Design actions give feedback in seconds, and
safety violations are impossible to miss.

**Success definition (north star).** A user can go from a fresh browser tab to
a validated, exportable 500-drone show — image formation, second formation,
collision-checked transition, simulated launch — in under 10 minutes of effort,
without reading a manual.

---

## 2. Target User & Context

**Primary user:** the project owner — a lead GNC systems engineer using the
tool as a personal experimentation bench for choreography concepts, trajectory
generation algorithms, and GCS interaction patterns. Expert in flight dynamics,
estimation, and mission operations; fluent in constraint-based validation;
expects correct kinematics and honest safety math.

**Secondary users:** engineers and hobbyists curious about drone shows, and
show designers who want to rough out a concept before committing to the
desktop tool chain. They should never need to know what a cost matrix is; the
defaults must produce good results unaided.

**Context of use:** desktop browser (1080p or wider), single session of
minutes to a few hours, no account, no network dependency after load. The tool
must be fully usable offline once served, and all data stays client-side.

---

## 3. Goals & Non-Goals

### Goals

- **G1 — Image to formation:** Convert an uploaded raster image into an exact-N
  point formation with per-drone color, meeting minimum-separation constraints,
  in ≤ 2 s.
- **G2 — Trajectory design:** Arrange formations on a timeline; generate
  optimal drone-to-slot assignments and kinematically feasible, synchronized
  transitions between them.
- **G3 — Safety validation:** Continuously validate proximity, velocity,
  acceleration, and altitude against configurable limits, with the industry's
  standard color conventions and one-click repairs.
- **G4 — Simulated GCS:** A credible light-GCS panel — fleet telemetry,
  preflight checks, commands, geofence, failure injection — operating on a
  deterministic virtual fleet.
- **G5 — Portability:** Export shows as Skybrush-compatible CSV so work feeds
  real pipelines; project save/load as a versioned JSON file.
- **G6 — Performance:** 500 drones at ≥ 55 fps playback on the reference
  machine; every heavy computation off the main thread.

### Non-Goals (v1)

- **NG1 — No real hardware control.** No MAVLink, no radio links, no real
  vehicles. The architecture keeps a seam (the fleet-sim worker's
  command/telemetry interface) where a bridge could later attach.
- **NG2 — No backend.** No server, no accounts, no cloud storage, no
  collaboration. Static hosting only.
- **NG3 — No monocular depth estimation.** "3D from an image" means planar
  placement plus luminance extrusion and parallax layers — not ML depth
  reconstruction (v2 candidate; would add a 50–100 MB model download).
- **NG4 — No continuous replanning.** No ORCA/RVO-style online collision
  avoidance. Collision-freedom comes from the CAPT precondition (§5, FR-3.4)
  plus sampled validation and one-click repairs.
- **NG5 — No vendor execution formats.** No .skyc compilation (LED bytecode is
  the long pole), no DSS/HighGreat/LiteBee/Verge formats. The document schema
  is kept .skyc-shaped so native export is a later serialization task.
- **NG6 — No music/audio sync in v1.** Cue markers exist; audio playback
  alignment is a v2 candidate.
- **NG7 — No mobile/touch support.** Desktop pointer + keyboard only.

---

## 4. Key Assumptions & Decisions

Assumptions the owner should confirm or override:

- **A1 — Pure client-side SPA.** No backend; deployable as static files.
- **A2 — Fleet scale.** Design target 500 drones; UI and algorithms budgeted
  for 500, rendering headroom to ~2,000.
- **A3 — Reference hardware.** Performance criteria are measured on the
  owner's development machine with a discrete or capable integrated GPU;
  CI never asserts frame rates (it runs software GL).
- **A4 — Export target.** Skybrush CSV ZIP (one CSV per drone) is the v1
  interchange, because it round-trips into Skybrush Studio and therefore into
  real .skyc pipelines.
- **A5 — Positioning model.** Default constraint presets assume GPS-class
  positioning (3 m separation); an RTK preset (2 m) is provided. Hard floor
  1.5 m. Each preset also carries its CAPT safety radius R (FR-3.4): 1.0 m
  GPS, 0.7 m RTK, so the collision-freedom guarantee stays available at the
  preset's own spacing.
- **A6 — English-only UI.** No i18n in v1.

Decisions already made (rationale in §7 and the research record):

- **D1 — Stack:** React 19 + TypeScript 5.9 + Vite 7; three.js r185 via
  @react-three/fiber 9.6 + drei; Zustand 5 + zundo (undo); Comlink workers;
  Zod 4 schemas; idb (autosave); d3-delaunay, lap-jv, culori for the math.
- **D2 — Coordinate frame:** Internal right-handed **Z-up local frame in
  meters** (ENU-style; X east/stage-right, Y north/downstage, Z up = AGL),
  origin at takeoff-grid center. Matches the .skyc show frame. Conversion to
  three.js Y-up happens **only** at the render boundary: show (x, y, z) →
  scene (x, z, −y). NED never appears (it is autopilot-side only). An optional
  geodetic anchor {lat, lon, amsl, orientation°} is stored for export parity.
- **D3 — Vocabulary:** **Show** (the whole timeline) → **Formation** (a named
  spatial arrangement; the thing on the timeline) → **Transition** (generated
  segment between formations) → **Trajectory** (one drone's time-parameterized
  path) → **Cue** (a time marker) → **Keyframe** (reserved for intra-formation
  color/position animation only). "Scene" is avoided.
- **D4 — Storyboard model, not free keyframing:** the show is an ordered
  sequence of formations with hold durations, joined by generated transitions
  (the Skybrush model). Per-drone hand animation is out of scope except spline
  hero paths (Phase 6).
- **D5 — Determinism is a requirement, not a preference.** All randomness
  flows through an injected seeded PRNG (`Math.random` banned in core logic);
  the fleet sim uses a fixed timestep and an injected clock (`Date.now` /
  `performance.now` banned in sim logic); trajectory pose is a pure function
  of (document, t).
- **D6 — Two-tier limits.** The **validation limits** default to values
  derived from the Skybrush Studio safety-check defaults (safety_check.py —
  pin the exact commit during Phase 1 and re-verify each number against it):
  minimum separation 3.0 m, max horizontal velocity 10 m/s, max ascent
  2 m/s, max descent 2 m/s, max acceleration 4 m/s², minimum navigation
  altitude 2.5 m. Deliberate bb_rocket deviations from that source: the
  altitude limit is restructured as a 120 m AGL ceiling (FAA 400 ft
  regulatory overlay) with a warning band up to Skybrush's 150 m default;
  max yaw rate 30°/s is stored for .skyc parity only and **not validated in
  v1** (trajectories are point-mass; FR-4.1 intentionally omits it). The
  **transition planner** designs below those limits by default — v_xy
  6 m/s, v_up 1.5 m/s, v_down 1.2 m/s, a 2.5 m/s² — so generated motion
  always validates clean against the **kinematic** limits (velocity,
  acceleration) and preserves wind margin (design speed ≤ platform limit −
  expected wind); mid-transition **proximity** is governed separately by
  FR-3.4 and may legitimately flag in the 2R-to-d_min band. All values
  user-editable per show; planner defaults must remain ≤ validation limits
  (enforced in UI).

---

## 5. Functional Requirements

Requirements are numbered FR-\<module\>.\<item\> for traceability. "Must"
items are v1 scope; "should" items are stretch within their phase.

### Module 1 — Show document & persistence

- **FR-1.1** The show document is a single JSON-serializable object:
  `{ schemaVersion: int, appVersion: semver, show: {...} }`, validated with
  Zod on load. Loading an invalid or corrupted file surfaces a readable error
  and never crashes or half-loads.
- **FR-1.2** The document schema is forward-compatible with .skyc: it includes
  `environment.type` (outdoor/indoor), `meta.segments` (takeoff/show/landing
  windows), `settings.validation` (same field names as .skyc: maxAltitude,
  maxVelocityXY, maxVelocityZ, maxVelocityZUp, minDistance), `settings.geofence`
  (polygons + action enum: report/land/RTL, serialized to the .skyc tokens
  `report`/`land`/`return` on export; exact spelling re-verified against the
  show-format schema during Phase 1), and `settings.cues` (name + time).
- **FR-1.3** Save via File System Access API where available (Chromium), with
  anchor-download fallback (Firefox/Safari). Load via file picker and
  drag-drop. Source image embedded as a data URL (source capped at 4096 px).
- **FR-1.4** Migrations are forward-only chained functions
  (`migrate_v1_v2`, ...); old files are never mutated in place.
- **FR-1.5** Undo/redo on the document store: ≥ 100 entries, rapid drags
  coalesced into one entry. Session state (playhead, selection, camera) is
  never undoable and never serialized into the project file.
- **FR-1.6** Autosave (Phase 6): IndexedDB ring buffer, last 10 snapshots,
  debounced 2–5 s after the last mutation, "Recover unsaved work?" prompt on
  boot.
- **FR-1.7** Site volume: `settings.site` — an axis-aligned show volume
  {width, depth, ceiling} in the show frame, default 200 × 150 × 120 m,
  editable in the inspector and rendered as an optional wireframe in the
  viewport. Referenced by FR-2.5 (frame auto-grow and altitude placement)
  and used as the default altitude cap in FR-5.7.

### Module 2 — Image → formation pipeline

- **FR-2.1** Accept PNG/JPEG/WebP via drag-drop or picker. Decode with
  `createImageBitmap`, transfer to a Web Worker, downscale on an
  OffscreenCanvas to ≤ 512 px long edge. The main thread performs zero pixel
  work.
- **FR-2.2** Sampling algorithm: weighted Voronoi stippling (Secord 2002) —
  exactly N points, initialized by rejection sampling on the density map, then
  50–80 weighted-Lloyd iterations on d3-delaunay. Density
  ρ = L^γ + λ·|∇L| with L = Rec.709 luminance, γ ∈ [1.5, 2.0], Sobel gradient
  weight λ ≈ 0.5. An **invert toggle** flips the density (drones are lights on
  a dark sky; dark-on-light source images need inversion). N is a slider
  50–500, default 300.
- **FR-2.3** Budget: ≤ 2.0 s from file drop to rendered formation at N = 500
  from a 1080p source; intermediate Lloyd iterations stream back for a live
  "settling" preview; a progress indicator updates at least every 200 ms.
- **FR-2.4** With a fixed seed, the pipeline is bit-deterministic: same image
  + same parameters + same seed → identical point positions and colors.
- **FR-2.5** Scaling to show space: user chooses formation frame width/height
  in meters (default 90 × 60 m) and altitude placement within the site volume
  (FR-1.7). After scaling, the minimum pairwise distance (taken from the
  Delaunay edge set) is compared to d_min: auto-grow the frame if it still
  fits the site volume, else run spatial-hash constraint-projection repair
  (≤ 10 iterations).
  The **achieved minimum spacing is always displayed** after every generate.
- **FR-2.6** Color assignment: per-Voronoi-cell average computed in linear
  RGB (sRGB→linear before averaging, back after), then k-means quantization
  (k ≤ 16) in Oklab to an LED palette. Post-rules: brightness floor (HSV
  V ≥ 0.3) or explicit "dark drone" marking; near-neutrals (Oklab chroma
  < 0.03) snap to white. Each drone stores a **palette index**, not raw RGB,
  so editing a palette entry re-themes every member drone.
- **FR-2.7** Depth options: planar (default); luminance extrusion slider
  z_i = k·(L_i − 0.5), k ∈ [0, 15] m, where **L_i is the point's
  Voronoi-cell mean luminance** (the same cell average FR-2.6 uses for
  color — pinned so tests can recompute it independently); parallax layering
  into 2–4 luminance bands offset 5–15 m in depth. Any depth operation triggers a 3D
  min-distance recheck and reports the result.
- **FR-2.8** Point editing: select, drag (with live min-distance readout),
  delete, and add points within a formation; edits re-validate separation
  live. (Brush/eraser region tools are Phase 6.)
- **FR-2.9** Procedural formations: takeoff grid generator (default 8 × 8,
  3 m spacing, extendable to fleet size) — required for show start/end; simple
  primitives (grid, circle, line, star) as formation sources without an
  image.

### Module 3 — Storyboard, transitions & playback

- **FR-3.1** The timeline shows the storyboard: ordered formation blocks with
  hold durations, transition segments between them, and the playhead
  (violation markers land in Phase 4; cue markers land in Phase 6). Blocks can
  be reordered by drag; hold and transition durations are editable with 0.1 s
  snapping.
- **FR-3.2** Drone-to-slot assignment between consecutive formations:
  minimize **total squared Euclidean distance** via the Jonker-Volgenant
  solver (lap-jv) in a Web Worker. 500 × 500 solves must complete ≤ 500 ms.
- **FR-3.3** Transition motion: all drones follow straight lines under a
  **single fleet-common normalized progress function β(t)** — drone i's
  position is x_i(t) = s_i + β(t)·(g_i − s_i), with β(0) = 0, β(T) = 1 and
  β a trapezoidal profile. (A common β is required by the CAPT proof,
  FR-3.4; per-drone profiles stretched to a common duration would void it.)
  Limits aggregate as follows: each drone's effective speed limit along its
  line is v_eff,i = min over axes with a nonzero component of
  (v_limit,axis · D_i / D_i,axis) — horizontal v_xy·D_i/D_i,xy, climb
  v_up·D_i/D_i,z when Δz > 0, descent v_down·D_i/|D_i,z| when Δz < 0 (for
  straight-line motion, |acceleration| = |s̈|, so the acceleration limit
  needs no axis scaling). The normalized limits are
  β̇_max = min_i(v_eff,i/D_i) and β̈_max = a_max/max_i(D_i); the minimum
  feasible duration is T_min = 1/β̇_max + β̇_max/β̈_max when
  1 ≥ β̇_max²/β̈_max, else 2/√β̈_max. (Note: the naive per-axis
  T_min = D/v + v/a maximized over axes **underestimates** the coupled
  minimum for diagonal moves — e.g. D_xy = D_z = 10 m at planner defaults
  gives 7.27 s per-axis but 7.52 s coupled — which is why the effective-
  limit form is normative.) The transition duration defaults to T_min
  rounded up to 0.1 s; longer user-set durations stretch β (reduced peak
  rate, common progress preserved). Durations below T_min are clamped with
  an explanatory message showing the computed T_min.
- **FR-3.4** Collision-freedom by construction (CAPT, Turpin/Michael/Kumar
  2014): when the assignment minimizes total squared distance, all drones
  follow straight lines under the fleet-common progress function β(t)
  (FR-3.3 — the theorem's proof requires common time-scaling), and every
  start/goal pairwise separation ≥ 2√2·R, no two drones come within 2R
  mid-transition. **R is a per-show safety radius stored with the
  positioning preset**: 1.0 m for GPS (2√2·R = 2.83 m ≤ 3.0 m d_min) and
  0.7 m for RTK (2√2·R = 1.98 m ≤ 2.0 m d_min), user-editable under the
  enforced constraint 2√2·R ≤ d_min. The guaranteed
  clearance scales as s_min/√2 (s_min = minimum endpoint separation across
  both formations) — a **collision-avoidance bound, not a d_min compliance
  bound**: a guaranteed transition may still legitimately draw proximity
  warnings in the band between 2R and d_min, and the validator must report
  them. The app verifies the endpoint condition per transition and shows the
  guarantee status with the active R and computed clearance bound; when the
  precondition is broken (hand edits, splines, staggered departures/arrivals
  per FR-3.5, via-point repairs per FR-4.6), the transition's status flips
  to "sampled-validation only" and the sampled validator (Module 4) is the
  authority.
- **FR-3.5** Staggered departures/arrivals: optional per-transition wave
  delays (0.5–1.0 s per wave, grouped by cluster or row) as both a design
  choice and a repair action. Applying a stagger breaks the common-β premise
  and therefore immediately flips the transition's CAPT status to
  "sampled-validation only" (FR-3.4) and triggers an incremental validation
  sweep.
- **FR-3.6** Playback: master clock t = t₀ + (performance.now() − wallStart) ×
  rate, recomputed each rAF (never accumulated). Pose is a **pure function**
  of (document, t) — scrubbing and playback share one code path. Play, pause,
  scrub, playback rates 0.25×–4×, loop. Position evaluation is closed-form
  per drone per frame and writes directly into typed-array GPU buffers.
- **FR-3.7** LED color over time: each formation holds its palette colors
  during hold; colors crossfade linearly in Oklab over the transition (v1
  rule; per-formation color keyframes are v2).
- **FR-3.8** Show structure bookends, generated automatically as the first
  and last storyboard entries, each a **two-segment profile** so no drone
  translates horizontally below the minimum navigation altitude (D6/FR-4.1):
  takeoff climbs vertically from the grid slot (1.5 m/s default, staggered
  by altitude layers) to a staging altitude ≥ the minimum navigation
  altitude before any horizontal translation toward the first formation
  slot; landing reverses this — translate at staging altitude to above the
  grid slot, then descend vertically (1.0 m/s default).

### Module 4 — Safety validation

- **FR-4.1** Validation limits (per-show, editable, defaults per D6):
  minimum separation, max horizontal velocity, max ascent, max descent, max
  acceleration, minimum navigation altitude (no horizontal translation below
  it), altitude ceiling + warning band.
- **FR-4.2** A background Worker samples all trajectories at 0.1 s over the
  show, inserts positions into a uniform spatial hash (cell = d_min), and
  checks: pairwise proximity, per-axis velocity, acceleration, altitude
  bounds, and minimum navigation altitude. Comparisons are strict: proximity
  flags d < d_min; velocity and acceleration flag values > their limits. Full-sweep budget: ≤ 5 s for 500
  drones × 10 min; incremental re-validation of an edited transition ≤ 1 s.
- **FR-4.3** Violations render with the Skybrush color code (industry
  convention): **red** drones + red line joining the closest offending pair
  (proximity), **yellow** (altitude), **blue** (velocity), **magenta**
  (acceleration), plus a text overlay listing current-frame violations in the
  viewport. During playback only the worst pair is flagged per frame (cheap
  check); the full sweep runs asynchronously.
- **FR-4.4** The timeline displays violation markers at the offending times;
  clicking one moves the playhead there and selects the drones involved.
- **FR-4.5** Analysis charts: nearest-neighbor distance, velocity, and
  altitude vs time, each drawing its configured threshold as a reference
  line. Charts follow the playhead.
- **FR-4.6** One-click repairs on a flagged transition: (a) staggered
  departure waves; (b) transit altitude layering with **band pitch ≥ the
  configured minimum separation** (default 3 m bands, e.g. 0/±3 m — a 2 m
  pitch cannot restore 3 m separation on its own), applied via a
  mid-trajectory via-point; band assignments must keep every drone above
  the minimum navigation altitude and within v_up/v_down given the
  transition duration (the repair extends the duration if required). Both
  repairs leave formation endpoints unchanged, are single-step undoable,
  flip the transition's CAPT status to "sampled-validation only" (FR-3.4),
  and trigger automatic re-validation.
- **FR-4.7** Energy budget check (design-time): using the drain model
  (FR-4.8), estimate worst-drone state of charge at landing; the show fails
  the check if any drone lands below the 25 % reserve. This is a
  differentiator — no surveyed design tool models energy.
- **FR-4.8** Battery drain model (single source of truth, shared with the
  fleet sim): SOC drains at a hover rate calibrated to an 18-minute-hover
  platform (~5.5 %/min), scaled by maneuver factor (1 + 0.4·(v/v_max)²),
  plus a fixed 1–2 % arming/takeoff cost; 25 % landing reserve. Phase 4
  implements and owns this model; Phase 5 integrates it — the two phases
  must not ship divergent copies.

### Module 5 — Simulated GCS

- **FR-5.1** The virtual fleet runs in a dedicated Worker at a fixed timestep
  (20–50 Hz accumulator), deterministic under a seed, publishing telemetry
  snapshots to the UI at 2 Hz (10 Hz "live" toggle). Virtual drones track
  their commanded trajectory with a small configurable tracking-error model.
- **FR-5.2** Per-drone state machine: IDLE → ARMED → TAKEOFF → SHOW ↔ HOLD →
  RTL → LANDING → LANDED, with ERROR reachable from any state. Commands apply
  to selection or fleet; illegal commands are rejected with a reason, never
  silently. The **authoritative legality matrix** (the oracle for the Phase 5
  state-machine test; owner may amend before Phase 5 starts):

  | Command | Legal from | Effect |
  |---|---|---|
  | arm | IDLE | → ARMED |
  | disarm | ARMED, LANDED | → IDLE |
  | takeoff | ARMED | → TAKEOFF |
  | start show (scheduled countdown) | ARMED | fleet sequences TAKEOFF → SHOW per schedule |
  | hold | TAKEOFF, SHOW | → HOLD |
  | resume | HOLD | → SHOW |
  | RTL | TAKEOFF, SHOW, HOLD | → RTL |
  | land | TAKEOFF, SHOW, HOLD, RTL | → LANDING |
  | kill (motor stop) | any | → ERROR |
  | flash lights (identify) | any | no state change |
- **FR-5.3** Fleet health strip (always visible in GCS view): drone counts by
  state, min/mean battery %, worst GPS fix, show clock (T−/T+), and
  drones-on-trajectory count.
- **FR-5.4** UAV table: virtualized (500 rows smooth), sortable columns —
  sID, state, mode, battery % + simulated voltage, **position error**
  |actual − commanded| in m (yellow > 1 m, red > 3 m), altitude AGL, speed,
  GPS fix (RTK+ / RTK / 3D / 2D / None, with injectable degradation),
  current LED color swatch. Clicking a row selects the drone in 3D and opens a
  QGroundControl-style instrument readout (relative altitude, horizontal/
  vertical speed, flight time, distance-to-origin, heading).
- **FR-5.5** Automated preflight page: named pass/fail rows — show data
  loaded, origin/heading set, geofence computed, every drone on its takeoff
  slot within 0.5 m, all batteries ≥ 95 %, GPS fix ≥ 3D on all drones, clock
  sync OK — plus a short manual checklist. "Start show" is blocked until all
  automated checks pass; an explicit override is available and logged.
- **FR-5.6** The fleet sim integrates the FR-4.8 drain model in real time
  (same implementation, not a copy) and adds SOC→voltage via a two-segment
  LiPo curve (4.2 → 3.7 → 3.3 V/cell) and failsafes: RTL at 25 %, force-land
  at 15 %.
- **FR-5.7** Geofence: auto-computed convex hull of all trajectories plus a
  configurable horizontal margin (default 10 m) and altitude cap (default =
  site ceiling, FR-1.7), rendered in the 3D viewport; breach action selector mirrors the .skyc enum (report /
  land / RTL). Breaches trigger the selected action on the offending drone.
- **FR-5.8** Failure injection panel: wind gust (vector + duration), single
  drone dropout, battery cell sag, GPS degradation (fix downgrade + error
  inflation). Each produces observable telemetry consequences and appropriate
  state transitions — this is what makes the simulated GCS a rehearsal tool
  rather than decoration.

### Module 6 — Export

- **FR-6.1** Skybrush CSV export: a ZIP containing one CSV per drone
  (filename = drone name), header exactly
  `Time [msec],x [m],y [m],z [m],Red,Green,Blue`, integer milliseconds,
  meters in the Z-up show frame, RGB 0–255, sampled at 4 Hz (configurable
  1–10 Hz). Baking runs in a Worker with progress.
- **FR-6.2** Exported positions must match `pose(document, t)` at every
  sample time within 1 mm. Linear interpolation between exported samples
  must stay within 0.05 m of the true trajectory (bounded by a·(Δt/2)²/2) —
  a bound that is only satisfiable when a_show·(Δt/2)²/2 ≤ 0.05 m (≥ ~3.2 Hz
  at the 4 m/s² validation limit), so it applies at export rates ≥ 4 Hz. The
  export dialog computes the minimum compliant rate and floors the rate
  selector there by default; if the user overrides to a lower rate, the
  dialog displays the computed worst-case interpolation error and the
  validation report records it (DX-10).
- **FR-6.3** Re-import of a bb_rocket CSV ZIP reconstructs the show as a
  sampled-trajectory document (verification path for round-trip testing and
  a migration path for external CSVs), using the sanctioned
  sampled-trajectory representation defined in AR-2/AR-3: per-drone typed
  (t, x, y, z, rgb) samples with linear interpolation in `pose()`; such
  shows are read-only with respect to transition generation.
- **FR-6.4** Validation report: exportable summary (JSON + printable view) of
  the constraint set, violation list, energy budget, and show metadata.

---

## 6. Design & Experience Requirements

- **DX-1 — Layout:** three-pane workspace — dominant 3D viewport; bottom
  timeline/storyboard strip; right-side context inspector (selected
  formation/transition/drone). The GCS is a fourth dockable pane (toggle
  between Design and GCS emphasis), not a separate page. Panel visibility
  states persist locally.
- **DX-2 — Theme:** dark theme only in v1 — the genre norm (every GCS and
  show tool is dark) and the content is literally lights against a night
  sky. Viewport offers night (default) and dusk background presets plus a
  ground grid with 10 m spacing and axis triad labeled X/Y/Z (show frame,
  meters).
- **DX-3 — The fleet reads as lights:** drones render as soft-glow points
  (additive blending, distance-attenuated size) with bloom on by default and
  a performance mode (shader-glow fallback, half-res bloom toggle).
  Selection uses a distinct ring/halo, never a color change that could be
  confused with LED color.
- **DX-4 — Direct manipulation:** click-select drones in 3D (click row in
  UAV table mirrors selection); marquee select; camera = orbit/pan/zoom with
  preset views (front-of-house, top, chase) and FPS-style fly navigation.
  Ghost/onion-skin rendering of previous/next formations at 20–30 % opacity
  during timeline editing (no incumbent has this; it directly serves
  transition design).
- **DX-5 — Feedback within a beat:** every design action reflects in the
  viewport in < 100 ms or shows determinate progress (image pipeline,
  assignment solve, validation sweep). Long tasks never freeze the UI; the
  main thread must not exceed 50 ms tasks during normal editing.
- **DX-6 — Violations are unmissable:** the Skybrush color code (FR-4.3), a
  persistent warning count chip in the header whenever the last sweep found
  violations, and timeline markers. A show with standing violations shows a
  "NOT VALIDATED" badge next to the export button (export remains allowed —
  this is an experimentation bench — but the report records it).
- **DX-7 — Credible instrumentation tone:** GCS labels and units follow
  QGroundControl/Skybrush Live conventions (AGL, m/s, %/V, fix type, T−
  clock). No toy skeuomorphism; flat, data-forward panels.
- **DX-8 — Empty states teach:** a fresh session offers "drop an image" and
  a one-click demo show (bundled sample image → 500-drone show) so the full
  loop is demonstrable in one action.
- **DX-9 — Keyboard:** space = play/pause, ←/→ = frame step, shift+←/→ =
  1 s step, home/end, delete, ctrl+Z/Y, F = frame selection. Shortcuts are
  discoverable via a ? overlay.
- **DX-10 — Numbers are honest:** achieved min spacing, T_min clamps, energy
  margins, and position errors are always shown as measured values, never
  rounded into false compliance (e.g. 2.96 m displays as 2.96 m, red, not
  "≈3 m").

---

## 7. Architecture & Tech Stack

### 7.1 Stack (pinned)

| Layer | Choice | Rationale |
|---|---|---|
| Language/build | TypeScript 5.9, Vite 7, Node ≥ 20.19 | Pin Vite 7 (Vite 8/Rolldown too new); SPA only, no SSR framework |
| UI | React 19 | r3f/drei/zustand ecosystem; 60 fps path never touches React |
| 3D | three.js 0.185 (WebGLRenderer; WebGPU behind a flag) + @react-three/fiber 9.6 + drei 10.7 + @react-three/postprocessing | Babylon is bundle/architecture overkill; drei's controls/gizmos save weeks |
| State | Zustand 5 + zundo (temporal) + immer | Transient subscriptions are load-bearing for 60 fps; RTK's selector re-renders are not |
| Workers | Comlink 4, transferable ArrayBuffers/ImageBitmaps | **No SharedArrayBuffer** — avoids COOP/COEP headers, keeps static hosting trivial |
| Math | d3-delaunay 6 (stippling), lap-jv (assignment), culori (Oklab) | All MIT, browser-native, no WASM required |
| Persistence | Zod 4 (schema), idb 8 (autosave), fflate (export ZIPs) | |
| Testing | Vitest 4.1 + fast-check 4, Playwright 1.5x | Property tests over seeded pure math; E2E asserts numeric hooks, not pixels |

### 7.2 Component & data-flow map

```mermaid
graph TD
  subgraph Main thread
    UI[React panels: inspector, GCS, toolbar]
    TL[Timeline canvas 2D]
    R3F[three.js viewport: Points + shader, bloom, gizmos]
    DOC[DocumentStore: Zustand + zundo, undoable]
    SES[SessionStore: playhead, selection, camera]
    POSE[pose document,t — pure closed-form eval]
    CACHE[Derived buffers: Float32Arrays keyed by doc revision]
  end
  subgraph Workers
    W1[Image worker: decode, downscale, stipple, colors]
    W2[Solver worker: LAPJV assignment]
    W3[Validator worker: 0.1s sweep, spatial hash]
    W4[Fleet sim worker: fixed-dt, battery, failures]
    W5[Export worker: CSV bake, ZIP]
  end
  IMG[Image file] --> W1 --> DOC
  DOC --> W2 --> DOC
  DOC --> W3 --> UI
  DOC --> POSE --> R3F
  SES --> POSE
  DOC --> W4 --> UI
  UI -->|commands| W4
  DOC --> W5 --> OUT[CSV ZIP / report]
  DOC <--> FILE[Project JSON file / IndexedDB autosave]
```

### 7.3 Architectural rules (binding on all phases)

- **AR-1** Per-frame data never flows through React state. Playback updates
  go useFrame → refs → typed arrays; panels sync via Zustand transient
  subscriptions. Zero React commits during steady-state playback.
- **AR-2** The document stores **sparse structure** (formations, assignments,
  profile parameters), never baked samples. Full-show baking as primary
  representation is forbidden (500 drones × 30 min × 30 Hz ≈ 324 MB); baking
  happens only in the export worker and an optional 60 s scrub cache.
  **Sanctioned exception:** a show created by CSV re-import (FR-6.3) may
  contain per-drone sampledTrajectory elements — typed (t, x, y, z, rgb)
  arrays with linear interpolation — because the import itself bounds their
  size (~15–25 MB at 500 drones × 10 min × 4 Hz); such shows are read-only
  with respect to transition generation.
- **AR-3** `pose(document, t)` is pure and total on t ∈ [0, duration]
  (clamped outside); it is the single source of truth for playback,
  scrubbing, validation sampling, GCS commanded positions, and export. For
  sampledTrajectory shows (AR-2 exception), `pose()` interpolates linearly
  between samples.
- **AR-4** All heavy computation (> 10 ms) runs in Workers; results return as
  transferables. Main thread owns only render, pose eval, and UI.
- **AR-5** Determinism: seeded PRNG injected everywhere randomness is needed;
  fixed-dt sim with injected clock; golden-vector tests assert at 1e-9
  relative tolerance (JS transcendentals are implementation-defined; bit-exact
  is required only where math is restricted to +,−,×,÷,√).
- **AR-6** Frame budget at 60 fps: render ≤ 6 ms (including bloom), pose eval
  ≤ 2 ms, timeline canvas ≤ 1 ms, telemetry ingest ≤ 1 ms amortized, ≥ 5 ms
  headroom.
- **AR-7** Test hooks: the app exposes `window.__bb` with `getState()`,
  `getDronePositions(t)` (pure evaluation), `getRenderedPositions()` (a copy
  of the live GPU-bound Float32 position array — observes the actual render
  path), `getFrameTimestamps()` (recent rAF timestamps for independent fps
  measurement), `getValidationSummary()`, and `setSeed(n)` in dev/test
  builds so Playwright asserts numbers, not pixels.
- **AR-8** The GCS command/telemetry boundary is a typed interface owned by
  the fleet-sim worker — the future seam for a real MAVLink/WebSocket bridge
  (NG1) — and no UI code may bypass it to mutate fleet state.

---

## 8. Phased Roadmap

Phases are independently shippable; each ends with a working, demonstrable
app. Exit criteria are written to be checked by a red-team without access to
the author. "Reference machine" = the owner's dev machine (A3); fps criteria
are measured there, never in CI.

---

### Phase 1 — Foundation: shell, document, viewport, persistence

**Objective:** a running app with the three-pane shell, the show document
model, a performant night-sky viewport rendering a procedural fleet, and
save/load/undo — the skeleton every later phase hangs on.

**Deliverables:** Vite/React/TS scaffold with lint/format/test toolchain;
document + session stores with zundo; Zod schema v1 (D6 defaults embedded,
.skyc-shaped per FR-1.2, including `settings.site` per FR-1.7); Z-up↔Y-up render mapping; THREE.Points fleet
renderer with glow shader + bloom + performance toggle; orbit/pan/zoom +
preset cameras; ground grid + axis triad; takeoff-grid and primitive
formation generators (FR-2.9); project save/load (FR-1.1, FR-1.3);
`window.__bb` test hooks; Vitest + Playwright harnesses green in CI.

**Exit / Acceptance Criteria:**

1. `npm run build`, `npm run test` (Vitest), and `npm run e2e` (Playwright,
   headless Chromium) all pass from a clean clone with no manual steps beyond
   `npm install`.
2. A procedurally generated 500-drone takeoff grid renders. The E2E computes
   fps independently from raw rAF timestamp deltas (`getFrameTimestamps()`)
   over a 10 s continuous camera orbit on the reference machine: it must be
   ≥ 55 fps **and** agree with the in-app fps meter within 2 fps
   (cross-validating the meter). Before the orbit, the test performs one
   document mutation and asserts `commitCount` increments by ≥ 1 (proving
   the counter is live), then asserts it increases by 0 during the orbit.
3. Frame-mapping property test: for 1,000 seeded random show-frame vectors,
   show→scene→show round-trip error < 1e-12 m per component, and a known
   vector (1, 2, 3) maps to scene (1, 3, −2) exactly.
4. Save→load round-trip through the bytes: the E2E snapshots
   `getState().document`, captures the saved file's actual bytes
   (intercepting the download / File System Access write), **hard-reloads
   the page** so all stores are fresh, loads the captured bytes through the
   normal file-load path, and asserts `getState().document` deep-equals the
   pre-reload snapshot. (A no-op load path must fail this test.) The
   document contains ≥ 2 formations and edited validation limits.
5. Loading each of three provided corrupt fixtures (truncated JSON, wrong
   schemaVersion with no migration path, valid JSON failing Zod) shows a
   readable error toast and leaves the current document untouched.
6. Undo/redo: a scripted sequence of 20 document mutations followed by 20
   undos restores the exact initial document (deep-equal), and 20 redos
   restore the exact final document; a scripted 50-step drag coalesces to a
   single undo entry.
7. All numeric core code paths pass a static check (lint rule or grep gate in
   CI) proving no direct use of `Math.random`, `Date.now`, or
   `performance.now` outside the sanctioned clock/PRNG modules.

---

### Phase 2 — Image → formation

**Objective:** the signature flow — drop an image, get a colored, separation-
compliant drone formation in seconds.

**Deliverables:** image worker pipeline (FR-2.1–FR-2.4); scaling + d_min
enforcement with achieved-spacing readout (FR-2.5); Oklab palette color
assignment with palette re-theming (FR-2.6); depth options (FR-2.7); point
editing (FR-2.8); formation inspector panel; bundled demo image + one-click
demo (DX-8, formation-only form at this phase; Phase 3 upgrades it to the
full demo show).

**Exit / Acceptance Criteria:**

1. Dropping the bundled 1920×1080 test image at N = 500 produces a rendered
   formation of **exactly 500 points** in ≤ 2.0 s on the reference machine,
   and a PerformanceObserver long-task probe records no main-thread task
   > 50 ms during the run.
2. Determinism: two runs with identical image/parameters/seed produce
   bit-identical position arrays and identical palette assignments (asserted
   via test hook array comparison).
3. For each of three bundled reference images (high-contrast logo, portrait,
   smooth gradient), the achieved minimum pairwise separation after generation
   is ≥ the configured d_min (default 3.0 m), and the UI readout equals the
   true minimum computed independently by the test (brute-force O(n²) check)
   within 0.01 m.
4. The palette contains ≤ 16 entries; every drone's color equals one palette
   entry; editing one palette entry changes exactly the member drones of that
   entry (asserted by counting affected indices).
5. The invert toggle demonstrably flips sampling: on a bundled black-glyph-on-
   white image, ≥ 90 % of sampled points lie on glyph pixels only when invert
   is on (point-in-mask test).
6. Setting luminance extrusion k = 10 m on the portrait image sets each
   point's Z to k·(L_i − 0.5) within 1e-6 m, where L_i (the Voronoi-cell
   mean luminance pinned in FR-2.7) is recomputed independently by the
   test; the 3D min-distance recheck runs and its reported 3D minimum
   matches an independent brute-force check within 0.01 m.
7. Dragging a point to within d_min of a neighbor shows the live violation
   readout and the affected pair; releasing preserves the violating
   coordinates in the document — the test reads the stored positions via
   `window.__bb.getState()` and confirms the offending pair's distance is
   still < d_min (no snap-back or silent repair; Phase 4 exit 1 separately
   proves the validator flags such states).
8. E2E: the one-click demo builds a 500-drone formation from the bundled
   image with zero further input.

---

### Phase 3 — Storyboard, transitions & playback

**Objective:** multiple formations on a timeline with optimal assignments,
feasible synchronized transitions, and scrub-anywhere playback.

**Deliverables:** custom canvas timeline (FR-3.1); LAPJV assignment worker
(FR-3.2); common-β trapezoidal progress profile + duration logic (FR-3.3);
CAPT precondition
check (FR-3.4); stagger option (FR-3.5); playback clock + pure pose
(FR-3.6); Oklab color crossfades (FR-3.7); takeoff/landing bookends
(FR-3.8); the one-click demo upgraded to the full **demo show** — the
3-formation storyboard (demo image → star → grid, 500 drones) exercised by
exit 8, with formation spacing meeting the Phase 4 exit-2 clearance
standard (all transition endpoint separations ≥ 4.25 m) so its violation
list is empty by construction; this artifact is "the demo show" referenced
by Phase 6 exits 1 and 8.

**Exit / Acceptance Criteria:**

1. Assignment optimality: on 50 seeded random 8×8 instances, the lap-jv
   result's total squared cost equals brute-force optimal (property test);
   on n = 500 the solve completes ≤ 500 ms in the worker and the result is a
   valid bijection (each slot exactly one drone).
2. Kinematic compliance: for 100 seeded random transitions — the generator
   must include diagonal moves with nonzero horizontal **and** vertical
   components — sampling every drone at 100 Hz shows horizontal speed ≤
   planner v_xy, ascent ≤ v_up, descent ≤ v_down, and |a| ≤ planner a
   (tolerance 1e-6), for both minimum-duration and stretched-duration cases.
3. Duration math: unit tests confirm the FR-3.3 effective-limit formulas —
   v_eff,i from direction-scaled axis limits, β̇_max = min_i(v_eff,i/D_i),
   β̈_max = a_max/max_i(D_i), T_min = 1/β̇_max + β̇_max/β̈_max (or 2/√β̈_max
   in the triangular case) — including the diagonal counterexample from
   FR-3.3 (D_xy = D_z = 10 m at planner defaults → T_min ≈ 7.52 s, where the
   rejected per-axis shortcut gives 7.27 s and would overspeed v_up by
   ~4.5 %). The transition default equals T_min rounded up to 0.1 s; the UI
   clamps a user-entered duration below T_min and displays the computed
   T_min as the reason.
4. Synchronization: in any generated transition, every drone's departure and
   arrival times match the transition boundaries within one 0.1 s sample.
5. CAPT status: on the GPS preset (R = 1.0 m), a transition between two
   d_min = 3 m compliant formations shows "guaranteed collision-free" with
   the active R displayed; moving one formation's points so any endpoint
   pair < 2.83 m flips the status and routes authority to the sampled
   validator; applying a stagger (FR-3.5) also flips it (state assertions
   via test hook).
6. Pure pose: property test — for 1,000 seeded random (document, t) pairs,
   two evaluations return identical results and never NaN/Infinity; t < 0 and
   t > duration clamp to the boundary poses.
7. Scrub–playback equivalence through the render path: E2E — play from 0 and
   pause when the master clock reaches t_p ≥ 37.0 s; assert
   `getRenderedPositions()` equals `getDronePositions(t_p)` within 1e-4 m
   per component (Float32 GPU-buffer quantization). Then reload to a cold
   state, scrub directly to t_p, and assert `getRenderedPositions()` matches
   the same array within the same tolerance.
8. A 3-formation, 500-drone show (demo image → star → grid) plays end-to-end
   at ≥ 55 fps on the reference machine with zero React commits during
   playback, measured with the Phase 1 exit-2 instrumentation (fps from rAF
   timestamps cross-validated against the meter; commit counter proven live
   by a positive control first).
9. Color crossfade: at transition midpoint, each drone's rendered color
   equals the Oklab midpoint of its endpoint colors within 1/255 per channel.

---

### Phase 4 — Safety validation suite

**Objective:** the show is continuously and visibly checked against the
constraint set, violations are precise and actionable, and repairs work.

**Deliverables:** validator worker (FR-4.1–FR-4.2); viewport color code +
overlay (FR-4.3); timeline markers + click-to-jump (FR-4.4); analysis charts
(FR-4.5); one-click repairs (FR-4.6); energy budget check and drain model
(FR-4.7, FR-4.8 — Phase 4 owns the model; Phase 5 integrates it).

**Exit / Acceptance Criteria:**

1. Seeded scenario tests: (a) two drones on crossing straight lines with
   closest approach 1.4 m at t = 12.3 s → the validator reports exactly that
   pair, distance within 0.05 m, time within 0.1 s; (b) a drone commanded at
   12 m/s horizontal → velocity flag at the correct samples; (c) an 8 m/s²
   segment → acceleration flag; (d) a trajectory dipping to 1.8 m AGL while
   translating → minimum-navigation-altitude flag. No other flags fire in
   each scenario.
2. Clean-show soundness: a bundled 3-formation 500-drone fixture —
   constructed so that for every transition (including the takeoff and
   landing bookends) both endpoint sets have all pairwise separations
   ≥ 4.25 m (= 2√2·R with R = 1.5 m, so CAPT guarantees ≥ 3.0 m
   mid-transition clearance; the fixture's takeoff/landing grid spacing must
   itself be ≥ 4.25 m) — produces **zero** violations of any type on a full
   sweep, and the sweep's reported global minimum pairwise distance is
   ≥ 3.0 m. (Note: a merely CAPT-precondition-compliant show is *not* a
   valid zero-violation fixture — CAPT at the 2.83 m precondition guarantees
   only 2.0 m clearance, and distances in the 2.0–3.0 m band are true
   positives the validator must flag.)
3. Sweep performance: full validation of 500 drones × 10 min completes ≤ 5 s;
   editing one transition re-validates ≤ 1 s (both timed via test hook on the
   reference machine).
4. Color code: E2E state assertions confirm proximity violators render red
   with a connecting line to the closest pair, altitude violators yellow,
   velocity blue, acceleration magenta, and the overlay lists current-frame
   violations while the playhead is inside a violation window.
5. Timeline markers appear at violation times; clicking one moves the
   playhead to that time (±0.1 s) and selects the involved drones.
6. Repairs: on a constructed crossing-conflict transition, applying staggered
   departures clears all proximity flags; independently, altitude layering
   clears them; both leave every formation endpoint position unchanged
   (deep-equal), both are single-step undoable, and each applied repair
   flips the transition's CAPT status to "sampled-validation only" (state
   assertion via test hook, per FR-3.4/FR-4.6).
7. Charts render nearest-neighbor distance, velocity, and altitude vs time
   with threshold reference lines; in scenario 1a the NN-distance trace's
   minimum equals the reported violation distance within 0.05 m.
8. Energy check: a deliberately long show (25 min) fails the energy budget
   naming the worst drone and its landing SOC; shortening the show below the
   threshold passes it.

---

### Phase 5 — Simulated GCS

**Objective:** a credible operator's seat: telemetry, preflight, commands,
geofence, and failure injection against a deterministic virtual fleet.

**Deliverables:** fleet-sim worker (FR-5.1, FR-5.6); state machine + commands
(FR-5.2); health strip (FR-5.3); UAV table + instrument readout (FR-5.4);
preflight (FR-5.5); geofence (FR-5.7); failure injection (FR-5.8); GCS pane
integration (DX-1, DX-7).

**Exit / Acceptance Criteria:**

1. State machine: a table-driven test enumerates every (state, command) pair
   and asserts exactly the transitions in the **FR-5.2 legality matrix**
   occur; every pair outside the matrix returns a rejection reason and
   leaves state unchanged. E2E: "start show" from unarmed drones is rejected
   visibly.
2. Preflight gating: each automated check fails when its condition is
   individually violated (seven tests: no show loaded; origin unset; no
   geofence; a drone 0.6 m off its slot; one battery at 90 %; one drone at
   2D fix; clock skew injected) and "Start show" stays disabled until all
   pass; the override path requires explicit confirmation and appears in the
   session log.
3. Battery model: at hover (v = 0) SOC drains at 5.5 ± 0.3 %/min of
   accelerated sim time; a drone flying at v_max drains ≥ 1.3× the hover
   rate; forcing SOC to 24 % triggers RTL and 14 % triggers force-land, with
   state transitions logged.
4. Determinism: two runs with the same seed and the same scripted command
   sequence produce byte-identical telemetry logs (hash compare); changing
   the seed changes the log.
5. UAV table: with 500 simulated drones, scrolling the table stays smooth
   (no dropped-frame bursts > 3 consecutive) and sorting by any column
   reorders correctly; the position-error cell turns yellow > 1 m and red
   > 3 m (verified by injecting known tracking errors).
6. Failure injection: (a) a 6 m/s wind gust raises mean position error above
   0.5 m within 5 sim-seconds and the affected drones' error cells change
   color; (b) drone dropout puts exactly that drone in ERROR and decrements
   the health strip's active count; (c) GPS degradation downgrades the fix
   column and fails the corresponding preflight check on re-run.
7. Geofence: with breach action = RTL, a wind-pushed drone crossing the
   fence transitions to RTL within one telemetry period and the breach is
   logged with drone ID, time, and position; with action = report, only the
   log entry occurs.
8. Selected-drone instrument readout shows altitude AGL, horizontal/vertical
   speed, flight time, distance-to-origin, and heading, each matching sim
   truth via test hook within display precision.

---

### Phase 6 — Export, refinement & polish

**Objective:** work leaves the tool in industry-consumable form, and the
design experience gets its finishing layer.

**Deliverables:** Skybrush CSV ZIP export + re-import (FR-6.1–FR-6.3);
validation report export (FR-6.4); IndexedDB autosave + recovery (FR-1.6);
brush/eraser region editing (extends FR-2.8); Catmull-Rom spline hero paths
(centripetal, α = 0.5, arc-length LUT; always subject to the sampled
validator — no CAPT guarantee); onion-skin ghosts (DX-4); cue markers on the
timeline; keyboard shortcut overlay (DX-9); README + in-app quick-start.

**Exit / Acceptance Criteria:**

1. CSV export of the demo show yields a ZIP with exactly one CSV per drone,
   filename = drone name, header exactly
   `Time [msec],x [m],y [m],z [m],Red,Green,Blue`; every row's position
   equals `pose(document, t)` at that timestamp within 0.001 m and colors
   are integers 0–255.
2. Interpolation bound: at the default 4 Hz export rate, for 100 seeded
   random inter-sample times, linear interpolation between adjacent exported
   rows differs from true pose by ≤ 0.05 m; exporting at a rate below the
   FR-6.2 minimum compliant rate displays the computed worst-case error in
   the dialog and records it in the validation report.
3. Round-trip: re-importing the exported ZIP reconstructs a show whose pose
   at every export timestamp matches the original within 0.001 m, and the
   drone count and duration match exactly; additionally, at 200 seeded
   random **inter-sample** times, the re-imported show's pose matches the
   original show's pose within 0.051 m (the FR-6.2 interpolation bound plus
   per-sample tolerance — a nearest-sample-hold importer must fail this).
4. Autosave recovery: an E2E test mutates the document, waits past the
   debounce, kills the page without saving, reloads, accepts the recovery
   prompt, and finds the mutation present; the ring buffer never exceeds 10
   snapshots (IndexedDB inspection).
5. Spline hero path: a drone assigned a 4-waypoint spline follows a path
   passing within 0.1 m of each waypoint, its sampled speed never exceeds
   the planner limits, and the sampled validator runs on it (a deliberately
   conflicting spline produces a proximity flag).
6. Brush eraser: brushing over a region removes exactly the points whose
   centers lie inside the brush circle, and the add-brush refuses placements
   closer than d_min (attempted placement shows rejection feedback).
7. Onion-skin toggle renders previous/next formations at reduced opacity
   (state hook asserts ghost sets match adjacent formation positions);
   cue markers can be added at the playhead, named, dragged, and are
   included in the project file and validation report.
8. The validation report (JSON) contains the constraint set, the full
   violation list (empty for the demo show, which Phase 3 constructs to the
   Phase 4 exit-2 clearance standard), the energy budget result, and show
   metadata; the printable view renders it.
9. From a clean clone: `npm install && npm run dev` plus the README
   quick-start reproduces the full demo loop (image → formations →
   transition → validate → simulate → export) with no undocumented steps.

---

### Post-v1 candidates (explicitly deferred)

Native .skyc export (needs LED bytecode); monocular depth (Depth Anything via
onnxruntime-web); music sync; bottleneck (min-max) assignment mode; per-
formation color keyframes; ORCA-style replanning; MAVLink/WebSocket bridge to
a SITL fleet; WebGPU renderer default; collaborative editing.

---

## 9. Risks & Open Questions

### Risks

- **R1 — WebGL in CI.** Headless CI runs SwiftShader; fps and visual
  assertions there are meaningless. Mitigation: numeric test hooks (AR-7),
  fps criteria bound to the reference machine, screenshots only as smoke
  tests. Residual: performance regressions surface only on dev hardware —
  the in-app fps meter and frame-budget instrumentation are therefore
  first-class deliverables (Phase 1), and per-phase exit criteria re-measure
  fps on the reference machine.
- **R2 — Skybrush CSV compatibility drift.** Our export is built to the
  documented format, but the proof is a successful import into Skybrush
  Studio for Blender. That external validation needs a Blender install;
  if unavailable at Phase 6 close, record it as **deferred evidence** in the
  release register (per the owner's engineering practice) rather than
  claiming compatibility — the internal round-trip (6.3) is not a substitute.
- **R3 — Custom timeline scope.** The canvas timeline is estimated at 2–3
  weeks and is core IP; no maintained library exists (@xzdarcy abandoned,
  theatre.js unembeddable). Mitigation: Phase 3 scopes it to blocks +
  playhead; violation markers land with Phase 4, cue markers with Phase 6;
  polish lands in Phase 6.
- **R4 — Stippling quality variance.** Recognizability at N ≤ 300 depends on
  source image contrast; a bad image yields a bad formation. Mitigation:
  invert toggle, γ contrast control, edge-weight λ, and the demo image sets
  expectations; recognizability itself is judged by the human, not gated.
- **R5 — GCS scope creep.** A "light" GCS can absorb unlimited realism.
  Guardrails: the FR-5 list is the ceiling for v1; anything beyond (RTK base
  station sim, link budgets, per-vendor quirks) is post-v1.
- **R6 — Single-developer bus factor / phase drift.** Exit criteria are
  written to be machine-checkable wherever possible so `/sprint` red-teams
  can verify without the author; document schema versioning (FR-1.4) protects
  work across phase boundaries.
- **R7 — Browser storage limits.** IndexedDB autosave with embedded images
  can hit quota. Mitigation: 4096 px image cap, 10-snapshot ring buffer,
  `navigator.storage.persist()`, and a documented fflate-container escape
  hatch when project files exceed ~20 MB.

### Open questions (owner input welcome, none blocking)

- **Q1** Should the geodetic anchor (lat/lon/heading) get a UI in v1, or
  remain a stored-but-hidden export field? (Currently: hidden field.)
- **Q2** Is GitHub Pages (or equivalent static host) the intended deploy
  target, and should CI publish on main? (Currently: local dev only.)
- **Q3** Fleet-size defaults: the bundled demo show is 500 drones (it
  doubles as the performance fixture for Phase 3 exit 8), while the N
  slider defaults to 300 for new formations (better stippling
  recognizability per point budget). Override either?
- **Q4** Should export include a static-formation CSV variant
  (`Name,x,y,z,R,G,B`) for single-frame handoff? (Currently: no.)
- **Q5** Any interest in an indoor preset (smaller frame, tighter d_min,
  no GPS simulation) in v1? (Currently: outdoor only.)

---

## Appendix A — Research provenance

This PRD synthesizes a four-track research pass (show operations & formats;
algorithms; browser stack; prior art & UX), with primary-source verification
of: Skybrush Studio safety-check defaults (safety_check.py), takeoff/landing
operator defaults, the .skyc container schema (show-format types.ts), the
Skybrush CSV export format and its 4 fps default (export_to_csv.py /
export_to_skyc.py), Skybrush Live UAV-list columns and commands, SPH Drone
Show Creator 2026.1.1 image tooling, Verge Aero Design Studio capabilities,
Vimdrones Designer features, QGroundControl instrument-panel values, and
current library versions (three r185, r3f 9.6, Vite 7, Vitest 4.1, zustand 5
/ zundo, d3-delaunay 6, lap-jv, culori). Key algorithmic bases: Secord 2002
(weighted Voronoi stippling), Jonker-Volgenant 1987 (LAPJV assignment),
Turpin/Michael/Kumar 2014 (CAPT collision-freedom guarantee), and standard
trapezoidal velocity-profile kinematics.

The draft was then adversarially red-teamed by three independent review
lenses (exit-criteria falsifiability, domain/kinematics correctness, scope
coherence), each finding verified by a second adversarial pass before
acceptance; 25 confirmed findings — including three blockers in the
transition-kinematics and validation-gate specifications — were resolved in
this version.
