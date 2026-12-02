# Radio and Telemetry: Requirements

**Owner(s):** Lucie\
**Status:** Draft\
**Last updated:** 2026-11-23

## 1. Scope

In a few sentences, describe what this subsystem is responsible for and what it is not. Name anything that might overlap with another subsystem.

-This subsystem is responsible for transmitting data between the rocket and ground. 

## 2. FAR-OUT requirements

List every rule in the FAR-OUT Rules & Requirements document that affects this subsystem.

Source: FAR-OUT 2026-27 Rules & Requirements, Rev. 2026-08-31. AV-xxx IDs match the team's [FAR-OUT Rules Applicable to Avionics](https://claude.ai/artifact/2U62yFiEvesXc2QKdn2qTq) doc.

| Rule #                 | Requirement (quote or summary)                                                                                                                            | How it affects this subsystem                                                                                                       | Importance |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 5.5 (AV-204)           | **No more than two GPS systems operating in the 915 MHz or 440 MHz bands per stage.**                                                                     | Caps how many trackers can share those bands; a telemetry radio on 915/440 may count against the limit (open question for FAR-OUT). | HIGH       |
| 5.5.1 (AV-205)         | **Identify every transmitter frequency.**                                                                                                                 | Keep a frequency list for every onboard and ground transmitter.                                                                     | HIGH       |
| 5.5.1, 3.2.2 (AV-206)  | Frequencies needing an FCC (HAM) license require a licensed team member at the launch site; otherwise the team cannot transmit on its assigned frequency. | Using 70 cm / 2 m HAM gear means a licensed member must attend competition.                                                         | LOW        |
| 5.5.1 (AV-207)         | Without a licensed member, use an ISM-band GPS, preferably 900 MHz.                                                                                       | Default to 900 MHz ISM unless the team commits to having a licensee on site.                                                        | LOW        |
| 5.5.2 (AV-208)         | Specify tracker frequencies after the final progress update; FAR-OUT may reassign channels to avoid overlap.                                              | Radios must be retunable to another channel at short notice.                                                                        | LOW        |
| 5.5.1, 5.7.5 (AV-209)  | **Practice pulling telemetry off the rocket at ranges at least 40% beyond expected apogee.**                                                              | Link budget, antennas and ground station must close at 1.4× apogee; the range test must be done and recorded.                       | HIGH       |
| 5.4.12, 5.7.5 (AV-212) | Practice controlling wireless GSE at 2,000 ft or more; wired GSE must be tested beyond 1,000 ft. Wireless GSE is strongly recommended.                    | The bunker-to-pad launch-control link needs a ≥2,000 ft range test.                                                                 | LOW        |
| 5.4.12, 5.7.5 (AV-213) | Mount GSE radio antennas on masts to clear shrubbery and ground reflections (20 ft in 5.4.12, 10 ft in 5.7.5).                                            | Plan a ground antenna mast; mast height is an open question for FAR-OUT.                                                            | LOW        |
| 5.4.12 (AV-214)        | **Prefer 440 MHz (70 cm) or 915 MHz for GSE radio; 2.4 GHz and 5.8 GHz channels will be shared under a band-sharing scheme.**                             | Choose GSE and flight radio bands so they don't overlap each other or the GPS trackers.                                             | MEDIUM     |

## 3. Questions

Write down as many questions as you can about what you need to know. No question is too basic. Keep adding to this list while you work on the other sections.

Example: *How many IMUs will we need?*

1. .How many IMU's are we using 
2. What is the frequency of the IMUs 
3. Frequency of the GPS? 
4. Do we need to send down GPS data if it is already sending separately? 
5. Which module should be used that works best between Avionics and GSE?

## 4. Objectives

What this subsystem must do (not how it will do it). Note where each one comes from: a FAR-OUT rule number, or "team goal".
1. Send data to at least 1.4x expected apogee 
2. Miss no more than X% of the data 
3. Data packets are timestamped 
4. Send necessary data and bandwidth: 

- State data 
	- calculated attitude 
	- rates 
- Meta data 
	- Voltage 
	- State (with timestamps)
	- Tank pressures 
	- Tank valve states 
- As much raw data as possible 
	- 2-3 IMUs (what freq?)
	- 1-2 Barometers (what freq?)
	- 1 GPS (what freq?)

| #   | Objective | Source (rule # or team goal) |
| --- | --------- | ---------------------------- |
| 1   |           |                              |

## 5. Interfaces

One block per connection to another subsystem. If the other subsystem owns the interface, link to its file instead of copying the details.

### Interface: Radio and Telemetry ↔ [GSE]

- **Connects to:** GSE
- **Direction:** Data from sensors is packaged and transmitted through Radio, unpackaged, then analyzed by GSE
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
- University of Georgia used UART and I2C communications and with an RF system, sent packaged data that was unpackaged then a ground system displayed live video feed. They used a COTS flight computer, Missileworks RRC3, and BTU.656 protocol data from a COTS Runcam Nano 2.
[Implementation and Uses of Telemetry Communications in a Sounding Rocket](https://arc.aiaa.org/doi/pdf/10.2514/6.2025-99724)
- Safran’s HyperLink telemetry transmitters are often used by college rocketry teams
[HyperLink: Telemetry Transmitter - Safran DSI](https://www.safran-dsi.com/solutions/testing-amp-ground-evaluation/testing-telemetry/instrumentation-telemetry-for-flight-testing/rf-receivers-simulators-transmistters/telemetry-transmitters/hyperlink)