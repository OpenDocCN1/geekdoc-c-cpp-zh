
of a system, or we might think of a thread as something that is determined by a data context and a sequence of port-level input events, such as those in the context diagram of the SATM system. We could also think of a thread as a sequence of source statements, or as a sequence of machine instructions. The point is, threads are a generic concept, and they exist independently of how a system is described and developed.

We have already observed the structural versus behavioral dichotomy; here, we shall find that both of these views help us separate integration and system testing. The structural view reflects both the process by which a system is built and the techniques used to build it. We certainly expect that test cases at various levels can be traced back to developmental information. Although this is necessary, it fails to be sufficient: We will finally make our desired separation in terms of behavioral constructs.

### 12.4.1 Structural Insights

Everyone agrees that some distinction must be made, and that integration testing is at a more detailed level than system testing. There is also general agreement that integration testing can safely assume that the units have been separately tested, and that, taken individually, the units function correctly. One common view, therefore, is that integration testing is concerned with the interfaces among the units.

One possibility is to fall back on the symmetries in the waterfall life cycle model and say that integration testing is concerned with preliminary design information, while system testing is at the level of the requirements specification. This is a popular academic view, but it begs an important question: How do we discriminate between specification and preliminary design? The pat academic answer to this is the what versus how dichotomy: The requirements specification defines what, and the preliminary design describes how. Although this sounds good at first, it does not stand up well in practice. Some scholars argue that even the choice of a requirements specification technique is a design choice

The life cycle approach is echoed by designers who often take a “Don’t Tread on Me” view of a requirements specification: a requirements specification should neither predispose nor preclude a design option. With this view, when information in a specification is so detailed that it “steps on the designer’s toes,” the specification is too detailed. This sounds good, but it still does not yield an operational way to separate integration and system testing.

The models used in the development process provide some clues. If we follow the definition of the SATM system, we could first postulate that system testing should make sure that all 15 display screens have been generated (an output domain-based, functional view of system testing). The entity/relationship model also helps: The one-to-one and one-to-many relationships help us understand how much testing must be done. The control model (in this case, a hierarchy of finite state machines) is the most helpful. We can postulate system test cases in terms of paths through the finite state machine(s); doing this yields a system-level analog of structural testing. The functional models (data flow diagrams and structure charts) move in the direction of levels because both express a functional decomposition. Even with this, we cannot look at a structure chart and identify where system testing ends and integration testing starts. The best we can do with structural information is identify the extremes. For instance, the following threads are all clearly at the system level:

- 1. Insertion of an invalid card (this is probably the “shortest” system thread)
- 2. Insertion of a valid card, followed by three failed PIN entry attempts
- 3. Insertion of a valid card, a correct PIN entry attempt, followed by a balance inquiry
- 4. Insertion of a valid card, a correct PIN entry attempt, followed by a deposit
- 5. Insertion of a valid card, a correct PIN entry attempt, followed by a withdrawal
- 6. Insertion of a valid card, a correct PIN entry attempt, followed by an attempt to withdraw more than the account balance

We can also identify some integration-level threads. Go back to the pseudocode descriptions of ValidatePIN and GetPIN. ValidatePIN calls GetPIN, and GetPIN waits for KeySensor to report when a key is touched. If a digit is touched, GetPIN echoes an “X” to the display screen; but if the cancel key is touched, GetPIN terminates, and ValidatePIN considers another PIN entry attempt. We could push still lower and consider keystroke sequences such as two or three digits followed by cancel keystroke.

### 12.4.2 Behavioral Insights

Here is a pragmatic, explicit distinction that has worked well in industrial applications. Think about a system in terms of its port boundary, which is the location of system-level inputs and outputs. Every system has a port boundary; the port boundary of the SATM system includes the digit keypad, the function buttons, the screen, the deposit and withdrawal doors, the card and receipt slots, and so on. Each of these devices can be thought of as a port, and events occur at system ports. The port input and output events are visible to the customer, and the customer very often understands system behavior in terms of sequences of port events. Given this, we mandate that system port events are the “primitives” of a system test case; that is, a system test case (or equivalently, a system thread) is expressed as an interleaved sequence of port input and port output events. This fits our understanding of a test case, in which we specify preconditions, inputs, outputs, and postconditions. With this mandate, we can always recognize a level violation: If a test case (thread) ever requires an input (or an output) that is not visible at the port boundary, the test case cannot be a system-level test case (thread). Notice that this is clear, recognizable, and enforceable. We will refine this in Chapter 14 when we discuss threads of system behavior.

Threads support a highly analytical view of testing. Unit-level threads, for example, are sequences of source statements that execute (feasible paths). Integration-level threads can be thought of as sequences of unit-level threads, where we are concerned not with the “internals” of unit threads, but the interaction among them. Finally, system-level threads can be interpreted as sequences of integration-level threads. We will also be able to describe the interaction among system-level threads. To end on a pun, the definitions of the next two chapters will tie these threads together.

## References

- Agresti, W.W., New Paradigms for Software Development, IEEE Computer Society Press, Washington, D.C., 1986.
- Boehm, B.W., A spiral model for software development and enhancement, IEEE Computer, Vol. 21, No. 6, IEEE Computer Society Press, Washington, D.C., May 1988, pp. 61–72.
- Topper, Andrew et al., Structured Methods: Merging Models, Techniques, and CASE, McGraw-Hill, New York, 1993.

## Chapter 13

### Integration Testing

In September 1999, the Mars Climate Orbiter mission failed after successfully traveling 416 million miles in 41 weeks. It disappeared just as it was to begin orbiting Mars. The fault should have been revealed by integration testing: Lockheed Martin Astronautics used acceleration data in English units (pounds), while the Jet Propulsion Laboratory did its calculations with metric units (newtons). NASA announced a $50,000 project to discover how this could have happened (Fordahl, 1999). They should have read this chapter.

Craftspersons are recognized by two essential characteristics: they have a deep knowledge of the tools of their trade, and they have a similar knowledge of the medium in which they work so that they understand their tools in terms of how they work with the medium. In Parts II and III, we focused on the tools (techniques) available to the testing craftsperson. Our goal there was to understand testing techniques in terms of their advantages and limitations with respect to particular types of software. Here, we shift our emphasis to the medium, with the goal of improving the testing craftsperson's judgment through a better understanding of the medium. We make a deliberate separation here: this chapter and the next address testing for software that has been defined, designed, and developed with the traditional models for function, data, control, and structure. Testing for object-oriented software is deferred to Part V. We continue our refinement of the simple automated teller machine (SATM) system in this chapter and use it to illustrate three distinct approaches to integration testing. For each approach, we begin with its basis and then discuss various techniques that use the base information. To continue the craftsperson metaphor, we emphasize the advantages and limitations of each integration testing technique.

### 13.1 A Closer Look at the SATM System

In Chapter 12, we described the SATM system in terms of its output screens (Figure 12.6), the actual terminal (Figure 12.7), its context and partial data flow diagrams
