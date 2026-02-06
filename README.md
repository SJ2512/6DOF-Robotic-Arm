# 6-DOF High-Torque Robotic Arm Platform

## Overview

This project is a high-torque 6-DOF robotic arm platform engineered for smooth, precise, and repeatable manipulation.
Built as a personal obsession and long-term development platform, the system focuses on achieving stable motion, proper power delivery, and realistic payload capability using hobby-grade servo actuation.

The arm is designed not as a toy pick-and-place unit but as a **serious mechatronic manipulation platform** for studying motion control, payload behavior, and future vision-assisted desk automation.

Current development focuses on achieving visually smooth and mechanically stable motion before payload stress testing and advanced autonomy integration.

---

## Key Specifications

| Parameter     | Value                                    |
| ------------- | ---------------------------------------- |
| DOF           | 6                                        |
| Reach         | ~48 cm                                   |
| Base Rotation | 180°                                     |
| Actuation     | High-torque metal gear servos            |
| Control       | Arduino Mega + dedicated servo power PCB |
| Power System  | External high-current regulated supply   |
| Motion Focus  | Smooth trajectory & repeatability        |
| Status        | Active development                       |

---

# Why this project exists

Most hobby robotic arms suffer from:

* Weak power delivery
* Servo jitter
* Poor motion smoothness
* Low payload capability
* Inconsistent repeatability

This project was built to engineer a **stable, high-current, smooth-motion servo manipulator** capable of continuous operation and realistic manipulation tasks.

The objective is to study:

* Multi-servo power distribution
* Torque vs structure stability
* Motion smoothing algorithms
* Payload limits of hobby servo systems
* Integration toward intelligent desk-assist robotics

---

# Mechanical Architecture

## DOF Layout

| Joint        | Actuator               |
| ------------ | ---------------------- |
| Base (waist) | 20 kg·cm digital servo |
| Shoulder     | 20 kg·cm digital servo |
| Elbow        | 15 kg·cm digital servo |
| Wrist pitch  | MG996R                 |
| Wrist roll   | MG996R                 |
| Gripper      | MG996R                 |

All servos use metal gear systems for improved durability.

**Total reach:** ~48 cm
**Structure weight:** ~372 g brackets
**Servo weight:** ~345 g

Aluminium brackets, multipurpose mounts, and bearing-supported joints provide structural integrity.

Bearings used:

* F693ZZ bearings for smoother rotation and load handling.

---

# Power Architecture (Critical Engineering Area)

This arm is designed around **high-current stable servo power delivery**, a common failure point in hobby robotic arms.

## Input Power

* External regulated variable power supply
* 6.5V high-current servo rail
* Up to ~20A available

## Regulation

Originally built using:

* 24V 5A AC-DC supply
* 300W buck converter

Later converted into a dedicated variable bench supply now used to power the arm.

## Distribution

A dedicated high-power servo distribution PCB (stacked on Arduino Mega) handles:

* Bulk capacitors
* High-current traces
* Stable servo rail distribution
* Noise suppression

This eliminated:

* Voltage drop
* Brownouts
* Random servo resets

Before PCB integration:

* PCA9685 used only for signal generation
* External power routing via PCT connectors

---

# Control System

## Current Control Mode

Primary control currently uses Arduino-based motion scripting with advanced smoothing logic.

Focus areas:

* Cosine easing motion profiles
* Gradual acceleration/deceleration
* Reduction of jerk between joint transitions
* Repeatable motion sequences

The main objective is achieving **visually smooth, stable motion** before heavy payload testing.

---

# Motion Characteristics

The most distinctive feature of this arm is its **extremely smooth and visually refined motion** achieved through:

* Mathematical motion easing
* Careful servo tuning
* Stable power delivery
* Mechanical balancing

This results in movement quality significantly smoother than typical hobby servo arms.

---

# Engineering Challenges & Observations

## Servo Behaviour & Deadband Effects

Unexpected behavior observed:

MG996R analog servos:

* Wide deadband
* Ignore micro deviations
* Result: smoother visual motion

High-torque digital servos:

* Very low deadband
* Constant micro-correction
* Result: jitter and “hunting” effect

This created a counterintuitive scenario where:

> High-end digital servos sometimes appeared less stable than analog ones.

This insight is now shaping further control tuning.

---

## Structural Stability

Some structural flex contributes to:

* Micro positional deviations
* Servo correction loops
* Visible jitter

Future reinforcement planned to improve rigidity.

---

## Voltage & Torque Behavior

Initial testing at 5V caused:

* Shoulder servo jitter
* Reduced torque stability

Increasing servo voltage improved:

* Holding torque
* Stability
* Motion smoothness

---

# Current Development Status

Mechanically complete
Power system complete
Servo distribution optimized
Motion control actively under development

Primary ongoing focus:

> achieving maximum smoothness and repeatability

---

# Experimental ROS Exploration (Limited)

A preliminary ROS2 + MoveIt integration was explored to:

* Create URDF model
* Visualize in RViz
* Test inverse kinematics motion mapping

This validated that the physical arm could follow simulated trajectories accurately.
Further ROS work is paused until depth sensing integration is available.

(Current focus remains on core motion engineering.)

---

# Future Development Roadmap

## Short Term

* Final motion smoothing optimization
* Payload testing & stress analysis
* Structural reinforcement
* Repeatability testing

## Mid Term

* Depth camera integration
* Vision-assisted manipulation
* Workspace mapping

## Long Term Vision

A desk-assistant robotic arm capable of:

* Recognizing workspace objects
* Assisting with daily tasks
* Semi-autonomous manipulation

---

# Why this project matters

This platform explores real engineering challenges in hobby-scale manipulators:

* High current servo systems
* Multi-axis motion smoothing
* Structural vs torque tradeoffs
* Power integrity in servo robotics
* Path toward intelligent manipulation

It serves as a long-term experimental platform for advanced robotics development.
