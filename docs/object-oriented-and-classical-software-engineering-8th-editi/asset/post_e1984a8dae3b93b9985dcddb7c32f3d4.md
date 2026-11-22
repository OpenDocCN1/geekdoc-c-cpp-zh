
## Chapter Review

Object-oriented analysis is introduced (Section 13.1). Extracting entity classes is described in Section 13.2. The technique is then applied to the elevator problem case study (Section 13.3); functional modeling, entity class modeling, and dynamic modeling are performed in Sections 13.4, 13.5, and 13.6, respectively. Next, object-oriented analysis aspects of the test workflow are covered in Section 13.7. Extraction of boundary and control classes is the subject of Section 13.8. The class extraction of the MSG Foundation case study is described in Section 13.9 (the initial functional model), Section 13.10 (the initial class diagram), Section 13.11 (the initial dynamic model), Section 13.12 (revision of the entity classes), Section 13.13 (extraction of the boundary classes), and Section 13.14 (extraction of the control classes). Application of the Unified Process to the MSG Foundation case study resumes in Section 13.15 (realization of the use cases), Section 13.16 (class diagram incrementation), and Section 13.17 (test workflow). The specification document for the Unified Process is discussed in Section 13.18. Additional information regarding actors and use cases appears in Section 13.19. CASE tools and metrics for object-oriented analysis are described in Sections 13.20 and 13.21, respectively. The chapter concludes with a discussion of the challenges of the object-oriented analysis workflow (Section 13.22).

An overview of the MSG Foundation case study for Chapter 13 appears in Figure 13.64, and for the elevator problem in Figure 13.65.

## FIGURE 13.64 Overview of the MSG Foundation case study for Chapter 13.

| Initial functional model | Section 13.9 |
| --- | --- |
| Seventh iteration of the use-case diagram | Figure 13.15 |
| Initial class diagram | Section 13.10 |
| First iteration of the class diagram | Figure 13.21 |
| Second iteration of the class diagram | Figure 13.22 |
| Eighth iteration of the use-case diagram | Figure 13.23 |
| Second iteration of the class diagram, with attributes added | Figure 13.24 |
| Initial dynamic model | Section 13.11 |
| Initial statechart | Figure 13.25 |
| Revising the entity classes | Section 13.12 |
| Third iteration of the class diagram | Figure 13.28 |
| Extracting the boundary classes | Section 13.13 |
| Extracting the control classes | Section 13.14 |
| Use-case realization | Section 13.15 |
| Estimate Funds Available for Week use case | Section 13.15.1 |
| Manage an Asset use case | Section 13.15.2 |
| Update Estimated Annual Operating Expenses use case | Section 13.15.3 |
| Produce a Report use case | Section 13.15.4 |
| Incrementing the class diagram | Section 13.16 |
| Fourth iteration of the class diagram | Figure 13.63 |

## FIGURE 13.65 Overview of the elevator problem case study for Chapter 13.

| Object-oriented analysis | Section 13.3 |
| :--- | :--- |
| Functional modeling | Section 13.4 |
| Entity class modeling | Section 13.5 |
| First iteration of the class diagram | Figure 13.5 |
| Second iteration of the class diagram | Figure 13.6 |
| Dynamic modeling | Section 13.6 |
| First iteration of the statechart for the elevator controller | Figure 13.7 |
| Test workflow | Section 13.7 |
| Third iteration of the class diagram | Figure 13.10 |
| Fourth iteration of the class diagram | Figure 13.12 |
| First iteration of the statechart for the elevator subcontroller | Figure 13.13 |

## For Further Reading

