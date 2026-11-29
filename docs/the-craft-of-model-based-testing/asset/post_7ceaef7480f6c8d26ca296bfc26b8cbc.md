
- 4. The number of “at fault” claims in the past five years (0, 1–3, and 4–10).
- 5. Drivers with more than 10 at fault claims in the past five years cannot be insured.
- 6. The reduction for being a good student ($50).
- 7. The reduction for being a non drinker ($75).

The calculation values are shown in Tables 1.1 through 1.3.

| Age Ranges | ageMultiplier |
|---|---|
| 16 <= age < 25 | x = 1.5 |
| 25 <= age < 65 | x = 1.0 |
| 65 <= age < 90 | x = 1.2 |

| “At Fault” Claims in the Past Five Years | claimsPenalty |
|---|---|
| 0 | $0 |
| 1 to 3 | $100 |
| 4 to 10 | $300 |

| c1. good student | T | T | F | F |
|---|---|---|---|---|
| c2. non drinker | T | F | T | F |
| a1. Apply $50 reduction | x | x | – | – |
| a2. Apply $75 reduction | x | – | x | – |
| a3. Do nothing | – | – | – | – |

## 1.8.2 A System Level Problem: The Garage Door Controller

A system to open a garage door is composed of several components: a drive motor, the garage door wheel tracks with sensors at the open and closed positions, and a control device. In addition, there are two safety features: a laser beam near the floor and an obstacle sensor. These latter two devices operate only when the garage door is closing. While the door is closing, if either the light beam is interrupted (possibly by a pet) or if the door encounters an obstacle, the door immediately stops, and then reverses its direction. To reduce the size of models in subsequent chapters, only the light beam sensor is considered. The corresponding analyses for the obstacle sensor are almost identical. When the door is in motion, either closing or opening, and a signal from the control device occurs, the door stops. A subsequent control signal starts the door in the same direction as when it was stopped. Finally, there are sensors that detect when the door has moved to one of the extreme positions, either fully open or fully closed. When either of these occurs, the door stops. Figure 1.2 is a SysML context diagram of the Garage Door Controller.

![](img/0096fa764a08ff27c5cf778d518ab893_32_0.png)

Figure 1.2 SysML diagram of the Garage Door Controller.

In most garage door systems, there are several control devices: a digital keyboard mounted outside the door, a separately powered button inside the garage, and possibly several in-car signaling devices. For simplicity, we collapse these redundant signal sources into one device. Similarly, as the two safety devices generate the same response, we will drop consideration of the obstacle sensor and just consider the light beam device.

## 1.8.3 Additional Examples

There are several other examples that are used to illustrate and compare modeling theory and techniques: these are deliberately chosen to illustrate model-specific features. Table 1.4 describes the utility of various modeling choices on the examples in Table 1.5.

### Table 1.4 Model Choices for the Examples in Table 1.5

|  | Flowchart | Decision Tables | Finite State Machines | Ordinary (Petri) Nets | Event-Driven Petri Nets | Statecharts |  |  |
|---|---|---|---|---|---|---|---|---|
| Good Choice | WCF | ND | EVM | EVM | EVM | EVM | WCF | Wind Chill Formula |
|  | IP | WW | VRX | VRX | VRX | RRX | IP | Insurance Premium |
|  |  |  | WW | WW | WW | WW | ND | NextDate |
|  |  |  | PCP | PCP | PCP | EVM |  | Espresso Vending Machine |
|  |  | GDC | GDC | GDC | GDC | RRX |  | RR Crossing Gate controller |
| Can Work, But... | ND | IP | WW |  |  |  | WW | Windshield Wiper |
|  | EVM | EVM |  |  |  |  | GDC | Garage Door Controller |
|  | RRX | RRX |  |  |  |  | PCP | Producer-Consumer Problem |
|  | WW | GDC |  |  |  |  |  |  |
| Poor Choice | PCP | WCF | WCF | WCF | WCF | WCF |  |  |
|  | GDC | PCP | IP | IP | IP | IP |  |  |
|  |  | ND | ND | ND | ND |  |  |  |
|  |  | PCP |  |  |  |  |  |  |

### Table 1.5 Chapter-Specific Supplemental Examples Used in Part 1 Chapters

