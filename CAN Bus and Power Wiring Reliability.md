# CAN Bus and Power Wiring Reliability
A collection of tips for improving the reliability of CAN bus and power distribution at Steel Ridge Robotics.

## General Principles
The following team principles influence robot control system implementations.
* Steel Ridge is a student led team.
* The team embraces typical industry practices.
* Decisions are driven by verifiable data.

## Controls Certification
The team trains new members using a [Controls Certification process](policies/Controls%20Certification%202024-2025.pdf).

During the 2018 season, the controls mentor was missed several weeks of build season.
As a result, several of PP45 connectors had been built using a pliers instead of the proper crimp tool.
The members working on the robot that day did not know any better.
This inspired the creation of the controls certification process.
The controls certification process emphasizes the following:
* Proper crimp tool usage.
* Inspection of crimp quality before installation.
* Knowledge of game manual rules related to controls, including safety.
* Team specific controls standards.

## CAN Bus
The team uses CAN Bus for all motor control applications.
CAN Bus is also becoming increasingly common in sensor applications.

### Reliability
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

### Molex SL Connectors
Molex SL connectors provide superior usability and reliability compared to the older "PWM style" connectors.
The Molex connector is polarized and the green is pin 1 team standard prevents reversed polarity connections.
The professional grade Molex crimp tool produces reliable connections.
The team acquired its two crimp tools through the FIRST Choice program.
Molex also makes a lower cost service grade crimp tool, but it is a little harder to use.

<img src="images/Molex%20Crimp%20Tool.jpg" alt="Molex SL Professional Grade Crimp Tool" width="300">

More information about Molex SL parts and crimp tools can be found on their [FRC web page](https://www.molex.com/en-us/experience/first-robotics).

### Multiple CAN Buses
Implementing multiple CAN buses on the same robot makes it easier to communicate and isolate CAN bus faults.
CAN bus faults unrelated to the drive train, can still allow a robot to play defense.
In 2027, we are planning to use unique CAN bus wire colors to more easily distinguish different buses in a cable bundle.

## Power Distribution
Power distribution is major function of an FRC robot control system.

### Reliability
The team follows the rules specified in the FRC game manual.
In addition, the team follows these general design guidelines to increased reliability:
* Minimize the number connections between the battery and the load.
* Use the PDP 2 and its Wago connectors for a reliable power distribution.
* Use wire ferrules to prevent loose wire stands, where appropriate.
* Use split lock wires to prevent screws from vibrating loose.
* Do not overtighten screws (can shear off PEM nuts on Kraken motors).

### Battery
See the separate [Battery Management document](Battery%20Management.md).

### Main Circuit Breaker
The team always uses a **new** circuit breaker when building a new competition robot.
Cycling a circuit breaker slowly wears out the switch mechanism, so reusing circuit breakers can eventually lead to nuisance trips or increased IR loss.

### Wire Gauge
The team uses the following standardized wire sizes on a robot.
* 2/10/20 Amp Circuits - 18 AWG stranded wire
* 30/40 Amp Circuits - 10 AWG stranded wire

Note: CTR Electronics CANcoders use 22 AWG stranded wire for its power connection.
The team uses a red crimp butt splice terminal to convert 22 AWG power wire to the 18 AWG standard used by the team.
Fold the exposed wire in half length-wise to increase the effective wire diameter before inserting the exposed wire into the terminal.

### 3M Link Connector
The team uses 3M Link connectors to distribute regulated 12V power from the Voltage Regulator Module (VRM) to sensors such as the CANcoder.
These connectors use insulation displacement that works well with 18 AWG red/black bonded wire.
The crimp tool is a set of regulator pliers.
These connectors have been available through FIRST Choice for the last several years.

### Weidmuller Connectors
Weidmuller connectors are used on some FRC components such as the Voltage Regulator Module (VRM).
The team uses Weidmuller connectors when necessary.
Connections between Weidmuller connectors and wire ferrules can become unreliable over the span of several months.
Failed connections have been observed twice.
Both failures occurred at off season events in the Fall.
The author suspects this might be caused by fretting correction, but the root cause has not be determined.
To prevent a failed connection, the wire ferrules can be removed and reinserted into the Weidmuller connector.

## Cable Routing, Strain Relief & Labeling
Wires should be directly or indirectly secured to the robot chassis.
Zip ties and wire protection mesh (a.k.a. Loom) is typically used for this purpose.
The ends of each bonded cable should be labels so that mating connection can be quickly identified.
* The PDP port number.
* A match label on the mating cable (i.e. "5V").
* A motor number (assuming the motors are labeled).

**[NEW]**  This year, the team will evaluate heatshrink labels on the ends of wires.

Cable routing has always been a challenge for the team.
The mechatronics subteam needs to actively provide feedback early in the design cycle to ensure adequate clearance for cable routing is available. 

## Documentation
The controls subsystem must be adequately described in a controls document for the robot design binder.

Example Coming Soon...
