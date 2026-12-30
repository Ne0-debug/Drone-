# DIY Autonomous Delivery Drone

A low-cost quadcopter prototype, built by hand, with one goal: **autonomous delivery using GPS and AI/ML**. It is developed in two phases, so that the drone is safe to fly by hand before it is allowed to fly itself.

## Abstract

This project is a low-cost, self-built quadcopter that aims to become an autonomous delivery drone using GPS and AI/ML. It combines an ESM450 frame with a DIY ESP32 flight controller, an MPU6050 motion sensor, two BMP280 barometers and a HotRC HT-10A radio with its F-10A receiver. Phase 1 focuses on dependable manual flight, with failsafes, low-battery warnings and telemetry software for tuning. Phase 2 will build on that base to add GPS navigation, AI/ML vision and package delivery. The design and pin mapping are worked out; the flight controller and telemetry software are in development.

![Front view of the quadcopter prototype](images/drone-front-view.jpg)

![Top view of the quadcopter prototype](images/drone-top-view.jpg)

## Project status

| Phase | Goal | Status |
|---|---|---|
| **1** | Manual control and safety backups | 🔧 In progress |
| **2** | Autonomous delivery with GPS and AI/ML | 📋 Planned |

The airframe, motors and speed controllers are mounted.

**Done**
- [x] Airframe, motors and speed controllers mounted
- [x] Sensors, radio and battery monitoring approach chosen
- [x] Planned pin map, wiring, capacitor and failsafe settings (below)

**In progress / next** (bench work with propellers off)
- [ ] Confirm the ESP32 board model
- [ ] Measure the receiver signal voltage
- [ ] Check the ESC BEC rating
- [ ] Read and calibrate the MPU6050, then read the receiver
- [ ] Calibrate ESCs, check motor order and spin direction
- [ ] Arming and failsafe logic
- [ ] Angle estimation, PID and motor mixing
- [ ] PID tuning on a secured test rig, then first hover
- [ ] Telemetry software for tuning and failsafe monitoring

No firmware has been published here yet, and the wiring below is not yet tested.

## Hardware

| Part | Details |
|---|---|
| Frame | ESM450 (450 class) quadcopter frame with tall landing gear |
| Motors | 4 × A2212/13T brushless, 1000 KV |
| Propellers | 4 × 1045 (10 × 4.5 in), two CW and two CCW, plus spares |
| Speed controllers | 4 × 30 A SimonK ESC |
| Battery | 3S LiPo (3000–5000 mAh range), XT60, with balance charger |
| Power | Frame's power distribution plate; one ESC BEC (5 V) feeds the ESP32 and receiver |
| Flight controller | DIY, based on an ESP32 development board (in progress) |
| IMU | MPU6050 (accelerometer and gyroscope) |
| Altitude sensors | 2 × BMP280 (one is enough; the second is a spare or for averaging) |
| Radio control | HotRC HT-10A transmitter, F-10A 10-channel PWM receiver |
| Alerts | Indicator LEDs and buzzer |
| Gripper | Servo between the landing legs, driven by the receiver (planned) |
| Still to be finalised | GPS module, camera, gripper servo and its 5 V BEC |

## Planned wiring

Assumes an ESP32-WROOM DevKit.

| GPIO | Function |
|---|---|
| 34, 35, 32, 14 | Receiver CH1 (roll), CH2 (pitch), CH3 (throttle), CH4 (yaw) |
| 23 | Receiver CH5: arm/disarm (SWA) |
| 4 | Receiver CH7: link-loss flag (SWC) |
| 16, 17, 18, 19 | ESC 1 (rear right, CW), 2 (front right, CCW), 3 (rear left, CCW), 4 (front left, CW) |
| 21, 22 | I2C SDA, SCL |
| 36 (VP) | Battery voltage sense (100 kΩ from battery +, 22 kΩ to GND) |
| 25, 26 | Green LED, red LED (220 Ω–1 kΩ series resistor) |
| 27 | Buzzer through an NPN transistor (1 kΩ base resistor) |
| 33 | Calibration/safety button to GND |
| 13 | Optional test-mode switch to GND |

