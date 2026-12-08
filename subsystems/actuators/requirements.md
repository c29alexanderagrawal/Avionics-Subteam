# Actuators: Requirements

**Owner(s):** TBD\
**Status:** Draft\
**Last updated:** YYYY-MM-DD

## 1. Scope

In a few sentences, describe what this subsystem is responsible for and what it is not. Name anything that might overlap with another subsystem.

-

## 2. FAR-OUT requirements

List every rule in the FAR-OUT Rules & Requirements document that affects this subsystem.

Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. AV-xxx IDs and levels match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc ("By subsystem" tab, Valves and tanks). Importance is not yet rated.

| Rule # | Requirement (quote or summary) | Level | Importance | How it affects this subsystem |
|---|---|---|---|---|
| 5.4.7.3 (AV-411) | Vehicle-mounted PRVs must vent outside the airframe; venting inside is known to freeze internals. | Shall | | Plumb relief outlets through the airframe, away from electronics and actuators. |
| 5.4.5.1–2 (AV-414) | Keep ground power connected as late as possible; prefer break-away power, or normally open valves powered closed until umbilical release, over check valves. | Should | | Valve drivers run on ground power through the umbilical for as long as possible. |
| 5.4.5 (AV-415) | On loss of onboard power, the normally open dump/abort valve must open immediately. | Shall | | Dump valve must be normally open, with the driver failing to the vent state. |
| 5.4.4.1 (AV-416) | Piloted dump valves: normally open, actuator vents (dumps) when de-energized. Piloted run valves: normally closed, actuator vents (shuts down) when de-energized. | Shall | | Sets the de-energized state of every pilot solenoid. |
| 5.4.4 (AV-417) | GSE must fail safe; a normally open purge solenoid on loss of power or control is strongly suggested. | Shall / Should | | Loss of link or power must leave the system venting, not sealed. |
| 5.2.8 (AV-418) | Propellant left onboard after in-flight shutoff must be dumped before landing (e.g. a normally open valve held closed by power). | Shall | | Only applies if in-flight shutoff is used; then a powered-closed NO dump valve is needed. |
| 5.4.7, 5.4.7.1 (AV-419) | Remote abort must drain all non-DOT flight tanks, fill lines and GSE up to the primary fill valve; the dump valve must actuate independently of tank or fill state. | Shall | | Remote dump command available at all times, with no fill-state interlock blocking it. |
| 5.7.8.1 (AV-424) | Valve hold times: NC dump and vent hold open, and NO emergency vent hold closed, for 3× the abort or operating time; NC fill 2× fill time; NC run 10× run time. | Shall | | Sets coil duty cycle and driver thermal limits; size drivers and power accordingly. |
| 5.4.4 (AV-425) | Team-built servo actuators on manual valves are allowed if rigorously tested and they do not change the valve's pressure rating. | Shall | | Servo-actuated ball valves are an option, with a documented test campaign. |
| 5.7.6 (AV-513) | Abort test from a full tank after a 10-minute (or quoted maximum) hold. | Shall | | Proves valve, coil and battery endurance through a hold and abort. |
| 5.7.8, 5.7.8.2 (AV-514) | Test all valves; experimental valves need at least 20 actuation cycles at 1.5× MEOP with under 5% failure. | Shall | | Plan and record a valve test campaign, including the electrical actuation path. |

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

### Interface: Actuators ↔ [other subsystem]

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
