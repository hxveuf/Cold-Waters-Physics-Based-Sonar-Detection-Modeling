# Cold Waters Physics-Based Sonar Detection Modeling

[中文](README.release.md) · [Technical whitepaper](TECHNICAL.en.md)

A BepInEx plugin for Cold Waters that upgrades torpedo detection of **underwater targets** from the vanilla "angle window + hard range cutoff" to **sonar-equation-driven probabilistic detection**, and improves the submarine's own sonar, active-torpedo radiation and frequency-dependent propagation along the way.

## Quick look

- **What the mod does**:
  1. A physics-based underwater acoustics model, with gameplay-minded trade-offs, focused on the underwater part of the game.
  2. Torpedoes: no longer detect targets by "suddenly" appearing at a fixed range. Detection now weighs target noise, range, sea state, terrain and weapon era; weak contacts surface gradually as observation continues. Active and passive torpedoes have clearer roles — active sonar excels against quiet submarines, passive against noisy ones. Active pinging is no longer an underwater beacon: the beam is focused ahead of the seeker, so submarines off the flank are less likely to hear it. Torpedoes are also smarter about recognizing sonar decoys on their own.
  3. Submarines: all weak contacts accumulate and become easier to detect over time; cavitation penalties are heavier and stern baffles are improved. Sonar now computes in-water attenuation for the VL / L / M / H bands — VL / L attenuate slowly and carry farther, M / H attenuate faster and carry less far.
