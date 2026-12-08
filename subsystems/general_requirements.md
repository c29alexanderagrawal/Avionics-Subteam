# Avionics: General Requirements (FAR-OUT)

**Owner(s):** Alex\
**Status:** Draft\
**Last updated:** 2026-12-07

Every FAR-OUT rule that applies to the avionics package: 99 rules, each in exactly one bucket. Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. IDs (AV-xxx) match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc, which also holds the importance ratings.

**Avionics package:** flight altimeters and deployment electronics, GPS trackers and telemetry radios, custom PCBs, onboard batteries and arming switches, onboard sensors and valve drivers, and the electrical umbilical and radio link to GSE.

**Level:** *Shall* = the rulebook says must, required, shall or not allowed. *Should* = recommended or encouraged. Per §0.2, where two rules conflict the more restrictive one governs.

| Bucket | Rules | Subsystem file |
|---|---|---|
| [Valves and tanks](#valves-and-tanks) | 11 | [actuators](actuators/requirements.md) |
| [Power](#power) | 7 | [power-arming](power-arming/requirements.md) |
| [Radio](#radio) | 9 | [radio-telemetry](radio-telemetry/requirements.md) |
| [Pyro and recovery](#pyro-and-recovery) | 21 | [pyro-recovery](pyro-recovery/requirements.md) |
| [Sensors: GPS](#gps) | 5 | [sensors](sensors/requirements.md) |
| [Sensors: research flight computer](#research-flight-computer) | 6 | [sensors](sensors/requirements.md) |
| [Sensors: primary altimeter](#primary-altimeter) | 7 | [sensors](sensors/requirements.md) |
| [Sensors: other](#other-sensors) | 5 | [sensors](sensors/requirements.md) |
| [Build](#build) | 12 | General |
| [Misc](#misc) | 10 | General |
| [Irrelevant](#irrelevant) | 6 | n/a |

## Valves and tanks

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-411 | 5.4.7.3 | Vehicle PRVs must vent outside the airframe; venting inside is known to freeze internals. | Shall | |
| AV-414 | 5.4.5.1, 5.4.5.2 | Keep ground power connected as late as possible; magnetic break-away power or normally open valves powered closed until release are preferred to check valves. | Should | |
| AV-415 | 5.4.5 | On loss of onboard power, the normally open dump or abort valve must open immediately (top-fill self-pressurizing motors). | Shall | Fail-safe state is set by the valve driver design. |
| AV-416 | 5.4.4.1 | Piloted dump valves: normally open, actuator vents (dumps) when de-energized. Piloted run valves: normally closed, actuator vents (shuts down) when de-energized. | Shall | |
| AV-417 | 5.4.4 | GSE must fail safe; a normally open purge solenoid on loss of power or control is strongly suggested. | Shall / Should | |
| AV-418 | 5.2.8 | If propellant may be left onboard after shutdown, dump it before landing, e.g. a normally open valve held closed by limited onboard and ground power. | Shall | Only if in-flight shutoff is used. |
| AV-419 | 5.4.7, 5.4.7.1 | Remote abort must drain all non-DOT flight tanks, fill lines and GSE up to the primary fill valve; the dump valve must actuate independently of tank or fill state. | Shall | |
| AV-424 | 5.7.8.1 | Valve hold times: dump and vent (NC) hold open, and emergency vent (NO) hold closed, for 3× the abort or operating time; fill valves (NC) 2× fill time; run valves (NC) 10× run time. | Shall | Sets coil duty cycle and driver thermal limits. |
| AV-425 | 5.4.4 | Team-built servo actuators on manual valves are allowed if rigorously tested and they do not change the valve's pressure rating. | Shall | |
| AV-513 | 5.7.6 | Abort test from a full tank after a 10-minute (or quoted maximum) hold. | Shall | Validates battery and valve-coil endurance. |
| AV-514 | 5.7.8, 5.7.8.2 | Test all valves; experimental valves need at least 20 actuation cycles at 1.5× MEOP with under 5% failure. | Shall | Includes the electrical actuation path. |

## Power

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-108 | 5.5.5 | The primary COTS flight computer must have a truly independent circuit: its own power supply and switching, shared with no other avionics. | Shall | |
| AV-401 | 5.5.6 | Permitted: LiFePO4 (any form or casing); alkaline and NiMH in metal casing; LiPo only if manufacturer-installed or manufacturer-supplied (e.g. Featherweight GPS, RRC3, GoPro); other Li-ion only in cylindrical metal casing; lithium primary coin cells in metal casing. | Shall | |
| AV-402 | 5.5.6 | Prohibited: LiPo (other than above), rectangular or plastic-cased Li-ion, wet-cell lead-acid, nuclear batteries. | Shall | |
| AV-403 | 5.5.6, 6.4.4 | Move as many batteries as possible to ground systems; fire-safety measures such as battery choice and protection are viewed favorably. | Should | |
| AV-404 | 5.4.6 | Expect hold times of at least 10 minutes at full pressure; a team that cannot hold must recycle or abort. | Should | Battery and valve-coil endurance must cover arming, fill, hold and flight. |
| AV-211 | 5.7.5 | Endurance-test electronics for idle time on the pad and for post-launch tracker life. | Should | Size against hold time (AV-404) and recovery time. |
| AV-310 | App. I | Recovery inspection scores zero if the rocket starts a brush fire from battery failure, or if it did not pass 1,500 ft. | Shall | |

## Radio

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-204 | 5.5 | No more than two GPS systems operating in the 915 MHz or 440 MHz bands per stage. | Shall | |
| AV-205 | 5.5.1 | Identify every transmitter frequency. | Shall | |
| AV-206 | 5.5.1, 3.2.2 | Frequencies needing an FCC (HAM) license require a licensed team member at the launch site; without one the team cannot transmit on its assigned frequency. | Shall | |
| AV-207 | 5.5.1 | Without a licensed member, use an ISM-band GPS, preferably 900 MHz. | Shall / Should | |
| AV-208 | 5.5.2 | Declare tracker frequencies after the last progress update; FAR-OUT may reassign channels to avoid overlap. Final frequencies are posted on Discord and at the field. | Shall | Radios must be retunable. |
| AV-209 | 5.5.1, 5.7.5 | Practice pulling telemetry off the rocket at ranges of at least 40% beyond expected apogee. | Shall | |
| AV-212 | 5.4.12, 5.7.5 | Practice controlling wireless GSE at 2,000 ft or more; wired GSE must be tested beyond 1,000 ft. Wireless GSE is strongly recommended. | Shall / Should | |
| AV-213 | 5.4.12, 5.7.5 | Mount GSE radio antennas on masts to clear shrubbery and ground reflection. | Should | Rules give both 20 ft and 10 ft; see Open questions. |
| AV-214 | 5.4.12 | Prefer the 440 MHz (70 cm) or 915 MHz bands for GSE radio. 2.4 GHz and 5.8 GHz will be shared under a band-sharing scheme set after the final progress update. | Should | Avoid frequency overlap with flight trackers (AV-204). |

## Pyro and recovery

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-109 | 5.5.5 | No e-match may be shared between deployment devices. | Shall | |
| AV-110 | 5.5.5 | The CO2 or black-powder ejection system fired by the COTS computer may not be shared with any other deployment device. | Shall | |
| AV-111 | 5.6.1.2, 5.6.1.3 | Every parachute-bay pressurization system must be fully redundant: separately wired altimeters to separate e-matches to separate charges or CO2 systems. | Shall | |
| AV-112 | 5.6.1.3 | Each altimeter's drogue output goes only to the drogue bay and main output only to the main bay. | Shall | |
| AV-113 | 5.6.1.2.2 | Critical recovery release hardware (e.g. Tender Descenders) must be redundant, in series or parallel. | Shall | |
| AV-114 | 5.6.1.2.2, 5.6.1.2.3 | Route and slack e-match leads to release devices and line cutters so harness loads cannot tear them out. | Should | |
| AV-115 | 5.6 | Fire the first recovery event at apogee so descent stays between 50 and 150 ft/s below 30,000 ft. | Shall | |
| AV-116 | 5.6 | Slow descent below 25 ft/s at some point below 1/3 of target altitude and above 1,000 ft AGL. Main opening above 1/3 of target loses recovery points. | Shall | Sets the main deploy altitude window. |
| AV-118 | 5.5.3 | Altimeters must be disarmable from outside the rocket while it is vertical on the rail. | Shall | |
| AV-119 | 5.5.3 | Arm altimeters once the rocket is vertical and before igniter leads are connected. | Shall | |
| AV-120 | 5.5.5 | Every electronic system needs a physical arming switch to prevent activation while loading on the rail. | Shall | |
| AV-121 | 5.5.5 | If switches are out of reach of the second-tallest attending member's outstretched arm, add wireless switches in series and keep the rocket disarmed with them while the rail is raised or lowered. | Shall | Check against the rail height actually used, FAR or own. |
| AV-122 | 5.5.5 | Ladders may not be used to reach arming switches at FAR. | Shall | Overrides §5.5.3's ladder language; see Open questions. |
| AV-123 | 5.5.5 | Any remote disarm switch for the COTS computer serves that computer only; each flight computer needs its own. Non-tracking, non-deployment systems may share arming (not advised). | Shall | |
| AV-124 | 6.4.1, 6.9 | Deployment and pyro electronics stay off under GREEN flag. Critical Flight Personnel arm them after RED flag; arming must be rehearsed to take under 10 minutes. | Shall | Drives the arming checklist and switch access design. |
| AV-125 | 5.7.7 | Determine whether a cold-gas blowdown (run valve opens, no ignition) would lift the rocket above 400 ft, where COTS computers could fire deployment charges. | Shall | |
| AV-309 | App. I | Recovery inspection scores the ratio of ejection charges fired to charges available; an unfired backup costs points. | Shall | Program backup charges to fire even after a good primary. |
| AV-507 | 5.7.5 | Demonstrate that recovery electronics can fire an e-match or ejection charge. | Should | |
| AV-508 | 5.7.11 | Recovery test: integrate as flown, fire stage 1 and show the bay separates, yank-test, fire stage 2, yank-test the main out. | Shall | |
| AV-509 | 5.7.11 | Ideally fire the recovery test from a flight computer; any flight computer not used in the integrated test must be shown separately firing the same igniter type. | Shall | Every altimeter needs a recorded firing test. |
| AV-510 | 6.8.3 | Ejection testing must be done before competition; a field test area exists for changed deployment systems. | Shall | |

## Sensors

### GPS

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-201 | 5.5.1 | Use a COTS GPS to determine position relative to the touchdown point. | Shall | |
| AV-202 | 5.5.1 | Fit a GPS in each separately recovered section of the vehicle. | Shall | Includes any ejected payload or separated section; a tethered nose cone counts as part of its section. |
| AV-203 | 5.5.1 | GPS must come from the acceptable list or be approved by FAR-OUT. | Shall | Eggfinder, Quasar, Big Red Bee and BRB Iridium are approved for final position only, not altitude. |
| AV-210 | 5.7.5 | Test recovery and tracking electronics, research and COTS; run a fox hunt out to the expected recovery distance. | Should | |
| AV-305 | 5.5.4 | If altimeter data is lost, GPS altitude is used for motor-performance points only, clipped to the contract-apogee window (50–150%). | Shall | GPS should log altitude, not only position. |

### Research flight computer

Rules for the team's custom flight computer flying as the second altimeter. No rule names IMUs directly; IMU data on this board is research data and does not count toward scored altitude.

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-102 | 5.5.3 | Two altitude systems must be working at launch, determine apogee and initiate recovery events. | Shall | |
| AV-104 | 5.5.3 | The secondary altimeter may come from the approved deployment-altimeter list; a research altimeter may also serve as the secondary. | Optional | RRC3 Sport, RRC2+, AIM USB and MARSA are approved for A and B only. |
| AV-105 | 5.5.3 | Research altimeters may fly but cannot be the primary or be used for altitude determination; flight-test them on a smaller rocket first. | Shall / Should | |
| AV-307 | 5.7.10 | Define the operating envelope (fill % vs. oxidizer pressure). Any combination below the minimum altitude for the altimeters to register a launch is unsafe. | Shall | Avionics must supply that launch-detect threshold. |
| AV-308 | 7.2–7.4 | Motor-performance, altitude-accuracy and simulation-precision scores all use measured apogee. Simulation points require the measured apogee to be within 10% of the apogee projected in the final progress update. | Shall | |
| AV-409 | 5.1.8 | Barometric e-bays need at least 3 evenly spaced static ports (4 recommended), sized by the §5.1.8 formula from airframe diameter and bay length. | Shall | |

### Primary altimeter

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-101 | 5.5 | Carry at least one COTS GPS and two altimeters, at least one of them COTS. | Shall | |
| AV-103 | 5.5.3 | At least one altimeter must be a Bluetooth-capable Featherweight Blue Jay or Blue Raven (for quick recovery check-in). | Shall | FAR-OUT supplies one Blue Jay to each attending Category A team at check-in. |
| AV-106 | 5.5.3 fn 1–5 | Blue Jay, Blue Raven, Raven 4, Perfectflite SLCF and SL100 need a dab of epoxy under the capacitor for high-g flight. | Shall | Applies to the supplied Blue Jay. |
| AV-107 | 5.5.3 fn 6–9 | Kit altimeters (Eggtimer Quasar, Proton, Quantum, Quark) need a vacuum-chamber test or a comparison flight against a listed altimeter to verify pressure curves and deployment outputs. | Shall | |
| AV-301 | 5.5.3 | Official altitude = average of the COTS altimeters' recorded apogees; baro and accel altitudes within one altimeter are averaged first. | Shall | Primary source is the Blue Jay or Blue Raven unless it is damaged. |
| AV-303 | 5.6.2.4 | No altitude points unless COTS altimeter data is retrieved; data must be readily extractable at post-flight check-in. Later recovery does not change scores. | Shall | Plan a field readout path (Bluetooth app, laptop, cable). |
| AV-304 | 5.6.2.4 | Consider a load-bearing, breathable crash cage around the COTS altimeter that keeps proper air sampling. | Should | |

### Other sensors

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-420 | 5.4.3, 5.4.3.1 | Provide fill monitoring that alerts at the target fill state; propellant loading state must be available to launch control at all times. A calibrated load cell is recommended. Test and tune before arrival; recheck after pad setup. | Shall | |
| AV-421 | 5.4.3.1 | Monitor oxidizer tank pressure so launch control knows when the vehicle is safe to approach. | Shall | |
| AV-422 | 5.4.3.2 | Supply-bottle pressure must be available to pad and launch control at all times; if the bottle is heated or cooled, its mass too, and autonomous temperature control needs a PID loop. | Shall | |
| AV-423 | 5.2.2.3, 5.2.2.4, 5.2.2.6 | Externally pressure-fed and cryogenic tanks need a remote vent valve and pressure transducer; pressurant bottles need temperature and pressure sensors. | Shall | Only if the propulsion design uses these. |
| AV-312 | 7.5 | Non-removable scientific sensors (e.g. fin strain gauges, recovery load cells) earn 5 pts/kg of payload credit. | Should | |

## Build

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-405 | 5.5.5 | Secure wiring and switches so they cannot pull out or toggle off under boost and deployment loads; switches must stay armed in flight. | Shall | |
| AV-406 | 5.5.5 | Make cable management a priority so electronics can be swapped in the field. | Should | Favors connectorized, removable sleds. |
| AV-407 | 5.5.5 | Exterior wire harnesses (e.g. to an abort valve forward of the tanks) must be protected from abrasion on the tower and from airflow. | Shall | |
| AV-408 | 5.5.5 | If an exterior harness is severed, the failure must not affect anything outside the isolated bay, and the isolated board must detect the loss and abort automatically. | Shall | Needs a link-loss watchdog on any board across a harness. |
| AV-410 | 5.4.9 | Oxidizer-plumbed sections need drainage at their lowest point to keep liquid oxidizer from pooling and chilling electronics or valves. | Shall | Locate e-bays away from oxidizer plumbing. |
| AV-412 | 5.4.4 | Rockets with onboard active pressure relief need a pull-off electrical umbilical carrying the remote vent-valve, pressure and temperature lines. | Shall | |
| AV-413 | 5.4.4 | The umbilical must have enough slack that the rocket travels 12 in up the rail before it disconnects. | Shall | |
| AV-505 | 5.7 | Hard testing freeze on flight hardware April 15; later flight-hardware tests need FAR-OUT safety approval. Backups may still be tested. | Shall | |
| AV-506 | 5.7 | Any new system not covered by the rules must be adequately tested to prove it works and is safe; ask FAR-OUT first. | Shall | Applies to research flight computers or custom valve drivers. |
| AV-511 | 5.7.4, 5.7.12 | GSE must demonstrate remote fill, remote dump, ignition and fill-level indication via wet dress, static fire or flight test, recorded on video before April 15. | Shall | |
| AV-512 | 5.7.12 | Wet dress rehearsal before the final update: full setup, fill and abort, with video and a timed report of setup, fill and abort. | Shall | Launch control and telemetry are exercised end to end here. |
| AV-515 | 5.7.9 | Flight-test the rocket, electronics, motor and payload when possible; subsystems may fly on another vehicle. | Should | |

## Misc

| ID | § | Requirement | Level | Category A note |
|---|---|---|---|---|
| AV-501 | 4.4.2 | Submit schematics of every custom-designed PCB (avionics and payload). | Shall | Mandatory by the final update; earlier submissions get more feedback. |
| AV-502 | 4.4.2 | Submit electrical schematics of the rocket, including propulsion control, recovery control, payload wiring and active control wiring. | Shall | |
| AV-503 | 4.4.2 | Submit the electrical schematic of the GSE. | Shall | |
| AV-504 | 4.4.4 | Final update must document the completed rocket and its tests (static fires, wet dress, integration and recovery tests) with test conditions. Missing items cost a salvo vote and points. | Shall | |
| AV-516 | 4.6 | Launch checklist must cover arming, tracking, battery swap, launch-control setup and test, GPS telemetry test, ready-state bootup, GPS lock and safing. | Shall | Avionics owns these checklist sections. |
| AV-517 | 6.4.3 | Prepare abort and safing procedures any other team could follow. | Shall | Include how to safe the avionics. |
| AV-518 | 6.11 | Do not touch another team's rocket after landing; it may still be armed. Safe your own before packing it. | Shall | Field safing must be fast and visible. |
| AV-519 | 5.4.12 | Include a fluid plumbing diagram showing all valves and their controls in the technical report. | Shall | Avionics supplies the control-side mapping. |
| AV-520 | 6.8.2 | Flight-critical measurements are checked against submitted reports at arrival. | Shall | Keep the as-built avionics matching the reported design. |
| AV-311 | 7.6 | Video: 250 pts live in-flight, 100 pts recovered onboard, 150 pts 360° onboard (500 cap). Minimum 1080p at 30 fps, submitted the same day as recovery. | Should | Onboard and live video are an avionics design option. |

## Irrelevant

Out of avionics scope, or not applicable to a Category A entry without active control. Kept here so nothing goes missing.

| ID | § | Requirement | Why set aside |
|---|---|---|---|
| AV-117 | 5.6.1.2.5 | Jolly Logic Chute Release is not allowed on any rocket whose prefill weight exceeds 15 lb. | Mechanical recovery hardware |
| AV-215 | 5.3.2, 5.3.6 | Remote-controlled payloads or gliders must follow FAA Part 107 and FCC Part 97; active aero must be preprogrammed and may not steer off vertical. | No active control planned |
| AV-216 | 6.11 | Recovery teams check in by radio every 15 minutes until all members return. | Ground comms, not flight avionics |
| AV-302 | 5.5.3 | Category C uses GPS altitude with a 2,000 ft MSL correction. | Category C only |
| AV-306 | 0.4 | The rocket must be able to reach more than 2,700 ft to launch. | Propulsion and simulation |
| AV-313 | 6.5 | Do not disclose your altitude to other teams before awards. | Team conduct |

## Open questions for FAR-OUT

- [ ] **Ladders (AV-118, AV-122).** §5.5.3 says teams must bring a ladder if switches are out of reach; §5.5.5 says ladders cannot be used at FAR. Assuming no ladders per §0.2.
- [ ] **GSE antenna mast height (AV-213).** §5.4.12 recommends 20 ft; §5.7.5 says 10 ft.
- [ ] **Frequency declaration timing (AV-208).** §5.5.2 says after the "third" progress update, but this cycle has only two (Jan 15 and Apr 15).
- [ ] **Telemetry range (AV-209).** Is "40% greater than expected apogee" a slant range of 1.4× apogee from the ground station?
- [ ] **GPS band limit (AV-204).** Does a GSE radio on 915 or 440 MHz count against the two-transmitter-per-stage limit?
- [ ] **Static port sizing (AV-409).** The §5.1.8 formula is garbled in the PDF text; confirm the equations from the original page.
- [ ] **Supplied Blue Jay (AV-103, AV-509).** It arrives at check-in, days before launch, but every flight computer needs a recorded firing test. Buy our own for testing? Does a Featherweight-recommended 1S LiPo count as manufacturer-supplied under §5.5.6?
- [ ] **Rulebook year.** This is the 2026-27 rulebook. If our Category A entry is the 2028 competition, re-check every row against the 2027-28 rulebook when it is released.
