# Model Rocket: Precision Apogee with Altimeter Payload

**AE 1601: Introduction to Aerospace Engineering · Georgia Tech · Fall 2024**  
**Team:** Landon Sosebee, Aiden Bernstein, Ethan Chitnis

<img src="media/launch.gif" width="300" align="right" />

**Goal:** design and fly a model rocket to an apogee of exactly **125 ft** while carrying a fragile altimeter in a payload bay, keeping a stability margin between 1 and 2 calibers.

We started from an Estes Viking kit but redesigned almost all of it. Most of the airframe was modeled in OpenRocket and CAD and 3D printed in PLA, which let us control the size and mass of every part.

**Result:** stable flight to **92 ft** (altimeter), against an OpenRocket prediction of 141 ft. Most of this writeup is about why it came up short.

<br clear="right"/>

## My role

We split the design, simulation, and build work evenly across the three of us. I was responsible for **3D printing the airframe parts**, including the reprints after each design iteration.

## Design

| | |
|---|---|
| ![OpenRocket model](media/openrocket_model.png) | ![Printed parts](media/printed_parts.png) |
| OpenRocket model | Printed parts before assembly |

- **Airframe:** 14.43 in long, 0.906 in diameter, one uniform printed body tube sized to fit the altimeter. This avoided a transition piece but added mass.
- **Material:** PLA, picked over PETG for strength-to-weight. PETG is stronger but heavier, and PLA had enough margin for model rocket loads.
- **Motor:** Estes A8-3
- **Recovery:** switched from the kit streamer to a parachute (see below)
- **Payload:** altimeter cushioned in a vented payload bay. The vent holes let static pressure inside match outside so the altitude reading is accurate.

### CAD

| Nose cone | Payload bay | Integrated bulkhead/hook | Body tube + fins |
|---|---|---|---|
| ![](media/cad_nosecone.png) | ![](media/cad_payload_bay.png) | ![](media/cad_bulkhead_hook.png) | ![](media/cad_body_tube_fins.png) |

## Design iterations

1. **Undersized payload bay and loose nose cone.** The first print didn't fit the altimeter, and the nose cone didn't seat. We reprinted both with corrected dimensions.
2. **Streamer → parachute.** OpenRocket predicted a **50 mph** landing with the streamer. Safe model rocket landings are under about 14 mph, so we switched to a parachute.
3. **Glued internals → printed-in features.** Gluing the bulkhead, engine block, and shock-cord hook deep inside the tube was imprecise. We remodeled the body tube with the engine block built in and merged the bulkhead and hook into one printed part.
4. **Landing speed creep.** The reprint added mass and pushed landing speed back up, so we added cushioning around the altimeter instead of adding another redesign loop.

## Weight and balance

| Component | Mass (oz) |
|---|---|
| Nose cone | 0.413 |
| Payload bay | 0.522 |
| Altimeter | 0.260 |
| Body tube + fins | 0.750 |
| Parachute | 0.092 |
| Shock cord | 0.049 |
| Tube coupler | 0.018 |
| Bulkhead/hook | 0.011 |
| Engine block | 0.004 |
| **Measured total** | **2.119** |

- **CG:** 8.79 in from nose · **CP:** 10.30 in from nose
- **Stability:** (10.30 − 8.79) / 0.906 = **1.66 calibers**, inside the 1.5 to 2.0 target

## Predicted vs. actual

| | Apogee |
|---|---|
| Target | 125 ft |
| OpenRocket prediction | 141 ft |
| Expected (after ~25 ft OpenRocket overshoot, per AE Maker Space mentors) | ~116 ft |
| **Measured (altimeter)** | **92 ft** |

![Altimeter data](media/altimeter_flight_data.png)

The flight was stable and matched the OpenRocket stability prediction, drifting slightly with the wind. Two things went wrong after apogee: the parachute partially melted together from the ejection charge and acted more like a streamer, and the motor was pushed out the back at ejection. The altimeter still came back intact.

### Why it came up short

Looking back at the data now, our original report blamed mass, but the numbers don't fully back that up. **The measured mass (2.12 oz) was lower than OpenRocket's estimate (2.33 oz)**, which should have made the rocket go *higher* than predicted, not lower. So the miss probably came mostly from drag and losses OpenRocket didn't model:

- the rough, layer-lined surface of the 3D-printed parts versus the smooth finish OpenRocket assumes
- tape added around the nose cone joint and the motor for fit
- launch rod friction and the wind that curved the flight path

The lesson I took from it: a simulation is only as good as its inputs. Measuring real part masses was the right move. The next step would have been to calibrate drag, for example by flying once and adjusting the simulation's surface finish setting until it matched the result.

## What I'd change

- Thinner printed walls, or a cardboard body tube with printed fins and nose cone only
- More flame protection (wadding) and a longer shroud line so the parachute deploys fully
- Friction-fit or clip motor retention instead of tape
- A B-class motor (e.g. Estes B4-4) for more margin, with the delay chosen to match the new apogee

## Files

- [`docs/Rocket_Project_Report.pdf`](docs/Rocket_Project_Report.pdf): full team report (design, weight and balance, test data, references)

## Tools
OpenRocket · SolidWorks · 3D printing (PLA) · Altimeter data logging