**I2C addresses:** MPU6050 `0x68` (AD0 to GND), BMP280 `0x76` (SDO to GND) and `0x77` (SDO to 3V3). Power all three from 3V3.

**Power and ground**
- All grounds are common.
- Insulate the BEC red wires of the other three ESCs.
- Disconnect the BEC 5 V while USB is plugged in.

**Receiver signals:** ESP32 inputs take 3.3 V. With a channel at 2000 µs and 50 Hz, a multimeter reading of about 0.33 V means connect directly; about 0.50 V means add a 10 kΩ / 20 kΩ divider to each signal. A 1 kΩ series resistor is advised on GPIO14, which pulses at boot.

**Capacitors**

| Location | Value |
|---|---|
| Each sensor, VCC–GND | 0.1 µF ceramic |
| ESP32 VIN–GND | 470 µF, 10 V or higher |
| ESP32 3V3–GND | 10 µF + 0.1 µF |
| Battery input on distribution plate | 470–1000 µF low-ESR, 35 V |
| Gripper servo power | 470 µF |

**Gripper:** signal to receiver CH6, power from a separate 5 V BEC with its ground joined to the receiver ground. Do not connect that BEC's 5 V to the receiver.

## Transmitter setup

| Setting | Value |
|---|---|
| CH5 / CH7 | SWA (arm) / SWC (kept at 1000) |
| CH6 | VRA or SWB (gripper) |
| Throttle lock and dual rate | **OFF**, so SWA only arms |
| Mixing | NULL |
| Servo speed | 50 Hz |
| Low-voltage alarm (Alarm V) | 10.5 V |
| Failsafe CH1, CH2, CH4 | 1500 |
| Failsafe CH3 | 1000 |
| Failsafe CH6 | HOLD |
| Failsafe CH7 | 2000 |

**Battery on the transmitter screen:** connect the receiver's EXT-V lead to the balance plug (outermost + pin and ground), checking with a multimeter first. Match the reading using the Correction setting. Voltage dips under heavy throttle are normal.

## Phase 1: Manual control and safety

The pilot flies the drone, and the firmware protects it when something goes wrong.

**Control**
- Throttle, roll, pitch and yaw from the HotRC HT-10A transmitter
- Stabilisation using the MPU6050
- Height sensing using a BMP280 (altitude hold comes after stable flight)
- Deliberate arm and disarm action, so motors never start by accident

**Telemetry and tuning** (in progress)

Custom software to tune the flight controller and to monitor and handle every failsafe.

**Low-battery warning**

The pilot is warned in two ways: the transmitter shows live voltage and alarms, and the flight controller measures the battery itself to drive the indicator LED and buzzer. Current sensing is not part of the present design.

**Planned failsafes** (starting values, to be tuned in testing)

| Problem | Detection | Response |
|---|---|---|
| Out of range / signal lost | CH7 jumps to 2000, or no valid pulses for 1 s | Early tests: cut motors. Goal: level out, descend slowly, disarm on landing |
| Low battery | Below 3.5 V per cell | Indicator LED and buzzer |
| Critical battery | Below 3.3 V per cell | Controlled landing |
| Excessive tilt / crash | Tilt beyond safe limit | Cut motors |
| Emergency | SWA disarm (kill switch) | Cut motors immediately |
| Controller freeze | Watchdog timer | Reset with motor outputs off |

Set the radio receiver's own failsafe too: some receivers keep sending the last stick positions after the link drops, which the controller cannot tell apart from real commands.

A descent after signal loss must use the controller's own throttle value, since the receiver's CH3 failsafe is 1000. Test it by turning the transmitter off with propellers removed.

Without GPS, Phase 1 cannot return to the take-off point, so it lands where it is.

**Phase 1 is complete when** the drone hovers stably and every failsafe above has been tested.

## Phase 2: Autonomous delivery

The drone flies from pickup to drop-off on its own, with a pilot able to take over at any time.

1. **GPS navigation:** position hold, waypoints and return-to-home
2. **Mission planning:** set a delivery point, then take off, cruise, deliver and return
3. **AI/ML vision:** detect the landing zone and avoid people and obstacles
4. **Delivery mechanism:** automated payload release using the gripper (which will then need flight controller control)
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
