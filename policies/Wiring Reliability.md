# Wiring Reliability
A collection of tips for improving the reliability of CAN bus and power distribution at Steel Ridge Robotics.

## 1 General Principles
The following team principles influence robot control system implementations.
* Steel Ridge is a student led team.
* The team embraces typical industry practices.
* Decisions are driven by verifiable data.

## 2 Controls Certification
The team trains new members using the [Controls Certification process](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-controls-certification).
Anyone building or modifying controls cables must complete the certification before doing that work independently. Members who are still learning may help only under direct supervision from a certified member, who checks their work before the cable is used.

During the 2018 season, the controls mentor was missed several weeks of build season.
As a result, several of PP45 connectors had been built using a pliers instead of the proper crimp tool.
The members working on the robot that day did not know any better.
This inspired the creation of the controls certification process.
The controls certification process emphasizes the following:
* Proper crimp tool usage.
* Inspection of crimp quality before installation.
* Knowledge of game manual rules related to controls, including safety in the [current FRC season](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-frc-season).
* Team specific controls standards.

### 2.1 CAN Bus
The team uses CAN Bus for all motor control applications.
CAN Bus is also becoming increasingly common in sensor applications.
CAN Bus connections have historically been a major source of reliability problems.
With the number of CAN bus devices attached used on each robot increasing, these problems have become increasingly significant.
It has also become increasingly difficult and time-consuming to isolate a failed CAN bus connection.

To reduce the severity of these issues, the team has recently adopted the following design guidelines over the last few years:
* Use only keyed 3-pin Molex SL connectors, except use ring terminals for Kraken motors.
* The green wire is assigned to pin 1 of the connector.
* Use Molex branded crimp tools.
* Implement the drive train control on a dedicated CAN bus.
* **[NEW]** Use different CAN Bus wire colors on different buses.
* **[NEW]** Use multiple CAN Bus ports provided by the SystemCore robot controller.
* **[NEW]** Do not place connectors inside e-chains or other cable bundles that will experience significant movement. 

In addition to the recent changes, the team also conforms to the following design guidelines:
* Construct each CAN bus as a daisy chain. One continuous path is easier to trace and avoids branches that can complicate signal integrity.
* Terminate each CAN bus with a 120 ohm resistor at each physical end to reduce signal reflections. Termination may be internal or external; check the documentation for the actual endpoint devices and do not assume a device includes a terminator. See [WPILib CAN wiring guidance](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-wpilib-can).
* Match the contact plating (such as tin or gold) on both sides of each connection. Mating dissimilar contact finishes can increase corrosion risk when moisture or contamination is present; matching finishes reduces that risk but does not prevent all corrosion. See the [galvanic corrosion overview](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-corrosion-overview).

The Kraken CAN ring-terminal connection is a team workaround for current adapter constraints, not a proven reliability improvement over a correctly built Molex cable. CAN is a low-current data connection, so the voltage-drop rationale for minimizing joints in the high-current motor-power path does not apply to this choice. Verify the Kraken pinout and connection method against the actual hardware documentation before building the cable.

Repeated movement bends the wire near its terminal and strain relief, which can fatigue the wire or damage the termination and lead to an intermittent or open connection. In August 2026, a Molex SL terminal failed during an exposition at the Clark County Fairgrounds while its connector was inside a flexing cable assembly serving the robot's rotating turret and launcher. This example is consistent with the risk of placing connectors in moving cable sections, but it does not prove that flexing caused the failure.

#### 2.1.1 Molex SL Connectors
Molex SL connectors are keyed and polarized, which helps prevent them from being mated in the wrong orientation. The team uses them in place of older "PWM style" connectors as its standard for controls cables. Using the specified Molex crimp tool and inspecting each crimp helps produce consistent connections; the tool does not replace cable testing.
The team acquired its two crimp tools through the FIRST Choice program.
Molex also makes a lower cost service grade crimp tool, but it is a little harder to use.

<img src="https://raw.githubusercontent.com/SteelRidgeRobotics/Controls/main/images/Molex%20Crimp%20Tool.jpg" alt="Molex SL Professional Grade Crimp Tool" width="300">

More information about Molex SL parts and crimp tools can be found on their [FRC web page](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-molex-frc).

