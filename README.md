# Transformable Biomimetic Hexapod Robot

A six-legged walking robot that transforms from a **spider** into a **scorpion** by deploying a tail from beneath its body. First-year Mechatronics Engineering project at Universidad Internacional del Ecuador (UIDE), developed between September and December 2019.

<img width="1032" height="774" alt="robot_final_version" src="https://github.com/user-attachments/assets/81753df1-c262-4c38-ad55-13f352d33cf9" />


## Overview

- **Two functional states:** walks as a spider; extends a tail to take the shape of a scorpion.
- **18 DOF locomotion:** six radially arranged legs, each with three joints (coxa, femur, tibia) driven by MG90S servomotors.
- **Tail mechanism:** a stepper motor drives a rack and pinion that pushes a two-syringe hydraulic link, inspired by the hydraulic leg extension of real spiders.
- **Gripper:** driven by an additional servomotor.
- **Gait:** alternating tripod, so three legs always form a stable support triangle.
- **Control:** USC-32 servo controller with a wireless PS2 gamepad.
- **Structure:** 3D printed in PLA.

<img width="877" height="726" alt="robot_render" src="https://github.com/user-attachments/assets/526ea976-2de5-49ed-a9e1-262254e0d8a3" />


## Documents

| Document | Description |
|---|---|
| [Paper](<docs/Paper - Design and Implementation of a Transformable Biomimetic Hexapod Robot.pdf>) | Design, leg kinematics (mobility, forward and inverse), gait strategy, results and test plan |
| [Presentation](<docs/Presentation - Transformable Biomimetic Hexapod Robot.pdf>) | Project presentation slides |
| [User manual](<docs/User Manual.pdf>) | Operation and maintenance manual |

## Hardware

| Component | Qty. | Function |
|---|---|---|
| TowerPro MG90S servomotor | 18 | Legs |
| Servomotor | 1 | Gripper |
| Stepper motor | 1 | Tail (rack and pinion) |
| USC-32 servo controller | 1 | Control |
| PS2 wireless receiver and gamepad | 1 | Remote control |
| 7.4 V, 2600 mAh LiPo battery | 1 | Power supply |
| Voltage regulator | 1 | Regulation |

## About the software

The first prototype used an Arduino Mega with an HC-06 Bluetooth module, but coordinating 18 servos in C++ became hard to manage. The final version moved to a USC-32 board, whose PC software lets you set each servo's position and save sequences of poses as *action groups*. The walking, turning, gripper and tail routines were built this way and mapped to buttons on the PS2 gamepad, so this repository contains no firmware source code.

## Credits

The mechanical design of the legs and body is based on the open-source [Hexapod v2](https://github.com/SmallpTsai/hexapod-v2-7697) by Smallp Tsai. The body was modified to house the tail mechanism and the gripper, and the electronics were replaced.

## Authors

- María Fernanda Maldonado
- Christian Montúfar

School of Mechatronics Engineering, Universidad Internacional del Ecuador, Quito, Ecuador.

## License

The documents in this repository are licensed under [CC BY 4.0](LICENSE).
