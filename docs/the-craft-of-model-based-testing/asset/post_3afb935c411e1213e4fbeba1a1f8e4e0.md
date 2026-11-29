
Port input events may occur in different logical contexts. The physical event of a cat crossing the light beam can occur in several contexts: when the door is open, when it is opening, or when it is closing. The logical event only occurs when the door is closing. Frequently, event contexts are represented as states in some finite state machine (FSM). As we examine various models for the way they support MBT, the ability to represent, and recognize, context sensitive input events will be important. Also, this forces attention to the port input devices themselves. Suppose, for example, that a tester wanted to test the light beam sensor, particularly its failure modes. The common device failures are Stuck-at-1 (SA-1) and Stuck-at-0 (SA-0). With a SA-1 failure, the light beam sensor will ALWAYS send a signal, regardless of a physical input event that may or may not occur. Note that it will be impossible to close the garage door with this fault. (See use case EEUC-SA-1 in the table given below.) The SA-0 fault is more insidious—the door will not reverse under the physical interruption. I am sure the lawyers will get very upset about SA-0 faults on a safety device. It will be modeled in Chapter 8.

| Use Case Name | Light Beam Sensor Stuck-at-1. |
| :--- | :--- |
| Use Case ID | EEUC-SA-1. |
| Description | A customer attempts to close an open door with a control device signal. The Light Beam Sensor has a SA-1 fault. |
| Preconditions | 1. The garage door is open. 2. The Light Beam Sensor has a SA-1 fault. |
| Event Sequence | |
| Input events | Output events |
| 1. Control device signal. | 2. Start motor down. |
| 3. Light beam SA-1 fault. | 4. Stop and reverse motor. |
| 5. End of up track reached. | 6. Stop motor. |
| Postconditions | 1. The garage door is open. 2. The Light Beam Sensor has a SA-1 fault. |

Stuck-at faults, and indeed other failure modes, are difficult to anticipate. They may or may not appear in the requirement specification. Even if they do, they are hard to model in many MBT models. We will revisit this in great detail in Chapter 8. Is it likely that a customer would offer use cases such as EEUC-SA-1? Possibly, based on past experience, but this would be a challenge in an agile development.

## 1.3 Test Cases

There are two fundamental forms of a test case—abstract and real (some parts of the MBT community refer to the latter as “concrete test cases”). An abstract test case can usually be derived from a formal model; what makes it “abstract” is that the inputs are usually expressed as variables. A real (concrete) test case contains actual values of input variables and values of expected output values. Both forms should include pre- and post-conditions.

## 1.4 An Architecture for Test Case Execution

Figure 1.1 sketches a generalized architecture for automated test case execution. It is based on a system my team developed for regression testing of telephone switching systems in the early 1980s. The computer houses the overall test case processor, which controls and observes test case execution. Test cases are expressed in a simple language that can be executed interpretively. The language consists of CAUSE and VERIFY statements that refer to the port boundary of the SUT. A CAUSE statement typically has parameters that refer to port input events and the devices where they occur (these may have additional parameters). Similarly, VERIFY statements refer to expected port output events. In a telephone SUT, we might have the following two statements in a test case:

```
CAUSE InputDigit(9) on Line12
VERIFY DigitEcho(9) on Line12
```

In these statements, InputDigit refers to a parameterized port input event that occurs on the device named Line12 and a port output event that occurs on the same device. The key to making this work is to develop a “harness” that connects the test case processor to the SUT. The harness essentially performs logical-to-physical translations of port input events in a CAUSE statement, and physical-to-logical translations of port output events in a VERIFY statement.

![](img/0096fa764a08ff27c5cf778d518ab893_28_0.png)

Figure 1.1 A generic test execution architecture.

All of this is directed at system level testing. Given the popularity of unit level automatic testing support programs such as the nUnit family, the CAUSE and VERIFY statements are replaced by ASSERT statements that contain both unit level inputs and outputs, thereby replacing the harness needed for system testing. In this book, we ignore integration testing, as there is little MBT tool support for this level. This chapter ends with examples of MBT at both the unit and the system levels. For now, it is important to understand that, for MBT to be successful, the underlying models must refer to both stimuli and responses, whether at the unit or the system level.

## 1.5 Models for MBT

Software (and system) design models are of two general types—structural or behavioral. In the Unified Modeling Language (UML), the _de facto_ standard, structural models focus on classes, their attributes, methods, and connections among classes (inheritance, aggregation, and association). There are two main behavioral models—Statecharts and activity (or sequence) diagrams. Part 1 of this book presents nine behavioral models: Flowcharts, Decision Tables, Finite State Machines, Petri nets, Event-Driven Petri Nets, Statecharts, Swim Lane Event-Driven Petri Nets, UML (use cases and activity charts), and the Business Process Modeling and Notation (BPMN). Each of these, except Swim Lane Event-Driven Petri Nets [Jorgensen 2015] and BPMN, is explained and illustrated fully in [Jorgensen 2008]. The focus here is the extent to which these models support MBT. One inescapable limitation of MBT is that the derived test cases are only as good as the information in the model from which they are derived. Thus a recurring emphasis in Part 1 is the expressive power as well as the limitations of the various models.

## 1.6 The ISTQB MBT Extension

This book is intended to coordinate with the MBT extension to the ISTQB Foundation Level Syllabus, which was released in October 2015. The ISTQB (International Software Testing Qualification Board) is a nonprofit organization that, in 2013, had certified more than 336,000 software testers in 100 countries [http://www.istqb.org/]. Part 2 of this book consists of six vendor-supplied chapters describing their commercial products, and the results of their products on the two continuing examples (defined in Section 1.8).

## 1.7 Forms of Model-Based Testing

There are three commonly identified forms of model-based testing: manual, semi-automated, and fully automated [Utting 2010]. In manual MBT, a model of the SUT is developed and analyzed to identify test cases. For example, if the SUT is modeled by a finite state machine, paths from initial states to final states can be visually identified and converted into test cases. The next step is to apply some selection criterion to choose which test cases should be executed. The selection criterion is most likely some coverage metric. These will then need to be “concretized” (the popular term in MBT circles) to replace abstract terms, such as Personal ID number with a real value, such as “1234.” The final step is to execute the concretized test cases on the SUT. As a side note, Craig Larman [Larman 2001] identifies four levels of Use Cases (more on this in Chapter 9). The third level, Expanded Essential Use Cases, contains abstract variable names; Larman’s fourth level, Real Use Cases, replaces the abstract terms with actual values that can be tested. This is exactly the sense of the concretization process. The early use of tools distinguishes manual from semiautomated MBT. Tools are usually some engine that can execute a suitable model and generate abstract test cases. The next step could be either manual or automated: selecting a set of test cases from among the generated set. In a finite state machine example, possible selection criteria can be those test cases that

- 1. Cover all states.
- 2. Cover all transitions.
- 3. Cover all paths.

The selection process can be automated. In fully automated MBT, the steps of semiautomated MBT are followed by automated test case execution. (More on this in Part 2.)

## 1.8 Continuing Examples

### 1.8.1 A Unit Level Problem: Insurance Premium Calculation

Premiums on an automobile insurance policy are computed by cost considerations that are applied to a base rate. The inputs to the calculation are as follows:

- 1. The base rate ($600).
- 2. The age of the policy holder (16 <= age < 25; 25 <= age < 65; 65 <= age < 90).
- 3. People less than age 16 or more than 90 cannot be insured.