#### 2.1.2 Multiple CAN Buses
Separate CAN buses can limit a fault to fewer devices and connections to inspect. Keeping drivetrain devices on their own bus can also leave basic drivetrain functions available when an unrelated bus has a fault, though it does not guarantee the robot can continue operating normally. Use separate SystemCore ports only when its documentation confirms how the ports map to CAN buses and describes any shared resource limits. Different wire colors help identify a bus but do not isolate electrical faults. In 2027, the team plans to use unique CAN bus wire colors to make buses easier to distinguish in a cable bundle.

#### 2.2 Cable Pinout Verification and Testing
Before building a cable or adapter, verify its pin assignments and connector orientation against the documentation for the actual hardware. Do not assume that prototype hardware, older documents, wire colors, or a connector's appearance confirm the pinout. Mark unresolved pin assignments as TBD and do not use the cable until they are verified.

Pinout and continuity checks catch wiring errors such as an open or misrouted conductor before a cable is installed, when they could prevent communication or damage connected hardware. Test each completed cable or adapter against its intended wiring before installation. Check continuity for each assigned signal and confirm that required unused pins are open. Record the test results for adapters and other nonstandard cables.

## 3 Power Distribution
Power distribution is major function of an FRC robot control system.
The team strictly follows the rules specified in the [FRC game manual and season updates](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-frc-season).
This is the single most important means of improving reliability.
In addition, the team follows these general design guidelines to increased reliability:
* Minimize the number of connections between the battery and the load. Each high-current joint can add contact resistance, which causes voltage drop and heating under load.
* Use the PDP 2 and its Wago connectors as the team's standard power distribution hardware, within the device's documented limits.
* Use wire ferrules to prevent loose wire stands, where appropriate.
* Use split lock wires to prevent screws from vibrating loose.
* Do not overtighten screws (can shear off PEM nuts on Kraken motors).

The team's experience with the PDP family has been consistently positive, with no known failures in competition. This supports continuing to use a familiar standard, but is team experience rather than comparative evidence that the PDP 2 or its Wago terminals are inherently more reliable than other legal distribution hardware. Follow the [PDP 2.0 User's Guide](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-pdp2-guide) for its installation and terminal limits.

Disconnect the robot battery before adding or changing power wiring. Removing the high-current source reduces the chance that a tool or loose conductor will cause an arc, burns, or equipment damage. Before powering on after wiring work, verify polarity and connections against the component markings and wiring diagram; reversed polarity can damage electronics, so do not rely on wire color alone.

Power distribution is broken up into battery voltage power distribution and regulated voltage power distribution.
Battery voltage power is distributed directly from the 12V SLA robot battery through a CTR Electronics Power Distribution Panel (PDP).

### 3.1 Battery Voltage Distribution
See the separate [Battery Management document](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-battery-guidance) and the team's [Battery Management Policy](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-battery-policy) for tips on handling batteries.

#### 3.1.1 SB120 connectors
The team used to use 6 AWG wire and SB50 connectors with their batteries.
However, when the team switched from tank drive to swerve drive, the average load on the battery increased resulting in more frequent brown outs even when using freshly charged batteries.
To reduce the "IR drop" across the battery cable and connector, the team switched to 4 AWG wire and SB120 connectors.
This made a big improvement and eliminated the brown out problem.

#### 3.1.2 Battery Cable Length
To minimize "IR" loss use the shortest feasible battery wires on the robot.

##### 3.1.2.1 "IR" Loss
All wires at room temperature have a finite resistance.
When current flows through a wire it develops a voltage drop along its length according to Ohm's Law.
Ohm's Law state that voltage across a resistance (i.e. length of wire) is equal to the current flowing through the resistance times the value of the resistance.

$$
V = I * R
$$

Therefore, the larger the resistance the larger the voltage drop seen along the length of a wire for a given current.
This is known colloquially as "IR" loss.
For a robot, the voltage loss is seen as a reduction in the available battery voltage. 

#### 3.1.3 Battery Cable Lugs
The change to 4 AWG stranded wire forced the team to find a replacement crimp on wire lug.
This took longer than expected because the lugs available at AndyMark and Amazon were not compatible with our hydraulic crimp tool.
Eventually, we found a lug made by Würth Elektronik we could purchase from Mouser.
The manufacturer part number is [5580625](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-wurth-datasheet) (Mouser P/N: [710-5580625](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-mouser-5580625)).


