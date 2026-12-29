# DIY Autonomous Delivery Drone

A low-cost quadcopter prototype, built by hand, with one goal: **autonomous delivery using GPS and AI/ML**. It is developed in two phases, so that the drone is safe to fly by hand before it is allowed to fly itself.

## Abstract

This project is a low-cost, self-built quadcopter that aims to become an autonomous delivery drone using GPS and AI/ML. It combines an ESM450 frame with a DIY ESP32 flight controller, an MPU6050 motion sensor, a barometer and FlySky FS-i6X based radio control. Phase 1 focuses on dependable manual flight, with failsafes, low-battery warnings and telemetry software for tuning. Phase 2 will build on that base to add GPS navigation, AI/ML vision and package delivery. The flight controller and telemetry software are currently in development.

![Front view of the quadcopter prototype](images/drone-front-view.jpg)

![Top view of the quadcopter prototype](images/drone-top-view.jpg)

## Project status

| Phase | Goal | Status |
|---|---|---|
| **1** | Manual control and safety backups | 🔧 In progress |
| **2** | Autonomous delivery with GPS and AI/ML | 📋 Planned |

The airframe, motors and speed controllers are mounted. Work in progress:

- DIY flight controller
- Telemetry software for tuning and for handling all failsafes

Neither has been published here yet.

## Hardware

| Part | Details |
|---|---|
| Frame | ESM450 quadcopter frame with tall landing gear |
| Motors | 4 × A2212/13T brushless, 1000 KV |
| Propellers | 4 × 1045 (10 × 4.5 in) |
| Speed controllers | 4 × ESC, one per arm |
| Power | XT60 battery lead, soldered to the frame's power distribution plate |
| Flight controller | DIY, based on an ESP32 development board (in progress) |
| IMU | MPU6050 (accelerometer and gyroscope) |
| Altitude sensor | Barometer |
| Radio control | FlySky FS-i6X based |
| Alerts | Transistor-driven indicator LED and buzzer |
| Still to be finalised | Battery, GPS module, camera, payload mount |

## Phase 1: Manual control and safety

The pilot flies the drone, and the firmware protects it when something goes wrong.

**Control**
- Throttle, roll, pitch and yaw from the FlySky FS-i6X transmitter
- Stabilisation using the MPU6050
- Height sensing using the barometer
- Deliberate arm and disarm action, so motors never start by accident

**Telemetry and tuning** (in progress)

Custom software to tune the flight controller and to monitor and handle every failsafe.

**Low-battery warning**

The controller watches the battery voltage and uses transistors to switch an indicator LED and a buzzer, so the pilot is warned by both light and sound.

**Planned failsafes** (starting values, to be tuned in testing)

| Problem | Detection | Response |
|---|---|---|
| Out of range / signal lost | No valid command for 1 s | Level out and descend slowly, then disarm on landing |
| Low battery | Below 3.5 V per cell | Indicator LED and buzzer |
| Critical battery | Below 3.3 V per cell | Controlled landing |
| Excessive tilt / crash | Tilt beyond safe limit | Cut motors |
| Emergency | Kill switch | Cut motors immediately |
| Controller freeze | Watchdog timer | Reset with motor outputs off |

Set the radio receiver's own failsafe too: some receivers keep sending the last stick positions after the link drops, which the controller cannot tell apart from real commands.

Without GPS, Phase 1 cannot return to the take-off point, so it lands where it is.

**Phase 1 is complete when** the drone hovers stably and every failsafe above has been tested.

## Phase 2: Autonomous delivery

The drone flies from pickup to drop-off on its own, with a pilot able to take over at any time.

1. **GPS navigation:** position hold, waypoints and return-to-home
2. **Mission planning:** set a delivery point, then take off, cruise, deliver and return
3. **AI/ML vision:** detect the landing zone and avoid people and obstacles
4. **Delivery mechanism:** payload holder with controlled release
5. **Telemetry:** live position, battery and mission status on a ground station

The AI/ML models will likely need a companion computer (such as a Raspberry Pi), since the ESP32 has limited processing power.

```mermaid
flowchart LR
    A[Delivery request] --> B[Plan GPS route]
    B --> C[Pre-flight checks]
    C --> D[Take off and cruise]
    D --> E[Find safe landing zone]
    E --> F[Release package]
    F --> G[Return to home]
```

## Safety

- **Remove the propellers** for all bench testing, wiring and firmware uploads.
- Test failsafes without propellers first, then tethered, then in open space.
- Keep LiPo batteries in a fire-safe bag, and never discharge them deeply.
- Before flying outdoors, check the current Drone Rules on [DGCA Digital Sky](https://digitalsky.dgca.gov.in/), including airspace zones, registration and pilot requirements.
