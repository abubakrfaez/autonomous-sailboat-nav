# Autonomous Sailboat Navigation

<p align="center">
  <img src="assets/figures/canal_gps.png" alt="GPS track of an autonomous run on the Aston Junction canal" width="480">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino_Mega_2560-00979D?logo=arduino&logoColor=white" alt="Arduino Mega 2560">
  <img src="https://img.shields.io/badge/Firmware-C%2B%2B-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Analysis-Python_3-3776AB?logo=python&logoColor=white" alt="Python 3">
</p>

Waypoint navigation for a small wind-driven sailboat, running entirely on an Arduino Mega 2560 with no laptop or ground station. The boat follows the line-following controller of Jaulin and Le Bars (2013), tacks on its own when the target lies upwind, and is switched between manual and autonomous control by gestures on an ordinary two-channel RC transmitter.

Built by a team of six students for the Autonomous System Design module (EI4ASD) of the MSc Robotics and Autonomous Systems at Aston University, Birmingham.

**My role.** I led the team. I verified the hardware, designed and wrote all of the software, including the finite state machine, designed the tests and ran the trials on the water.

The boat was tested in two stages: a dry run on land, then runs on a narrow canal with the boat on a safety tether. It has not yet sailed in open water.

## How it works

- **Guidance.** Line following toward a recorded waypoint with the Jaulin and Le Bars vector field, with a cutoff distance of 12 m.
- **Tacking.** When the desired course falls inside the no-go zone, 45 degrees either side of the wind, the boat sails on one tack just outside it. A 0.5 m hysteresis on the cross-track error stops it from switching tack too often.
- **Control.** Proportional rudder control, 20 degrees of rudder per radian of heading error, limited to ±50 degrees. A cardioid sail law closes the sail in a headwind and eases it fully downwind.
- **Gestures.** With the sail stick fully down, holding the rudder stick right for 1.5 s records the current position as the target, and holding it left for 1.5 s starts autonomous mode. Moving the sail stick up cancels autonomous mode, after a 3 s grace period.
- **Safe Park.** Inside 7.0 m of the target the boat counts as arrived: it stops navigating, eases the sail and centres the rudder. The 7.0 m radius comes from the accuracy of the GPS.
- **Timing.** A non-blocking loop timed with `millis()` reads the sensors at 10 Hz, runs the guidance at 5 Hz and logs to the SD card at 4 Hz. A GPS jump of more than 50 m in one step is ignored.

## Hardware

| Part | Model | Connection |
|---|---|---|
| Microcontroller | Arduino Mega 2560 | |
| GPS | Seeed Grove Air530Z | Serial2 (pins 16, 17) |
| Compass | CMPS12, tilt-compensated | Serial3 (pins 14, 15) |
| Wind sensor | Wind direction and speed | A15 (direction), pin 19 interrupt (speed) |
| Servo driver | Adafruit 16-channel PWM shield | I2C, address 0x40 |
| Sail winch | Hitec HS-785HB | Shield channel 0 |
| Rudder servo | Hitec HS-322HD | Shield channel 1 |
| SD card | HW-125 module | SPI, CS pin 53 |
| RC receiver | Two channels used | Pin 2 (rudder), pin 23 (sail) |

## Tests and results

**Dry run on land** (`data/dry_tests/Dry_test.CSV`). The boat was carried along a path on the university grounds with the whole system running, to test the software and sensors before going on the water. In the autonomous part, 122 s long, the distance to the target fell from 53.7 m until arrival was detected at 6.1 m and Safe Park was triggered. The logged sail commands follow the cardioid law to within about one PWM unit on average. The motion came from the person carrying the boat, so this run says nothing about sailing performance.

**Canal runs** (`data/field_tests/NAV027.CSV`). The Aston Junction canal is 5 to 10 m wide, while the arrival circle and the GPS error would need about 24 m, so the boat was kept on an 11 m safety tether. The log covers about 104 minutes. Autonomous mode was started 20 times, and the boat reached the target in 4 of them. When the boat came close to the canal banks, the operator took back control with the cancel gesture.

| Run | Duration | Start distance | Arrival detected at |
|---|---|---|---|
| 1 | 21 s | 15.9 m | 6.6 m |
| 2 | 22 s | 7.2 m | 6.6 m |
| 3 | 592 s | 34.1 m | 6.7 m |
| 4 | 452 s | 22.8 m | 6.1 m |

The arrival distance is where the boat was when its GPS first placed it inside the 7.0 m circle. Run 4, shown in the map above, is the one analysed in the project report: mean wind 0.8 m/s with gusts to 3.6 m/s, and the sail eased from 360 to 240 PWM on arrival.

<p align="center">
  <img src="assets/figures/canal_dynamics.png" alt="Rudder and sail commands during canal run 4" width="760">
</p>

The figures of the dry run are `assets/figures/dry_test_gps.png` and `assets/figures/dry_test_dynamics.png`.

## Limitations

- The tether and the narrow canal shaped the boat's path, so path efficiency could not be judged. Untethered trials in wider water are the next step.
- In the dry run the GPS gave a new position only about every 2 s, so the boat moved 1.2 to 1.6 m between fixes.
- The rudder gain of 20 still needs tuning in open water.
- Safe Park is not held: after arrival the firmware returns to manual mode, and the next control step applies the RC sticks again. A latched park state would fix this.

## Repository layout

```
src/        Arduino firmware: main.ino and the GPS, compass, wind, RC, servo and navigation classes
analysis/   Python scripts for the logs
data/       dry_tests/Dry_test.CSV (dry run) and field_tests/NAV027.CSV (canal)
assets/     figures
```

## Running it

**Firmware.** Install the Arduino IDE and these libraries from its Library Manager: Adafruit PWM Servo Driver Library, TinyGPSPlus and TimerOne. The IDE needs a sketch to sit in a folder of the same name, so copy the files in `src/` into a folder called `main` and open `main/main.ino`. Select the Arduino Mega or Mega 2560 board and upload.

**Analysis.**

```bash
pip install -r analysis/requirements.txt
python analysis/plot_NAV027_success.py   # map and actuator figures for each canal arrival
python analysis/plot_navtest4.py         # two-panel figure of the dry run
```

Both scripts write their figures into `analysis/`. Without `contextily` and `pyproj` the maps have no satellite background. `nav_analysis.py` is an early diagnostic script for a bench log with an older column layout, kept for reference.

## Acknowledgements

Dr Jian Wan, Senior Lecturer at Aston University, supervised the project and supported the trials on the canal. Aston University provided the canal access and the laboratory equipment. My MSc studies were funded by the Ernest Edward Scholarship.
