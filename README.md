# ByteDog

A low-cost quadruped robot: 3D-printed body, 8 SG90 servos (2 per leg) and an ESP32. All parts come from AliExpress.

<img src="images/3.jpeg" alt="ByteDog" width="500">

| CAD model | Assembled |
|---|---|
| <img src="3d/Final.png" alt="CAD" width="250"> | <img src="images/1.jpeg" alt="Assembled" width="250"> |

<img src="images/2.jpeg" alt="Leg detail" width="500">

Two servos per leg: one at the hip, one at the knee.

## Parts

| Part | Qty |
|---|---|
| ESP32 DevKit | 1 |
| SG90 servo | 8 |
| LM2596 step-down converter | 1 |
| TP4056 charging module (Li-ion) | 1 |
| Li-ion cell or 2S LiPo | 1 |
| Dupont wires, screws, spacers | - |
| 3D-printed parts (`3d/`) | see below |

## 3D files

| File | Print |
|---|---|
| `3d/ByteDog_.stl` | 1 (body) |
| `3d/ByteDog_Leg_L.stl` | 2 |
| `3d/ByteDog_Leg_R.stl` | 2 |
| `3d/ByteDog_Foot.stl` | 4 |

## Assembly

1. Print the parts.
2. Mount the 8 servos on the body and legs.
3. Wire the servos to the ESP32 (breadboard or perfboard).
4. Add the battery, charging module and step-down converter (servos at 5 V).
5. Flash the ESP32 with PlatformIO or the Arduino IDE.

The firmware is not in this repository yet.

## Next steps

- Drive the walk cycles from animations made in Blender.
- Run the servos at a higher voltage for more torque.
- Add a low-latency control link (real-time remote control).
