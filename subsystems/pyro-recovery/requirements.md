# Pyro / Recovery: Requirements

**Owner(s):** Peter\
**Status:** Draft\
**Last updated:** YYYY-MM-DD

## 1. Scope

Recovering the Rocket: Circuit within avionics board to blow black powder charges at the correct altitude and deploy parachutes for a slow landing, close to the launch site


## 2. FAR-OUT requirements

List every rule in the FAR-OUT Rules & Requirements document that affects this subsystem.

Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. AV-xxx IDs, levels and importance match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc ("By subsystem" tab).

| Rule # | Requirement (quote or summary) | Level | Importance | How it affects this subsystem |
|---|---|---|---|---|
| 5.5.5 (AV-109) | No e-match may be shared between deployment devices. | Shall | HIGH | Every charge gets its own e-match; no paralleled matches across devices. |
| 5.5.5 (AV-110) | The ejection charges fired by the COTS computer are shared with no other deployment device. | Shall | | The COTS altimeter's charges are dedicated to it alone. |
| 5.6.1.2–3 (AV-111) | Fully redundant chains: separately wired altimeters to separate e-matches to separate charges or CO2 systems, per bay. | Shall | | Two independent firing chains per bay: primary altimeter and research FC. |
| 5.6.1.3 (AV-112) | Each altimeter's drogue outputs go only to the drogue bay and main outputs only to the main bay. | Shall | HIGH | Wiring and labeling must make a cross-wired bay impossible; verify on the checklist. |
| 5.6.1.2.2 (AV-113) | Recovery release devices (e.g. Tender Descenders) must be redundant, in series or parallel. | Shall | MED | Single-bay designs need two release devices, each on its own channel. |
| 5.6.1.2.2–3 (AV-114) | Route and slack e-match leads to release devices and line cutters so they cannot tear out. | Should | | Plan lead length, strain relief and routing through the harness. |
| 5.6 (AV-115) | First recovery event at apogee; descent between 50 and 150 ft/s below 30,000 ft. | Shall | HIGH | Drogue fires at apogee on both altimeters (backup on a short delay). |
| 5.6 (AV-116) | Descent below 25 ft/s at some point between 1/3 of target altitude and 1,000 ft AGL. | Shall | HIGH | Sets the main-deploy altitude window for both altimeters. |
| 5.5.3 (AV-118) | Altimeters must be disarmable from outside the rocket while it is vertical. | Shall | | Switches accessible through the airframe at the pad. |
| 5.5.3 (AV-119) | Arm altimeters once the rocket is vertical and before igniter leads are connected. | Shall | | Fixes the arming order in the pad checklist. |
| 5.5.5 (AV-120) | Physical arming switch on every electronic system. | Shall | MED | Each altimeter and pyro board has its own physical switch. |
| 5.5.5 (AV-121) | If switches are out of reach of the second-tallest member, add wireless switches in series and keep the rocket disarmed with them while raising or lowering. | Shall | | May require a remote arming board in series with the physical switches. |
| 5.5.5 (AV-122) | No ladders may be used to reach arming switches. | Shall | | Switch height must account for rail height. |
| 5.5.5 (AV-123) | Each flight computer has its own remote disarm, used for nothing else. | Shall | HIGH | Separate wireless disarm per flight computer if remote switching is used. |
| 6.4.1, 6.9 (AV-124) | Pyro electronics off at GREEN flag; armed at RED flag in under 10 minutes. | Shall | HIGH | Arming must be quick and rehearsed. |
| 5.7.7 (AV-125) | Determine whether a cold-gas blowdown would lift the rocket above 400 ft, where COTS computers could fire charges. | Shall | | Check launch detection and deployment behavior for a no-ignition blowdown. |
| App. I (AV-309) | Unfired backup charges cost recovery points. | Shall | MED | Program backup charges to fire even after a successful primary. |
| 5.7.5 (AV-507) | Demonstrate that recovery electronics can fire an e-match or ejection charge. | Should | | Bench-fire test for each altimeter. |
| 5.7.11 (AV-508) | Integrated recovery test: fire stage 1, yank test, fire stage 2, yank test. | Shall | | Full recovery test before the final progress update. |
| 5.7.11 (AV-509) | Any flight computer not used in the integrated test must be shown separately firing the same igniter type. | Shall | | Every flight computer needs a recorded firing test. |
| 6.8.3 (AV-510) | Ejection testing must be done before competition. | Shall | | Ground ejection tests on the pre-competition schedule. |

## 3. Questions

Write down as many questions as you can about what you need to know. No question is too basic. Keep adding to this list while you work on the other sections.

Example: *How many IMUs will we need?*

1.

## 4. Objectives

What this subsystem must do (not how it will do it). Note where each one comes from: a FAR-OUT rule number, or "team goal".

| # | Objective | Source (rule # or team goal) |
|---|---|---|
| 1 | | |

## 5. Interfaces

One block per connection to another subsystem. If the other subsystem owns the interface, link to its file instead of copying the details.

### Interface: Pyro / Recovery ↔ [other subsystem]

- **Connects to:** [other subsystem](../other-subsystem/requirements.md)
- **Direction:** what flows from whom to whom
- **What crosses:** power / data / signal / mechanical / RF / procedure
- **Details:** TBD
- **Owner:** TBD
- **Status:** TBD / Proposed / Agreed

<details>
<summary>Details to think about, by interface type</summary>

- **Electrical power:** voltage and tolerance, peak and average current, connector, switched or always on, battery life
- **Data:** protocol (I²C, SPI, UART, CAN), data rate, message content, update frequency, which side is the master
- **Discrete signals:** arm/fire lines, interrupts, logic level, active high or low, timing
- **Mechanical:** mounting points, available volume, mass, board size, vibration and shock
- **RF:** frequency band, antenna location, data rate, range
- **Software:** shared data structures, timing, who calls whom
- **Operational:** arming sequence, pad procedures, ground station connection, before launch and after recovery

</details>

## 6. Prior art and notes

What other teams, commercial flight computers, or past Blue Horizon rockets did for this subsystem. Add links.

-