| Chapter | Model | Chapter-Specific Supplemental Examples |
|---|---|---|
| 2 | Flowcharts | Espresso Vending Machine (EVM), NextDate (ND), Wind Chill Formula (WCF) |
| 3 | Decision tables | NextDate (ND) |
| 4 | Finite state machines | Railroad Crossing Gate Controller (RRX), Windshield Wiper Controller (WW) |
| 5 | Petri nets | Producer-consumer problem (PCP) |
| 6 | Event-Driven Petri Nets | Windshield Wiper Controller (WW) |
| 7 | Statecharts | Windshield Wiper Controller (WW) |
| 8 | Swim Lane EDPNs |  |
| 9 | Unified Modeling Language |  |

## 1.9 The MBT Surveys

In its manual form, model-based testing has been in use since the 1980s. The advent of open-source MBT tools (primarily in the academic community) expanded the interest in MBT. More recently, the availability of commercial MBT products has brought the technology into the industrial practice. Some of the motivating factors for adopting MBT are highlighted in two surveys conducted by Robert V. Binder. The initial survey of MBT users was in 2011, and a follow-up survey was made in 2014. As this book goes to press, the 2016 survey is in progress. These surveys summarize the hopes and concerns of the early MBT adopters. Binder highlights the following observations of the 2011 survey [Binder 2012]:

- “MBT usage spans a wide range of application stacks, software processes, application domains, and development organizations.”
- “MBT is accessible and practical: half of the respondents report becoming minimally proficient with their MBT tool with 80 or fewer hours of training or coaching; 80% with 100 hours or less.”
- On average, respondents report MBT reduced escaped bugs by 59%.
- On average, respondents report MBT reduced testing costs by 17%.
- On average, respondents report MBT reduced test duration by 25%.

The survey was repeated in 2014, this time two other MBT practitioners, Anne Kramer (see Chapter 18) and Bruno Legeard (see Chapter 14) joined the effort [Binder 2014]. There were exactly 100 responses. The referenced report highlights the following points (quoted directly or paraphrased):

### Testing levels

- 77.4% used MBT for system testing.
- 49.5% used MBT for integration testing.
- 40.9% used MBT for acceptance testing.
- 31.2% used MBT for component testing.

### Generated artifacts

- 84.2% automated test scripts.
- 56.6% manual test cases.
- 39.5% test data.
- 28.9% other documents.

### Biggest benefits

- Test coverage.
- Mastering complexity.
- Automatic test case generation.
- Reuse of models and model elements.

### Biggest limitations

- Tool support.
- Skill availability for MBT.
- Resistance to change.

### General observations

- 96% used MBT for functional testing.
- 81% used graphical models.
- 59% modeled behavioral aspects.
- Approximately 80 hours needed to become a proficient user.
- 72% of participants were very likely to continue using MBT.

### User expectations for MBT

- 73.4% more efficient test design.
- 86.2% more effective test cases.
- 73.4% manage complexity of system testing.
- 44.7% improve communication.
- 59.6% start test design earlier.

### Overall effectiveness of MBT

- 23.6% extremely effective.
- 40.3% moderately effective.
- 23.6% slightly effective.
- 5.6% no effect.
- 1.4% slightly ineffective.
- 2.8% moderately ineffective.
- 2.8% extremely ineffective.

## References

[Binder 2012] Binder, Robert V., Real Users of Model-Based Testing, blog, http://robertvbinder.com/real-users-of-model-based-testing/, January 16, 2012.

[Binder 2014] Binder, Robert V., Anne Kramer, and Bruno Legeard, 2014 Model-Based Testing User Survey: Results, 2014.

[Jorgensen 2008] Jorgensen, Paul C., Modeling Software Behavior—A Craftsman’s Approach, CRC Press, Boca Raton, FL, 2008.

[Jorgensen 2013] Jorgensen, Paul C., Software Testing—A Craftsman’s Approach, 4th ed. CRC Press, Boca Raton, FL, 2013.

[Jorgensen 2015] Jorgensen, Paul C., A Visual Formalism for Interacting Systems. In Petrenko, Schlingloff, Falkuin (Eds.): Tenth Workshop on Model-Based Testing (MBT-2015), Proceeding MBT 2015, arXiv:1504.01928, EPTCS 180, 2015, pp. 41–55. DOI:10.4204/EPTCS.180.3.

[Larman 2001] Larman, Craig, Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design, 2nd ed. Prentice-Hall, Upper Saddle River, NJ, 2001.

[Utting 2010] Utting, Mark, Pretschner, Alexander, and Legeard, Bruno, A taxonomy of model-based testing approaches. Software Testing, Verification and Reliability 2012;22:297–312. Published online in Wiley InterScience (www.interscience-wiley.com). DOI:10.1002/stvr.456.
