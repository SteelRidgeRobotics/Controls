# Project Documentation

A collection of requirements for documenting the controls design and the complete robot project at Steel Ridge Robotics.

## 1 General Principles

Project documents help students and mentors understand the design, build the robot consistently, review safety and reliability, and troubleshoot problems.

- Keep documentation clear, technically accurate, and useful to someone who did not make the design decision.
- Separate general team practices from requirements for a particular robot or season. Use policies for team-wide practices, plans for intended season-specific implementation, and specifications for the robot as designed and built.
- Mark undecided or unverified information as **TBD**. Do not treat a guess or an old robot's configuration as a verified fact.
- Update the relevant document when the design changes. Diagrams, tables, and written descriptions should agree with one another and with the robot.
- Use current FRC rules and manufacturer documentation when checking requirements and component limits.

## 2 Controls Plan

For each FRC season, the controls team must maintain a controls plan. The plan records the intended controls-system implementation and the season-specific choices the team still needs to make. It must not be used as a substitute for documenting the actual robot.

The plan must:

- Identify decisions that are still open and mark undecided requirements or assignments **TBD**.
- Describe the planned controls architecture, major devices, wiring, connectors, power distribution, and communications such as CAN and network connections.
- Record applicable team standards and season-specific implementation requirements, including relevant pinouts, cable practices, device assignments, and electrical limits.
- Include or link to useful diagrams, checklists, references, and supporting drawings.
- Include design-review and inspection guidance so students and mentors can check the planned design and the completed robot.
- Identify the maintained master copy and explain how permanent changes to the plan are made.

Review the controls plan as the season's design develops. Resolve or carry forward each open question explicitly; do not silently replace a TBD with an assumption.

## 3 Robot Mechatronics Design Specification

For each competition robot, the team must create and maintain a robot mechatronics design specification. This document describes the robot that is actually designed and built, including how its mechanical systems, controls, sensors, power, and software work together. Use it to understand the robot, find component information, and support troubleshooting and repair.

The specification must include:

- The team name, robot name, season, document title, and document status.
- A revision-history table with the revision, change description, author, and date; a table of contents; consistent numbered headings; page numbers; and captions for figures and tables.
- A robot overview, major mechanisms, design priorities, important size, weight, power, and service-access limits, and a labeled overall robot view or CAD image.
- Mechanical descriptions of the chassis and mechanisms, including how each moves and is powered, relevant motors and gear ratios, key dimensions, sensors, and useful labeled CAD views.
- Controls hardware and locations; battery, main breaker, and power-distribution layout; regulated power assignments and loads; radio and vision connections; and power-distribution and CAN-bus diagrams.
- Verified connector pinouts and adapters used by the robot. Mark physical pin assignments that have not been verified **TBD**.
- A motor table with one row per motor and these fields: function, motor, controller, firmware, CAN bus, CAN ID, PDP port, and breaker or fuse.
- A sensor table with one row per external sensor and these fields: function, sensor, firmware, related mechanism or motor, CAN bus, CAN ID or port, and power source. List built-in motor sensors separately or explain why they are not included.
- For other electrical devices, record the power source, PDP port, and breaker or fuse. Document CAN termination, connector types, and links to wiring drawings where applicable.
- The software language and framework, major subsystems and their mechanisms, how software uses motors and sensors, a link to the robot code repository, and relevant software versions. Record controller and sensor firmware in their device tables.
- References to current FRC rules and relevant manufacturer documents, plus links to the final CAD assembly, wiring diagrams, and robot code.

Do not copy values from an earlier robot as if they were current. Record actual assignments and protection values for this robot, and mark unresolved information **TBD** until verified.

## 4 Review and Revision

Students and mentors must review the controls plan and robot specification during design and before the robot is marked ready for competition. Check that component assignments, wiring and power diagrams, tables, CAD, and software information agree with each other and with the robot.

Update the specification whenever a design or implementation change makes it inaccurate. Keep a useful revision history, identify the author and date of each revision, and make sure links to supporting drawings, code, and references are accessible. Before powering the robot after controls-system wiring changes, use the controls plan's applicable inspection guidance and verify that the specification reflects the changed wiring.

## References

1. [2027 Steel Ridge Controls Plan, section 18: Robot Mechatronics Design Specification](https://github.com/SteelRidgeRobotics/Controls/blob/main/plans/2027%20Steel%20Ridge%20Controls%20Plan.md#18-robot-mechatronics-design-specification), used as an example of season-specific documentation requirements.