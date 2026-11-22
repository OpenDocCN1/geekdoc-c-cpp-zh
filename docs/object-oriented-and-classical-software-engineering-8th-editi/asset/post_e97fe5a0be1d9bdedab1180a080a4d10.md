
### FIGURE 13.3 The first iteration of a normal scenario (the missing responsibilities and the use of the passive voice will be corrected in the next iteration).

- 1. User A presses the Up floor button at floor 3 to request an elevator. User A wishes to go to floor 7.
- 2. The Up floor button is turned on.
- 3. An elevator arrives at floor 3. It contains User B, who has entered the elevator at floor 1 and pressed the elevator button for floor 9.
- 4. The elevator doors open.
- 5. The timer starts.
- 6. User A enters the elevator.
- 7. User A presses the elevator button for floor 7.
- 8. The elevator button for floor 7 is turned on.
- 9. The elevator doors close after a timeout.
- 10. The Up floor button is turned off.
- 11. The elevator travels to floor 7.
- 12. The elevator button for floor 7 is turned off.
- 13. The elevator doors open to allow User A to exit from the elevator.
- 14. The timer starts.
- 15. The elevator doors close after a timeout.
- The elevator proceeds to floor 9 with User B.

A use case provides a generic description of the overall functionality; a scenario is a specific instantiation of a use case, just as an object is an instantiation of a class. In general, there are a large number of scenarios, each representing one specific set of interactions. In this section, we consider the scenario of Figure 13.3, which incorporates instantiations of both use cases.

Figure 13.3 depicts a normal scenario; that is, a set of interactions between users and elevators that corresponds to the way we understand elevators should be used. Figure 13.3 was constructed after carefully observing different users interacting with elevators (or, more precisely, with elevator buttons and floor buttons). The 15 numbered events describe in detail the two interactions between User A and the buttons of the elevator system (event 1 and event 6) and the operations performed by the components of the elevator system (events 2 through 5 and 7 through 15). Two items, User A enters the elevator and User A exits from the elevator, are unnumbered. Such items essentially are comments; User A does not interact with the components of the elevator when entering or leaving an elevator.

In contrast, Figure 13.4 is an exception scenario. It depicts what happens when a user presses the Up button at floor 3 but actually wants to go down to floor 1. This scenario, too, was constructed by observing the actions of many users in elevators; it is unlikely that someone who has never used an elevator would realize that users sometimes press the wrong button.

There is a serious mistake throughout Figures 13.3 and 13.4. Recall that, as stated in Section 1.9, responsibility-driven design is a feature of the object-oriented paradigm. From the very beginning of the life cycle, that is, from the requirements workflow onward, it is essential to specify the responsibility for each action. Consider event 2 in Figure 13.3, The Up floor button is turned on. This statement does not specify who is responsible for turning on the button. Instead, the scenario should have stated, "The system turns the Up floor button." Similarly, event 4 states, The elevator doors open. But who or what is responsible for opening the doors? Is it a manual elevator in which the users have to open and close the doors? Or is it an automatic elevator in which the system is responsible for opening and closing the doors? Accordingly, in use cases and scenarios (instantiations of use cases), the responsibility for each action must be explicitly stated.

Furthermore, it is bad practice to use the passive voice in a use case, a scenario, or in any other UML diagram that specifies actions. For example, event 2, The Up floor button is turned on, should not be in the passive voice. A use case describes an interaction between the software product and the user; for clarity, an action should be described in the active voice. Furthermore, a use case should be written from the user's perspective, that is, what the user does and how the software product responds. Finally, it should be written in the present tense, to give a sense of immediacy.

In summary, statements in a use case or scenario should take the form, "A user does this and the software product responds by doing that." In view of the fact that the use cases will eventually be refined into the run-time behavior of the product, the statements in that form are easy to test, easy to document, and easy to modify. The mistakes in the scenarios of Figures 13.3 and 13.4 are corrected in a subsequent iteration, in Section 13.7.

### FIGURE 13.4 An exception scenario (the missing responsibilities and the use of the passive voice will be corrected in the next iteration).

- 1. User A presses the Up floor button at floor 3 to request an elevator. User A wishes to go to floor 1.
- 2. The Up floor button is turned on.
- 3. An elevator arrives at floor 3. It contains User B, who has entered the elevator at floor 1 and pressed the elevator button for floor 9.
- 4. The elevator doors open.
- 5. The timer starts.
- 6. User A enters the elevator.
- 7. User A presses the elevator button for floor 1.
- 8. The elevator button for floor 1 is turned on.
- 9. The elevator doors close after a timeout.
- 10. The Up floor button is turned off.
- 11. The elevator travels to floor 9.
- 12. The elevator button for floor 9 is turned off.
- 13. The elevator doors open to allow User B to exit from the elevator.
- 14. User B exits from the elevator.
- 15. The elevator proceeds to floor 1 with User A.

As explained at the beginning of Chapter 7, the object-oriented paradigm did not suddenly appear out of nowhere. Instead, it evolved out of the classical paradigm, in response to perceived shortcomings in the classical paradigm.

Entity class modeling is an example of this evolution. It is an extension of the classical technique of entity-relationship modeling, as described in Section 12.6, entity-relationship modeling has been used for database modeling since 1976.

The scenarios of Figures 13.3 and 13.4, plus innumerable others, are specific instances of the use cases shown in Figure 13.2. The OOA team should study sufficient scenarios to gain a comprehensive insight into the behavior of the system being modeled. This information is used in the next step, entity class modeling, to determine the entity classes.

## Case Study

### 13.5 Entity Class Modeling: The Elevator Problem Case Study

In this step, the entity classes and their attributes are extracted and represented in a UML class diagram (see Just in Case You Want to Know Box 13.2). Only the attributes of an entity class are determined at this time, not the methods; the latter are assigned to the classes during the object-oriented design (OOD) workflow.

A characteristic of the whole object-oriented paradigm is the various steps rarely are easy to carry out. Fortunately, the benefits of using objects make the effort worthwhile. So it should not come as a surprise that the first part of the analysis workflow, extracting entity classes and their attributes, usually is difficult to get right the first time.

One method of determining the entity classes is to deduce them from the use cases. That is, the developers carefully study all the scenarios, both normal and exception, and identify the components that play a role in the use cases. From just the scenarios of Figures 13.3 and 13.4, candidate entity classes are elevator buttons, floor buttons, elevators, doors, and timers. As we will see, these candidate entity classes are close to the actual classes extracted during entity class modeling. In general, however, there are many scenarios and, consequently, a large number of potential classes. An inexperienced developer may be tempted to infer too many candidate entity classes from the scenarios. This has a deleterious effect on the entity class modeling, because it is easier to add a new entity class than to remove a candidate entity class that should not have been included.

Another approach to determining the entity classes, which is effective when the developers have domain expertise, is CRC cards (Section 13.5.2). However, if the developers have little or no experience in the application domain, then it is advisable to use noun extraction, described in Section 13.5.1.
