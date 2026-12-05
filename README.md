# Humanoid torso: single-motor MX-64T base plate

**One Dynamixel MX-64T turns the torso's base plate through a 5:1 gear pair. You type a plate angle and
it goes there, the short way round.** This is the bench script I used to characterise the base joint:
gear ratio, the angle→tick conversion, and the multi-turn logic that stops the plate unwinding the long
way round.

Lab script, not a library: no trajectory planner, no ROS node, no test suite.

> **Read [Known issues](#known-issues) before running it.** Until
> [#4](https://github.com/Osford1/Humanoid-Torso/pull/4) is merged, `basic_torso_control.py` stops with
> a `TypeError` during setup, before the motor moves.

![Torso assembly clip](docs/images/torso-assembly.gif)

## What it does

- Opens a U2D2 serial port, enables torque and prints the motor's current operating mode.
- Asks which operating mode to use (answer `4`, Extended Position Control).
- Writes the profile acceleration, profile velocity and position P/I/D gains.
- Asks for a plate angle in degrees, converts it to a motor goal through the 18:90 gear pair, and picks
  the motor goal nearest the current position so the plate takes the short way round.
- Polls the motor until it is within 10 counts of the goal, then asks for the next angle.

## Hardware

| Item | What I used |
| --- | --- |
| Motor | 1 × Dynamixel MX-64T, Protocol 2.0 |
| ID | 1 |
| Interface | U2D2 (USB to TTL) |
| Gears | 18-tooth pinion into a 90-tooth gear on the base plate (ratio 5.0) |
| Encoder | 4096 counts per motor revolution |
| Baud | 57600 |
| Port | `COM4` on my machine; change it (see Known issues) |
| Gains | P 850, I 0, D 100, written to the motor at startup |
| Base | Lazy Susan turntable bearing on an aluminium extrusion frame (see `cad/BOM.md`) |

### Wiring

1. Bolt the MX-64T into the base plate mount (the mount has one index hole for the pinion).
2. Motor → U2D2, U2D2 → laptop over USB.
3. Power the motor from its own supply.

## Software requirements

- Python 3 (dry-run checked with 3.13)
- [`dynamixel-sdk`](https://pypi.org/project/dynamixel-sdk/) (checked with 4.1.0), listed in
  `requirements.txt`

## Installation

```bash
git clone https://github.com/Osford1/Humanoid-Torso.git
cd Humanoid-Torso
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python basic_torso_control.py
```

The intended sequence:

1. it opens the port, enables torque and prints the current operating mode,
2. it **asks for an operating mode**: enter `4` (Extended Position Control), which is the mode
   multi-turn absolute positioning needs,
3. it prompts `Enter angle (0 - 360, -9999999 to exit)`; enter a plate angle in degrees,
4. it reads the present position, computes the nearest equivalent motor target, writes it, and polls
   the position every loop until the motor is within 10 counts of the target,
5. enter `-9999999` to exit; torque is disabled and the port closed.

```text
Enter angle (0 - 360, -9999999 to exit): 90
Enter angle (0 - 360, -9999999 to exit): 0
Enter angle (0 - 360, -9999999 to exit): -9999999
```

### Knobs

| Constant | File | Default | What it does |
| --- | --- | --- | --- |
| `DXL_ID` | `basic_torso_control.py` | 1 | motor ID |
| `BAUDRATE` | `basic_torso_control.py` | 57600 | bus speed |
| `DEVICENAME` | `basic_torso_control.py` | `"COM4"` | meant to be the serial port, but the port is opened with a hard-coded `PortHandler("COM4")` on line 51; change that line too |
| `TEETH_SMALL`, `TEETH_LARGE` | `basic_torso_control.py` | 18, 90 | gear teeth; sets `GEAR_RATIO = 5.0` |
| `PLATE_PERIOD_DEG` | `basic_torso_control.py` | 360.0 | one plate revolution |
| `MOTOR_PERIOD_DEG` | `basic_torso_control.py` | 1800.0 | the same revolution in motor degrees |
| `COUNTS_PER_TURN` | `basic_torso_control.py` | 4096.0 | counts per motor revolution |
| `POSITION_P_GAIN` / `_I_` / `_D_` | `basic_torso_control.py` | 850 / 0 / 100 | written to the motor at startup through `init.setPosition_*_gain()` |
| `PROFILE_ACCELERATION` | `basic_torso_control.py` | 20 | ramp-up |
| `PROFILE_VELOCITY` | `basic_torso_control.py` | 200 | cruise speed |

Changing `TEETH_SMALL`/`TEETH_LARGE` is the one edit needed to retarget this at a different gear pair:
the ratio feeds both the angle conversion and the multi-turn period.

## Project structure

```text
basic_torso_control.py   main script: setup, mode prompt, angle prompt, multi-turn target, motion wait
initialize.py            helpers: torque, operating mode, profiles, gains, extended-position loop
requirements.txt         Python dependency
cad/
  torso-v3.step          Torso V3: the printed facade (case)
  stl/                   Torso V3 printed parts
  torso-gears-5-to-1/    18-tooth pinion and 90-tooth plate gear (STEP + STL)
  lazy-susan-torso/      full torso on the Lazy Susan base (STEP + STL)
  BOM.md                 draft bill of materials (items marked CHECK still to confirm)
docs/images/, docs/videos/   photos, renders and the assembly clip
```

## How it works: choosing the short way round

A plate angle repeats every 360°. The motor does not: it keeps counting past one revolution, so
"plate at 0°" is a different motor position every turn. The script reads the motor's present position,
converts it to degrees, then picks the integer `k` that puts the target nearest the current angle:

```python
motor_angle_desired_deg = plate_angle_deg * GEAR_RATIO
k = round((motor_angle_current_deg - motor_angle_desired_deg) / MOTOR_PERIOD_DEG)
motor_angle_target = motor_angle_desired_deg + k * MOTOR_PERIOD_DEG
```

`MOTOR_PERIOD_DEG` is one full plate revolution in motor degrees: 360° × 5 = 1800°. Without the `k`
term the plate takes the long way round and can run through the cable. With it, commanding 0° from 10°
moves 10° back, not 350° forward. That logic is `extended_position_control()` in `initialize.py`.

## Known issues

Found by reading the code and dry-running it against a fake `dynamixel_sdk` on 2026-12-05. Not yet
checked on the hardware.

1. **Setup crashes.** Lines 73, 80, 83, 86 and 91–93 of `basic_torso_control.py` call the helpers in
   `initialize.py` without the `packetHandler` argument, for example
   `init.readOperatingMode(portHandler, DXL_ID, OPERATING_MODE_ADDRESS)`. The helpers take
   `packetHandler` first, so the script stops at line 73 with
   `TypeError: readOperatingMode() missing 1 required positional argument`. Fixed in
   [#4](https://github.com/Osford1/Humanoid-Torso/pull/4), which passes `packetHandler` first, as line
   70 does; with that fix the dry run completes.
2. **`DEVICENAME` is ignored.** Line 51 opens `PortHandler("COM4")` directly.
3. **The wait loop can hang on a negative goal.** The short-path logic can pick a negative motor goal
   (for example plate 350° from a start of 0° gives −568 counts). The present position is read back
   as an unsigned 32-bit value, so `abs(target - present) <= 10` is never true and the loop never
   exits. This is the likely cause of the "never exits the wait loop" row below.

### Troubleshooting (errors I actually hit)

| Symptom | Cause | Fix |
| --- | --- | --- |
| `failed to open the port` | wrong COM number | check Device Manager / `ls /dev/ttyUSB*`, then edit line 51 |
| Motor holds but does not move | wrong operating mode | enter `4`; position mode (3) is single-turn |
| Plate takes the long way round | `MOTOR_PERIOD_DEG` does not match the real ratio | count the teeth and fix `TEETH_SMALL`/`TEETH_LARGE` |
| Motor buzzes or oscillates at the target | gains too stiff for the load | lower `POSITION_P_GAIN`; it is written to the motor at startup, so editing the constant is enough |
| Script never exits the wait loop | position stalled more than 10 counts away, or a negative goal (issue 3) | the 10-count threshold is the tolerance in `extended_position_control()` |

### Limitations

Ran on the bench with the real mechanism. The script's loop is polling-based, so it prints a position
line per iteration; it was written to watch the joint settle, not to drive the robot. Next step was
feeding this from the robot's control layer instead of the terminal, which never happened in this file.
No soft limits and no homing.

## Pictures

![Torso V3, CAD](docs/images/torso-v3-cad.png)
*Torso V3 in CAD.*

![5:1 gear pair, CAD](docs/images/torso-gears-5-to-1-cad.png)
*The 18-tooth pinion and 90-tooth plate gear.*

![Humanoid torso, white case](docs/images/torso-case-finished.jpg)
*PLA case: wood filler finish with paint.*

![Torso case, second view](docs/images/torso-case-side.jpg)
*Same shell from the other side, with the upper section angled.*

![Aluminium extrusion frame](docs/images/torso-frame.png)
*Aluminium extrusion frame, T-nuts for adjustable sizing.*

![Lazy Susan base](docs/images/torso-lazy-susan.png)
*Lazy Susan structure: low-friction rotation base, being fitted on the round base plate.*

[Video: torso-assembly.mp4](docs/videos/torso-assembly.mp4) (the clip at the top of this page).

## CAD

Exported from Fusion; units are millimetres. `cad/BOM.md` lists printed, cut and bought parts; it is a
draft and items marked CHECK still need confirming. The mechanism is the MSP team's design (see
Credits).

## Credits

Built for the University of Melbourne MSP humanoid's torso mechanism: the mechanism and gearing are
the team's, the control code here is mine. Servo API from
[ROBOTIS DynamixelSDK](https://github.com/ROBOTIS-GIT/DynamixelSDK) (Apache-2.0); control-table
addresses and the MX-64T page are from the [Robotis e-manual](https://emanual.robotis.com/docs/en/dxl/mx/mx-64-2/).

MIT, see `LICENSE`.
