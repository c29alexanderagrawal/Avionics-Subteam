# Pyro / Recovery: Requirements

**Owner(s):** Peter\
**Status:** Draft (architecture decided; sizing and board changes in progress)\
**Last updated:** 2026-12-08

## 1. Scope

Recovering the Rocket: Circuit within avionics board to blow black powder charges at the correct altitude and deploy parachutes for a slow landing, close to the launch site

Architecture: dual-separation dual-deploy, following the Half Cat Rocketry Mojave Sphinx guidebook (HCR-5100). Two boards (a prebuilt board, still to be chosen, plus the custom research flight computer), two channels each, four e-matches and four charges in total. No Tender Descenders.

## 2. FAR-OUT requirements

Every rule in the FAR-OUT Rules & Requirements document that affects this subsystem.

Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. AV-xxx IDs, levels and importance match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc ("By subsystem" tab) and the team's Avionics General Requirements file (2026-12-07). Blank importance cells were not given in the source table.

| Rule # | Requirement (quote or summary) | Level | Importance | How it affects this subsystem |
|---|---|---|---|---|
| 5.5.5 (AV-109) | No e-match may be shared between deployment devices. | Shall | HIGH | Every charge gets its own e-match; no paralleled matches across devices. |
| 5.5.5 (AV-110) | The CO2 or black-powder ejection system fired by the COTS computer may not be shared with any other deployment device. | Shall | | The COTS altimeter's charges are dedicated to it alone. |
| 5.6.1.2–3 (AV-111) | Fully redundant chains: separately wired altimeters to separate e-matches to separate charges or CO2 systems, per bay. | Shall | | Two independent firing chains per bay: the prebuilt board (to be chosen) and the custom research flight computer. Four charges in total. |
| 5.6.1.3 (AV-112) | Each altimeter's drogue output goes only to the drogue bay and main output only to the main bay. | Shall | HIGH | Drogue wires exit only through the aft bulkhead and main wires only through the forward bulkhead, so a cross-wired bay is impossible by construction; verify on the checklist. |
| 5.6.1.2.2 (AV-113) | Critical recovery release hardware (e.g. Tender Descenders) must be redundant, in series or parallel. | Shall | MED | Not applicable: this design uses no release devices. Revisit if any are added. |
| 5.6.1.2.2–3 (AV-114) | Route and slack e-match leads to release devices and line cutters so harness loads cannot tear them out. | Should | | E-match leads are 3 ft; leave slack and strain relief at each bulkhead hole. Do not extend the leads. |
| 5.6 (AV-115) | First recovery event at apogee so descent stays between 50 and 150 ft/s below 30,000 ft. | Shall | HIGH | Drogue fires at apogee on both boards (backup on a short delay). |
| 5.6 (AV-116) | Slow descent below 25 ft/s at some point below 1/3 of target altitude and above 1,000 ft AGL. Main opening above 1/3 of target loses recovery points. | Shall | HIGH | At a 15,000 ft target the main window is 1,000 to 5,000 ft AGL. The main must open below 5,000 ft AGL and be under 25 ft/s somewhere in the band. |
| 5.5.3 (AV-118) | Altimeters must be disarmable from outside the rocket while it is vertical on the rail. | Shall | | Switches accessible through the airframe at the pad (switch band on the bay). |
| 5.5.3 (AV-119) | Arm altimeters once the rocket is vertical and before igniter leads are connected. | Shall | | Fixes the arming order in the pad checklist. Igniters are connected to a live, armed board, so the board must be inert while armed. |
| 5.5.5 (AV-120) | Every electronic system needs a physical arming switch. | Shall | MED | Each flight computer has its own physical switch. The custom board needs an arming stage in the pyro power path. |
| 5.5.5 (AV-121) | If switches are out of reach of the second-tallest attending member's outstretched arm, add wireless switches in series and keep the rocket disarmed with them while the rail is raised or lowered. | Shall | | May require a remote arming board in series with the physical switches. Depends on rail height (open). |
| 5.5.5 (AV-122) | Ladders may not be used to reach arming switches at FAR. | Shall | | Switch height must account for rail height. |
| 5.5.5 (AV-123) | Any remote disarm for the COTS computer serves that computer only; each flight computer needs its own. | Shall | HIGH | Separate wireless disarm per flight computer if remote switching is used. |
| 6.4.1, 6.9 (AV-124) | Pyro electronics off under GREEN flag; armed after RED flag; arming rehearsed to take under 10 minutes. | Shall | HIGH | Arming must be quick and rehearsed. |
| 5.7.7 (AV-125) | Determine whether a cold-gas blowdown (run valve opens, no ignition) would lift the rocket above 400 ft, where COTS computers could fire charges. | Shall | | Check launch detection and deployment behavior for a no-ignition blowdown. |
| App. I (AV-309) | Recovery inspection scores charges fired against charges available; an unfired backup costs points. | Shall | MED | Program backup charges to fire even after a successful primary. |
| 5.7.5 (AV-507) | Demonstrate that recovery electronics can fire an e-match or ejection charge. | Should | | Bench-fire test for each flight computer. |
| 5.7.11 (AV-508) | Integrated recovery test: integrate as flown, fire stage 1 and show the bay separates, yank-test, fire stage 2, yank-test the main out. | Shall | | Full recovery test before the final progress update. |
| 5.7.11 (AV-509) | Any flight computer not used in the integrated test must be shown separately firing the same igniter type. | Shall | | Every flight computer needs a recorded firing test with the Apogee Firewire initiator. |
| 6.8.3 (AV-510) | Ejection testing must be done before competition. | Shall | | Ground ejection tests on the pre-competition schedule. |
| 5.5.5 (AV-108) | The primary COTS flight computer must have a truly independent circuit: its own power supply and switching, shared with no other avionics. | Shall | | The prebuilt board gets its own battery and switch; the custom board gets its own. |
| 5.5.6 (AV-401, AV-402) | Permitted: LiFePO4, alkaline or NiMH in metal casing, manufacturer-supplied LiPo, cylindrical metal-cased Li-ion. Prohibited: other LiPo, rectangular or plastic-cased Li-ion. | Shall | | The 7.4 V pyro rail must come from an allowed chemistry (for example 2S cylindrical metal-cased Li-ion), not a plain pouch LiPo. |
| 5.5.3 (AV-103, AV-105, AV-107) | At least one altimeter must be a Featherweight Blue Jay or Blue Raven; research altimeters cannot be primary and should be flight-tested on a smaller rocket first; kit altimeters need extra verification. | Shall | | Prebuilt board not chosen yet. AV-103 needs a Blue Jay or Blue Raven among the altimeters, so if the chosen backup is neither, a different pairing or a third flight computer is needed. The custom board is the research secondary and cannot be primary. |
| 5.5.5 (AV-405) | Secure wiring and switches so they cannot pull out or toggle off under boost and deployment loads. | Shall | | Locking connectors, ferrules, strain relief, and switches that stay armed in flight. |
| 4.4.2 (AV-501, AV-502) | Submit schematics of every custom PCB and of the rocket's recovery control wiring. | Shall | | The pyro schematic is a required deliverable; keep it clean and reviewable. |
| 5.7 (AV-506) | Any new system not covered by the rules must be tested to prove it works and is safe. | Shall | | Applies to the custom pyro board. |

