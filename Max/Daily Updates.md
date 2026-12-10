# Max: Daily Updates

**Subsystem:** Sensors

Add a new entry under **Log** each day you work on avionics, newest first. See the [Team Updates README](../README.md) for what each field means.

## Template

Copy this block, paste it under **Log**, and fill it in:

```markdown
## YYYY-MM-DD

**Worked on:** -\
**Completed:** -\
**Next:** -\
**Blockers:** -\
**Parts:**
- part name | subsystem | qty | status
```

## Log

<!-- Newest entry goes directly below this line. -->

## 2026-12-09

**Worked on:** I configured and constructed the pin layout for my barometer and IMU on our CPU in CubeMX. I began the KiCad schematic of the sensor suite.\
**Completed:** CubeMX pin layout for sensors.\
**Next:** Finish KiCad schematic.\
**Blockers:** -\
**Helped:** -\
**Helped by:** Alex\
**Collaboration notes:** -\
**Photos:**\
![2026-12-09 photo 1](photos/2026-12-09-a39d9113ae.jpg)\
**Parts:**
- none

## 2026-12-03

**Worked on:** I finalized the Barometer to be the BMP390. I then figured out which pins the BMI270 and BMP390 could share and which could have shared lines in preparation for the sensor suite KiCad schematic. I also discussed the mode that the IMU will be in so that she could compare specs and requirements with radios she is researching. I also discussed the chip for the flight controller we will be using  (STM32H743ZIT6) with Alex to get an idea for the future CubeMX pin assignments.\
**Completed:** Selected barometer (BMP390).\
**Next:** I plan to start my KiCad schematic and CubeMX layout.\
**Blockers:** -\
**Helped:** Lucie\
**Helped by:** Alex\
**Collaboration notes:** -\
**Parts:**
- BMP390 | Sensors | 2 | needed

## 2026-11-19

**Worked on:** Ironed out rule specifications for the scoring data sensors. Researched possible barometers.\
**Completed:** -\
**Next:** Finalize barometer and find magnometer. Configure pin layout for sensor suite. Begin kicad schematic for sensor suite.\
**Blockers:** My own expertise :'(.\
**Helped:** Alex\
**Helped by:** -\
**Collaboration notes:** -\
**Parts:**
- none

## 2026-11-18

**Worked on:** I discussed IMU configuration with Caleb to get a better idea of his needs and timelines. Further researched the BMI270 IMU, particularly its required circuitry and pin layout.\
**Completed:** Selected the BMI270 as our IMU.\
**Next:** I plan to further look into the BMI270 pin layout and circuitry. I also plan to find a magnometer and barometer to integrate into the sensor suite.\
**Blockers:** My own expertise :,(\
**Helped:** Caleb\
**Helped by:** Caleb\
**Collaboration notes:** -\
**Parts:**
- BMI270 | Sensors | 2 | needed
