# Cold Waters Physics-Based Sonar Detection Modeling — Technical Whitepaper

Release README: [README.release.en.md](README.release.en.md) · [中文](TECHNICAL.md)

This is the technical companion to the release README, for readers who want the mechanisms, equations and verification process behind the layers. It covers the physics rationale, implementation details, diagnostics and combat-verification logs for L0–L13.

> **Status legend**: "Verified" = checked window-by-window in combat logs; "Finalized" = conclusion closed out and key data checked, usually not re-run because the environment window is limited; "Untested" = off by default or outside testable scope; "Model projection" = computed from equations, not measured.

---

## Detection model layers

![Layer interaction diagram](docs/model-layers-overview.en.svg)

The plugin switches between two models via `DetectionModel`:

- **`Empirical` (L0, default)**: empirical probability gates. Stable detection in the center, probabilistic at the edges, weak detection of over-range targets by cross-grade probability. Predictable behavior, intuitive parameters.
- **`Snr` (L1 and later)**: the physical sonar equation. It reuses the game's own passive sonar equation and real parameters to compute SNR, then converts to detection probability with a sigmoid. Propagation gains (L2), land masking and integration (L3), the soft range gate and self-noise (L4), and the active equation (L5) stack on top. Detection varies realistically with target noise, range, sea state and thermocline.

L2–L5 only apply physical corrections to the SNR from L1 — **no new detection model**. L6–L8 are countermeasure and era grading on top of the criterion; L9 acts on the submarine side and never calls into the torpedo side. L10 (listener-side changes) shares the listener's native sonar chain with L9 and never calls into the torpedo-side L0–L8; it holds three finalized corrections — cavitation source level, probabilistic detection and continuous propagation. L11 (active-torpedo radiation directivity) acts on the torpedo-as-source side, beaming active-ping noise along its own sensor cone.

---

## Layer-by-layer

### L0: Empirical probability gates

**Real-world reference.** A real transducer/array beam is not a perfect rectangle — it has a main lobe, side lobes and a rolled-off edge: the farther a target is off beam center, the weaker the echo and the harder to detect, and range decays the echo via propagation loss. L0 approximates this beam pattern with two probability gates.

**Implementation.** Normalized angle and distance grading jointly set the single-pass detection probability. The closer to the beam centre, the higher the probability; each range grade beyond sensor range lowers it.

```
ratio  = max(|yaw|/angleX, |pitch|/angleY)                    // normalized angle vs beam half-angle
P_ang  = ratio < EdgeStartRatio ? 1 : Lerp(EdgeBaseChance, 1, roll²)
layers = max(1, ceil((equivalent range − sensor range)/sensor range))
P_rng  = layers == 1 ? Layer1Chance : Layer2Chance
P      = P_ang × P_rng
```

`roll = 1 − min(ratio, 1)` is the edge-normalization factor (1 at beam centre, 0 at the boundary); `yaw/pitch` are the target's off-axis angles relative to the torpedo heading and `angleX/angleY` the beam half-angles. Equivalent range includes the game's layer-depth penalty, so crossing a thermocline is naturally reflected in the grade count.

![Beam pattern comparison: physical beam, mod probability gates, native angular window](docs/beam-shape-compare.en.svg)

The figure contrasts three angular responses: a real transducer beam is a continuous main lobe plus side lobes (illustrated with a uniform line array, first side lobe ≈ −13 dB, still responding weakly beyond the beam boundary); the native game uses a rectangular angular window with constant detection inside and an immediate cut-off outside; this mod adds a squared roll-off at the edge, but likewise truncates at the beam boundary and has no side lobes. The key difference is precisely that the side lobes outside the boundary are simplified away — the probability gates are a deliberate approximation of the physical pattern, not a reproduction. The top row shows polar lobes and the bottom row normalized response curves; the vertical axis is normalized amplitude for the physical beam and single-pass detection probability for the game curves. All are shape illustrations, not measurements.

### L1: Sonar-equation SNR detection

**Real-world reference.** The passive sonar equation is the basis of underwater detection: `SNR = SL − TL − NL + Sens` — the target's own noise level (SL), minus propagation loss (TL), minus ambient noise (NL), plus receiver sensitivity (Sens), compared to a detection threshold (DT). Detection probability is not a switch but a sigmoid transition as SNR crosses the threshold.

![Passive one-way and active two-way sonar equations](docs/sonar-equation-flow.en.svg)

**Implementation.** The game's player sonar `SensorManager.CheckSingleSonar` already contains a full passive equation, but the torpedo seeker degenerated into a hard range cutoff. L1 ports that equation onto torpedoes using only native implementations: SL from `GetVesselNoiseLevel` (including speed, cavitation, damage and silent running), TL from native spreading and absorption coefficients, NL from ambient noise, with sensitivity and threshold from config. Finally `P(detect) = sigmoid((SNR − SnrThreshold)/SnrSoftness)`. If reflection reading fails it falls back to L0 behavior, never worse than vanilla.

**Off-axis handling depends on the detection model.** This mod offers two mutually exclusive detection models. The empirical-gate model detects outright inside the beam core and applies a squared-rolloff probability at the edge — a "roll a die to decide detection" approach. The sonar-equation model skips that die roll and instead folds the off-axis angle into SNR as a loss growing with the square of the angle (largest at the edge), letting the detection curve follow naturally. The angle-loss parameter therefore only takes effect in the sonar-equation model and does nothing in the empirical-gate model — the two never stack. This keeps "hard to detect near the beam edge" true in both models, via different routes: one lowers detection probability directly, the other lowers signal strength first.

### L2: Propagation gains

**Real-world reference.** Sound speed varies with depth, and the thermocline bends rays downward: within the surface mixed layer a "surface duct" carries sound long distances with low loss; crossing the layer weakens the signal; and at certain ranges the bent rays reconverge into a "convergence zone" (CZ) where detection range increases sharply. A convergence zone is a ring-shaped band of high acoustic intensity tens of kilometres across, with shadow zones between bands; in this game the CZ centre sits at roughly 35–44 km, generated from terrain and a random seed that vary per mission.

![Thermocline refraction, surface duct, shadow zone and convergence zone](docs/propagation-zones.en.svg)

**Implementation.** Reuses native methods to add two gains: `UseLayerBonus` calls native `GetLayerBonus` — a duct bonus when both are above the layer, a depression-angle penalty when one crosses it; `UseConvergenceZone` calls native `GetConvergenceZoneBonus` — a tiered bonus near the CZ distance, including a bottom-bounce branch. Each gain is isolated; failure degrades only that term. Convergence zones are terrain- and seed-generated and are not present every mission; the bonus is skipped when there is no CZ.

### L3-A: Land masking

**Real-world reference.** Headlands, islands and seamounts block sound rays and cast an acoustic "shadow zone" behind them, significantly weakening the signal — a decisive factor in littoral and island warfare.

**Implementation.** Reuses native `GetLandMaskingPenalty(Transform, Transform)`: a ray from listener to target returns an absorption factor of 3–4 when it crosses a land mask, otherwise 1. The plugin applies `snr /= landPenalty` after L1/L2 and before the sigmoid. **Dimensional note**: the native `GetLandMaskingPenalty` returns a 3-4 **multiplier**, so dividing here follows the native convention as an absorption approximation rather than a strict dB-domain subtraction — an engineering approximation, not a dimensional error. It is a low-frequency mechanism, triggering only when land actually lies between torpedo and target; no trigger in open water is normal.

### L3-B: Temporal detection integration

**Real-world reference.** A real sonar operator does not conclude from a single echo, but watches a faint contact over time so multiple independent observations accumulate. For non-coherent detection, processing gain grows as `5·log₁₀(T/dwell)` — doubling integration time adds only about 1.5 dB. The implementation uses `5·log₁₀(1+T/dwell)`; the `+1` makes the gain exactly 0 at `T=0` without changing the long-time slope. This is how passive sonar detects distant weak signals.

![Non-coherent integration gain curve](docs/ref-temporal-integration.en.png)

**Implementation.** For each (torpedo × target) pair it maintains contact state and accumulates exposure time `T`, adding `min(5·log₁₀(1+T/dwell), MaxIntegrationGainDb)`. The key is `dwell` gating: if the native ~44Hz call rate made a detection judgment every frame, a weak P=0.1 contact would be raised to ~99% detection within a second — physically wrong. The plugin makes one independent decision every `SampleInterval` (default 2s), reusing the last result in between. A `DetectionHoldTime` prevents flicker after acquisition; exceeding `ResetTimeout` clears accumulation.


### L3-C: Range-graded cumulative confirmation

**Real-world reference.** Establishing a reliable track takes multiple independent contacts (an M-of-N criterion): close-range signals are strong and one or two contacts suffice, while distant weak signals need more confirmation. A scanning sonar's beam also sweeps across a target periodically, and evidence already gathered should survive the intervals when the target is outside the beam rather than resetting each time.

**Implementation.** Turns "detected" into a cumulative event: each (torpedo × target) pair keeps a `ConfirmCount`, +1 per passed dwell decision, with failures only slowing progress, never zeroing it. The target count `N` interpolates linearly between `ConfirmNearCount` (default 2, fast acquisition) inside the soft gate and `ConfirmFarCount` (default 8, slow) at the hard gate, using that torpedo's own adaptive gates so different ranges scale automatically. "Sweep memory" handles the ~10°/s search rotation: a target is inside the ±45° beam only about 9s per revolution, so during the ~27s sweep-out the accumulated count is preserved and exposure timing frozen, then resumed on sweep-back. Applies to ships only; decoys keep L6's two-stage logic.

### L4: Soft range gate

**Real-world reference.** Detection probability is a smooth function of SNR that declines gradually with range — there is no physical switch that makes a target suddenly undetectable beyond a given distance. A distant target has a low initial detection probability but can still emerge with sustained observation.

![Hard range cutoff versus soft range gate](docs/ref-soft-range-gate.en.png)

**Implementation.** When the native range is shorter than the adaptive soft start, over-range targets are no longer rejected at the distance gate but passed to the SNR decision with a soft penalty that grows linearly with range (0 dB at native range, `OverRangeMaxPenaltyDb` = 6 dB at the adaptive hard gate). The penalty is progressively compensated by L3-B's integration gain, so detection probability rises monotonically with sustained observation. Targets beyond the adaptive hard gate are still absolutely rejected to avoid infinite tracking. Key constraint: `OverRangeMaxPenaltyDb ≤ MaxIntegrationGainDb`, otherwise distant targets cannot compensate for the difference and the behavior degenerates into a hard cutoff.