## 3. Decisions and open questions

1. **Recovery design.** DECIDED: dual-separation dual-deploy, same as the Mojave Sphinx (HCR-5100), with no Tender Descenders. The rules refer to a drogue bay and a main bay (AV-112), and AV-113 would force two release devices on any single-bay design. Two joints: the drogue joint, where the avionics bay slides out of the lower tube, and the main joint, where the upper tube comes off the bay's forward end.

2. **Wiring and rigging.** DECIDED for layout; sizing OPEN. Stock Sphinx hardware as the starting point:
   - Tank recovery bulkhead U-bolt to bay aft U-bolt: 24 ft drogue harness (3,000 lbf nylon), z-folded. The drogue chute joins at the quick link on the bay end.
   - Bay forward U-bolt to nose cone eyebolt: 24 ft main harness (3,000 lbf nylon). The main chute joins on a loop 6 to 8 ft from the nose end.
   - Quick links rated 1,400 lb; stock main uses 250 lb Kevlar shroud lines and a Nomex parachute protector at each chute.
   - OPEN: opening-shock loads against these ratings, final chute sizes, and any changes to cord lengths.

3. **Aurora board.** DECIDED: use the Aurora pyro stage as the base and modify it instead of redesigning it. The design is a high-side P-FET driven by a low-side N-FET with gate pull-downs and pull-ups, which is a sound structure. Planned changes: an arming stage in the 7.4 V pyro path with a physical switch (AV-120), room for wireless arming in series (AV-121), reverse-polarity protection, better continuity sensing (limited to the e-match's 40 mA test current), locking connectors, and a firmware fire-pulse limit with "backups always fire" (AV-309). OPEN: whether boards are already fabricated, whether the pyro rail is separate from the logic supply, and the full schematic and board size.

4. **E-matches and channels.** DECIDED: four e-matches and four charges, two channels per board. Board A fires drogue charge A and main charge A; board B fires drogue charge B and main charge B. One channel drives one e-match, which fires one charge, and no e-match is shared (AV-109, AV-111). E-match: Apogee Firewire initiator (P/N 89868): 3 ft leads, max no-fire 300 mA, min all-fire 600 mA, recommended 1 A, max test current 40 mA. OPEN: the prebuilt backup board is not chosen yet; it needs separate drogue and main outputs that can fire this e-match.

5. **Ignitor placement.** DECIDED, per the Sphinx guidebook's avionics bay wiring diagram: one e-match in each charge cup. Main charges sit on the bay's forward bulkhead, in the upper tube below the main chute. Drogue charges sit on the bay's aft bulkhead, in the lower tube above the tank bulkhead. Wires pass through the bulkhead wire-exit holes. Gas pressure separates the sections: the main charge shears the 4 nylon shear screws that hold the upper tube, and the drogue charge pushes the bay out of the lower tube. OPEN: charge sizes (ground test), confirmation of where charges mount, and how the lower tube is retained.

6. **Demo apparatus.** OPEN, proposed: a bench rig with a board, its own battery, the physical arming switch, and an e-match in a charge cup or test fixture, with continuity read-out and a recorded firing test. This supports AV-507 and AV-509. Once the prebuilt board is chosen, ground-test its pyro outputs with this rig while the custom board is still being finished.

7. **Descent rates and main altitude.** Target altitude 15,000 ft. DECIDED: drogue descent must be 50 to 150 ft/s (AV-115). The main opens below 5,000 ft AGL (one third of target) and above 1,000 ft AGL, and must be under 25 ft/s somewhere in that band (AV-116). Preliminary estimate (assumes 28 to 36 lb at recovery, the stock 36" drogue, standard air density, drag coefficients of 0.7 to 0.8): drogue descent about 70 to 100 ft/s, inside the limits. The stock 7.2 ft hex main probably gives about 27 to 34 ft/s, which is above 25 ft/s, so plan on a larger main (roughly 8 to 10 ft equivalent round diameter). OPEN: recovery mass, launch site elevation, final main size, and the exact main-deploy altitude within 1,000 to 5,000 ft AGL.

### Inputs still needed

- Vehicle mass at recovery, airframe diameter and length (confirm the stock 4 in Sphinx airframe)
- Launch rail height, and what counts as "reachable" for arming switches
- Launch site elevation
- Battery cells for the 7.4 V rail (allowed chemistry) and the prebuilt board's battery
- Whether Aurora boards are already fabricated; pyro rail separate from logic; full schematic and board size
- Which prebuilt board is chosen, its pyro outputs, voltage and firing current, and whether it meets AV-103; space for two boards on the 2.25 in by 6 in sled
- Safety officer and pyro reviewer; charge-test location

## 4. Objectives

1. [x] Decide on recovery system architecture (dual-sep dual-deploy, Mojave Sphinx style)
2. [x] Pick out redundancy level (two boards, four independent chains)
3. [ ] Estimate parachute sizes and target descent rates (needs mass and site elevation; talk to structures / controls)
4. [ ] Derive electrical requirements (e-match limits known; FET current, battery and fuse sizing pending)
5. [x] How many pyro channels (including backups): 2 per board, 4 total
6. [ ] How channels arm and stay safe on power up (arming stage and inert-while-armed design in progress)
7. [ ] Continuity (existing circuit is about 2.7 mA, safe for this e-match; improve short vs good detection)
8. [ ] Design and prototype
9. [ ] Test (AV-507, 508, 509, 510)

## 5. Interfaces

| Interface | With | What crosses it | Status |
|---|---|---|---|
| Airframe and avionics bay | Structures | 4 in tube; coupler with forward and aft bulkheads; wire-exit holes; U-bolts; 4 nylon shear screws on the main joint; switch band with openings for arming wires | Stock Sphinx design; confirm dimensions |
| Harness and anchor points | Structures | U-bolts on bay forward, bay aft and tank recovery bulkhead; nose cone eyebolt; 3,000 lbf harnesses; 1,400 lb quick links | Opening loads still to be checked |
| Parachutes | Structures / controls | Drogue and main sizes, packing volume, descent rates, deploy altitude | Waiting on mass and site elevation |
| Charges and e-matches | Pyro / safety officer | Charge sizes; Apogee Firewire e-matches in cups at the bulkheads; wire exit through bulkhead holes | Charge sizing by ground test |
| Power | Power / avionics | Separate battery per flight computer (AV-108); 7.4 V pyro rail from an allowed chemistry (AV-401/402); arming switch in series with pyro power | Battery decision open |
| Arming and pad procedures | GSE / launch operations | Physical switches (AV-120), wireless arming if required (AV-121), arm before igniters connected (AV-119), under 10 minutes (AV-124) | Depends on rail height |
| Flight computers | Avionics | Prebuilt board (to be chosen) plus the custom research secondary; each needs two outputs (drogue, main) | Prebuilt board not chosen; check AV-103 |
| Launch detect and propulsion | Propulsion | No-ignition cold-gas blowdown check (AV-125); minimum altitude for launch detection | Open |
| Tracking | Avionics / GPS | GPS in each separately recovered section (AV-202); dual-sep leaves pieces tethered | Ask FAR-OUT whether the tethered assembly counts as one section |
| Submissions and tests | Competition | Schematics (AV-501/502); firing tests (AV-507, 509); integrated recovery test (AV-508); ejection test (AV-510) | Schedule open |

## 6. Prior art and notes

Chosen reference: Half Cat Rocketry Mojave Sphinx guidebook (HCR-5100). Dual-sep dual-deploy with two Eggtimer Quark altimeters on a plywood sled, separate 9 V batteries, twist-and-tape power switches through the switch band, a 36 in drogue and a 7.2 ft hex main, 24 ft nylon harnesses, and 4 nylon shear screws on the upper tube. Our changes: a prebuilt board (to be chosen) replaces one Quark, the custom board replaces the other, and the batteries are replaced by an allowed 7.4 V pack for the custom board.

BPS Space Lumineer: Single Sep Dual Deploy (Drogue + Main Chute w/ Tender Descenders). Not used: AV-113 would require redundant release devices.

BPS Space Send It: Dual Sep Dual Deploy 2x Drogue + Main Chute (no info on pyrotechnics). Not used: three events exceed 2 channels per board.

Open items to confirm with FAR-OUT: whether the tethered assembly counts as one section for the GPS rule (AV-202).
