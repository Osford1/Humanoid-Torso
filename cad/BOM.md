# Bill of materials: humanoid torso

Draft generated from the Fusion designs on 2026-12-04. Items marked **CHECK** still need confirming
against the real build. Check with the MSP team which parts are team design before publishing.

## Files

| File | What it is |
|---|---|
| `torso-v3.step` | Torso V3: the PLA facade (case) |
| `stl/` | Torso V3 printed parts (facade bodies, bracket) |
| `torso-gears-5-to-1/` | The 18-tooth pinion and 90-tooth plate gear (5:1), STEP + STL |
| `lazy-susan-torso/` | Full torso on the Lazy Susan base: facade, MDF storage boards, Dynamixel bracket, gears |

## Printed / cut parts

| Part | Size (mm) | Made by | File |
|---|---|---|---|
| Torso facade (2 bodies) | 280 × 410 × 222 | 3D print (PLA, wood filler + paint) | `stl/Torso_Facade__*.stl` |
| Spur gear, 18 teeth (pinion) | 60 × 59 × 15 | 3D print | `torso-gears-5-to-1/stl/` |
| Spur gear, 90 teeth (plate gear) | 276 × 276 × 12 | CHECK (print or laser cut) | `torso-gears-5-to-1/stl/` |
| Dynamixel bracket | 74 × 65 × 40 | 3D print | `lazy-susan-torso/stl/` |
| Storage boards (`Right 1/2`, `Left 1/2`, `Component1`) | 90–207 × 12 | MDF, laser cut. CHECK | `lazy-susan-torso/stl/` |

## Bought parts

| Part | From the model | Qty | Source |
|---|---|---|---|
| Dynamixel MX-64T | `MX-64AT_AR`; README | 1 | ROBOTIS |
| U2D2 USB interface | README | 1 | ROBOTIS |
| Lazy Susan turntable bearing, 400 mm | `Lazy susan` | 1 | CHECK |
| Aluminium extrusion, 20 × 20 (50 mm) | `Component2`–`4` | 3 | CHECK |
| Aluminium extrusion, 10 × 10 (60, 80, 148 mm) | `Component5`, `6`, `11` | 4 | CHECK |
| T-nuts / corner brackets | `Body003[1]`, `Body1[1]` | CHECK | |
| Fasteners | | CHECK | |
