# Revised 2027 Steel Ridge Controls Plan

**Last Updated:** December 25, 2026  
**Document Status:** Draft

The following plan highlights design elements that will be incorporated into the 2027 competition robot for FIRST BIOCORE.  In all cases, the controls design will conform with the rules specified in the game manual.  The contents of this plan are subject to change.

## Changes to this Document

The master copy of this document is located at [2027 Steel Ridge Controls Plan on GitHub](https://github.com/SteelRidgeRobotics/Controls/blob/main/plans/2027%20Steel%20Ridge%20Controls%20Plan.md).

**All permanent changes to this document** must be made to the master copy only, and all other derivative copies of this document should not be modified directly.

## Open Questions

- **Ferrules:** Which ferrules or other approved wire terminations will the team use?
- **Swerve connectors:** Will each swerve module use three separate service connectors? Confirm the connector layout without adding unwanted joints to motor power wiring.
- **CANivore:** Will the robot use any CANivores, or only SystemCore CAN ports?
- **SystemCore pinouts:** What are the pinouts of the SystemCore I/O connectors?
- **New CAN bus pinout:** If there is a new standard CAN bus pinout, should we adopt it this season?
- **Neo Pixel:** Will the robot include any Neo Pixel LEDs?
- **3M Link Connector:**  Which wire color is assigned to pin 1 of the #M Link connector?

## Table of Contents

- [Changes to this Document](#changes-to-this-document)
- [Open Questions](#open-questions)
- [1 Major Components](#1-major-components)
- [2 Limelight System Core](#2-limelight-system-core)
- [3 SystemCore Connector Pinouts](#3-systemcore-connector-pinouts)
  - [3.1 SystemCore CAN Ports](#31-systemcore-can-ports)
  - [3.2 Steel Ridge 2-Pin to 3-Pin CAN Adapter](#32-steel-ridge-2-pin-to-3-pin-can-adapter)
  - [3.3 Other SystemCore I/O](#33-other-systemcore-io)
- [4 Wiring and Battery Reliability](#4-wiring-and-battery-reliability)
- [5 Main Breaker](#5-main-breaker)
- [6 CTRE Pigeon](#6-ctre-pigeon)
- [7 CTRE CANivore](#7-ctre-canivore)
- [8 CTRE Power Distribution Panel 2](#8-ctre-power-distribution-panel-2)
  - [8.1 Circuit Breakers](#81-circuit-breakers)
- [9 Vivid Hosting FRC Radio](#9-vivid-hosting-frc-radio)
- [10 Limelight 4](#10-limelight-4)
- [11 CTRE Voltage Regulator Module](#11-ctre-voltage-regulator-module)
- [12 Kraken x60 and x44 Motors](#12-kraken-x60-and-x44-motors)
- [13 Swerve Drive Modules](#13-swerve-drive-modules)
  - [13.1 Swerve Motors](#131-swerve-motors)
  - [13.2 Pigeon & CANivore](#132-pigeon--canivore)
  - [13.3 CANcoders](#133-cancoders)
- [14 NeoPixel LEDs](#14-neopixel-leds)
- [15 Cable Assemblies](#15-cable-assemblies)
- [16 Wire](#16-wire)
  - [16.1 Ethernet Cables](#161-ethernet-cables)
  - [16.2 USB Cables](#162-usb-cables)
  - [16.3 CAN Bus](#163-can-bus)
- [17 Connectors](#17-connectors)
  - [17.1 SB120 Battery Connectors](#171-sb120-battery-connectors)
  - [17.2 Anderson Powerpole PP45 & PP15 Connectors](#172-anderson-powerpole-pp45--pp15-connectors)
  - [17.3 3M 381 Series Connectors](#173-3m-381-series-connectors)
  - [17.4 Wire Ferrules](#174-wire-ferrules)
  - [17.5 Butt Splices](#175-butt-splices)
  - [17.6 Ring Terminals](#176-ring-terminals)
  - [17.7 Molex SL Connectors](#177-molex-sl-connectors)
- [18 Robot Mechatronics Design Specification](#18-robot-mechatronics-design-specification)
  - [18.1 Document Format and Revision History](#181-document-format-and-revision-history)
  - [18.2 Robot Description and Design Priorities](#182-robot-description-and-design-priorities)
  - [18.3 Mechanical Design](#183-mechanical-design)
  - [18.4 Controls Design and Power Distribution](#184-controls-design-and-power-distribution)
  - [18.5 Motor Controller Table](#185-motor-controller-table)
  - [18.6 Sensor Table](#186-sensor-table)
  - [18.7 Power Distribution Tree](#187-power-distribution-tree)
  - [18.8 CAN Bus Block Diagram](#188-can-bus-block-diagram)
  - [18.9 Other Electrical Devices](#189-other-electrical-devices)
  - [18.10 Software Design](#1810-software-design)
  - [18.11 References and Design Review](#1811-references-and-design-review)
- [19 Indicator Lights and Diagnostics](#19-indicator-lights-and-diagnostics)
  - [19.1 Controller, Radio, and Vision](#191-controller-radio-and-vision)
  - [19.2 Power and CAN Devices](#192-power-and-can-devices)
- [20 Design Review Checklist](#20-design-review-checklist)
  - [Rules and Architecture](#rules-and-architecture)
  - [Connectors and Harnesses](#connectors-and-harnesses)
  - [Power and Mechanical Layout](#power-and-mechanical-layout)
  - [Documentation and Training](#documentation-and-training)
- [21 Robot Inspection Checklist](#21-robot-inspection-checklist)
  - [Before Power-On](#before-power-on)
  - [CAN and Low-Voltage Wiring](#can-and-low-voltage-wiring)
  - [Power-On and Communications](#power-on-and-communications)
  - [Functional Test and Sign-Off](#functional-test-and-sign-off)
- [22 Robot First Turn On Checklist](#22-robot-first-turn-on-checklist)
- [23 Controls Maintenance Checklist](#23-controls-maintenance-checklist)
  - [Between Match Items](#between-match-items)
  - [Daily Items](#daily-items)
  - [Between Event Items](#between-event-items)

## 1 Major Components

The following major components make up the robot control system.

* Limelight System Core  
* Main Breaker  
* Pigeon  
* 2x CANivore  
* Vivid Hosting FRC Radio  
* Power Distribution Panel 2  
* VRM  
* Limelight 4  
* Kraken X60 Motor  
* Kraken X44 Motor  
* CANdi  
* CANrange  
* CANcoder  
* ThroughBore CANcoder  
* USB Hub

## 2 Limelight System Core 

The System Core robot controller must be located so that it is easily accessible while setting up the robot on the game field.


## 3 SystemCore Connector Pinouts

The SystemCore must be easy to reach during field setup. Beta hardware uses **2-pin gold-plated Molex SL** CAN connectors. Older alpha documents list Weidmüller connectors. Verify the production hardware before making cables. [Chief Delphi hardware discussion](https://www.chiefdelphi.com/t/systemcore-biocore-2027-model-3d/526235).

### 3.1 SystemCore CAN Ports

| SystemCore physical pin | Signal | Wire color |
| --- | --- | --- |
| TBD | CAN Low | Green |
| TBD | CAN High | Yellow or approved bus color |

### 3.2 Steel Ridge 2-Pin to 3-Pin CAN Adapter

| Steel Ridge pin | Signal | Color | SystemCore pin |
| --- | --- | --- | --- |
| 1 | CAN Low | Green | TBD |
| 2 | NC (not connected) | No wire | None |
| 3 | CAN High | Yellow, orange, purple, etc. | TBD |

If the robot will use a mix of 2-pin and 3-pin CAN bus connectors, an adapter cable will be required.  Use gold-plated mating contacts with the 2-pin connector. Confirm pin numbers and latch orientation on actual hardware. Check each adapter for correct continuity, an open pin 2, and no shorts.

### 3.3 Other SystemCore I/O

| Port | Signal | Physical pin |
| --- | --- | --- |
| Smart I/O | Signal | TBD |
| Smart I/O | 3.3 V | TBD |
| Smart I/O | Ground | TBD |
| I²C | SDA | TBD |
| I²C | SCL | TBD |
| I²C | 3.3 V | TBD |
| I²C | Ground | TBD |
| RSL | Output | TBD |
| RSL | Return | TBD |
| Power / MotionCore bridge | Power and CAN as applicable | TBD |

## 4 Wiring and Battery Reliability

This section sets the team's basic rules for building reliable wiring and handling batteries. These practices help prevent loose connections, reduce voltage loss, and make problems easier to find. Students and mentors should follow them during design, assembly, and inspection.

For team-wide requirements that support this season's implementation, see the policy sections on [Controls Certification](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#2-controls-certification), [CAN Bus](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#21-can-bus), [cable pinout verification and testing](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#22-cable-pinout-verification-and-testing), [power-circuit review](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#33-circuit-by-circuit-power-review), [regulated power](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#32-regulated-power-distribution), [PP45 retention](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#34-pp45-connector-retention), and [inspection and defect follow-through](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#5-inspection-testing-and-defect-follow-through).

- Students making controls cables must complete team controls certification.
- Use the correct crimp tool and inspect every crimp.
- Use keyed Molex SL CAN connectors with matching contact plating.
- Keep drivetrain CAN separate from other CAN devices.
- Use daisy-chain CAN wiring with 120-ohm termination at both ends.
- Keep connectors out of moving e-chains.
- Plan protected, serviceable cable routes before assembly.
- Label both ends of each cable with its function and port number.
- Keep the PDP, breaker, radio, SystemCore, and USB hub easy to reach.
- Secure radio and USB cables and protect connectors from impacts.
- Use 4 AWG battery wire and SB120 connectors; keep battery cables short.
- Mount the battery securely with access from above, not below the robot.
- Replace the battery after each match; test it before marking it charged.
- Avoid deep discharge during practice; rotate batteries onto the charger.

## 5 Main Breaker

The 120A main breaker must be located so that it is easily accessible while setting up the robot on the game field.  It must be located so the robot can be disabled without requiring a person to stick their hand into the robot.  Only a **new** 120A main breaker will be used on the robot.  **DO NOT** use lock tight on electrical connections.

## 6 CTRE Pigeon

The Pigeon, an inertial navigation module, must be located on the belly pan as close to the center of the robot, as defined by the location of the swerve drive modules, as possible. The Pigeon must be mounted as rigidly as possible to the frame of the robot. The Pigeon must be wired into the same CAN bus as the reset of the drivetrain.

## 7 CTRE CANivore

The System Core provides multiple CAN Bus interfaces, and starting in 2028, the Carnivore will not be allowed to be used for motor control.  
Are we planning to use the CANivore this season?

## 8 CTRE Power Distribution Panel 2

The power distribution panel (PDP 2\) will be used for distribution of battery voltage to the other robot components.  This must be accessible during robot inspection.  

**Note:** Consider routing cable assembled under the PDP 2 to improve accessibility during robot inspection.

The battery cable must be secured to the PDP 2 using M6 screws and split lock washers. Tighten the screws so they are snug, but do not exceed its 2.5 Nm torque rating.

### 8.1 Circuit Breakers

REV Robotics circuit breakers are preferred. CTRE circuit breakers are also allowed when their ratings and compatibility meet the game rules. Assign PDP ports to keep high-current wire runs short and **minimize IR (voltage) loss**; matching motor CAN IDs to PDP port numbers is not required.

## 9 Vivid Hosting FRC Radio

The Vivid-Hosting VH-109 radio will use a **passive PoE injector** connected to the radio's **RIO** Ethernet port. The injector must receive power directly from a power distribution (PD) device. Under the 2026 REBUILT manual, rules **R616–R617**, the radio power source must connect to a non-switched PD output protected by a **10 A fuse or circuit breaker**, with no other load on that circuit. Rule R616 also permits direct wiring from the PD to the radio's 12 V input, or both methods. **Do not use the older VRM-to-radio arrangement.** Check the 2027 game manual before building the robot. [2026 REBUILT Game Manual, R616–R617](https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf).

## 10 Limelight 4

The Limelight 4 is a vision coprocessor to support autonomous navigation of the robot.  The Limelights will be connected to the AUX ports on the FRC Radio.  Each Limelight will be powered by a dedicated port on the PDP.

## 11 CTRE Voltage Regulator Module

The CTRE Voltage Regulator Module (VRM) provides regulated **12 V** and **5 V** power for sensors and other approved low-power devices. The following rules apply to the VRM described in the [CTRE VRM User's Guide](https://ctre.download/files/user-manual/VRM%20User's%20Guide.pdf). Confirm the exact hardware revision before wiring.

- Disconnect the robot battery before adding or changing VRM wiring.
- Power the VRM from a protected PDP output. The CTRE guide specifies a **20 A fused PDP supply** for this VRM; confirm the 2027 game rules and the installed PDP 2 output before connecting it.
- Connect positive and negative wires to the marked terminals. Check polarity before powering on.
- Use **18 AWG** wire with VRM's Weidmüller terminals.
- Choose the correct output for each device: **12 V/500 mA**, **12 V/2 A peak**, **5 V/500 mA**, or **5 V/2 A peak**.
- Keep the combined load on each 500 mA rail at or below **500 mA**.
- Keep continuous current on each 2 A rail at or below **1.5 A**; **2 A is a peak rating**, not a continuous rating.
- Add up the current used by every device on each rail before wiring it.
- Do not connect a device to a rail with the wrong voltage.
- Check the VRM status LEDs during testing. The 500 mA rail LEDs show when those channels are powered, but **do not show whether a 2 A rail is current-limited**.
- Do **not** power the VH-109 radio through the VRM. Use the passive PoE connection described in the radio section and verify the 2027 rules.
- Record VRM output assignments and estimated current loads in the wiring diagram.

## 12 Kraken x60 and x44 Motors

The Kraken x60 and x44 motors are the only type of motors used on the competition robot.

## 13 Swerve Drive Modules

The robot will utilize the Swerve Drive Specialties Mk5n swerve module.  Since driving is the most critical robot function, special consideration is provided for swerve drive control and power distribution.

### 13.1 Swerve Motors

Each swerve module is driven by a Kraken X60 motor and Kraken X44, a drive motor and a steering motor, respectively.  Except for the termination at the motor, each motor is connected to the PDP through a single continuous wire harness without any series connectors.  The termination at the motor consists of a \#4 and \#6 crimp-on ring terminals.  All connections to the motor must include split lock washers to prevent the screws retaining the ring terminals from backing out the motor.  Each drive motor is protected by a 40A circuit breaker, and each steering motor is protected by a 30A or 40A circuit breaker.  The drive motor power supply wires between the PDP2 and drive motor will be made as short and direct as possible.

### 13.2 Pigeon & CANivore

The Pigeon and CANivore are powered through a 18 AWG wire from the 12V, 500mA VRM output.  This supply is dedicated for these functions, so no other devices may be powered from the 12V, 500mA VRM output.

### 13.3 CANcoders

The CANcoders used on the swerve drive modules are powered from the 5V, 500mA VRM output.  This supply is dedicated for this function, so no other devices may be powered from the 5V, 500mA VRM output.

## 14 NeoPixel LEDs

One or more strings of WS2812B NeoPixel multicolor LEDs may be included on the robot.  The NeoPixel strips will be powered from the 5V, 2A VRM output, which can potentially support up to 3 LED strips.  Additional LED strips will require additional VRMs.

## 15 Cable Assemblies

Cable assemblies consist of a collection of wires and connectors.  They consist of both power distribution and data cables that connect various robot control elements together.

## 16 Wire

The robot will be wired using stranded wire of varying gauges as described in the following table.  All cable assemblies will be strain relieved by securing them to the robot structure.  Highly flexible silicon insulated with is generally preferred; however, stiffer PVC-insulated wire is also allowed. Select insulation based on flexibility, routing, durability, and current game rules.

| AWG | Color | Protection | Application |
| :---- | :---- | :---- | :---- |
| 4 AWG | Red / Black | 120 A | Battery Connection |
| 10 AWG | Red / Black | 40 A / 30 A | Motor Controller / Motor |
| 18 AWG | Red / Black | 10 A / 20 A | RoboRIO Power, VRM Power, Radio Power |
| 22 AWG | Red / Black | N/A | RSL Power |
| 22 AWG | Green / *Color* | N/A | CAN Bus (CTRE wire only) |
| 22 AWG | Red / White / Black | N/A | PWM Control / Sensors |

### 16.1 Ethernet Cables

Only new Ethernet cables will be used on the robot.

### 16.2 USB Cables

A USB cable will be required to connect the CANivore to the roboRIO.

### 16.3 CAN Bus

CAN Bus cables will use Molex SL 2.0, 3-position latching connectors.  For the Steel Ridge 3-pin harness, **pin 1 is green (CAN Low), pin 2 is NC, and pin 3 is CAN High** (yellow, orange, purple, or another approved bus color).

Plan separate CAN buses, with the drivetrain on a dedicated bus. The final number of buses and whether CANivore is used remain open. The original design proposed a bus originating at the CANivore and is dedicated for swerve drive control only.  This includes one Kraken X60 motor, one Kraken x44 motor, and one CANcoder on each swerve module and the Pigeon.  Other buses control non-drivetrain CAN devices.  The wire assemblies of the two buses are marked so they can be easily distinguished from each other.

## 17 Connectors

### 17.1 SB120 Battery Connectors

All robot batteries will use 4 AWG wire and SB-120 connectors.  The wire routing between the battery and PDP will be made as short and direct as possible.  Buy 5–6 new batteries each season before competition. Bring at least four healthy, tested, serial-numbered batteries to each event.

### 17.2 Anderson Powerpole PP45 & PP15 Connectors

**Zip ties are required on all PP45 connections** to help keep the connectors together. Install ties so they do not pull on wires or damage the housings. Inspect the ties before every event.

Attach the red and black portions of the connector together with the red connector on the right side, as shown in the linked image.

[PP45 / PP15 Connector Orientation](https://github.com/SteelRidgeRobotics/Controls/blob/main/images/PP45%20PP15%20Connector%20Orientation.jpg)

### 17.3 3M 381 Series Connectors

The 3M 381 series connectors are used for distributing  regulated 12V power to the CTRE CANcoders. The connector support both butt and spliced connections.

### 17.4 Wire Ferrules

Wire ferrules are used to terminate 18 AWG wire at the VRM's Weidmüller terminals. 

**Open question:** Decide which wire ferrules to use with the PDP 2, or whether a different approved termination is more reliable. Test candidate connections with the actual terminals before selecting a standard. Follow connector manufacturer instructions.

### 17.5 Butt Splices

Red butt splice connectors are used to join 22 AWG wire to 18 AWG wire. Strip off twice the normal amount of insulation from the 22 AWG wire and fold the wire in half length-wise before inserting it into the butt splice connector.

| Distributor | Manufacturer | MPN | Description |
| --- | --- | --- | --- |
| Digikey 281-3066-ND | Weidmüller | 0462900000 | Wire Ferrule, 18 AWG, White |


### 17.6 Ring Terminals

Ring terminals are used to attach wires to Kraken motors. Split lock washers must be used when attaching ring terminals to the Kraken motor. **DO NOT** use lock tight on electrical connections.

### 17.7 Molex SL Connectors

Molex SL connectors are the team standard for CAN wiring. Use **keyed, latching housings** and **gold-plated contacts** that match the SystemCore CAN connectors. Use the correct Molex crimp tool and inspect each terminal before installing it.

- SystemCore CAN ports use **2-pin Molex SL** connectors.
- Steel Ridge CAN harnesses use **3-pin Molex SL** connectors.
- On the team connector, **pin 1 = green CAN Low**, **pin 2 = NC**, and **pin 3 = CAN High** (yellow, orange, purple, or another approved bus color).
- Use the documented 2-pin-to-3-pin adapter at each SystemCore CAN connection.
- Keep the mating contacts' plating the same. Do not mate gold contacts with tin contacts.
- Use positive-latch housings and terminal-position assurance (TPA) when supported.
- Check the latch, wire strain relief, and continuity before installing each cable.
- Do not place Molex SL connections inside moving e-chains.

| Distributor | Manufacturer | MPN | Description |
| --- | --- | --- | --- |
| Digikey WM2510-ND | Molex | 0016020102 | Connector terminal, female, tin, 22-24 AWG, Molex SL |
| Digikey WM2517-ND | Molex | 0016020114 | Connector terminal, male, tin, 22-24 AWG, Molex SL |
| Digikey WM2512-ND | Molex | 0016020103 | Connector terminal, female, **gold**, 22-24 AWG, Molex SL |
| Digikey WM2515-ND | Molex | 0016020115 | Connector terminal, male, **gold**, 22-24 AWG, Molex SL |
| Digikey WM2900-ND | Molex | 0050579402 | Connector receptical, 2 pos, latching, Molex SL |
| Digikey WM2901-ND | Molex | 0050579403 | Connector receptical, 3 pos, latching, Molex SL |
| Digikey WM2533-ND | Molex | 0701070001 | Connector plug, 2 pos, latching, Molex SL |
| Digikey WM2534-ND | Molex | 0701070002 | Connector plug, 3 pos, latching, Molex SL |

## 18 Robot Mechatronics Design Specification

The team must create a **Microsoft Word document** named **`2027 Robot Mechatronics Design Specification.docx`**. It will explain how the robot's mechanical systems, electrical controls, sensors, and software work together. Students and mentors should be able to use it to understand the design, find component information, and troubleshoot the robot.

Use the 2026 *Mechanical Operations Engineering Design Specification* as the guide for the document's organization and level of detail. Describe the **actual 2027 robot**, not the 2026 mechanisms or component assignments. Keep the language clear and technical. Include drawings and tables where they make the design easier to understand.

### 18.1 Document Format and Revision History

- Create the document in Microsoft Word (`.docx`) using the required filename.
- Include the Steel Ridge team name, robot name, season, document title, and status.
- Include a revision-history table with **revision, description, author, and date**.
- Add a table of contents that uses Word heading styles.
- Use numbered headings and consistent names for components and mechanisms.
- Add page numbers and captions for figures and tables.
- Identify information that is not yet decided as **TBD**.

### 18.2 Robot Description and Design Priorities

- Explain the robot's main functions and overall design.
- List the major mechanical systems and what each one does.
- List design priorities in order, so the team can make trade-off decisions.
- Identify important design limits, including size, weight, power, and service access.
- Include an overall robot CAD image or labeled assembly view.

### 18.3 Mechanical Design

- Describe the chassis and swerve drive layout.
- Identify the swerve module model and drive and steering gear ratios.
- Describe each game-piece mechanism selected for the 2027 game.
- Describe the climber or endgame mechanism, if used.
- For each mechanism, explain the motion, power source, and drive method.
- Record motor types, gear ratios, belts, chains, gears, and key dimensions.
- Identify the sensors used by each mechanism.
- Include labeled CAD views or drawings for complex mechanisms.
- Explain how mechanisms can be accessed, adjusted, or repaired.

### 18.4 Controls Design and Power Distribution

- List all major controls hardware and its location on the robot.
- Describe the SystemCore controller location, mounting, and power connection.
- Describe the main breaker location and how it can be reached quickly.
- Describe the battery mounting, connectors, and cable route to the PDP.
- Describe the PDP 2 layout and how power circuits are assigned.
- Explain that PDP port choices minimize wire length and IR voltage loss; CAN IDs do not need to match PDP ports.
- List the VRM outputs used and the current budget for each output.
- Describe the VH-109 radio and passive PoE injector connections.
- Describe the Limelight cameras and their network and power connections.
- Include a power distribution diagram and a CAN bus diagram.
- Record SystemCore connector pinouts and any 2-pin-to-3-pin CAN adapters; mark unverified physical pins **TBD**.

### 18.5 Motor Controller Table

Include one row for **each motor**, following the document's motor controller table. Use these columns:

| Function | Motor | Controller | Firmware | CAN bus | CAN ID | PDP port | Breaker / fuse |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

Use the actual 2027 motor assignments and protection values. 

### 18.6 Sensor Table

Include one row for **each external sensor**, following the sensor table. Use these columns:

| Function | Sensor | Firmware | Related mechanism or motor | CAN bus | CAN ID / port | Power source |
| --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD | TBD |

List built-in motor sensors separately or explain why they are not included in the table.

### 18.7 Power Distribution Tree

Include a power distribution tree using the following template:

```text
SLA Battery: 8 V - 13 V
└── Main Breaker @ 120 A
    └── PDP 2.0
        ├── Port 0
        │   └── 30 A ──► Kraken x44 Motor: Left Steering
        ├── Port 1  
        │   └── 40 A ──► Kraken x44 Motor: Left Drive
        ├── Port 2  
        │   └── Empty
        ├── Port 3  
        │   └── 20 A ──► VRM
        │                 └── 12 V @ 2 A
        │                 │   └── Passive PoE Cable
        │                 └── 12 V @ 200 mA
        │                 │   └── CANcoder: Left Front Steering
        │                 │   └── CANcoder: Right Front Steering
        │                 │   └── CANcoder: Left Rear Steering
        │                 │   └── CANcoder: Right Rear Steering
        │                 │   └── CANcoder: Left Steering
        │                 └── 5 V @ 2 A
        │                 │   └── Unused
        │                 └── 5 V @ 200 mA
        │                     └── Beam-Break Sensor
        ├── Port 4 
        │   └── Empty
        ├── Port 5 
        │   └── 10 A ──► System Core Robot Controller
        │                 └── USB 0 @ TBD Amps
        │                 └── USB 1 @ TBD Amps
        │                 └── USB 2 @ TBD Amps
        │                 └── USB 3 @ TBD Amps

```

### 18.8 CAN Bus Block Diagram

If possible, include a block diagram that shows the signal connections between the System Core and its associated devices.

See the [example control block diagram](https://github.com/SteelRidgeRobotics/Controls/blob/main/plans/example%20control%20block%20diagram.mmd).

### 18.9 Other Electrical Devices

- Add a table for devices such as the radio, VRM, Limelights, USB hub, and lights.
- Record each device's power source, PDP port, and breaker or fuse rating.
- Identify CAN bus termination locations and connector types.
- Describe the Steel Ridge CAN wire-color and Molex SL pin standards.
- Include wiring diagrams or links to the approved wiring drawings.

### 18.10 Software Design

- Identify the programming language and robot software framework.
- Describe the main software subsystems and their related mechanisms.
- Explain how software uses motors, encoders, the Pigeon, and vision sensors.
- Link to the competition robot source-code repository.
- Include a software-version table for the controller image, framework, radio, motor-control library, and major packages.
- Record motor-controller and sensor firmware versions in their device tables.

### 18.11 References and Design Review

- Link to the current FRC game manual and key manufacturer documents.
- Link to the final CAD assembly, wiring diagrams, and robot code.
- Review all motor, sensor, CAN ID, PDP port, and breaker assignments for consistency.
- Check that drawings and tables match the robot as built.
- Have students and mentors review the document before it is marked final.
- Update the revision history whenever the robot design changes.

**Deliverable:** Save the completed specification as **`2027 Robot Mechatronics Design Specification.docx`**. Keep the working document updated during the build season and publish a reviewed version before competition.

## 19 Indicator Lights and Diagnostics

These quick-reference patterns are for planned hardware. Check the installed model and firmware before diagnosing a fault. **TBD** means the team must verify the indicator on real hardware.

### 19.1 Controller, Radio, and Vision

| Hardware | Pattern | Meaning |
| --- | --- | --- |
| SystemCore STATUS / OLED | TBD | Check display and fault telemetry. |
| RSL | Solid / blinking / off | Disabled / enabled / no power or wiring issue. |
| VH-109 radio POWER | Green / off | Power present / no power. |
| VH-109 SYSTEM | Solid green / 1 Hz blink / 20 Hz blink / 50 Hz blink | Field reachable / unreachable / firmware update / first boot. |
| VH-109 2.4 GHz / 6 GHz | Solid green / solid blue | Wi-Fi available / 6 GHz connected. |
| Limelight 4 | TBD | Check power, Ethernet, and vision telemetry. |
| USB hub | TBD | Depends on selected hub model. |

### 19.2 Power and CAN Devices

| Hardware | Pattern | Meaning |
| --- | --- | --- |
| PDP 2.0 | TBD | Verify the exact model's fault indicators. |
| VRM | Green output LEDs | Regulated output active; check actual voltage. |
| Pigeon 2 | Off / alternating red / alternating green | No power / CAN issue / CAN active; see device guide for other states. |
| CANdi | Off / alternating red / alternating green | No power / CAN issue / CAN active. |
| CANrange | Off / alternating red / alternating orange / alternating green | No power / CAN issue / target outside threshold / target inside threshold. |
| CANcoder | Slow bright red / fast bright red / orange / green | CAN issue / magnet out of range / reduced accuracy / magnet in range. |
| Kraken X60 / X44 | TBD | Check Talon FX manual for firmware-specific codes. |
| CANivore, if used | Green or red STAT patterns | Check CTRE guide for USB, CAN, and power states. |
| ThroughBore CANcoder | TBD | Verify the exact product. |
| NeoPixel LEDs | Software controlled | Team code defines the meaning. |

References: [WPILib status light guide](https://docs.wpilib.org/en/stable/docs/hardware/hardware-basics/status-lights-ref.html), [CTRE Phoenix 6](https://v6.docs.ctr-electronics.com/).

alled hardware.


## 20 Design Review Checklist

Complete before releasing drawings for fabrication.

### Rules and Architecture

- [ ] Review the 2027 FRC game manual.
- [ ] Confirm SystemCore and radio rules.
- [ ] Confirm passive PoE wiring follows current rules.
- [ ] Select SystemCore CAN ports.
- [ ] Decide whether CANivore is needed.
- [ ] Assign a dedicated drivetrain CAN bus.
- [ ] Assign CAN IDs to each device.
- [ ] Draw each CAN bus.
- [ ] Mark all 120-ohm CAN terminations.
- [ ] Choose a color or label for each CAN bus.

### Connectors and Harnesses

- [ ] Verify SystemCore CAN High physical pin.
- [ ] Verify SystemCore CAN Low physical pin.
- [ ] Photograph SystemCore connector orientation.
- [ ] Confirm gold-plated Molex contacts.
- [ ] Draw the 2-pin to 3-pin adapter.
- [ ] Map green CAN Low to team pin 1.
- [ ] Leave team pin 2 unconnected.
- [ ] Map CAN High to team pin 3.
- [ ] Plan an adapter continuity test.
- [ ] Decide the swerve service connector layout.
- [ ] Select ferrules or an approved alternative.
- [ ] Choose the correct crimp tools.
- [ ] Plan cable labels at both ends.
- [ ] Plan wire strain relief.
- [ ] Keep connectors out of moving chains.

### Power and Mechanical Layout

- [ ] Confirm top-access battery mounting.
- [ ] Review battery retention hardware.
- [ ] Use 4 AWG battery wire and SB120 connectors.
- [ ] Specify a new 120 A main breaker.
- [ ] Make the breaker reachable from outside.
- [ ] Assign PDP ports to minimize IR loss.
- [ ] Check wire gauge for every circuit.
- [ ] Check protection rating for every circuit.
- [ ] Prefer REV breakers; allow compliant CTRE breakers.
- [ ] Calculate the VRM load.
- [ ] Confirm the passive PoE power source.
- [ ] Check the radio cable route.
- [ ] Check Limelight power wiring.
- [ ] Keep the PDP visible for inspection.
- [ ] Keep the USB hub accessible.
- [ ] Protect connectors from impacts.
- [ ] Require zip ties on PP45 connectors.

### Documentation and Training

- [ ] Complete the cable routing drawing.
- [ ] Complete the CAN wiring diagram.
- [ ] Document verified SystemCore pinouts.
- [ ] Confirm students completed controls certification.
- [ ] Review crimp quality standards.
- [ ] Review the indicator-light reference.
- [ ] Assign owners to unresolved TBD items.
- [ ] Add approved wiring drawings to the design binder.
- [ ] Record review findings and owners.

## 21 Robot Inspection Checklist

Use this team checklist before official inspection; also follow the current FIRST inspection checklist.

### Before Power-On

- [ ] Turn the robot off before checking wiring.
- [ ] Inspect the battery case.
- [ ] Test battery charge.
- [ ] Confirm the battery serial number.
- [ ] Check battery retention.
- [ ] Confirm battery access from above.
- [ ] Inspect SB120 connectors.
- [ ] Inspect 4 AWG battery cables.
- [ ] Check main breaker access.
- [ ] Check high-current terminals.
- [ ] Look for exposed copper.
- [ ] Look for damaged insulation.
- [ ] Check for sharp-edge contact.
- [ ] Check connector impact protection.
- [ ] Check PDP access.
- [ ] Check **zip ties on every PP45 connection**.
- [ ] Check PP45 ties do not strain wires.

### CAN and Low-Voltage Wiring

- [ ] Check the verified SystemCore CAN pinout.
- [ ] Check CAN Low connects to team pin 1.
- [ ] Check team pin 2 is open.
- [ ] Check CAN High connects to team pin 3.
- [ ] Check CAN adapters for shorts.
- [ ] Check CAN connector latches.
- [ ] Check CAN wire labels.
- [ ] Check CAN termination.
- [ ] Check connectors are outside moving chains.
- [ ] Check motor power connections.
- [ ] Check regulated power wiring.
- [ ] Check RSL connector retention.
- [ ] Check radio cable retention.
- [ ] Check passive PoE injector connections.
- [ ] Check the radio power circuit protection.
- [ ] Check Ethernet cable retention.
- [ ] Check USB hub cable retention.

### Power-On and Communications

- [ ] Power on in a safe test area.
- [ ] Confirm SystemCore starts.
- [ ] Check SystemCore fault messages.
- [ ] Check the radio POWER indicator.
- [ ] Confirm Driver Station communication.
- [ ] Confirm the RSL shows disabled.
- [ ] Check PDP fault indications.
- [ ] Check VRM outputs.
- [ ] Confirm expected CAN devices appear.
- [ ] Check each CAN device ID.
- [ ] Check for CAN errors.
- [ ] Check Pigeon orientation readings.
- [ ] Check swerve encoder readings.
- [ ] Check Limelight communication.
- [ ] Check vision telemetry.

### Functional Test and Sign-Off

- [ ] Enable only in a safe test area.
- [ ] Confirm the RSL shows enabled.
- [ ] Test each drive motor at low power.
- [ ] Test each steering motor at low power.
- [ ] Check motor direction.
- [ ] Check wire slack during movement.
- [ ] Check wires clear moving parts.
- [ ] Review logs for brownouts.
- [ ] Review logs for controller resets.
- [ ] Review logs for CAN faults.
- [ ] Disable the robot after testing.
- [ ] Record any defects.
- [ ] Assign an owner to each defect.
- [ ] Fix all inspection-blocking defects.
- [ ] Record the date and reviewer.

## 22 Robot First Turn On Checklist

Complete this checklist before the first power-up of a new robot and before powering the robot after any control-system modification or repair. Start a new checklist after each additional change. For a new robot, check the whole robot; after later work, check the changed parts and anything connected to or affected by them. Mark an item N/A only when it does not apply, and write why. Do not apply power until every applicable check passes and each defect is corrected and rechecked. Follow the team [wiring reliability policy](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#5-inspection-testing-and-defect-follow-through), including its cable-testing and circuit-review requirements.

- [ ] Verify the battery is disconnected from the robot.
- [ ] For wiring changes, compare each changed connection with the robot mechatronics specification document. Update the specification document if it no longer matches the robot.
- [ ] For each changed SystemCore CAN connector, including the 2-pin-to-3-pin adapter, confirm pin numbers and connector orientation against the production hardware and approved pinout. Resolve TBD physical pin numbers before use.
- [ ] Inspect each changed crimp and terminal before installation.
- [ ] Confirm changed cable assemblies are secured to the robot structure for strain relief, check that Molex SL CAN connector latches hold, and keep those connectors out of moving e-chains.
- [ ] For each changed power circuit, verify the wire gauge and fuse or breaker rating against the requirements for that circuit in this plan and the current FRC rules.
- [ ] For each changed VRM output, confirm that connected devices use the correct voltage, add their expected current draws, and compare the total with the rail limits in section 11. Do not exceed 500 mA on a 500 mA rail or 1.5 A continuous on a 2 A rail.
- [ ] Before installing each new or repaired cable or adapter, use a multimeter's continuity setting to check each assigned pin against its documented pinout. Keep the cable disconnected from the robot and other powered equipment while testing. Record test results for adapters and other nonstandard cables.
- [ ] Apply power after all applicable checks pass.
- [ ] After correcting a defect, repeat the applicable checks for the repaired part and its connections.

## 23 Controls Maintenance Checklist

The following controls items must be regularly inspected and maintained:

### Between Match Items

- [ ] Replace the robot battery.
- [ ] Log the voltage of the used, partially discharge battery.
- [ ] Log the voltage of the freshly charged battery.
- [ ] Complete the Robot First Turn On Checklist after making modifications or repairs to the robot.

### Daily Items

- [ ] Check the torque of the nuts attaching the battery cable to the main breaker.
- [ ] Check the torque of the screws attaching the battery cable to the PDP 2.
- [ ] Check the torque if the fasteners securing the battery cable to the battery terminals on all batteries.
- [ ] Perform a functional check of the robot before the first match of the day.

### Between Event Items

- [ ] Reseat the wire ferrules in all Weidmüller connectors (VRM, etc.).
- [ ] Complete the Robot Inspection Checklist after making modifications or repairs to the robot.