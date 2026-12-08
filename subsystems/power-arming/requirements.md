# Power and Arming: Requirements

**Owner(s):** TBD\
**Status:** Draft\
**Last updated:** YYYY-MM-DD

## 1. Scope

In a few sentences, describe what this subsystem is responsible for and what it is not. Name anything that might overlap with another subsystem.

-

## 2. FAR-OUT requirements

List every rule in the FAR-OUT Rules & Requirements document that affects this subsystem.

Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. AV-xxx IDs, levels and importance match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc ("By subsystem" tab).

| Rule # | Requirement (quote or summary) | Level | Importance | How it affects this subsystem |
|---|---|---|---|---|
| 5.5.5 (AV-108) | The primary COTS flight computer must have a truly independent circuit: its own power supply and switching, shared with no other avionics. | Shall | HIGH | The Blue Jay/Blue Raven gets a dedicated battery and switch; no shared rails with the research FC or trackers. |
| 5.5.6 (AV-401) | Permitted: LiFePO4 (any casing); alkaline, NiMH and lithium coin cells in metal casing; Li-ion only in cylindrical metal casing; LiPo only if installed or supplied by the device manufacturer. | Shall | HIGH | Custom boards are limited to LiFePO4 or metal-cased cylindrical cells (e.g. 18650). |
| 5.5.6 (AV-402) | Prohibited: other LiPo, rectangular or plastic-cased Li-ion, wet-cell lead-acid, nuclear batteries. | Shall | HIGH | No pouch LiPo packs on custom avionics. |
| 5.5.6, 6.4.4 (AV-403) | Move as many batteries as possible to ground systems; fire-safe battery choice and protection are viewed favorably. | Should | MED | Use ground power through the umbilical until liftoff where practical; add battery protection. |
| 5.4.6 (AV-404) | Expect hold times of at least 10 minutes at full pressure; a team that cannot hold must recycle or abort. | Should | HIGH | Battery capacity must cover arming, fill, holds and flight, with margin for delays. |
| 5.7.5 (AV-211) | Endurance-test how long electronics can idle on the pad and how long trackers keep transmitting after launch. | Should | MED | Run and record pad-idle and post-landing endurance tests. |
| App. I (AV-310) | Recovery score is zero if a battery failure starts a brush fire. | Shall | MED | Protect cells against crash damage and short circuits. |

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

### Interface: Power and Arming ↔ [other subsystem]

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
