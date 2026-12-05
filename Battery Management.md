# Battery Management
A collection of tips for managing batteries at Steel Ridge Robotics.

## Battery Management Policy
The team follows a written [Battery Management Policy](policies/Team%206343%20Battery%20Management%20Policy%20V2.0.pdf).

## Battery Reliability
The most important aspect of maintaining healthy batteries is keeping them charged.
Sealed Lead Acid (SLA) batteries are damaged when they are overdischarged resulting in a loss of storage capacity or outright failure.
* A layer of insulating sulfur crystals forms on the lead plates and hardens if not immediately removed by charging the battery.
* Sulfur crystals can damage the lead plates as they grow larger.
* An SLA consists of a series of six cells. One of the cells can become reverse biased which can ruin that cell.

### Battery Replacement
Despite striving to maintain healthy batteries, they experience considerable abuse over the course of a year. 
For example, some battery are overdischarged while driving the robot during exhibition events such as the Clark County Fair because people simply loose track of time.
To ensure the batteries used during competition, the batteries are replaced before the first competition of each new season.
The team purchases 5-6 new batteries each season.
A minimum of 4 healthy batteries is needed for each FRC event.
All batteries are labeled with a serial number so they can uniquely identified.
Old batteries are recycled.

### Using Batteries
To prevent batteries from being overdischarged, care must be taken during robot testing and driver practice.
Unlike during an actual competition match, it is easy to drive the robot until the battery runs out of charge.
People driving the robot tend to ignore the early signs of a dying battery, and they just keep going until the robot becomes undrivable.
This is not good for the battery.
During actual driver practice we run timed matches on the driver station as much as we can and replace the battery between matches.

### Charging Batteries at "The Forge"
When not actively driving the robot, we maintain our batteries in a dedicated battery charge stand.
During each robots practice, we pull the charger stand out of the storage closet and plug it in.
We also periodically rotate the batteries on the charger.
This includes pulling batteries out of the various robots maintained by the team and placing them on the charger.

## Battery Safety
During one season, two batteries where discovered to connected together on the charging stand.
This represented a potential hazard so steps were taken to prevent a reoccurrence.
* The battery charger stand is redesigned to so that the charger-side connectors look different from the battery-side connectors.
* The team's battery policy was created.
* A students who handle batteries are trained in proper handling procedures.

## Managing Batteries at Events
During competition, we replace our battery between each match.
In past seasons, we have removed used batteries at the end of a match just to turn around and put those same discharged batteries back into the robot by mistake.
We now use an EXPO marker to indicate freshly charged batteries to prevent that type of mix up.
When taking a battery off the charger, we check that charge indicates the battery is full charged and we use a battery tester to also verify the charge state of the battery before marking it.

## Design Practices
These are standard team design practices related to batteries.

### Battery Mounting
The battery must be mounted rigidly to the robot chassis so that it is accessible from the top side of the robot.
Standard battery retention uses an aluminum strip held in place with two wings nuts on 10-32 studs.
The bottom of the battery rests on a bracket securely mounted ot the robot chassis.

#### Mounting under Robot
The team does not mount the battery under the robot.
During the 2023 season, the team mounted the battery under the robot.
This decision caused numerous problems.
In a couple of matches, the battery came loose during the match and was being pulled along behind the robot.
It was time-consuming to reach under the robot to swap the batteries between matches.
It was difficult to verify battery mounting when placing the robot on the field.
As a result, the team decided to always located the battery on the top of the robot.

### SB120 connectors
The team used to use 6 AWG wire and SB50 connectors with their batteries.
However, when the team switched from tank drive to swerve drive, the average load on the battery increased resulting in more frequent brown outs even when using freshly charged batteries.
To reduce the "IR drop" across the battery cable and connector, the team switched to 4 AWG wire and SB120 connectors.
This made a big improvement and eliminated the brown out problem.

### Battery Cable Length
To minimize "IR" loss use the shortest feasible battery wires on the robot.

#### "IR" Loss
All wires at room temperature have a finite resistance.
When current flows through a wire it develops a voltage drop along its length according to Ohm's Law.
Ohm's Law state that voltage across a resistance (i.e. length of wire) is equal to the current flowing through the resistance times the value of the resistance.

$$
V = I * R
$$

Therefore, the larger the resistance the larger the voltage drop seen along the length of a wire for a given current.
This is known colloquially as "IR" loss.
For a robot, the voltage loss is seen as a reduction in the available battery voltage. 

### Cable Lugs
The change to 4 AWG stranded wire forced the team to find a replacement crimp on wire lug.
This took longer than expected because the lugs available at AndyMark and Amazon were not compatible with our hydraulic crimp tool.
Eventually, we found a lug made by Würth Elektronik we could purchase from Mouser.
The manufacturer part number is [5580625](datasheets/Wurth%20WA-CLUG%204%20AWG%20M6%205580625.pdf) (Mouser P/N: [710-5580625](https://www.mouser.com/en/ProductDetail/Wurth-Elektronik/5580625?qs=lykWx4dhCCEDl15AgBRUJQ%3D%3D))