**The two soft-band attenuations are independent.** The adaptive soft start and hard gate are computed as multiples of each torpedo's own native range (2× and 4× by default); the metre values are fallbacks used only if range reading fails, so torpedoes of different ranges scale automatically. The soft-gate penalty is measured from the native range up to the hard gate and is the main mechanism by which over-range targets are weakened and then recovered by integration; a separate "soft-band extra attenuation" applies only between the soft start and the hard gate and is off by default — in that state decay in the band comes entirely from propagation loss. Setting the extra attenuation to zero does not disable the soft-gate penalty: they act over different intervals and stack, with the extra term only tightening the soft band further. The absolute cutoff at the hard gate is unaffected by either parameter.

**Surface ships use the soft gate too (on by default).** The native and existing L1/L5 gates relax the distance cutoff only for `shipType = SUBMARINE`; every non-submarine target falls back to the native geometry gate, where a target beyond the torpedo's native `SensorRange` is declared "not detected". Near-surface targets are further multiplied by a 1.5–2.2 sea-state factor in the native `CheckWithinSensorAngles`, inflating the equivalent range, so a full-speed surface ship often has to close to about 1 km before it is identified. Surface ships have no anechoic hull, louder engines and a stronger echo, so physically they should be exposed earlier than submarines. `SurfaceUseSnrGate` (default `true`) routes `CAPITAL/ESCORT/MERCHANT` surface ships through the same L1/L5 SNR soft range gate and probability decision as submarines — the passive source level comes from the game's surface-ship noise calculation and the active TS from that hull's `ActiveSonarReflection`, so identification range is driven by noise and echo instead of a geometric hard gate. `BIOLOGIC` and `OILRIG` targets keep the native geometry gate; setting this to `false` restores the native hard cutoff for surface ships. Decoys remain governed by the separate `DecoyUseSnrGate`.

### L4-A: Listener self-noise

**Real-world reference.** A platform moving fast raises its own flow and propeller noise, lifting the noise floor and masking its own sonar, which reduces detection capability. This effect is especially pronounced for a torpedo in high-speed pursuit: the higher the speed, the weaker the detection capability.

**Implementation.** In the native passive equation self-noise applies only to vessel listeners; a torpedo listener gets only ambient noise. L4-A adds speed-dependent self-noise to the torpedo seeker: `speedKnots = actualCurrentSpeed / globalTranslationSpeed × 10`, `ownNoise = OwnNoiseDbAtFullSpeed × clamp01(speedKnots / OwnNoiseReferenceKnots)`, added to NL. Default 4 dB at full speed with a 40-knot reference is deliberately conservative; raising it substantially requires rebalancing `SnrReceiverSensitivity`.

### L5: Active sonar equation

**Real-world reference.** Active sonar emits a ping and receives the echo over a **two-way** path, losing TL on both the outbound and return legs — hence `−2TL`. In exchange it yields "target strength" (TS), which depends strongly on the target's hull type, material and geometry: a quiet nuclear submarine echoes weakly, a large surface ship strongly. This is the physical basis for active classification.

![Passive one-way and active two-way sonar equations](docs/sonar-equation-flow.en.svg)

**Implementation.** Applies only to triggered active-homing torpedoes (`sensorsActive && !passiveHoming`), computing a separate SNR with the native active equation `SNR = SL − 2×(TL+atten) + TS − NL + layer + CZ + sens`. SL is the torpedo's active source level; TS reads the target hull's `ActiveSonarReflection`, so the same torpedo sees a dozen-dB difference between hull types; by default only the active echo is the criterion (`UseEchoOnly=true`), since the outgoing ping masks passive reception. It receives the same post-processing as passive: beam pattern, land masking, soft range gate. Passive, untriggered, early non-homing and wire-guided torpedoes are entirely unaffected.

### L5/L1: Detection gate for decoy targets

**Real-world reference.** Acoustic decoys are deliberately loud fake targets; they should first be "heard" and "locked" like a ship, then judged real or fake — not unconditionally detected the moment they enter the beam.

**Implementation.** With `DecoyUseSnrGate=true`, all three decoy types go through the same SNR gate: passive source level from `DecoyGateSourceLevelDb` (decoys are loud, near submarine source-level ceiling), active TS from `DecoyGateTSdB` (simulating a large hull echo), sharing layer gain, convergence zone, land masking and integration with ships. A failed decision means the decoy is not detected that pass. L6's rejection logic still runs afterward, producing a two-stage "detected and locked first, rejected later" flow.

### L6: Active torpedoes versus acoustic decoys

**Real-world reference.** Towed noise makers and decoys are real torpedo countermeasures: the torpedo is first lured by the fake target and only rejects it after sustained tracking reveals echo features inconsistent with a real submarine (e.g. missing hull echo, wrong noise rhythm). This is the electronic counter-countermeasure (ECCM) game.

**Implementation.** Applies only to triggered active-homing torpedoes; passive, wire-guided and non-homing torpedoes keep vanilla jamming behavior. The default two-stage adaptive criterion keeps per-(torpedo × decoy) state:

- **Stage 1 · first-lock immunity**: for `FirstLockImmunePeriods` periods `P=0` with no random trial — the torpedo chases the decoy as if it were real, unable to reject it either by near-field noise jamming or far-field large echo.
- **Stage 2 · second lock**: after the accumulated periods pass the immunity threshold or a re-lock occurs, decide every `DecisionIntervalSeconds`. Rejection probability `P = dF × tF`, where the distance factor `dF` grows 0.1 per 1000 m and saturates at 10 km, and the time factor `tF` grows with the square of accumulated periods (100% at period 8). A successful judgment grants that decoy permanent immunity for this torpedo; both channels ignore it and the torpedo resumes searching for the real submarine.

An alternative "relative echo strength" criterion is available. Note: these percentages and thresholds are this mod's design/simulation values for game balance, not measured torpedo counter-decoy success rates — real figures are highly classified and vary with model, band and environment, with no citable universal value.

**Theoretical rejection timing.** Because the mechanism is fully defined by its equations, the timing can be calculated directly without combat records. With default parameters, the torpedo spends 16 seconds with no rejection at all after contact, plus one decision-period grace; the first trial occurs at 18 seconds, followed by one trial every 2 seconds. The cumulative probability of rejection rises over time, with a median that shortens as range grows: at 10 km the decoy is certain to be rejected on the first trial, at 6 km about 20 seconds, at 4 km about 24 seconds, and at point-blank or within 1 km about 30 seconds. In short, a closer decoy delays the torpedo longer, but is still eventually seen through. The figures below show the cumulative rejection probability and the single-trial probability across range and tracking duration.

![Cumulative rejection probability: how long a decoy holds the torpedo](docs/release-decoy-cumulative.en.png)

![Range × period: single-trial rejection probability](docs/release-decoy-heatmap.en.png)

### L7: Passive-mode traits

**Real-world reference.** Passive sonar only listens: it is quiet and covert, but short-ranged and susceptible to ambient noise. Passive-homing torpedoes are the same — hard for enemy sonar to detect, but with shorter reach and more susceptible to decoys and underwater noise.

**Implementation.** Applies to all passive torpedoes (not triggered active homing): ① subtract `StealthReductionDb` (default 30 dB) from compressed radiated noise so enemy sonar has a harder time, excluding decoy types (decoys should be loud); ② subtract `PassiveDetectionPenaltyDb` (default 10 dB) from own passive SNR — a soft reduction of detection range via the sigmoid; ③ "susceptible to interference" stays vanilla — passive torpedoes are not protected by L6 and all three native jamming channels remain active.

<a id="l8"></a>


### L8: EccmProfile — ECCM graded by weapon era

**Real-world reference.** Counter-decoy capability is a product of the arms race: newer torpedoes have more advanced signal processing and ECCM logic — they suspect decoys sooner, reject them faster and detect fakes earlier. Grading this capability continuously by service year is more realistic than one parameter set for every weapon.

**Implementation.** An embedded table transcribed from epicmod `weapons.txt` comments (168 weapons, 1955–2018), overridable per weapon block with `EccmYear=<year>`. Strength `s = clamp01((year−1955)/(2030−1955))`, `k = 2s−1`. Relative to the config baseline, newer weapons get a shorter first-lock immunity, a shorter full-period, a smaller distance-step, and higher decoy-gate source level and TS — i.e. suspect sooner, reject faster, detect fakes earlier. The three active sonar parameters (output/sensitivity/TS fallback) use one-sided decay `weapon value − (1−s)·Span` so an `s=1` new weapon keeps weapon-side values exactly. Unlisted weapons have `k=0`, matching the global baseline.

