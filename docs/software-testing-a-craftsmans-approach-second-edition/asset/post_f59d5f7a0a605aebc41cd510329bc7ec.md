
![](img/7c7320dd48da670d4f4cad64e5051f36_261_0.png)

Figure 14.1 E/R model of basis concepts.

## 14.2.7 Modeling with the Basis Concepts

All flavors of requirements specification develop models of a system in terms of the basis concepts. Figure 14.2 shows three fundamental forms of requirements specification models: structural, contextual, and behavioral. Structural models are used for development; these express the functional decomposition, data decomposition, and the interfaces among components. Contextual models are often the starting point of structural modeling. They emphasize system devices and, to a lesser extent, actions, and threads very indirectly. The models of behavior (also called control models) are where four of the five basis constructs come together. Selection of an appropriate control model is the essence of requirements specification: models that are too weak cannot express important system behaviors, while models that are too powerful typically obscure interesting behaviors. As a general rule, decision tables are a good choice only for computational systems; finite state machines are good for menu-driven systems; and Petri nets are the models of choice for concurrent systems. Here, we use finite state machines for the SATM system, and in Chapter 15, we will use Petri nets to analyze thread interaction.

![](img/7c7320dd48da670d4f4cad64e5051f36_261_1.png)

Figure 14.2 Modeling relationships among basic constructs.

![](img/7c7320dd48da670d4f4cad64e5051f36_262_0.png)

Figure 14.3 Event partitioning view of function F.

We must make an important distinction between a system itself (reality) and models of a system. Consider a system in which some function F cannot occur until two prerequisite events E1 and E2 have occurred, and that they can occur in either order. We could use the notion of event partitioning to model this situation. The result would be a diagram like that in Figure 14.3.

In the event partitioning view, events E1 and E2 occur on their respective external devices. When they occur, they are held in their respective event stores. (An event store acts like a destructive read operation.) When both events have occurred, function F gets its prerequisite information from the event stores. Notice that we cannot tell from the model which event occurs first; we only know that both must occur.

We could also model the system as a finite state machine (FSM) in Figure 14.4, in which states record which event has occurred. The state machine view explicitly shows the two orders of the events.

Both models express the same prerequisites for the function F, and neither is the reality of the system. Of these two models, the state machine is more useful to the tester, because paths are instantly convertible to threads.

![](img/7c7320dd48da670d4f4cad64e5051f36_262_1.png)

Figure 14.4 FSM for function F.

![](img/7c7320dd48da670d4f4cad64e5051f36_263_0.png)

Figure 14.5 Top-level SATM state machine.

## 14.3 Finding Threads

The finite state machine models of the SATM system are the best place to look for system testing threads. We will start with a hierarchy of state machines; the upper level is shown in Figure 14.5. At this level, states correspond to stages of processing, and transitions are caused by logical (instead of port) events. The Card Entry “state,” for example, would be decomposed into lower levels that deal with details like jammed cards, cards that are upside down, stuck card rollers, and checking the card against the list of cards for which service is offered. Once the details of a macro-state are tested, we use an easy thread to get to the next macro-state.

The PIN Entry state is decomposed into the more detailed view in Figure 14.6, which is a slight revision of the version in Chapter 12. The adjacent states are shown because they are sources and destinations of transitions from the PIN Entry portion. At this level, we focus on the PIN Retry mechanism; all of the output events are true port events, but the input events are still logical events. The states and edges are numbered for reference later when we discuss test coverage.

To start the thread identification process, we first list the port events shown on the state transitions; they appear in Table 14.1. We skipped the eject card event because it is not really part of the PIN Entry component.

Notice that Correct PIN and Incorrect PIN are really compound port input events. We cannot actually enter an entire PIN — we enter digits, and at any point, we might hit the cancel key. These more detailed possibilities are shown in Figure 14.7. A truly paranoid tester might decompose the digit port input event into the actual choices (0-pressed, 1-pressed,..., 9-pressed), but this should have been tested at a lower level. The port events in the PIN Try finite state machine are in Table 14.2.

![](img/7c7320dd48da670d4f4cad64e5051f36_264_0.png)

Figure 14.6 PIN Entry finite state machine.

The “x” in the state names in the PIN Try machine refers to which try (first, second, or third) is passing through the machine.

In addition to the true port events in the PIN Try finite state machine, there are three logical output events (Correct PIN, Incorrect PIN, and Canceled); these correspond exactly to the higher level events in Figure 14.6.

The hierarchy of finite state machines multiplies the number of threads. There are 156 distinct paths from the First PIN Try state to the Await Transaction Choice or Card Entry states in Figure 14.6. Of these, 31 correspond to eventually correct PIN entries (1 on the first try, 5 on the second try, and 25 on the third try); the other 125 paths correspond to those with incorrect digits or with cancel key-strokes. This is a fairly typical ratio. The input portion of systems, especially interactive systems, usually has a large number of threads to deal with input errors and exceptions.

It is good form to reach a state machine in which transitions are caused by actual port input events, and the actions on transitions are port output events. If we have such a finite state machine, generating system test cases for these threads is a mechanical process — simply follow a path of transitions and note the port inputs and outputs as they occur along the path. This interleaved sequence is

Table 14.1 Events in the PIN Entry Finite State Machine

| Port Input Events | Port Output Events |
| :--- | :--- |
| Legitimate card | Display screen 1 |
| Wrong card | Display screen 2 |
| Correct PIN | Display screen 3 |
| Incorrect PIN | Display screen 4 |
| Canceled | Display screen 5 |

![](img/7c7320dd48da670d4f4cad64e5051f36_265_0.png)

Figure 14.7 PIN Try finite state machine.

Table 14.2 Port Events in the PIN Try Finite State Machine

| Port Input Events | Port Output Events |
|---|---|
| Digit | echo 'X- . -' |
| Cancel | echo "XX- ." |
| | echo "XXX-" |
| | echo "XXXX'" |

performed by the test executor (person or program). Tables 14.3 and 14.4 follow two paths through the hierarchic state machines. Table 14.3 corresponds to a thread in which a PIN is correctly entered on the first try. Table 14.4 corresponds to a thread in which a PIN is incorrectly entered on the first try, cancels after the third digit on the second try, and gets it right on the third try. To make the test case explicit, we assume a precondition that the expected PIN is 1234.

The event in parentheses in the last row of Table 14.3 is the logical event that “bumps up” to the parent state machine and causes a transition there to the Await Transaction Choice state.

If you look closely at Tables 14.3 and 14.4, you will see that the bottom third of Table 14.4 is exactly Table 14.3; thus, a thread can be a subset of another thread.

## 14.4 Structural Strategies for Thread Testing

Although generating thread test cases is easy, deciding which ones to actually use is more complex. (If you have an automatic test executor, this is not a