Fusion [Coleman et al., 1994] is a second-generation OOA technique, a combination (or fusion) of a number of first-generation techniques, including OMT [Rumbaugh et al., 1991] and Objectory [Jacobson, Christerson, Jonsson, and Overgaard, 1992]. The Unified Software Development Process unifies the work of Jacobson, Booch, and Rumbaugh [1999]. Catalysis is another important object-oriented methodology [D'Souza and Wills, 1999].

Real-time OMT is an object-oriented methodology for real-time software [Selic, Gullekson, and Ward, 1995]. An introduction to real-time object-oriented technologies can be found in [Awad, Kulesa, and Ziegler, 1996].

Full details regarding UML can be found in [Booch, Rumbaugh, and Jacobson, 1999] and [Rumbaugh, Jacobson, and Booch, 1999]. The October 1999 issue of *Communications of the ACM* contains a broad variety of papers on the use of UML. UML is now under the control of the Object Management Group; the latest version of UML will be found at the OMG Website, www.omg.org.

The noun-extraction technique used in this text to extract candidate classes is formalized in [Juristo, Moreno, and López, 2000]. CRC cards were first put forward in [Beck and Cunningham, 1989]. [Wirfs-Brock, Wilkerson, and Wiener, 1990] is a good source of information on CRC cards.

A number of comparisons of object-oriented analysis techniques have been published, including [de Champeaux and Faure, 1992], [Monarchi and Puhr, 1992], and [Embley, Jackson, and Woodfield, 1995]. A comparison of both object-oriented and classical analysis techniques appears in [Fichman and Kemerer, 1992].

Management of iteration in object-oriented projects is described in [Williams, 1996]. Statecharts are described in [Harel and Gery, 1997]. The reuse of specifications in the object-oriented paradigm is described in [Bellinzona, Fugini, and Pernici, 1995].

A variety of papers on formal techniques for object-oriented software appear in the July 2000 issue of *IEEE Transactions on Software Engineering*.

## Key Terms

- abstract noun 411
- actor 407
- analysis workflow 405
- attribute 411
- backtrack 430
- boundary class 405
- class diagram 411
- class-responsibility-collaboration (CRC) cards 413
- communication diagram 435
- control class 406
- dynamic modeling 406
- entity class 405
- entity class modeling 406
- event 431
- exception scenario 408
- flow of events 440
- functional modeling 406
- interaction diagram 435
- legacy system 405
- millennium bug 405
- normal scenario 408
- noun-extraction method 411
- object-oriented analysis (OOA) 404
- realize (in the Unified Theory context) 435
- responsibility-driven design 408
- role 457
- scenario 406
- sequence diagram 435
- specification document 456
- state 418
- state variable 418
- statechart 414
- stereotype 406
- test workflow 417
- transition 431
- use case 407
- use-case realization 435
- worker 457
- Y2K problem 405

## Problems¹

- 13.1 Modify the scenario of Figure 13.11 to reflect the fourth iteration of the class diagram of the elevator problem case study (Figure 13.12).
- 13.2 Develop a statechart for the **Button Class** shown in Figure 13.12.
- 13.3 Develop a statechart for the **Elevator Class** shown in Figure 13.12.
- 13.4 Develop a statechart for the **Elevator Doors Class** shown in Figure 13.12.
- 13.5 Construct a CRC card for the **Floor Subcontroller Class** shown in Figure 13.12.
- 13.6 Why must the finite state machine formalism of Section 12.7 be changed when used for object-oriented analysis?
- 13.7 What is the latest point in the analysis workflow in which classes can be introduced without adversely affecting the project?
- 13.8 What is the earliest point in the Unified Process in which classes can meaningfully be introduced?
- 13.9 Is it possible to represent the dynamic model using a formalism other than the statechart described in this chapter? Explain your answer.
- 13.10 What are the attributes of the classes but not the methods determined during object-oriented analysis?
- 13.11 A noun-extraction process is described in Section 13.5.1. Why do we not also extract the verbs? And what about the other six parts of speech (adjectives, adverbs, conjunctions, interjections, prepositions, and pronouns)?
- 13.12 Give an extended scenario of the use case Manage an Investment of Figures 11.30 and 11.31.
- 13.13 Give an extended scenario of the use case Update Estimated Annual Operating Expenses of Figures 11.17 and 11.18.
- 13.14 Give the flow of events of the interaction diagrams of Figures 13.43 and 13.44.
- 13.15 Give the flow of events of the interaction diagrams of Figures 13.46 and 13.47.
- 13.16 Check that your answer to Problem 13.13 is a possible scenario for the interaction diagrams of Figures 13.51 and 13.52. If not, modify your scenario.

¹Problem 12.16 (Term Project) and Problems 12.20 and 12.21 (Case Study) can be done at the end of either Chapter 12 or Chapter 13.
