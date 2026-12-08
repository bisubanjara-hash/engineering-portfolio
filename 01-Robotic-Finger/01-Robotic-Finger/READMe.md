
# Robotic Finger — Design and Development

## Project Overview

This project explores the development of an affordable robotic finger through two different actuation approaches: direct-driven and tendon-driven mechanisms.

The objective is to investigate mechanical complexity, joint mobility, actuator placement, and cost-effective robotic manipulation.

## Version 1: Direct-Driven Robotic Finger

### Design Specifications

| Parameter | Specification |
|---|---|
| Degrees of Freedom | 4 |
| Actuators | 4 Servo Motors |
| Controller | Arduino Uno |
| CAD Software | SolidWorks |
| Manufacturing | 3D Printing |

### Functional Capabilities

- Independent control of three bending joints.
- Side-to-side movement at the finger base.
- Programmable joint movements.
- Sequential and simultaneous joint actuation.

### Design Approach

The initial prototype utilized independently controlled servo motors to achieve articulated finger movements and investigate joint coordination.

## Version 2: Tendon-Driven Robotic Finger

The second prototype explores tendon-driven actuation as an alternative to mounting individual actuators at each joint.

### Design Specifications

| Parameter | Specification |
|---|---|
| Actuator | SG90 9g Servo |
| Material | PLA |
| Mechanism | Cable-Based Tendon |
| Manufacturing | FDM 3D Printing |
| Servo Cost | Approximately $2 |

### Design Objectives

- Reduce actuator count.
- Reduce mechanical complexity.
- Minimize finger weight.
- Improve affordability.
- Explore compact mechanical architecture.

## Design Comparison

| Feature | Direct-Driven | Tendon-Driven |
|---|---|---|
| Joint Control | Independent | Coupled |
| Actuator Count | Higher | Lower |
| Actuator Placement | At Joints | Remote |
| Control Approach | Individual Joint Control | Tendon Actuation |

## Engineering Challenges

- Tendon tension and slack.
- Joint range of motion.
- Mechanical friction.
- Actuator torque limitations.
- Component size and assembly.

## Testing and Validation

Initial functional testing focused on joint movement
and actuation.

Further quantitative evaluation will include:

- Fingertip force.
- Range of motion.
- Actuation speed.
- Repeatability.
- Grasping performance.

## Technical Skills Demonstrated

- Mechanical Design
- SolidWorks CAD Modeling
- Arduino Programming
- Servo Motor Control
- 3D Printing
- Iterative Prototyping
- Robotic Mechanism Development

## Future Development

Integrate the tendon-driven finger mechanism into
a three-finger robotic hand capable of practical
grasping and object manipulation.