#### 3.1.4 Main Circuit Breaker
The team always uses a **new** circuit breaker when building a new competition robot.
Cycling a circuit breaker slowly wears out the switch mechanism, so reusing circuit breakers can eventually lead to nuisance trips or increased IR loss.

#### 3.1.5 Battery Wire Gauge
The team uses the following standardized wire sizes on a robot to make cable building, inspection, and parts stocking more consistent:
* 2/10/20 Amp Circuits - 18 AWG stranded wire
* 30/40 Amp Circuits - 10 AWG stranded wire

These are team standards, not a substitute for checking each circuit. The conductor must meet the minimum size in the [current FRC rules](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-frc-season), suit the expected load and circuit protection, and fit the connected hardware. The 18 AWG standard is intended to meet the current manual minimum for the applicable 20 A circuits; check the current edition because rule requirements can change. The 10 AWG standard for higher-current circuits reduces wire resistance and voltage drop compared with thinner wire. PDP 2.0 output terminals accept up to 10 AWG wire, as specified in the [PDP 2.0 User's Guide](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-pdp2-guide). Confirm current rule and component limits before building.

Note: CTR Electronics CANcoders use 22 AWG stranded wire for its power connection.
When using the team's 18 AWG wiring with 3M Link connectors, a transition is needed between the CANcoder's 22 AWG power wire and the 18 AWG wire. The team has used a red crimp butt splice and folded the exposed 22 AWG conductor back as a workaround, but that does not establish that the method is approved or reliable long term. Use this method only if the splice manufacturer's wire-range and crimp instructions allow that conductor preparation; otherwise choose a compatible transition. Test the completed splice before installation.

### 3.2 Regulated Power Distribution
Recent robots designs distribute regulated 5V or 12V power to various sensors.
* CTR Electronics CANcoder
* CTR Electronics CANivore
* Custom beam break sensor

#### 3.2.1 3M Link Connector
The team uses 3M Link connectors to distribute regulated 12V power from the Voltage Regulator Module (VRM) to sensors such as the CANcoder.
These connectors use insulation displacement that works well with 18 AWG red/black bonded wire.
The crimp tool is a set of regulator pliers.
These connectors have been available through FIRST Choice for the last several years.

#### 3.2.2 PP15 Connectors
The PP15 connectors are used with 18 AWG wire for power distribution.

#### 3.2.3 Weidmüller Connectors
Weidmüller terminals are used on some FRC components, including the Voltage Regulator Module (VRM). Use them when required by the component.

Over several years, the team has observed two or three open connections involving wire ferrules in VRM Weidmüller terminals. The most recent was in Fall 2026, about six to eight months after the robot was built: a VRM 12 V output was not supplying current to a downstream node. Removing and reinserting the ferrule restored the connection. The ferrule was difficult to remove, which suggests it was seated, but does not establish the cause of the failure.

The cause of these failures is unknown. Fretting corrosion caused by robot vibration is one hypothesis, not a confirmed diagnosis. Galvanic corrosion is another possible concern when dissimilar contact metals are electrically connected and an electrolyte, such as moisture or contamination, is present; there is no evidence that it caused these failures. The connector-focused article [Galvanic corrosion in connector contacts](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-dataweek-corrosion) describes this corrosion mechanism and its potential to increase contact resistance. See this [overview of galvanic corrosion](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-corrosion-overview) for an introduction to the conditions it requires.

Removing and reinserting a ferrule restored the connection in the observed 2026 incident. Treat this as a troubleshooting observation, not a proven way to prevent future failures. Follow the component manufacturer's instructions when inspecting or servicing these terminals, and record future failures so the team can investigate the cause.

### 3.3 Circuit-by-Circuit Power Review
For each power circuit, identify its operating voltage, expected load (including starting or peak current when applicable), wire gauge, connector ratings, and fuse or breaker rating. Check these choices against the limits in the manufacturers' documentation and the [current FRC game manual](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-frc-season). Resolve any unknown ratings before building or using the circuit. This review helps catch mismatches that could overheat a conductor, exceed a connector or regulator rating, or cause a device to lose power.

For regulated power, confirm each device's required voltage and current. Add the expected load of every device connected to each regulator output and keep the load within that output's documented continuous and peak limits. Do not treat a peak rating as a continuous rating. Record output assignments and estimated loads in the robot's wiring diagram.

### 3.4 PP45 Connector Retention
Use a zip tie on every PP45 connection to help keep the connector housings together. Robot movement or cable pulls can loosen a connection and interrupt power; the tie reduces that risk but must not deform the housings or pull on the wires. Inspect the ties before each competition event and after work on the connection.

## 4 Cable Routing, Strain Relief & Labeling
Secure wires directly or indirectly to the robot chassis and provide strain relief. Impacts and robot movement can pull on cables and their terminations, creating intermittent or open connections; securing the cable reduces that load.
Zip ties and wire protection mesh (a.k.a. Loom) is typically used for this purpose.
Label both ends of each cable so it can still be identified when disconnected. Clear labels reduce the chance of reconnecting the wrong cable and speed repairs, especially when there are many power connections to restore between matches. Include useful identifiers such as:
* The PDP port number.
* The device or function served (for example, a sensor name or "5V").
* A motor number, when motors are labeled.

**[NEW]**  This year, the team will evaluate heatshrink labels on the ends of wires.

Cable routing has always been a challenge for the team.
The mechatronics subteam needs to actively provide feedback early in the design cycle to ensure adequate clearance for cable routing is available. 

## 5 Inspection, Testing, and Defect Follow-Through
Inspect wiring, connectors, and power circuits before applying power. Assembly and repair errors can happen, and inspection can catch faults before they damage components or create an unsafe condition. Test a newly wired or repaired circuit in a safe area, following the [current game manual](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Wiring%20Reliability.md#ref-frc-season) and team safety practices; an FRC robot is heavy and can move quickly, so unexpected motion can injure people nearby.

Record defects and lessons found during inspection or testing, identify the affected circuit or component, and assign someone to resolve each defect. Written records help reveal recurring problems, and clear ownership helps ensure each issue is addressed. Do not return an affected circuit to service until the issue is corrected and the repair has been checked; checking helps confirm the original problem is resolved and the repair has not introduced another fault.

## References

1. <a id="ref-controls-certification"></a>Steel Ridge Robotics, [Controls Certification process (2024–2025)](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Controls%20Certification%202024-2025.pdf).
2. <a id="ref-battery-guidance"></a>Steel Ridge Robotics, [Battery Management](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Battery%20Management.md).
3. <a id="ref-battery-policy"></a>Steel Ridge Robotics, [Team 6343 Battery Management Policy V2.0](https://github.com/SteelRidgeRobotics/Controls/blob/main/policies/Team%206343%20Battery%20Management%20Policy%20V2.0.pdf).
4. <a id="ref-frc-season"></a>FIRST Robotics Competition, [Season Materials](https://www.firstinspires.org/resources/library/frc/season-materials), including the current game manual and season updates.
5. <a id="ref-molex-frc"></a>Molex, [FIRST Robotics Competition resources](https://www.molex.com/en-us/experience/first-robotics).
6. <a id="ref-wurth-datasheet"></a>Würth Elektronik, [WA-CLUG 4 AWG M6, part number 5580625 datasheet](https://github.com/SteelRidgeRobotics/Controls/blob/main/datasheets/Wurth%20WA-CLUG%204%20AWG%20M6%205580625.pdf).
7. <a id="ref-mouser-5580625"></a>Mouser Electronics, [Würth Elektronik part 5580625, Mouser part 710-5580625](https://www.mouser.com/en/ProductDetail/Wurth-Elektronik/5580625?qs=lykWx4dhCCEDl15AgBRUJQ%3D%3D).
8. <a id="ref-dataweek-corrosion"></a>Dataweek, [“Galvanic corrosion in connector contacts”](https://www.dataweek.co.za/45918n).
9. <a id="ref-corrosion-overview"></a>Corrosion Doctors, [“Galvanic Corrosion”](https://www.corrosion-doctors.org/Forms-galvanic/galvanic-corrosion.htm).
10. <a id="ref-wpilib-can"></a>WPILib, [CAN Wiring Basics](https://docs.wpilib.org/en/stable/docs/hardware/hardware-basics/can-wiring-basics.html).
11. <a id="ref-pdp2-guide"></a>CTR Electronics, [PDP 2.0 User's Guide](https://ctre.download/files/user-manual/PDP%202.0%20User%27s%20Guide.pdf).