**Adding a new weapon from another mod.** Years come from two sources: the built-in `EccmYearGroups` table (hard-coded; editing it requires recompiling) and the `EccmYear=<year>` key in an override weapon file (recommended — no code changes). To register a new weapon, add a block in `StreamingAssets/override/weapons/weapon_*.txt` with `WeaponObjectReference=<prefab name>` first and `EccmYear=<service year>` inside the same block (the parser commits a block only when it meets the next `WeaponObjectReference`). Requirements: (1) the file name must match `weapon_*.txt` (L8 scans only that glob; epicmod's `weapons.txt` is not scanned); (2) the directory must be in `searchFolders` (currently `override, epicmod`, with `override` first); (3) `WeaponObjectReference` must match the weapon's `DatabaseWeaponData.weaponPrefabName` exactly, case-sensitive; (4) first-come-first-served per prefab, earlier folders win; (5) the year table is loaded and cached once (`_eccmYearsLoaded`), so **restart the game** after editing files — a scene change only clears the per-torpedo-instance cache, not the year table. Years outside 1955–2030 are clamped to the endpoints. A weapon with no year and not in the built-in table gets `s=−1` and uses the plain config baseline with no grading and no error — a safe degradation.

**epicmod dependency boundary.** The built-in table, core algorithm and carrier (`Torpedo.CheckWithinSensorAngles` of the L1 torpedo chain, `DatabaseWeaponData.weaponPrefabName`) all exist in the vanilla dll. The sole sticking point is `GameDataManager.searchFolders` (epicmod-only) used by the override year table, which is now read by name via reflection. So under a pure vanilla dll L8 era grading **still works** (the built-in table covers legacy weapons), but no `EccmYear=` overrides are read — custom new weapons fall back to baseline. To have a new weapon graded without epicmod, the only route is to edit the built-in `EccmYearGroups` and recompile.

### L9: Submarine-side enhancements

**Real-world reference.** All earlier layers act on the torpedo seeker (attacker); the submarine's own sonar is a separate system. Passive sonar also finds faint targets through long integration (TMA, target motion analysis); fast transient targets like torpedoes should not "slowly emerge" like ships; propeller noise creates an acoustic blind spot astern (baffles); submarine hull damage resulted in an altered acoustic signature.

![Stern baffle reference and softening](docs/baffles-softening.en.svg)

**Implementation.** L9 patches `SensorManager`'s passive equation with four items:

- **L9-B passive temporal integration (TMA)**: ports the torpedo-side L3-B non-coherent integration onto submarine passive sonar. It accumulates exposure `T` by `(listener, contact)` key and adds `min(5·log₁₀(1+T/dwell), MaxGainDb)`. Applies only to vessel listeners' passive equation; active sonar and aircraft/sonobuoy listeners are unchanged.
- **L9-C target-type filtering**: torpedo contacts use a shorter dwell (×0.5) and lower gain cap (×0.4) so transient targets are not slowly integrated into view; ship contacts keep standard parameters.
- **L9-D soft baffle gradient**: vanilla has a hard `−300dB` stern cutoff (>150° horizontal or >45° vertical). When enabled it becomes a linear gradient: `bearing ≤ 150°` barely penalized, `150°→180°` rising to 300 dB, full penalty dead astern. Only the player's own horizontal baffle is softened; enemy listeners and vertical baffles keep the vanilla hard penalty so the player is not made easier to detect. On by default (set `SoftBaffles=false` to restore the vanilla hard cutoff).
- **L9-E active damage-penalty fix**: the native active branch divides the BOWSONAR damage penalty by the passive SNR, so active sonar damage went unpunished; the plugin uses the active value instead. This only affects aircraft/sonobuoy active pings.

### L10: listener-side changes (cavitation / probabilistic detection / continuous propagation)（监听方改动）

L10 groups three corrections that act directly on the **listener's** native sonar chain — parallel to the torpedo-side L0–L8 and, like L9, part of the `SensorManager` system but with different purposes. Their configuration lives in the config section below (L10-A / L10-B / L10-C); this section collects the mechanism and finalization evidence:

- **L10-A cavitation source level**: all three versions share the same `isCavitating` gate (shallow water and `position.y > 1000 − (cavitationParameters.x×knots + y)×feetToUnits`); they differ only in how many dB are added once cavitating: **vanilla** is a fixed `+20 dB` (`NoiseFromCavitation=20`, speed-independent); **epicmod** uses `100/knots`, which *decreases* with speed (20 dB at 5 kn → 3.8 dB at 26 kn), the opposite of reality; **this mod** adds nothing below the critical speed and ramps linearly to a full +12 dB above it, with the critical speed scaled from an early to a late anchor by mission year. The three amplitude curves are in `docs/l10-cavitation-three-versions.svg`. It affects the passive source level; the player / enemy ship main detection and this mod's L1 torpedo chain call the same method and all inherit the change. **Finalized**: the 1982 combat log read `Vc=8.6kn` (matching the linear interpolation 8.62), +12 dB saturated at 16–26 kn, +5.8 dB on the ramp at 10 kn, and no addition below 8 kn; 5 kn passive P=0.2002 unchanged and none of the three sensitivities recalibrated.

![L10-A cavitation amplitude across three versions](docs/l10-cavitation-three-versions.en.svg)

*Model projection, not combat data: cavitation addition (dB) under the same `isCavitating` gate (shallow water + critical depth) — vanilla is a fixed `+20 dB` (speed-independent), epicmod is `100/knots` (decreasing with speed), and this mod is 0 below `Vc=8.6kn` then ramps linearly to `+12 dB` (3 kn ramp). Basis: `NoiseFromCavitation=20` (config.txt) and the 1982-run `Vc` interpolation.*

- **L10-B probabilistic ship-sonar detection**: the fixed threshold for player-detects-enemy is replaced by sigmoid gates (acquire `P_up`, loss `P_down`) with the two-threshold hysteresis retained, removing contact flicker. It only changes player-detects-enemy (`SonarCheck` local 12), not enemy-detects-player or `CheckSingleSonar`; the native CZ amplitude jitter is suppressed while enabled. **Finalized**: the 18:53 retest showed no Error and `SDet up` actually grew; on by default (set `SonarProbabilisticDetection=false` to restore the vanilla hard threshold).
- **L10-C continuous layer / convergence-zone gain**: the cross-layer hard jump becomes a linear pitch ramp and the convergence-zone bands become a Gaussian main lobe; same-layer full value and bottom bounce stay vanilla. Player / enemy main detection and the torpedo chain share the same gain methods and all inherit it. **Finalized**: `Prop[on=1]` in all 166 stats windows, `layer/cz` non-zero every window, no Error; the CZ environment was active this run (CZstr=0.57 / 38.9 km). Comparison curves are in `docs/continuous-propagation.png`.

![L10 listener-side corrections: principle diagram](docs/l10-listener-principles.en.svg)

Panel A replaces the epicmod "faster means quieter" cavitation curve (`100/knots`, decreasing) with no addition below the critical speed and a linear ramp to `+12 dB` above it (`Vc=8.6kn` in the 1982 run); vanilla is a fixed `+20 dB`. The three-version comparison is in `docs/l10-cavitation-three-versions.svg`. Panel B replaces the fixed threshold with a sigmoid gate carrying `P_up/P_down` hysteresis, removing contact flicker. Panel C turns the cross-layer hard jump into a linear pitch ramp and the convergence-zone bands into a Gaussian main lobe, leaving same-layer full value and bottom bounce vanilla.

![L10 combat simulation: target accelerating through the critical speed](docs/l10-combat-sim.en.svg)

*Model projection, not combat data: the target accelerates 5→26 kn. The lower panel back-solves passive detection range — the vanilla control zeroes the cavitation term and keeps only the speed term, rising slowly (vanilla actually adds a fixed `+20 dB`; the decreasing `100/knots` term is epicmod's — see `docs/l10-cavitation-three-versions.svg`); L10-A overlaps vanilla below `Vc=8.6kn`, then ramps linearly to `+12 dB`, sharply extending range (≈9.4 km at 26 kn vs ≈3.9 km vanilla).*

All three read configuration at startup (restart required to switch), and each master switch fully restores vanilla. Derivation and per-item verification are in `L0声呐方程物理基础.md` §12 (L10-A), `原生舰艇声呐实现与现实对比.md` §6.1/6.3/6.4 and the matching scripts under `calc/`.


### L11: Active torpedo radiation directivity

The vanilla `SensorManager.CheckSingleSonar` uses `noiseValues.y` (compressed) as an **omnidirectional scalar** for an active-homing torpedo (state 4: `sensorsActive && !passiveHoming`) — an enemy hears the same level from dead ahead or dead astern. That is unrealistic: active-ping energy is concentrated in the torpedo's own beam. L11 gives this noise directionality, using the same angles as the L0 receive beam (`torp.actualSensorAngles`, falling back to `sensorAngles`):

```
ratio  = max(|yaw| / angleX, |pitch| / angleY)   // listener relative to torpedo heading
t      = clamp01((ratio − Core) / Tail)           // Core=0.7 (matches L0 EdgeStartRatio), Tail=0.5
factor = 1 − t²(3−2t)                             // smoothstep: 1 in-beam, 0 off-beam
SL_eff = passive baseline(x/C+B) + factor × (active full(y/C+B) − passive baseline)
```

![L11 active torpedo radiation directivity: principle diagram](docs/l11-radiation-directivity.en.svg)

The left panel is a top-down sketch: a listener inside the torpedo beam hears full active noise, while off-beam listeners decay continuously with `ratio` back to the passive baseline (not silence). The right panel plots the smoothstep `factor` against normalized bearing ratio, with `Core=0.7`, `Tail=0.5`, reaching zero at `ratio=1.2`. The bars below show the effective source level interpolated between the passive baseline and the active-full value by `factor`.

![L11 combat simulation: bearing-dependent active-torpedo radiation](docs/l11-combat-sim.en.svg)

*Model projection, not combat data: three listener bearings (in-beam / off-axis / astern) around an active torpedo. The lower panel plots effective source level versus normalized bearing ratio: vanilla is omnidirectional at full active level, while L11 falls smoothly back to the passive baseline between `Core=0.7` and `1.2`.*

**Full active noise in-beam; continuously decaying to the passive baseline off-beam — not silence** (the mechanical noise of a torpedo abeam or astern is still audible). Only state-4 torpedoes; passive torpedoes (L7's domain) and decoys stay vanilla. L11 shares one transpiler injection with L7; both short-circuit on their own switches, so disabling either is zero-regression.

Config is under `[L11 Active Radiation]` in the config section; diagnostic line `RadB[on/hits/fac/ratio/last]` is emitted each engagement stats window (`hits` = directivity applications, `fac` = latest beam factor with 1=full active / 0=passive baseline, `ratio` = latest normalized bearing ratio). Startup summary includes `L11 ActiveRadBeam=`. **Verified**: `RadB[on=1]` in all 43 stats windows, non-zero `hits` (cumulative 4→35), `fac` spanning 0~~1 and `ratio` spanning 0~~3.25 varying continuously with listener bearing, with no Error / InvalidProgramException — full active noise in-beam and decay to the passive baseline off-beam work as designed.


### L12: Listener sonar frequency-band correction（监听方声呐频段修正）

The vanilla sonar equations ignore frequency entirely: `DatabaseSonarData.sonarFrequencies` (values `VL`/`L`/`M`/`H`, used only by the contact-profile UI) and `isTowed` never enter detection, and `GetVesselNoiseLevel` is a scalar with no frequency dimension. L12 wires these band labels into the listener's `SensorManager.CheckSingleSonar` with three corrections:

| Sub-item                            | Trigger                                                                | Correction                                                          | Physical basis                                                              |
| ----------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **L12-A1 towed-VL boost**           | listener equips and **deploys** a towed array whose band contains `VL` | passive SNR `+TowedVlPassiveDb` (default +6)                        | low-frequency towed array attenuates less, detects quiet submarines farther |
| **L12-A2 active M/H shorter range** | player's active sonar band contains `M` or `H`                         | `SonarCheck` player active SNR `−ActiveMhRangeDb` (default −6)      | higher frequencies attenuate faster, shorter active detection range         |
| **L12-A3 active M/H precision**     | listener's active sonar is M/H                                         | passive-side gain `+ActiveMhPrecisionDb` (default +4)               | "shorter but sharper": faster TMA build-up in the scalar model              |
| **L12-B towed-VL reading boost**    | player equips and deploys a towed-VL array                             | reading-panel T row lifted to ≥ passive reading `+TowedVlPassiveDb` | makes the display match A1's detection boost (see below)                    |

![L12 frequency-band correction chain: principle diagram](docs/l12-band-correction-chain.en.svg)

The diagram collects all three landing paths for the band labels: A1/A3 enter the `CheckSingleSonar` passive SNR anchor (after L9-B), A2 enters the `SonarCheck` player active SNR separately, and B enters the sonar reading panel's T row. A1 takes the towed-array ID from the listener's own `towedSonarID + GetDeployed()`, not `passiveSonarID`; with L13 enabled, A1/A2 fixed ±6 dB offsets are automatically neutralized while A3 and B keep their independent semantics.

![L12 combat simulation: band configuration and detection-range trade-off](docs/l12-combat-sim.en.svg)

*Model projection, not combat data: towed-VL passive `+6 dB` → range ×2.00; active M/H `−6 dB` over two ways → range ×0.71 (band L baseline = 1.00). A3's precision gain is not represented on the range axis; L13 automatically neutralizes the fixed A1/A2 offsets.*

Notes:

- **epicmod prerequisite**: the only epicmod-dependent member in L12 is `VesselMovement.towedArray` (absent from the vanilla dll), accessed in 8 places (4 null checks + 4 `GetDeployed()` calls) — A1's towed-deployment check, L12-B's player towed-deployment check, and two more deployment checks in the L12 chain. Under a pure vanilla dll those sites cannot obtain the deployment state, so **L12-A1 towed-VL boost and L12-B towed readout lift do not work** (`vl` stays 0, reading not lifted); A2 active M/H range shortening and A3 precision compensation rely only on the native `sonarFrequencies` plus `CheckSingleSonar`/`SonarCheck` and **still work under vanilla**. L13's range-dependent TL correction, if it reuses A1's towed-VL check (`towedSonarID + GetDeployed()`), has the same limitation on its towed branch; non-towed band TL/noise-spectrum corrections are unaffected. This is currently the only place the whole ConformalSonar.dll still needs epicmod (8 remaining `towedArray` member errors in the full native compile); fully dropping epicmod requires reflecting this field and falling back to a native deployment signal.
- Bands are read reflectively from `DatabaseSonarData.sonarFrequencies`, case-insensitive; no effect when `sonarID < 0` or the array is empty.
- **A1 reads the towed-array ID from the listener's own `Vessel.databaseshipdata.towedSonarID`, not from the `CheckSingleSonar` `passiveSonarID` argument.** That argument is always the hull passive-sonar ID (band M/L, `isTowed=false`); the towed array's gain is added separately by the native `GetArrayBonus` `passiveArrayBonus` and never replaces the ID, so testing `passiveSonarID` for `isTowed && VL` would be permanently false. A1 also requires `towedArray.GetDeployed()`.
- A1/A3 inject at the passive SNR anchor (after L9-B), Vessel listeners only (submarine / surface ship), **sharing one transpiler** with L7/L9-B/L9-E/L11, each short-circuiting on its own switch.
- **A2 injects separately into `SensorManager.SonarCheck`'s player active SNR (`num8`)**, not into `CheckSingleSonar`'s active branch: the player's ping on an enemy goes through `SonarCheck`, while `CheckSingleSonar`'s player-vessel call sites always use `mode=0` (pure passive) and its `mode>0` branch only serves aircraft/sonobuoys. The earlier A2 hook on `CheckSingleSonar` left `mhR` permanently 0 even with active sonar on — now corrected. A2 uses its own transpiler matching the `GetActiveSonarNoise → stloc → ldloc → ldloc → add → stloc` sequence, with the second `ldloc` (an `ldsfld` at the enemy-active site) naturally excluding the enemy's active SNR.
- **L12-B acts on a separate chain**: the in-game sonar reading panel's A/P/T rows come from `SensorManager.SonarCheck` writing `SensorData.playerSignatureData[0/1/2]`, not `CheckSingleSonar`. The native T (towed) reading has two branches: when `passiveArrayBonus>0` it is `(passive + arrayBonus.y) × (arrayBonus.y / passiveArrayBonus)` (a deployed towed array with an unmet vanilla speed/depth/bearing gate gives `arrayBonus.y=0`, collapsing the reading to 0); when `passiveArrayBonus<=0` it is **hard-written to 0**. The latter is a static database value (towed-array passive sensitivity − hull passive sensitivity, clamped to 0) independent of deployment — this explains "towed array deployed but the in-game VL reading stays 0". L12-B injects at the reading write on **both branches**: if the player equips and deploys a towed-VL array, the T reading is lifted to at least `passive reading + TowedVlPassiveDb`, matching detection. Switch `ReadingBoostEnabled` defaults on and is independently disableable.
- **On by default** (`BandEnabled=true`); set false to restore band-independent equations, restart required. No DLL change.
- Diagnostic line `L12[on/vl/mhR/mhP/pDb/aDb/tId/dep/rd/rb/ra/rc/rw]` per stats window: `vl` = towed-VL boosts, `mhR` = active M/H range penalties, `mhP` = precision compensations, `pDb/aDb` = latest passive/active-side dB correction, `tId` = listener's towed-sonar ID (-1 = none), `dep` = deployed, `rd/rb/ra` = reading-layer boost count and latest before/after readings, `rc` = total reading-layer calls, `rw` = last decision code (1=off/2=no vessel or ID/3=not deployed/4=not VL/5=native already high/6=boosted). Startup summary includes `L12 Band=`.
- **Status: all of L12 verified in combat.** A1 (towed-VL deployed → `vl` nonzero, `pDb=6.0`), A2 (active M/H → `mhR` nonzero, `aDb=-6.0`, hook at `SonarCheck`'s player active SNR), A3 (`mhP` nonzero, reads the equipped M/H band regardless of whether active sonar is actually on), and B reading-layer (95 windows all `rw=6`=boosted, `rb=0`=native writes 0, `ra≈passive+6`, panel VLF towed reading no longer 0) are all confirmed in combat. B covers both if/else branches, fixing "towed array deployed but panel still shows 0". The band↔Hz mapping table is not landed yet, so there is no target-line-spectrum matching sub-item; signature png remains display-only.


### L13: Band-to-Hz calibration and range-dependent propagation（频段↔Hz 映射）

L12 applies fixed dB offsets, which do not depend on range. Real absorption is range-dependent: high frequencies barely differ at short range but diverge at long range. L13 maps the VL/L/M/H labels to hand-calibrated representative frequencies and Thorp-referenced absorption coefficients, then pushes the correction into the native TL calculation sites. The α values are **design values calibrated against the Thorp curve**, not direct substitution: game distances are compressed, so values are scaled for balance (H is listed as 3.5 dB/km rather than the standard ~5.5 dB/km at 25 kHz, and VL as 0 rather than the constant term), with the native 0.8 dB/km compromise as baseline.

**Premise**: the game has no Hz data. `DatabaseSonarData` only holds `sonarFrequencies` string labels (`VL/L/M/H`), and the global attenuation coefficient is 0.8 dB/km for every sonar. The mapping table is therefore a mod-side calibration.

| Layer                    | Content                                                                                                         | Effect                                                               |
| ------------------------ | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **L13-A table**          | `[L13 Band Hz]`: representative Hz, Thorp α, `Scale`                                                            | Pure configuration, no IL                                            |
| **L13-B passive TL**     | Passive TL sites in `CheckSingleSonar` / `SonarCheck` use the listener band                                     | Low frequencies reach farther                                        |
| **L13-C active TL**      | Same TL sites use the active sonar band; the native active equation already uses `2·TL`, so the penalty doubles | High frequencies shorten active range                                |
| **L13-D noise spectrum** | Wenz-style `ΔNL(f)` at the existing L12 SNR anchors                                                             | Shipping/wave noise higher at low frequency, lower at high frequency |

![L13 band-to-Hz calibration and range-dependent propagation: principle diagram](docs/l13-band-hz-chain.en.svg)

The diagram collects the band labels' path into propagation: the L13-A table produces `α_eff`, which is pushed into four independent TL use points (player/enemy × passive/active), while L13-D's `ΔNL(f)` enters the existing L12 SNR anchors. Unlike L12's fixed ±6 dB offsets, these corrections accumulate with range; with L13 enabled the A1/A2 fixed terms are automatically neutralized while A3 and the reading boost remain.

![L13 combat simulation: range-dependent propagation](docs/l13-combat-sim.en.svg)

*Model projection, not combat data: concentric propagation envelopes (VL farthest, H shortest); the lower panel shows TL accumulating with range — curves hug the vanilla baseline at short range and diverge far out, with roughly 28 dB TL difference between H and VL at 40 km.*

Core formula (dB/km, relative to the vanilla 0.8 baseline): `α_eff = 0.8 + Scale × (α_thorp(f) − 0.8)`, clamped ≥ 0; `TL = 20·log10(R_m) + α_eff/1000 × R_m`. With the default `Scale=0.2`: VL 0.64, L 0.654, M 0.716, H 1.34 dB/km. M is slightly *less* attenuating than vanilla; H is clearly more. Absolute Thorp values are never used directly because game distances are compressed.

![L13 effective band absorption vs vanilla baseline](docs/l13-band-alpha.en.svg)

The red dashed line is the vanilla fixed `0.8 dB/km`. VL/L/M fall below the baseline (less absorption, longer reach) while H is clearly above it (faster decay) — the direct mathematical source of "low frequency reaches farther, high frequency is shorter-ranged". Note the vertical axis is the absorption coefficient (smaller = farther), inversely related to detection range.

![L13-D Wenz band noise spectrum offset](docs/l13-wenz-noise.en.svg)

The offset is relative to the L band (zero baseline): low frequencies (VL `+1.2 dB`) carry more shipping/wave noise, high frequencies (H `−1.6 dB`) less, scaled by `NoiseScale=0.2` and added to the passive noise term. So passively the VL SNR is slightly suppressed and H slightly raised, opposing the TL range effect and jointly shaping each band's real detection envelope.

Details:

- The global `attenuationFactor` field is **not** modified (that would also affect L1 torpedo and L4 decoy TL). Four TL sites instead replace `ldfld attenuationFactor; ldloc distance; mul` with an `L13TlDb*()` call: two in `CheckSingleSonar` (main equation + terrain masking), two in `SonarCheck` (player main equation + enemy masking). The main equation uses `activeSonarID` when `mode>0`, otherwise `passiveSonarID` (with the L12-A1 towed-VL + `GetDeployed()` rule).
- **Global including enemies**: `CheckSingleSonar` is shared; the enemy masking site in `SonarCheck` derives the listener index from the following `enemyvesselsonlevel[j]` load. The player main site chooses band by whether the player vessel is currently using active sonar.
- **De-duplication with L12**: enabling L13 auto-neutralises L12-A1 `+6 dB` and A2 `−6 dB`; A3 precision and B reading boost remain. L13-D is independent and works even with L12 off.
- Both `BandHzEnabled` and `NoiseSpectrumEnabled` default to true; set false to disable, restart required.
- **Bidirectional TL split**: vanilla `SonarCheck` shares one TL variable across all four detection chains (player passive, player active, enemy passive, enemy active). These are now split into four independent calculations, each selecting the band by the **real listener and mode**: player passive uses the player hull/towed-VL band, player active the player's active sonar, enemy passive the enemy hull sonar, enemy active the enemy's active sonar. Enemy active pings are no longer misattributed as player passive; `ea` now reflects genuine enemy-active TL hits.
- Diagnostics `L13[on/tl/p/a/nz/b/al/dt/dn/pt/et/pn/en/pa/ea]`: `on` TL-correction switch, `tl` TL calls, `p/a` passive/active hits, `nz` ΔNL injections, `b` last band, `al` last `α_eff`, `dt` last TL change vs vanilla, `dn` last ΔNL; `pt/et` TL hits from player/enemy listeners, `pn/en` ΔNL hits from player/enemy listeners, `pa/ea` active TL hits from player/enemy listeners (passive direction = `pt−pa` / `et−ea`). Startup summary includes `L13 BandHz=` and the `L13-split` four-chain injection result.

**Status: A/B/C/D fully implemented and combat-verified; the bidirectional TL is split into four independent chains, and all four player/enemy × passive/active hit counters (`pt/pa/et/ea`) plus bidirectional noise (`pn/en`) are confirmed in combat. Off by default.**

![L13 bidirectional detection hits (40 windows)](docs/l13-bidirectional-hits.en.svg)

Four-way hits from the final 40-window run: passive TL player `3561` / enemy `4045`, active TL player `600` / enemy `500`, noise ΔNL player `600` / enemy `289`. The key result is **enemy active `ea=500` (non-zero in 39/40 windows)** — never obtainable before the shared-TL split: vanilla shared one TL variable across all four detection chains, so enemy active pings were recorded as player passive and `ea` was structurally stuck at 0. After the split, enemy active uses the enemy's own active-sonar band independently, so the range penalty actually applies and is verifiable.

Counters are self-consistent: `pt+et` vs `tl`, `pn+en` vs `nz`, and `pa+ea` vs `a` all differ by non-negative amounts (2–6 per window), i.e. no double counting; the gap is aircraft/buoy calls that cannot be attributed to a specific vessel. L12 de-duplication holds (`vl=0`, `mhr=0`, A3 precision `mhp=5203` retained). This run was L×37 / M×3, α `0.65` / `0.72`, `dn=+0.8`, matching the `Scale=0.2` preset; startup injected `L13-split` four chains, with no Error / `InvalidProgramException` in the whole log.

---

## Measurements and verification

The figures below come from scenario simulation and combat logs, and check that the sonar equation, temporal integration and propagation gains behave as physics predicts. "Active chain" means the torpedo emits a ping and receives the echo (two-way propagation); "passive chain" means it only listens to the target's own radiated noise (one-way).

### Detection probability converges with range

![Detection probability and SNR versus range](docs/release-detection-vs-distance.en.png)

Both chains' signal-to-noise ratio falls with range according to propagation loss, and detection probability transitions smoothly through a sigmoid rather than hard-cutting. At short range the active echo is strong thanks to target strength; at long range the active chain's extra two-way loss makes it decay faster, and the passive chain gradually takes over. This matches the sonar rule of thumb: active for precision up close, passive for reach at distance.

### Temporal integration surfaces weak contacts earlier

![Temporal integration lets weak contacts cross the detection threshold earlier](docs/release-temporal-integration.en.png)

Solid lines are instantaneous per-frame detection probability; dashed lines are the result after dwell-period accumulation. For a continuously illuminated weak contact, integration gain grows as `5·log₁₀(1+T/T₀)` (capped at 10 dB), so the dashed lines cross the detection threshold markedly earlier — the monotonic rise in detection probability with sustained observation that characterizes real sonar.

### Speed division: quiet targets favour active, noisy ones favour passive

![Speed division: active excels against quiet targets, passive against noisy ones](docs/release-speed-advantage.en.png)

A target's radiated noise rises with speed. When quiet, its weak self-noise makes the passive chain struggle and the active echo dominates; when noisy, the passive chain's source level rises and overtakes. At the 2 km calibration distance the two chains' SNR cross at about 13 knots; at longer range the active chain needs a noisier target to catch up because of its two-way loss. This is why "use active against quiet targets, passive against fast ones".

### Surface duct gain grows linearly with duct strength

![Surface duct gain grows linearly with duct strength](docs/release-layer-gain.en.png)

When torpedo and target are both in the mixed layer above the thermocline, a low-loss "surface duct" forms and receive gain grows linearly with duct strength. Two independent combat environments (duct strength 0.21 / 0.55) measured +2.5 / +6.5 dB, implying a common 12 dB ceiling consistent with the native sonar method. Crossing the layer has the opposite effect: the signal is weakened, and a penalty applies only when the line-of-sight depression angle is below the layer-angle threshold; both sides below the layer get neither bonus nor penalty.

### Sweep memory retains confirmation through beam gaps

![L3-C sweep memory measurements](docs/l3c-sweep-memory.en.png)

In this active-homing run the target closed from 4352 m to 1655 m entirely inside the soft range gate (soft 4206 m, hard 8412 m), with a confirmation target of 2 (fast acquisition). Confirmation already accumulated was retained while the search beam swept off target: the nine windows show gap counts of 0/4/4/4/1/3/3/2/1, confirmation succeeded in windows 3/4/7, and cumulative progress reached 2/2. During the gap the confirmation count is retained but no echo arrives, so it adds no integration exposure; a gap beyond 45 s resets it as a loss. Decoys remain governed by the two-stage countermeasure logic.

### Passive penalty applies to every sample

![L7 passive detection penalty measurements](docs/l7-passive-detect.en.png)

A single test weapon formed two session segments in this run; across 21 engagement windows the passive penalty hit count matched the passive sample count exactly, showing that every detection sample was penalized. Target speed was confirmed correct: 5→18 knots in the first segment and 24→27 knots after re-lock, with two 0-knot readings coinciding with elevated jam checks. The 10 dB one-way penalty reduces detection range to about 0.32×.

### Damage echo grows with hull damage

The sonar equation's target-strength term increases the echo linearly with the target's damage fraction: a damaged submarine's anechoic coating is disrupted and its reflection strengthens, reaching about +10 dB at total loss, affecting real submarines only and not decoys. Combat logs segmented per torpedo confirmed that light, medium and total-loss tiers all land on the theoretical line, with hit counts matching sample counts exactly in every window. When a target is damaged its passive radiated noise rises in step, consistent with the active-side gain. Enhancement is only one term in the equation: a total-loss target at low source level and long range can still go undetected — it does not create detection from nothing.

### Two-stage decoy rejection

Active torpedoes show a complete two-stage behaviour against acoustic decoys in combat: fully fooled on first lock, then — after enough tracking periods accumulate — progressively seeing through the decoy by its range and tracking time during a second lock; once identified, that decoy is permanently ignored and the torpedo resumes searching for the real submarine. Point-blank decoys retain a minimum rejection probability, so no close-range deadlock occurs, and different decoys in the same engagement are judged independently. Rejection capability is graded continuously by weapon era — newer torpedoes suspect sooner and reject faster. The associated distances, durations and probabilities are game-balance design values.

### Verification summary

| Item                                       | Conclusion                                                                                                        | Status     |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- | ---------- |
| Detection probability converges with range | both chains' SNR fall with propagation loss, probability transitions smoothly through a sigmoid                   | Verified   |
| Temporal integration                       | weak contacts cross the threshold earlier under sustained observation, gain grows as `5·log₁₀`                    | Verified   |
| Speed division                             | active/passive SNR cross at a certain speed; active favours quiet targets                                         | Verified   |
| Surface duct gain                          | two combat environments measured +2.5 / +6.5 dB, implying a common ~12 dB ceiling                                 | Verified   |
| Sweep memory                               | accumulated confirmation survives beam gaps, successful confirmation can span a gap                               | Verified   |
| Passive penalty                            | applies to every sample, hit count matches sample count, 10 dB shrinks reach to ~0.32×                            | Verified   |
| Damage echo                                | echo gain grows linearly with damage fraction (about +10 dB at total loss), decoupled from the detection decision | Verified   |
| Decoy countermeasures                      | two-stage rejection with permanent immunity, capability graded by era                                             | Verified   |
| Land masking / convergence zone            | masking measured to lower SNR; CZ centres lie beyond torpedo engagement range and do not affect decisions         | Finalized  |
| Soft baffles (on by default)               | true gradient implemented, not part of routine verification                                                       | Unmeasured |
| L10-A cavitation source level              | noise steps up past the critical speed which scales by era; 1982 run Vc matches interpolation, +12 dB saturation  | Finalized  |
| L10-B probabilistic detection              | contact acquire / loss become sigmoid probabilities, removing flicker; retest showed no errors                    | Finalized  |
| L10-C continuous propagation               | layer and CZ gain made continuous; live in all 166 windows with no errors                                         | Finalized  |
| L11 radiation directivity                  | active-torpedo noise beamed along its sensor cone, decaying to baseline off-beam; verified in combat log          | Verified   |
| L12 frequency-band correction              | towed-VL passive boost, active M/H shorter but sharper, reading-panel sync; on by default                         | Verified   |
| L13 band-to-frequency calibration          | range-dependent absorption and band noise spectrum, both player and enemy; on by default                          | Verified,  |

---

---

## Development notes and diagnostics

The following integration and troubleshooting notes are not expanded in the release README.

### L12 implementation notes

- Bands are read reflectively from `DatabaseSonarData.sonarFrequencies`, case-insensitive; no effect when `sonarID < 0` or the array is empty.
- **A1 reads the towed-array ID from the listener's own `Vessel.databaseshipdata.towedSonarID`, not from the `CheckSingleSonar` `passiveSonarID` argument.** That argument is always the hull passive-sonar ID (band M/L, `isTowed=false`); the towed array's gain is added separately by the native `GetArrayBonus` `passiveArrayBonus` and never replaces the ID, so testing `passiveSonarID` for `isTowed && VL` would be permanently false. A1 also requires `towedArray.GetDeployed()`.
- A1/A3 inject at the passive SNR anchor (after L9-B), Vessel listeners only (submarine / surface ship), **sharing one transpiler** with L7/L9-B/L9-E/L11, each short-circuiting on its own switch.
- **A2 injects separately into `SensorManager.SonarCheck`'s player active SNR (`num8`)**, not into `CheckSingleSonar`'s active branch: the player's ping on an enemy goes through `SonarCheck`, while `CheckSingleSonar`'s player-vessel call sites always use `mode=0` (pure passive) and its `mode>0` branch only serves aircraft/sonobuoys. The earlier A2 hook on `CheckSingleSonar` left `mhR` permanently 0 even with active sonar on — now corrected. A2 uses its own transpiler matching the `GetActiveSonarNoise → stloc → ldloc → ldloc → add → stloc` sequence, with the second `ldloc` (an `ldsfld` at the enemy-active site) naturally excluding the enemy's active SNR.
- **L12-B acts on a separate chain**: the in-game sonar reading panel's A/P/T rows come from `SensorManager.SonarCheck` writing `SensorData.playerSignatureData[0/1/2]`, not `CheckSingleSonar`. The native T (towed) reading has two branches: when `passiveArrayBonus>0` it is `(passive + arrayBonus.y) × (arrayBonus.y / passiveArrayBonus)` (a deployed towed array with an unmet vanilla speed/depth/bearing gate gives `arrayBonus.y=0`, collapsing the reading to 0); when `passiveArrayBonus<=0` it is **hard-written to 0**. The latter is a static database value (towed-array passive sensitivity − hull passive sensitivity, clamped to 0) independent of deployment — this explains "towed array deployed but the in-game VL reading stays 0". L12-B injects at the reading write on **both branches**: if the player equips and deploys a towed-VL array, the T reading is lifted to at least `passive reading + TowedVlPassiveDb`, matching detection. Switch `ReadingBoostEnabled` defaults on and is independently disableable.
- Diagnostic line `L12[on/vl/mhR/mhP/pDb/aDb/tId/dep/rd/rb/ra/rc/rw]` per stats window: `vl` = towed-VL boosts, `mhR` = active M/H range penalties, `mhP` = precision compensations, `pDb/aDb` = latest passive/active-side dB correction, `tId` = listener's towed-sonar ID (-1 = none), `dep` = deployed, `rd/rb/ra` = reading-layer boost count and latest before/after readings, `rc` = total reading-layer calls, `rw` = last decision code (1=off/2=no vessel or ID/3=not deployed/4=not VL/5=native already high/6=boosted). Startup summary includes `L12 Band=`.

### L13 implementation notes

- **The global `attenuationFactor` field is not modified** (that would also affect L1 torpedo and L4 decoy TL). Four TL sites instead replace `ldfld attenuationFactor; ldloc distance; mul` with an `L13TlDb*()` call: `CheckSingleSonar` 2 sites (main equation + land masking), `SonarCheck` 2 sites (player main equation + enemy masking). The main equation uses `activeSonarID` when `mode>0`, otherwise `passiveSonarID` (with a deployed towed VL following L12-A1's `towedSonarID + GetDeployed()` test).
- **Global including enemies**: `CheckSingleSonar` is shared; the enemy masking site in `SonarCheck` derives the listener index from the following `enemyvesselsonlevel[j]` load. The player main site chooses the band by whether the player submarine is currently using active sonar.
- **Bidirectional TL split**: vanilla `SonarCheck` shares one TL variable across all four detection chains (player passive, player active, enemy passive, enemy active). These are now split into four independent calculations, each choosing the band by the **real listener and mode**: player passive uses the player's hull/towed VL, player active the player's active sonar, enemy passive the enemy's hull sonar, enemy active the enemy's active sonar. An enemy active ping is no longer misattributed to the player's passive chain; `ea` reflects the real enemy-active TL hits.
- Diagnostics `L13[on/tl/p/a/nz/b/al/dt/dn/pt/et/pn/en/pa/ea]`: `on` TL-correction switch, `tl` TL calls, `p/a` passive/active hits, `nz` ΔNL injections, `b` last band, `al` last `α_eff`, `dt` last TL change vs vanilla, `dn` last ΔNL; `pt/et` TL hits with player/enemy listener, `pn/en` ΔNL hits with player/enemy listener, `pa/ea` active TL hits for player/enemy listener (passive direction derived as `pt−pa` / `et−ea`). Startup summary includes `L13 BandHz=` and the `L13-split` four-chain injection result.

### Other diagnostics

- Engagement stats lines: sessions segmented as `T#N`, `END` summary on loss; L2 layer events as `LAYER±`; `Layer=` instantaneous layer gain, `d=` depression angle.
- L11 diagnostics `RadB[on/hits/fac/ratio/last]`: `hits` = directivity applications, `fac` = latest beam factor (1=full active / 0=passive baseline), `ratio` = latest normalized bearing ratio. In the retest `hits` grew 4→35, `fac` spanned 0–1, `ratio` spanned 0–3.25, with no Error / InvalidProgramException.
- L10-B retest (18:53): no Error, `patched SonarCheck` success, `SDet up` actually grew (`down=0` because the run stayed in the detected state). Only player-detects-enemy is changed (`SonarCheck` local 12); enemy-detects-player and `CheckSingleSonar` are untouched.

---

## Configuration

> **Default-switch policy**: all **gameplay feature switches default to on**, including L6 `UseEchoQualityGate`, L9 `SoftBaffles`, L10-B `SonarProbabilisticDetection`, L12 `BandEnabled`, and L13 `BandHzEnabled` / `NoiseSpectrumEnabled`. Only the two **diagnostic logging** switches `VerboseLog` and `ShowYearDiag` stay off by default to avoid log spam.

### General

| Key               | Default | Range | Description                                                                        |
| ----------------- | ------- | ----- | ---------------------------------------------------------------------------------- |
| `Enabled`         | `true`  | —     | Master switch; off keeps both gates vanilla.                                       |
| `EdgeStartRatio`  | `0.7`   | 0–1   | L0: normalized angle-ratio threshold; center below it is 100% detected.            |
| `EdgeBaseChance`  | `0.35`  | 0–1   | L0: single-pass detection probability at the beam edge, rising to 1 toward center. |
| `DistanceGrading` | `true`  | —     | L0: enable range grading; off keeps the vanilla hard cutoff.                       |
| `Layer1Chance`    | `0.5`   | 0–1   | L0: detection probability one range-grade out.                                     |
| `Layer2Chance`    | `0.2`   | 0–1   | L0: detection probability two or more range-grades out.                            |

### L1 SNR

| Key                       | Default     | Range             | Description                                                                                                                                                                                                      |
| ------------------------- | ----------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DetectionModel`          | `Empirical` | `Empirical`/`Snr` | Detection model: L0 gates / L1+L2 sonar equation.                                                                                                                                                                |
| `SnrThreshold`            | `10`        | −100–200          | Detection threshold DT (dB); SNR equal to it gives P=50%.                                                                                                                                                        |
| `SnrSoftness`             | `4`         | 0.1–50            | Sigmoid softness (dB); smaller is steeper.                                                                                                                                                                       |
| `SnrReceiverSensitivity`  | `38.02`     | 0–200             | Torpedo seeker equivalent receiver sensitivity (dB). Two-constraint calibration; effective value ≈29.06 for a 1982-era weapon after grading.                                                                     |
| `SnrSensitivityOffset`    | `0`         | −100–200          | Fine offset on top of sensitivity (dB).                                                                                                                                                                          |
| `SeekerHardRangeFactor`   | `4.0`       | 1–20              | Adaptive hard gate = this torpedo's native SensorRange × factor; per-torpedo envelope.                                                                                                                           |
| `SeekerSoftRangeFactor`   | `2.0`       | 1–20              | Adaptive soft start = native SensorRange × factor.                                                                                                                                                               |
| `SeekerHardRangeMeters`   | `8000`      | 500–50000         | Fallback hard cutoff (m), used only if SensorRange reading fails.                                                                                                                                                |
| `SeekerSoftRangeMeters`   | `4000`      | 200–50000         | Fallback soft start (m), used only if SensorRange reading fails.                                                                                                                                                 |
| `SeekerSoftAttenDb`       | `0`         | 0–60              | Extra SNR penalty over soft start→hard gate (dB); default 0 means the band relies on propagation loss alone. Stacks independently with the soft-gate penalty; setting 0 does not affect the latter. See L4 text. |
| `UseNativeRangeWhenShort` | `true`      | —                 | L4 soft gate: pass over-range targets to SNR with a soft penalty, compensated by integration gain; `false` restores the native hard cutoff.                                                                      |
| `OverRangeMaxPenaltyDb`   | `6`         | 0–40              | L4: max soft penalty at the adaptive hard gate (dB); should be ≤ `MaxIntegrationGainDb`.                                                                                                                         |
| `SurfaceUseSnrGate`       | `true`      | —                 | L4: surface ships (CAPITAL/ESCORT/MERCHANT) also use the L1/L5 SNR soft range gate and probability decision; `false` restores the native geometry hard gate (a full-speed surface ship is detected only within ~1 km). BIOLOGIC/OILRIG are unaffected. |
| `UseOwnNoise`             | `true`      | —                 | L4-A: fold torpedo speed into the noise floor.                                                                                                                                                                   |
| `OwnNoiseDbAtFullSpeed`   | `4`         | 0–40              | L4-A: full-speed self-noise (dB), scaled linearly with speed.                                                                                                                                                    |
| `OwnNoiseReferenceKnots`  | `40`        | 1–120             | L4-A: full-speed reference (knots).                                                                                                                                                                              |
| `SnrUseAnglePattern`      | `true`      | —                 | Only effective in the sonar-equation model: lowers signal strength by off-axis angle; no effect on the empirical-gate model, and never stacked with it. See L1 text.                                             |
| `SnrAngleAttenuationDb`   | `12`        | 0–60              | Extra SNR loss at the beam edge (dB), growing with the square of the off-axis angle; largest at the edge.                                                                                                        |

### L2 Propagation

| Key                  | Default | Range | Description                                      |
| -------------------- | ------- | ----- | ------------------------------------------------ |
| `UseLayerBonus`      | `true`  | —     | Add native layer/duct gains.                     |
| `UseConvergenceZone` | `true`  | —     | Add native convergence-zone/bottom-bounce gains. |

### L3 Propagation

| Key                      | Default | Range   | Description                                                                         |
| ------------------------ | ------- | ------- | ----------------------------------------------------------------------------------- |
| `UseLandMasking`         | `true`  | —       | L3-A: add native land-masking penalty.                                              |
| `UseTemporalIntegration` | `true`  | —       | L3-B: master switch; off returns to memoryless per-frame decisions.                 |
| `SampleInterval`         | `2`     | 0.05–30 | L3-B: dwell period (s) between independent decisions. Real passive dwell is 1–10 s. |
| `MaxIntegrationGainDb`   | `10`    | 0–40    | L3-B: integration gain cap (dB).                                                    |
| `DetectionHoldTime`      | `1`     | 0–60    | L3-B: forced-pass hold after acquisition (s), preventing flicker.                   |
| `ResetTimeout`           | `12`    | 0.5–120 | L3-B: seconds of contact loss before clearing accumulation.                         |
| `ConfirmCountEnabled`    | `true`  | —       | L3-C: master switch; off returns to single-dwell detection. Ships only.             |
| `ConfirmNearCount`       | `2`     | 1–60    | L3-C: successful dwells required inside the soft gate.                              |
| `ConfirmFarCount`        | `8`     | 1–60    | L3-C: successful dwells required at the hard gate.                                  |
| `SweepMemoryTimeout`     | `45`    | 0.5–300 | L3-C: sweep memory (s); must exceed the ~27 s sweep-out interval.                   |

### L5 Active

| Key                       | Default | Range    | Description                                                                       |
| ------------------------- | ------- | -------- | --------------------------------------------------------------------------------- |
| `Enabled`                 | `true`  | —        | L5 master switch; off returns to pure passive.                                    |
| `DefaultSonarOutputDb`    | `205`   | 0–300    | Default active source level (dB).                                                 |
| `DefaultTargetStrengthDb` | `25`    | -50–100  | Default target reflection strength (dB).                                          |
| `DefaultSensitivityDb`    | `20.5`  | -100–100 | Default active sensitivity addend (dB).                                           |
| `UseTargetReflection`     | `true`  | —        | Read TS from target hull `ActiveSonarReflection`, falling back to weapon TS.      |
| `UseWeaponOverrides`      | `true`  | —        | Read active sonar custom keys from weapons.txt.                                   |
| `UseEchoOnly`             | `true`  | —        | Active torpedoes use only active echo SNR; off returns to `max(passive, active)`. |
| `DecoyUseSnrGate`         | `true`  | —        | Decoys also go through the SNR gate.                                              |
| `DecoyGateSourceLevelDb`  | `170`   | 0–250    | Decoy equivalent radiated source level (dB) in the passive equation.              |
| `DecoyGateTSdB`           | `30`    | -100–100 | Decoy equivalent echo TS (dB) in the active equation.                             |

### L6 Countermeasures

| Key                                                            | Default | Range    | Description                                                                                                        |
| -------------------------------------------------------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------ |
| `Enabled`                                                      | `true`  | —        | L6 master switch; off keeps vanilla guaranteed jamming.                                                            |
| `UseAdaptiveDecision`                                          | `true`  | —        | Enable range + lock duration + period criterion; off returns to the legacy criterion.                              |
| `DecisionIntervalSeconds`                                      | `2`     | 0.5–30   | Interval (s) between rejection decisions for a pair.                                                               |
| `DistanceFactorStepMeters`                                     | `1000`  | 10–20000 | Distance factor +0.1 per this many meters, saturating at 10 km.                                                    |
| `MinDistFactor`                                                | `0.1`   | 0–1      | Distance-factor floor preventing contact-range deadlock.                                                           |
| `FirstLockImmunePeriods`                                       | `8`     | 0–60     | First-lock immunity periods during which no rejection occurs.                                                      |
| `QuadraticFullPeriod`                                          | `8`     | 1–60     | Period at which the time factor reaches 100%.                                                                      |
| `RelockGapSeconds`                                             | `6`     | 0.5–120  | Gap above which a new lock is counted, retaining accumulated periods.                                              |
| `StateTimeoutSeconds`                                          | `60`    | 10–600   | Unchecked state older than this is cleaned up.                                                                     |
| `DeficitMarginDb`                                              | `8`     | -50–100  | Legacy: how much stronger than the decoy the real hull echo must be.                                               |
| `DeficitSoftnessDb`                                            | `5`     | 0.5–50   | Legacy sigmoid softness.                                                                                           |
| `FixedRejectChance`                                            | `-1`    | -1–1     | Legacy only: ≥0 fixes the rejection probability.                                                                   |
| `UseEchoQualityGate`                                           | `true`  | —        | Legacy: add an absolute echo-SNR quality gate, on by default; turn off if rejection stops after calibrating SL/NL. |
| `RejectNoisemaker` / `RejectTowedDecoy` / `RejectTorpedoDecoy` | `true`  | —        | Whether active torpedoes reject each of the three decoy types.                                                     |

### L7 Passive Mode

| Key                         | Default | Range | Description                                                                                                           |
| --------------------------- | ------- | ----- | --------------------------------------------------------------------------------------------------------------------- |
| `Enabled`                   | `true`  | —     | L7 master switch.                                                                                                     |
| `StealthReductionDb`        | `30`    | 0–200 | Passive torpedo radiated-noise reduction (dB); the compressed-scale threshold is only 10 dB, so 30 is strong stealth. |
| `StealthExcludeDecoy`       | `true`  | —     | Whether decoy types are excluded from stealth.                                                                        |
| `PassiveDetectionPenaltyDb` | `10`    | 0–100 | Passive torpedo own-detection SNR penalty (dB); does not affect triggered active torpedoes.                           |

### L8 EccmProfile

| Key                         | Default         | Range     | Description                                                     |
| --------------------------- | --------------- | --------- | --------------------------------------------------------------- |
| `Enabled`                   | `true`          | —         | L8 master switch; off uses the global baseline for all weapons. |
| `YearMin` / `YearMax`       | `1955` / `2030` | 1900–2100 | Service years mapped to ECCM strength 0 / 1.                    |
| `ImmuneSpan`                | `4`             | 0–20      | First-lock immunity adjustment span (periods).                  |
| `FullPeriodSpan`            | `4`             | 0–20      | Full-period adjustment span (periods).                          |
| `DistanceStepScaleSpan`     | `0.5`           | 0–0.9     | Distance-step scale adjustment span.                            |
| `GateSourceLevelSpanDb`     | `8`             | 0–40      | Decoy passive-gate source level adjustment (dB).                |
| `GateTargetStrengthSpanDb`  | `6`             | 0–40      | Decoy active-gate TS adjustment (dB).                           |
| `SonarOutputSpanDb`         | `20`            | 0–60      | Active source-level era decay (dB).                             |
| `SonarSensitivitySpanDb`    | `8`             | 0–40      | Active sensitivity era decay (dB).                              |
| `SonarTargetStrengthSpanDb` | `6`             | 0–40      | TS fallback era decay (dB).                                     |

A weapon block can override the built-in year table with `EccmYear=<year>`, and calibrate active sonar with `ActiveSonarOutput` / `ActiveTargetStrength` / `ActiveSonarSensitivity`.

### L9 Submarine Sonar

| Key                      | Default | Range   | Description                                                  |
| ------------------------ | ------- | ------- | ------------------------------------------------------------ |
| `PassiveTmaEnabled`      | `true`  | —       | Submarine passive integration master switch.                 |
| `TmaDwellSeconds`        | `2`     | 0.5–30  | Integration dwell period (s).                                |
| `TmaMaxGainDb`           | `10`    | 0–40    | Integration gain cap (dB).                                   |
| `TmaResetTimeout`        | `12`    | 2–300   | Seconds of contact loss before clearing accumulation.        |
| `TmaTorpedoFilter`       | `true`  | —       | L9-C: shorter dwell and lower gain cap for torpedo contacts. |
| `TmaTorpedoDwellScale`   | `0.5`   | 0.1–1   | Torpedo dwell multiplier.                                    |
| `TmaTorpedoGainScale`    | `0.4`   | 0–1     | Torpedo gain-cap multiplier.                                 |
| `SoftBaffles`            | `true`  | —       | L9-D: soften the stern-baffle hard boundary, on by default.  |
| `BaffleStartDeg`         | `150`   | 100–179 | L9-D: bearing at which the gradient starts.                  |
| `BaffleMaxPenaltyDb`     | `300`   | 6–300   | L9-D: max baffle penalty (dB).                               |
| `FixActiveDamagePenalty` | `true`  | —       | L9-E: fix the native active-branch damage-penalty bug.       |


### L10-A Cavitation: critical-speed correction

|                                                                                   |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------------------------------------------- | - | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| In epicmod the cavitation noise amplitude is `100/knots` (\`noiseFromCavitation/( | z | ×2)`) and decreases as speed rises — the opposite of the real jump a submarine produces once it passes its no-cavitation speed; pure vanilla instead adds a fixed `+20 dB\`, independent of speed. This correction changes the epicmod addition to: add no noise below the critical speed and ramps linearly to a fixed increment over a few knots above it, while keeping the game's depth-based cavitation test. Player ships and torpedoes share the same radiated-noise calculation, so the change applies to both consistently. Enabled by default. |

Early Cold War nuclear submarines were quiet only up to about 4 kn at periscope depth, and the 667A Yankee class showed tip-vortex cavitation at 7 kn. A declassified CIA 1969 assessment of the 627 class recorded +12 dB narrowband and +14 dB broadband when speed rose from 6–7 to 12–15 kn. As hull and propulsion design improved, the no-cavitation threshold rose as well; the critical speed therefore scales from an early anchor to a late anchor by mission year. The goal is to stay quiet at low speed and become easier to lock passively once cavitating; the 15 kn active/passive crossover is not a calibration target.

**Mission year is read from the instance, not the type**: both date fields (`LevelLoadData.date`, `EventManager.currentFullDate`) are instance fields. An earlier build called `GetValue(null)` (the static-field form) on them, which throws `TargetException` and was silently swallowed — so every mission fell back to 1982 and era scaling never actually took effect. It now walks the native static singleton `UIFunctions.globaluifunctions`: primary `.levelloadmanager.levelloaddata.date` (the mission `Date=` line), fallback `.campaignmanager.eventManager.currentFullDate` (campaign calendar); `GetValue(null)` is used only on the static `globaluifunctions`. Field names are identical in both dlls, all access is by reflection with no compile-time dependency, and the parsed year is cached by date text (a new mission's different text recomputes it). The `yr=` diagnostic in the stats line now shows the real mission year.

**Works with the vanilla dll alone**: L10-A references no epicmod-only members. Hull type (used to pick the Vc anchor) is read by reflection from epicmod's `DatabaseShipData.isDiesel`; in a pure-vanilla environment where that field is absent, it falls back to the native `DatabaseShipData.submergedspeed` (nuclear boats ≥22 kn, diesels 17–20 kn; threshold 22 kn). The transpiler uses the first `add` after the `ldfld` as its end anchor, so both IL variants patch correctly — vanilla (fixed +20, no div) and epicmod (decreasing, with div). The L10-A code was extracted and compiled against the native `Assembly-CSharp.bak` with 0 errors and 0 warnings. The L5/L8 weapon override tables now also read epicmod's `GameDataManager.searchFolders` by name; in a pure-vanilla environment where it is absent, overrides are skipped and the built-in year table/defaults still apply.

| Key                               | Default         | Range     | Description                                                                |
| --------------------------------- | --------------- | --------- | -------------------------------------------------------------------------- |
| `CavitationModel`                 | `true`          | —         | Master switch; off restores the original effect.                           |
| `CavJumpDb`                       | `12`            | 0–60      | Full increment (dB), at the scale measured on early nuclear boats.         |
| `CavRampKnots`                    | `3`             | 0.1–30    | Knots past the critical speed needed to reach the full increment.          |
| `CavCriticalKnotsNuclear`         | `7`             | 0–40      | Early-era no-cavitation speed for nuclear-powered boats (kn).              |
| `CavCriticalKnotsDiesel`          | `6`             | 0–40      | Early-era no-cavitation speed for diesel boats (kn).                       |
| `CavEraScaling`                   | `true`          | —         | Raise the critical speed by mission year; off keeps the early value fixed. |
| `CavEraYearMin` / `CavEraYearMax` | `1955` / `2005` | 1900–2100 | Years for the early/late anchors.                                          |
| `CavEraYearFallback`              | `1982`          | 1900–2100 | Year used when the mission date cannot be read.                            |
| `CavCriticalKnotsNuclearLate`     | `10`            | 0–40      | Late-era anchor for nuclear boats (kn), conservative design judgement.     |
| `CavCriticalKnotsDieselLate`      | `8`             | 0–40      | Late-era anchor for diesel boats (kn), conservative design judgement.      |

Detectability below the quiet speed is unchanged; targets above it become easier to detect passively. For 1955/1982/2005, nuclear critical speed is about 7.0/8.6/10.0 kn and passive first dominates at about 9/10/12 kn. No sensitivity recalibration is required.

### L10-B Probabilistic ship sonar detection (optional)

The game uses a fixed threshold to decide whether the player detects an enemy ship, so contacts near the threshold flicker repeatedly. This option replaces that with a statistical decision: contacts are acquired and lost with sigmoid-based probabilities while preserving the vanilla two-threshold hysteresis, making contact changes smoother. **Only the player's own sonar contacts change**; the enemy detecting the player and torpedoes are untouched. On by default (set `SonarProbabilisticDetection=false` to restore vanilla behavior).

| Key                           | Default | Range  | Description                                                                                                             |
| ----------------------------- | ------- | ------ | ----------------------------------------------------------------------------------------------------------------------- |
| `SonarProbabilisticDetection` | `true`  | —      | Master switch, on by default; probabilistic player detection, off = vanilla.                                            |
| `SonarDetectSoftness`         | `4`     | 0.1–50 | Transition softness in dB. Smaller = closer to a hard threshold; larger = smoother.                                     |
| `SonarDetectDisableJitter`    | `true`  | —      | Suppress the game's convergence-zone amplitude jitter while probabilistic detection is on, avoiding stacked randomness. |


### L10-C Continuous layer and convergence-zone gain

The game quantizes layer and convergence-zone gain into discrete steps, so contact solution quality jumps at boundaries. This option replaces them with continuous curves: a smooth pitch ramp for cross-layer and a Gaussian main lobe for the convergence zone. Same-layer full value and bottom-bounce behaviour stay vanilla. Player ships, enemy ships and torpedoes share the same gain methods and all inherit the change. Enabled by default.

| Key                     | Default | Range    | Description                                                                                                                       |
| ----------------------- | ------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `ContinuousPropagation` | `true`  | —        | Master switch; off restores the vanilla stepped values.                                                                           |
| `CzGaussianWidth`       | `0.1`   | 0.02–0.5 | Gaussian main-lobe width as a fraction of the convergence-zone distance. 0.1 matches the vanilla window; smaller = narrower lobe. |


### L11 Active Radiation

| Key                      | Default | Range  | Description                                                                             |
| ------------------------ | ------- | ------ | --------------------------------------------------------------------------------------- |
| `ActiveRadBeamEnabled`   | `true`  | —      | L11 master switch. Off = active-torpedo radiated noise fully vanilla (omnidirectional). |
| `ActiveRadBeamCoreRatio` | `0.7`   | 0–5    | Bearing-ratio core; `ratio ≤ this` hears full active noise.                             |
| `ActiveRadBeamTailRatio` | `0.5`   | 0.01–5 | Rolloff width in ratio units; larger = wider transition.                                |

### L12 Frequency Band

| Key                   | Default | Range | Description                                                                                                        |
| --------------------- | ------- | ----- | ------------------------------------------------------------------------------------------------------------------ |
| `BandEnabled`         | `true`  | —     | L12 master switch, on by default; off = vanilla frequency-agnostic equations.                                      |
| `TowedVlPassiveDb`    | `6`     | 0–30  | Towed-VL passive bonus (dB); larger = quieter submarines detected farther; also the reading-panel boost amount.    |
| `ActiveMhRangeDb`     | `6`     | 0–30  | Active M/H range penalty (dB); larger = shorter detection range.                                                   |
| `ActiveMhPrecisionDb` | `4`     | 0–30  | Active M/H precision compensation (dB); larger = faster, sharper solution.                                         |
| `ReadingBoostEnabled` | `true`  | —     | Make the sonar reading panel's towed (T) row reflect the gain of a deployed towed-VL array; off = vanilla reading. |

### L13 Band Hz

| Key                                                        | Default                          | Range | Description                                                                                                                                    |
| ---------------------------------------------------------- | -------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `BandHzEnabled`                                            | `true`                           | —     | L13 range-dependent absorption master switch, on by default; on = neutralise L12's two fixed-dB range corrections.                             |
| `Scale`                                                    | `0.2`                            | 0–1   | Scaling of the absorption offset from vanilla. 0 = vanilla, 1 = full physical values (not recommended).                                        |
| `HzVL` / `HzL` / `HzM` / `HzH`                             | `50` / `1000` / `5000` / `25000` | —     | Representative frequencies for calibration only; **changing them does not affect detection** — the four `Alpha*DbKm` values below take effect. |
| `AlphaVLDbKm` / `AlphaLDbKm` / `AlphaMDbKm` / `AlphaHDbKm` | `0` / `0.07` / `0.38` / `3.5`    | —     | Absorption coefficients at those frequencies (dB/km).                                                                                          |
| `NoiseSpectrumEnabled`                                     | `true`                           | —     | L13 frequency-dependent ambient-noise spectrum, on by default, independent of absorption.                                                      |
| `NoiseScale`                                               | `0.2`                            | 0–1   | Scaling of the band noise offsets.                                                                                                             |
| `NoiseVLDb` / `NoiseLDb` / `NoiseMDb` / `NoiseHDb`         | `6` / `0` / `-4` / `-8`          | —     | Noise offsets relative to L before scaling.                                                                                                    |

### weapons.txt custom keys (syntax and precedence)

`UseWeaponOverrides` (active sonar) and `EccmYear` (era grading) follow the same `weapons.txt` parsing rules. All four keys go inside the target weapon's `WeaponObjectReference` block; key names are case-insensitive and the vanilla parser ignores unknown keys:

```
WeaponObjectReference=<prefab>
ActiveSonarOutput=<absolute dB>
ActiveTargetStrength=<dB>
ActiveSonarSensitivity=<dB>
EccmYear=<service year>
```

| Key                      | Meaning                                                                   | Fallback when absent                                          |
| ------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `ActiveSonarOutput`      | active sonar source level (absolute dB)                                   | `DefaultSonarOutputDb`                                        |
| `ActiveTargetStrength`   | weapon-side target strength (used when the real target TS cannot be read) | `DefaultTargetStrengthDb`                                     |
| `ActiveSonarSensitivity` | active sensitivity addend                                                 | `DefaultSensitivityDb`                                        |
| `EccmYear`               | service year → ECCM strength                                              | built-in year table; unlisted weapons use the global baseline |

Precedence: (1) earlier search folders (override) win first-come, later duplicate keys for the same weapon are ignored; (2) a key absent from the block falls back to its matching `Default*` config value, and an absent `EccmYear` falls back to the built-in year table; (3) era decay applies on top of the weapon value rather than replacing it — `effective = weapon value or default − (1−s)·Span`, so 2030 (`s=1`) keeps the original value and older weapons lose more; (4) `UseWeaponOverrides=false` disables only the three `ActiveSonar*` keys, while `EccmEnabled=false` disables `EccmYear` and era grading — the two switches are independent. In short, `EccmYear` sets the decay amount and the weapon block sets the starting baseline; `EccmYear` overrides the built-in year table, not the weapon's sonar values.

> BepInEx `Config.Bind` prefers the value already present in the `.cfg` file: changing a source default does not override an existing config. Sync the cfg manually or delete it to let the plugin regenerate it.

## Build from source

Edit the four `HintPath` entries in `ConformalSonar.csproj` to point at your own Cold Waters and BepInEx installations, then:

```bat
dotnet build -c Release
```

Output is `bin/ConformalSonar.dll`. Requires a .NET SDK supporting `net35` and the `Microsoft.NETFramework.ReferenceAssemblies.net35` package.

## Known limitations

**Switch-boundary behavior.** All settings are read at plugin startup; changing the detection model or disabling a layer requires a game restart to take effect — editing the config file while running does not change decisions immediately. The following combinations were checked against the source, and all boundaries behave correctly:

- **Switching detection model (`DetectionModel`)**: `Empirical` and `Snr` are mutually exclusive branches, so a switch cleanly separates the decision paths and the two never run at once. Accumulated state from the previous model is not carried over: it resets on timeout and rebuilding starts from zero; scene changes also clear it. Diagnostic contact counters may briefly retain pre-switch values, but they do not participate in detection and are cleared on restart.
- **Disabling temporal integration (`UseTemporalIntegration=false`)**: falls back to memoryless per-frame single-roll decisions, and cumulative confirmation, which depends on temporal integration, stops applying. Re-enabling starts accumulation from zero, independent of the pre-disable state.
- **Disabling cumulative confirmation (`ConfirmCountEnabled=false`)**: the confirmation target drops to one and sweep memory is switched off, degenerating to a single decision for detection. Decoy rejection does not use this path and is unaffected.
- **Disabling the active sonar equation (`Enabled=false` in the L5 section)**: only passive detection remains, and the better-of-active/passive selection is skipped as well. Note that the active echo criterion used by decoy rejection is an independent mechanism and is **not** disabled with L5 — this is intentional separation, not an overlooked switch.
- **Disabling decoy countermeasures (`Enabled=false` in the L6 section)**: the patches are not installed at load time and the rejection check returns early, so behavior falls back completely to the native decoy effect.
- **Disabling era grading (`Enabled=false` in the L8 section)**: all weapons fall back to global baseline values, with no era-based reduction or offset and no division-by-zero or out-of-range risk. Weapon sonar values in `weapons.txt` are read through a separate path and remain effective regardless of this switch.
- `Empirical` gates have no temporal throttling and roll dice every frame; lingering at the edge/over-range zone will eventually detect the target, only more slowly. Temporal integration applies only in `Snr` mode.
- Land masking triggers only when land lies between torpedo and target; no trigger in open water is normal.
- Detection state is keyed by (torpedo instance × target instance) and dead contacts are cleaned periodically; scene changes reset accumulation. L3-C depends on `UseTemporalIntegration=true`.
- Enhancements apply only to underwater targets (`shipType == "SUBMARINE"`), deliberately leaving anti-ship/decoy behavior unchanged.
- Source level relies on `GetVesselNoiseLevel`, designed for player sonar; it can produce a bimodal noise level for some targets — a property of the game data.
- Convergence zones are terrain- and seed-generated and are not present every mission.
- L9-A (active-sonar TS fix, `ActiveTargetTsFix`) is deprecated and removed from the code: an early version injected a "use the target's real TS" fix into `CheckSingleSonar`'s `targetStrength`, but testing confirmed it was a no-op. The real path for a player's active ping on an enemy ship is `SensorManager.SonarCheck()`, which already uses the enemy ship's real `activesonarreflection` natively (an enemy ping on the player uses the player sub's TS, also correct); all 7 `CheckSingleSonar` call sites pass the player's own sub, a torpedo, or a weapon as contact — never an enemy ship, so the fix has been reverted.
- Tested on Cold Waters with Unity 5.4 / Mono / x86 and BepInEx 5.4.23.6.

## License

MIT
