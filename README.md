# AI-Based Recycling Sorting System (Smart Bin)

A smart bin that sorts **plastic, glass, metal and paper** automatically. Three AS726X near-infrared (NIR) spectroscopy sensors read each item and **take a majority vote** on its material; a stepper-motor carousel then turns the matching bin into place. The goal is sorting at the source, in public spaces like malls and parks, to cut contamination before recyclables reach a facility. An experimental camera + YOLOv9 + Google Coral TPU path explores vision-based sorting.

<p align="center">
  <img src="media/smart-bin-assembly.png" width="48%" alt="SolidWorks model of the full smart bin: frame, sorting chamber and rotating carousel of four bins">
  <img src="media/sorting-chamber.png" width="48%" alt="SolidWorks model of the sorting chamber with three NIR sensor mounts and the servo-driven linkage">
</p>
<p align="center"><em>SolidWorks models: the full smart bin (left) and the sorting chamber with its three NIR sensors (right)</em></p>

## Results

| Metric | Before | After | How it was measured |
|---|---|---|---|
| Classification efficiency | [baseline] | +20% | [e.g. correct sorts out of N test items: one sensor vs. three voting sensors?] |
| System responsiveness | [baseline] | +30% faster | [e.g. time from item drop to bin in position, in ms] |

<!-- Fill in the baselines. "Compared to what?" is the first question an interviewer asks.
     If the 20% came from adding the 3-sensor vote, say so: it's a strong design story. -->

## How it works

```
                 ┌── AS726X NIR sensor 1 ──┐
item drops ──▶   ├── AS726X NIR sensor 2 ──┼──I2C──▶ controller ──▶ majority vote ──▶ stepper turns carousel ──▶ item released into bin
into chamber     └── AS726X NIR sensor 3 ──┘
```

1. **Chamber:** the item drops into a clear tube with three NIR sensors mounted around it.
2. **Sensing:** each AS726X sensor takes a spectral reading and classifies the item on its own. All three run identical code.
3. **Voting:** the final class is the one at least two sensors agree on. With no majority, the bin reports "no object identified" instead of guessing:

| Sensor 1 | Sensor 2 | Sensor 3 | Final classification |
|---|---|---|---|
| Plastic | Metal | Plastic | Plastic |
| No object | Plastic | Plastic | Plastic |
| Glass | Metal | Plastic | No object identified |

4. **Sorting:** a stepper motor rotates the four-bin carousel (plastic, glass, metal, paper) under the chamber, and [the servo-driven linkage] releases the item.
5. **Vision (experimental):** YOLOv9 with a camera on a Google Coral TPU, tested as a path to camera-based sorting. [What did you find?]

## Mechanical design (SolidWorks)

- **Frame:** 2020 aluminum extrusions, with a top panel for the electronics and display.
- **Sorting chamber:** a clear tube with mounts for the three NIR sensors, driven by [servo/stepper] motors through a linkage arm.
- **Carousel:** a stepper-driven rotating base carrying four easy-to-clean bins, one per material.
- **Safety and flexibility:** moving parts are enclosed; bin sizes can be changed and sensors added or swapped.

SolidWorks files are in [`cad/`](cad/), with PDF drawings exported so you can view them without SolidWorks.

## Repository layout

```
cad/        SolidWorks parts and assemblies + exported PDF drawings
src/        controller code: sensor reading, voting, carousel control
vision/     YOLOv9 + Coral TPU experiment
media/      renders, photos, demo video link
```

## What I'd do next

- Add more NIR sensors or better calibration for accuracy
- Replace the per-sensor rules with a trained classifier on the spectral readings
- Make the carousel reliable for heavier or irregular items
- Add IoT connectivity to report bin usage and fullness in real time

---
**My role:** I led the sensing and electronics: all of the NIR sensor integration, the firmware and majority-vote logic, and the hardware and electronics wiring. I also contributed to the SolidWorks design; the frame was designed by the team's mechanical engineer.

Engineering design project, University of Guelph (team project).