- **Easier or harder**: overall, harder. It stays close to real physics, so submarine tactics lean quiet and passive — first to detect means first to strike, and fighting outnumbered becomes difficult.
- **Prerequisite**: everything works in the vanilla game except towed-array features (L12-A1 towed-VL passive boost, L12-B towed readout lift, the L13 parts that reuse the towed-deployment check, and the tactical-map sonar range overlay (UI) passive-ring growth animation on towed-array deployment), which **require Epic Mod as a prerequisite**. Without Epic Mod, only those towed-array features stop working (the map's passive ring stays at the hull-sonar radius).
- **Fully reversible**: every layer has its own switch; turning one off restores vanilla behavior.

## What it changes

| Scope                    | Change                                                                                                                                                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Torpedo seeker (L0-L8)   | probability-gate / sonar-equation models; propagation, land masking, temporal integration, soft range gate, self-noise, active echo; decoy countermeasures and era grading                                                             |
| Submarine sonar (L9)     | passive temporal integration (TMA), torpedo-target filtering, soft stern baffles, damage-penalty fix                                                                                                                                   |
| Listener sonar (L10-L13) | cavitation makes fast targets easier to detect passively, smoother contact decisions, continuous layer/CZ gain; active-torpedo radiation follows the beam; frequency bands affect range; range-dependent absorption and noise spectrum |
| Tactical-map sonar range overlay (UI) | overlays the **stable-contact ranges** of your own passive/active sonar and the torpedo seeker's sonar; the passive ring smoothly grows/shrinks as the towed array is deployed/stowed; enemy contacts solved above 75% show passive and active sonar ranges             |

![Layer interaction diagram](docs/model-layers-overview.en.svg)

For full mechanisms, equations and verification logs see the [technical whitepaper](TECHNICAL.en.md).

## Default switches

| Feature                                                          | Switch                              | Default |
| ---------------------------------------------------------------- | ----------------------------------- | ------- |
| Master switch                                                    | `[General] Enabled`                 | on      |
| Detection model                                                  | `DetectionModel`                    | `Snr`   |
| Propagation / integration / soft gate / active in sonar equation | per `Use*`                          | on      |
| Decoy countermeasures                                            | L6 `Countermeasures`                | on      |
| Era grading                                                      | L8 `EccmProfile`                    | on      |
| Submarine passive integration                                    | L9 `PassiveTmaEnabled`              | on      |
| Soft stern baffles                                               | L9 `SoftBaffles`                    | on      |
| Cavitation source level / continuous propagation                 | L10-A / L10-C                       | on      |
| Probabilistic ship detection                                     | L10-B `SonarProbabilisticDetection` | on      |
| Active-torpedo radiation directivity                             | L11 `Active Radiation`              | on      |
| Frequency-band / band-to-Hz correction                           | L12 / L13                           | on      |
| Surface-ship sonar-equation detection                            | `SurfaceUseSnrGate`                 | on      |
| Absolute echo-quality gate (legacy criterion)                    | L6 `UseEchoQualityGate`             | on      |
| Tactical-map sonar range overlay (UI)                            | `Enabled`                       | on      |

> Note: all **gameplay feature switches** in the table and in the generated cfg now default to **on** (including L6 `UseEchoQualityGate`, L9 `SoftBaffles`, L10-B, L12 `BandEnabled`, L13 `BandHzEnabled` / `NoiseSpectrumEnabled`). Only the two **diagnostic logging** switches `VerboseLog` and `ShowYearDiag` stay off by default to avoid log spam. Earlier text describing these as "off by default / zero regression" is outdated — this table takes precedence.

All config keys, defaults and ranges are in the [whitepaper - Configuration](TECHNICAL.en.md#configuration).

## Installation

1. Install BepInEx 5.4.x (Unity Mono x86).
2. Copy `ConformalSonar.dll` into `Cold Waters/BepInEx/plugins/`.
3. Launch once to generate `BepInEx/config/com.yuyu.coldwaters.conformalsonar.cfg`, adjust as needed, then restart (config is read in `Awake()`, not at runtime).

**Uninstall**: delete `ConformalSonar.dll` and the `.cfg` above; the game returns to vanilla.

**Back to vanilla only**: set `Enabled=false` to disable all enhancements at once.

**Build from source**: see [whitepaper - Build from source](TECHNICAL.en.md#build-from-source) (edit 4 `HintPath` entries to your install paths).

## Compatibility

- Tested on Cold Waters with Unity 5.4 / Mono / x86 and BepInEx 5.4.23.6.
- The L8 weapon service-year table is transcribed from epicmod `weapons.txt` comments. **Epic Mod is not required** - the table is built in, and a weapon block can override it with `EccmYear` (see [whitepaper - L8](TECHNICAL.en.md#l8)). Other mods that also patch `SensorManager` / `weapons.txt` may conflict; decide per your setup.
- **L12's towed-array (VL band) changes require Epic Mod**: L12-A1 towed-VL passive boost and L12-B towed readout lift read the towed-array deployment state from `VesselMovement.towedArray`, which only exists in epicmod; without it these do nothing in a vanilla setup. A2 active M/H range penalty and A3 precision compensation do not depend on Epic Mod and still work.
- Interfaces directly with game assemblies (reflection + per-pair state), no network access; overhead is negligible at normal engagement scale.

## FAQ

**Q: The game got harder — what can I do?**  
A: All config lives in `BepInEx/config/com.yuyu.coldwaters.conformalsonar.cfg`; changes need a restart. To **boost your detection of enemies**: set `DetectionModel` to `Snr` and raise `SnrReceiverSensitivity` (e.g. 38→48) or `SnrSensitivityOffset`, so enemy ships and subs are found sooner; raising `TowedVlPassiveDb` detects quiet subs farther (needs Epic Mod + a deployed towed array). If era grading is holding detection back, set `Enabled=false` in the `[L8 EccmProfile]` section or give the weapon `EccmYear=2030`. To **reduce your own detectability**: lower `CavJumpDb` (default 12) or raise `CavCriticalKnotsNuclear` / `CavCriticalKnotsDiesel` so your ships only cavitate at higher speeds and stay hidden from passive sonar at quiet speeds; or set `CavitationModel=false` to turn off the cavitation fix entirely. All defaults and ranges are in the [whitepaper - Configuration](TECHNICAL.en.md#configuration).

**Q: What are the new circles and sectors on the tactical map?**  
A: They show your own and your torpedoes' sonar **stable-contact ranges** (tactical-map sonar range overlay, standalone UI part) — where the signal falls to the SNR gate (default 10 dB, the native classic detection threshold). The faint cyan ring is passive sonar (50% opaque, a rough-bearing hint only; deploying the towed array smoothly grows it and blends it to steel blue, stowing shrinks it back), the translucent amber sector is active sonar (one outbound wave per native ping, with an inward echo only when a target is inside the sector and range, drawn at half the outbound opacity), and the coral ripples are torpedo seekers (one wave per real ping, several coexisting at close range so none is overwritten; active torpedoes return only on a hit, passive ones only receive on a hit; waves propagate at 1500 m/s folded into the map). The circle around an enemy is its exposure radius, linked to your sonar mode: a grey-teal circle from your own radiated noise while you are passive, smoothly blending (~1.2 s) into a mauve ping-warning ring when you switch active sonar on (it detects you at the 10 dB gate). The red-orange sector is that enemy's active-sonar envelope with the same outbound/return wave design. Both enemy shapes appear only when the in-game contact solution is above 75%, at 30% opacity. They are solved live from the current sonar equation, using this vessel's own sonar parameters by default (`AdaptiveSensorParams=true`; set false for fixed calibrated values), and are **drawing only — no detection decision is changed**. To hide them, set `[Map Sonar Range Overlay] Enabled=false`.

**Q: Can't passive torpedoes find targets?**  
A: Passive sonar is not suited to detecting quiet targets. If an enemy sub is running quietly at around 5 kn, the torpedo may need to close to within 1 km.

**Q: Changed a config but nothing happened?**  
A: All config is read at startup; restart the game.

**Q: Will decoys fool a torpedo forever?**  
A: No. A decoy that has locked onto as a real ship raises the rejection probability progressively; once rejected it is permanently ignored by that torpedo.

**Q: Does it affect surface ships, wakes or other torpedoes?**  
A: Surface-ship sonar works. As torpedo targets, surface ships also use the sonar-equation detection by default. Wakes are not affected by this mod. Only acoustic-homing torpedoes are covered.


## Glossary

| Term            | Meaning                                                                                              |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| SNR             | Signal-to-noise ratio; the strength of a signal relative to noise, driving detection probability     |
| sigmoid         | Curve that smoothly maps SNR to a 0-1 detection probability                                          |
| dwell           | Interval between independent decisions, preventing per-frame randomness from inflating weak contacts |
| TL              | Transmission loss; decibels lost as sound travels                                                    |
| TMA             | Target motion analysis; here, long integration of a faint contact                                    |
| CZ              | Convergence zone - a ring of high intensity where refracted sound reconverges tens of km out         |
| ECCM            | Electronic/acoustic counter-countermeasures; a torpedo's ability to see through decoys               |
| transpiler / IL | Runtime method-rewriting mechanism used to inject fixes without editing game files                   |

## Verification

Detection probability converging with range, weak contacts surfacing earlier through integration, the speed split (active favours quiet targets, passive favours noisy ones), surface-duct gain, sweep memory, passive penalty, damage echo and two-stage decoy rejection are all checked against combat logs; L10-L13 are finalized or combat-verified. Charts and logs are in the [whitepaper - Measurements and verification](TECHNICAL.en.md#measurements-and-verification).

## License

MIT © 2026 yuyu
