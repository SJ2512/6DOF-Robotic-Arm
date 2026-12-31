# 6-Servo Robot Arm

> Early learning build and solo project, September 2025. Now disassembled. The code and the URDF were AI-generated, and the files are no longer available.

An arm with five joints and a gripper, built from bought aluminium brackets.

![Complete setup](images/roboarm%20complete%20setup.jpeg)

## Joints

| Joint | Servo |
|---|---|
| Base | 20 kg·cm |
| Shoulder | 20 kg·cm |
| Elbow | 15 kg·cm |
| Wrist pitch | MG996R |
| Wrist roll | MG996R |
| Gripper | MG996R |

## Parts

| Part | Qty |
|---|---|
| Arduino Mega 2560 | 1 |
| Servo shield (HowToMechatronics design) | 1 |
| Servos, as listed above | 6 |
| Variable bench supply, set to 6.5 V | 1 |
| Aluminium brackets, claw, servo mounts, M3 and M4 fasteners | |

## What I did

- Assembled the arm and wired it.
- Tested it with basic code to check that everything worked.
- Tried ROS 2 and MoveIt with AI-generated files, mostly by copy and paste. The real arm moved along with the model.
- Measured a reach of about 48 cm. It picked up a 100 g cube, but I never tested the payload properly.

## What went wrong and what I learned

- At 5 V the servos jittered. A higher voltage helped.
- The heavy aluminium brackets and claw made the arm wobble, even with 20 and 15 kg·cm servos.
- That pushed me toward a lighter, stepper-based arm, which I plan to build in 2027.

## Credits

- Servo shield: [Arduino Ant Hexapod Robot](https://howtomechatronics.com/projects/arduino-ant-hexapod-robot/) by Dejan, HowToMechatronics
