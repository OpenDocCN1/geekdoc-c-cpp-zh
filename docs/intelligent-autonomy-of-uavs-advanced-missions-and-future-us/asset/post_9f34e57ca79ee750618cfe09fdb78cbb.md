
![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_84_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Mission Framework

### 2.1 INTRODUCTION

Mission planning can be considered from the point of view of artificial intelligence, control theory, formal methods and hybrid systems. An automated mission planning can enable a high level of autonomy for a variety of operating scenarios. The mission planning has to define a series of steps to define a flight plan. A strategic level regarding the choice of the way-points must be made before the operational decisions. These decisions are strongly related to factors such as UAV range and endurance, topography and communications and the mission requirements. The calculation of a flight plan involves the consideration of multiple elements. They can be classified as either continuous or discrete, and they can include non-linear aircraft structure and performance, atmospheric conditions, wind forecasts and operational constraints. Moreover, multiple flight phases can also be considered in flight planning [79]. Scheduling algorithms must be integrated into an embedded architecture to allow the system to adapt its behavior to its state and dynamic environments. The approach can reduce the uncertainty inherent in a dynamic environment through on-line re-planning and incorporation of tolerances in the planning process [57]. The motion plan is constrained by aircraft dynamics and environmental/operational constraints. In addition, the planned path must satisfy multiple, possibly conflicting objectives such as fuel efficiency and flight time. Integration in route optimization must take into account that the activation calculations plan is triggered by events.

**Remark 15** Situation awareness includes both monitoring and diagnosis. Plan generation and execution are grouped. A hierarchical planning approach is chosen because it enables a rapid and effective response to dynamic mission events.

The embedded architecture must meet these two objectives by organizing the physical tasks of the mission and the tasks of reasoning. This reaction is conditioned by the inclusion of planning during execution in a control architecture.

Each controller is composed of a set of algorithms for planning, monitoring, diagnosing and executing. This architecture can be applied to complex problem solving, using hierarchical decomposition. As the mission problem is progressively broken down into smaller sub-problems, functional activities emerge. The control algorithms for multi-UAV missions typically have two levels, the higher-level task allocation and decision making algorithm that assigns UAVs to tasks based on their capabilities, and the UAV-level execution algorithms that include motion control algorithms. This approach provides a viable solution to real-time, closed-loop planning and execution problems:

- 1. The higher levels create plans with greatest temporal scope, but low level of detail in planned activities.

- 2. The lower levels' temporal scope decreases, but they have an increase in the detail of the planned activities.

At the lowest level of decomposition, the functional activities are operating on timescales of seconds. These activities are related to each other in a tree structure, with the lowest level nodes providing the output commands to the guidance, navigation and control system. In order to guarantee efficient execution and to maximize mission score, both algorithms have to work in close harmony [41]. The distinction between the strategic, tactical and operational decision making levels is widely recognized [47]. Forecasts that support such decisions are inherently different in nature. For example, strategic decisions require long-run forecasts at an aggregate level, while decisions at the highly dynamic operational level require short-term, very detailed forecasts. The differences in time granularity affect how these forecasts are generated. Since these forecasts are produced by different approaches and are based on different information sets, it is expected that they may not agree. This disagreement can lead to decisions that are not aligned.

### 2.2 AUTONOMY

It is important to develop a framework that provides standard definitions and metrics characterizing and measuring the autonomy level of a UAS.

**Definition 16** *Autonomy* is the quality of being self-governing. When applied to UAS, autonomy can be defined as UAS' own abilities of integrated sensing, perceiving, analyzing, communicating, planning, decision making and acting/executing, to achieve its goal as assigned by its human operator through a designed **human-robot interface (HRI)** or by another system that the UAS communicates with.

**Definition 17** An **unmanned aerial system** is defined to be **autonomous relative to a given mission** (relational mission) when it accomplishes its assigned mission successfully, within a defined scope, with or without further interaction with human or other external systems. A UAS is fully autonomous if it accomplishes its assigned mission successfully without any intervention from a human or any other external system, while adapting to operational and environmental conditions.

### 2.2.1 Levels of autonomy

The complex and dynamic nature of UAS greatly increases when the **levels of autonomy (LOA)** are considered and the assessment model must include this capability attribute. The dynamic interaction between the UAV and the operating environment of the UAV must be included in the assessment of the key performance attributes that involve safety.

**Definition 18** **Autonomy level** is defined as a set of progressive indices, typically numbers and/or names identifying a UAS capability of performing (mission complexity), the environments within which the missions are performed (environment complexity) and independence from any external system including any human element (external system independence).

The following distinction between automatic, autonomous and intelligent systems can be made:

- 1. An **automatic system** will do exactly as programmed because it has no capabilities of reasoning, decision making or planning.

- 2. An **autonomous system** has the capability to make decisions and to plan its tasks and path in order to achieve its assigned mission.

- 3. An **intelligent system** has the capabilities of an autonomous system plus the ability to generate its own goals from inside by motivations and without any instruction or influence from outside.

**Remark 19** In addition to autonomy characterization and evaluation, **two** other aspects are important for comparing and evaluating UAS: **performance** and **dependability**. Autonomy is related to what the UAS can do, performance is related to how well the UAS meets mission requirements (accuracy, time, etc.), and dependability is related to how often the UAS accomplishes the mission without problems (success rate, failure rates, etc.).

The following autonomy levels can be presented for guidance, navigation and control (GNC) [14, 52]:

- 1. **Level 0: Remote control**, all guidance functions are performed by external systems (mainly human pilot or operator). Sensing may be performed by the UAS; all data is processed and analyzed by an external system. Control commands are given by a remote external system (mainly human pilot).

- 2. **Level 1: Automatic flight control** concerns preprogrammed or uploaded flight plans (way-points, reference trajectories, etc.). All analyzing, planning and decision making is done by an external system. Most sensing and state estimation is made by the UAS and all perception and situation awareness by the human operator. Control commands are given by a remote external system.

- 3. **Level 2: External system independence navigation** (non-GPS) concerns pre-programmed or uploaded flight plans (way-points, reference trajectories, etc.). All analyzing, planning and decision making is done by an external system. All sensing and state estimation is made by the UAS (no external system such as GPS), all perception and situation awareness is made by the human operator. Control commands are given by a remote external system.

- 4. **Level 3: Fault/event adaptive UAS** concerns health diagnosis, limited adaptation, on-board conservative and low-level decisions, as well as execution of pre-programmed tasks. Most health and status sensing are made by the UAS, detection of hardware and software faults. Robust flight controller, reconfigurable or adaptive control compensates for most failures, mission and environment changes are recommended.

- 5. **Level 4: Real-time obstacle/event detection and path planning** concerns hazard avoidance, real-time path planning and re-planning, event driven decisions, and robust response to mission changes. Perception capabilities exist for obstacle and risks. Target and environment changes are detected, as well as real-time mapping and low-fidelity situational awareness are performed. Accurate and robust 3-D trajectory tracking capability is desired. Obstacles are a central issue for the flight path planning where a collision-free shortest path from an initial to a destination point has to be found.

- 6. **Level 5: Real-time cooperative navigation and path planning** concerns collision avoidance, cooperative path planning and execution to meet common goals, swarm or group optimization. There is relative navigation between UAS, cooperative perception, data sharing, collision detection, and shared low-fidelity situation awareness. Distributed or centralized flight control architectures, and coordinated maneuvers can be performed.

- 7. **Level 6: Dynamic mission planning** concerns reasoning, high-level decision making, mission-driven decisions, high adaptation to mission changes, tactical task allocation, and execution monitoring. High-level of perception to recognize and classify detected objects/events and to infer some of their attributes is used as well as situation awareness. Distributed or centralized flight control architectures, and coordinated maneuvers can be performed.
