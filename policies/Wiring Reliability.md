# Wiring Reliability
A collection of tips for improving the reliability of CAN bus and power distribution at Steel Ridge Robotics.

## 1 General Principles
The following team principles influence robot control system implementations.
* Steel Ridge is a student led team.
* The team embraces typical industry practices.
* Decisions are driven by verifiable data.

## 2 Controls Certification
The team trains new members using a [Controls Certification process](Controls%20Certification%202024-2025.pdf).

During the 2018 season, the controls mentor was missed several weeks of build season.
As a result, several of PP45 connectors had been built using a pliers instead of the proper crimp tool.
The members working on the robot that day did not know any better.
This inspired the creation of the controls certification process.
The controls certification process emphasizes the following:
* Proper crimp tool usage.
* Inspection of crimp quality before installation.
* Knowledge of game manual rules related to controls, including safety.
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
* Each CAN bus is constructed as a daisy chain.
* Each CAN bus is terminated (internally or externally) with a 120 ohm resistor at each end.
* The same contact plating (tin vs. gold) on each side of a connection is the same.

#### 2.1.1 Molex SL Connectors
Molex SL connectors provide superior usability and reliability compared to the older "PWM style" connectors.
The Molex connector is polarized and the green is pin 1 team standard prevents reversed polarity connections.
The professional grade Molex crimp tool produces reliable connections.
The team acquired its two crimp tools through the FIRST Choice program.
Molex also makes a lower cost service grade crimp tool, but it is a little harder to use.

<img src="../images/Molex%20Crimp%20Tool.jpg" alt="Molex SL Professional Grade Crimp Tool" width="300">

More information about Molex SL parts and crimp tools can be found on their [FRC web page](https://www.molex.com/en-us/experience/first-robotics).

#### 2.1.2 Multiple CAN Buses
Implementing multiple CAN buses on the same robot makes it easier to communicate and isolate CAN bus faults.
CAN bus faults unrelated to the drive train, can still allow a robot to play defense.
In 2027, we are planning to use unique CAN bus wire colors to more easily distinguish different buses in a cable bundle.

## 3 Power Distribution
Power distribution is major function of an FRC robot control system.
The team strictly follows the rules specified in the FRC game manual.
This is the single most important means of improving reliability.
In addition, the team follows these general design guidelines to increased reliability:
* Minimize the number connections between the battery and the load.
* Use the PDP 2 and its Wago connectors for a reliable power distribution.
* Use wire ferrules to prevent loose wire stands, where appropriate.
* Use split lock wires to prevent screws from vibrating loose.
* Do not overtighten screws (can shear off PEM nuts on Kraken motors).

Power distribution is broken up into battery voltage power distribution and regulated voltage power distribution.
Battery voltage power is distributed directly from the 12V SLA robot battery through a CTR Electronics Power Distribution Panel (PDP).

### 3.1 Battery Voltage Distribution
See the separate [Battery Management document](Battery%20Management.md) for tips on handling batteries.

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
The manufacturer part number is [5580625](../datasheets/Wurth%20WA-CLUG%204%20AWG%20M6%205580625.pdf) (Mouser P/N: [710-5580625](https://www.mouser.com/en/ProductDetail/Wurth-Elektronik/5580625?qs=lykWx4dhCCEDl15AgBRUJQ%3D%3D))


#### 3.1.4 Main Circuit Breaker
The team always uses a **new** circuit breaker when building a new competition robot.
Cycling a circuit breaker slowly wears out the switch mechanism, so reusing circuit breakers can eventually lead to nuisance trips or increased IR loss.

#### 3.1.5 Battery Wire Gauge
The team uses the following standardized wire sizes on a robot.
* 2/10/20 Amp Circuits - 18 AWG stranded wire
* 30/40 Amp Circuits - 10 AWG stranded wire

Note: CTR Electronics CANcoders use 22 AWG stranded wire for its power connection.
The team uses a red crimp butt splice terminal to convert 22 AWG power wire to the 18 AWG standard used by the team.
Fold the exposed wire in half length-wise to increase the effective wire diameter before inserting the exposed wire into the terminal.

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
The PP15 connectors

#### 3.2.3 Weidmuller Connectors
Weidmuller connectors are used on some FRC components such as the Voltage Regulator Module (VRM).
The team uses Weidmuller connectors when necessary.
Connections between Weidmuller connectors and wire ferrules can become unreliable over the span of several months.
Failed connections have been observed twice.
Both failures occurred at off season events in the Fall.
The author suspects this might be caused by fretting correction, but the root cause has not be determined.
To prevent a failed connection, the wire ferrules can be removed and reinserted into the Weidmuller connector.

## 4 Cable Routing, Strain Relief & Labeling
Wires should be directly or indirectly secured to the robot chassis.
Zip ties and wire protection mesh (a.k.a. Loom) is typically used for this purpose.
The ends of each bonded cable should be labels so that mating connection can be quickly identified.
* The PDP port number.
* A match label on the mating cable (i.e. "5V").
* A motor number (assuming the motors are labeled).

**[NEW]**  This year, the team will evaluate heatshrink labels on the ends of wires.

Cable routing has always been a challenge for the team.
The mechatronics subteam needs to actively provide feedback early in the design cycle to ensure adequate clearance for cable routing is available. 

## 5 Documentation
The controls subsystem must be adequately described in a controls document for the robot design binder.

Example Coming Soon...
