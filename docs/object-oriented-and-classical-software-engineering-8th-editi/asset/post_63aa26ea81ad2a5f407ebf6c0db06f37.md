
## For Further Reading

There is no substitute for reading the current version of the UML manual, to be found at the OMG website, www.omg.org. Two good introductory texts on UML are [Fowler and Scott, 2000] and [Stevens and Pooley, 2000].

## Key Terms

- action 582
- activation box 579
- activity 582
- activity diagram 583
- actor 577
- aggregation 573
- association 576
- association class 577
- class diagram 572
- collaboration diagram 580
- communication diagram 580
- component diagram 586
- composition 575
- deployment diagram 586
- discriminator 576
- event 581
- extend relationship 578
- fork 584
- generalization 576
- guard 580
- guillemets 578
- include relationship 578
- interaction diagram 579
- join 584
- multiplicity 574
- note 377
- package 585
- part-whole relationship 573
- return 580
- self-call 580
- sequence diagram 579
- statechart 581
- stereotype 578
- superstate 583
- swimlane 585
- transition 581
- use case 377
- use-case diagram 577

## Problems

- 17.1 Is UML a methodology? Carefully explain your answer.
- 17.2 Use UML to model airports. (Hint: Do not show any more details than are strictly needed to answer the question.)
- 17.3 Use UML to model chocolate cakes. A chocolate cake is made with eggs, flour, sugar, baking powder, milk, and cocoa. A chocolate cake is mixed, baked, frosted, and then eaten. To prevent unauthorized individuals from baking a chocolate cake, the ingredients are private, as are all but the last operation.
- 17.4 Add a note to your diagram of Problem 17.3 pointing out that the cake you modeled is a chocolate cake.
- 17.5 Use UML to model the following: Turn on the oven. Mix the ingredients for a chocolate cake. Mix the ingredients for an apple pie. Place the (raw) cake and pie in the oven. Remove the chocolate cake when it is done. Remove the apple pie when it is done. Turn off the oven.
- 17.6 How does your UML model of Problem 17.5 cope with the fact that we do not know, from the information given, which of the two items is removed from the oven first?
- 17.7 Modify your model of Problem 17.6 to reflect that the chocolate cake is prepared by the chocolate cake baker, the apple pie by the apple pie baker, and that the oven is switched on and off by the chief baker.
- 17.8 Model chocolate cakes and apple pies using one package.
- 17.9 Use UML to model dining rooms. Every dining room has to have a table, four or more chairs, and a sideboard. Optionally, it may also have a fireplace.
- 17.10 Model the dining rooms of Problem 17.9 using a combination of aggregation and composition.
- 17.11 Modify your UML model of Problem 17.9 to reflect that a dining room is a specific type of room.
- 17.12 Use UML to model. John Cage's somewhat controversial 1952 piano composition entitled 4'33". The piece consists of three silent movements, of length 30 seconds, 2 minutes 23 seconds, and 1 minute 40 seconds, respectively. (The title of the piece comes from its total length). The pianist walks onto the stage holding a stopwatch and the score (in conventional music notation but with blank measures). The pianist sits down on the piano stool, puts the score and the stopwatch on the piano, opens the score, starts the stopwatch, and then signals the start of the first movement by lowering the lid of the piano. After the first movement is, after 30 seconds of silence, followed by the second movement, carefully follows the blank movement, turning the page where necessary, the lid of the piano is raised to signal the end of the first movement. These actions are repeated for the second movement (2 minutes 23 seconds) and the third movement (1 minute 40 seconds). The pianist then closes the score, picks up the score and the stopwatch, gets up, and leaves the stage.

## References

- [Booch, Rumbaugh, and Jacobson, 1999] G. BOOCH, J. RUMBAUGH, AND I. JACOBSON, The UML Users Guide, Addison-Wesley, Reading, MA, 1999.
- [Fowler and Scott, 2000] M. FOWLER WITH K. SCOTT, UML Distilled, 2nd ed., Addison-Wesley, Upper Saddle River, NJ, 2000.
- [Stevens and Pooley, 2000] P. STEVENS WITH R. POOLEY, Using UML: Software Engineering with Objects and Components, updated edition, Addison-Wesley, Upper Saddle River, NJ, 2000.
- [Wikipedia, 2010] WIKIPEDIA, “Guillemets,” en.wikipedia.org/wiki/Guillemets, February 13, 2010.

## Chapter 18

### Emerging Technologies

### Learning Objectives

After studying this chapter, you should appreciate the importance of a variety of emerging technologies, including

- Aspect-oriented technology
- Model-driven technology
- Component-based technology
- Service-oriented technology
- Social computing
- Web engineering
- Cloud technology
- Web 3.0
- Computer security
- Model checking

In what direction is software engineering moving? What are the technologies of the future? How will we develop and maintain software in the year 2020? Or the year 2050? As explained in Just in Case You Wanted to Know Box 18.1, predicting the future is no easy task. As this chapter, we give an overview of a number of promising emerging technologies that may (or may not) be harbingers of the future direction of software engineering. The aim of this chapter is to give the flavor of 10 emerging technologies, with the technical details suppressed. The topics in this chapter are generally taught in graduate-level courses in software engineering. They are included in this textbook for the first course in software engineering because it is important to have a basic understanding of these emerging technologies.

Lawrence Peter "Yogi" Berra (born in 1925) achieved fame not only as a top baseball player and manager, but also for his witty comments, known as Yogisms. A characteristic of a Yogism is that, at first hearing, it appears to be meaningless, but after some thought, it makes perfect sense. For example, his home in New Jersey was equally accessible via two different roads that branched off at a fork. So, when giving directions to his home, he would say: "When you come to a fork in the road, take it." Regarding the subject of this chapter, Berra declared: "It's tough making predictions, especially about the future."

Throughout this book we have carefully analyzed the strengths and weaknesses of the techniques we have presented. However, it is too soon to determine the strengths and weaknesses of the technologies presented in this chapter.

### 18.1 Aspect-Oriented Technology

A concern of a software product is a specific set of behaviors of that product. For example, in a banking product, one concern is the set of interest computations: Banks pay interest to depositors and charge interest to borrowers. A second concern is the writing of information to the audit trail. A core concern of a software product is a primary set of behaviors of that product. In the banking example, interest computation is clearly primary, whereas writing to the audit trail, though absolutely essential from the viewpoint of auditing and security, is not a core banking concern.

As described in Section 5.4, separation of concerns [Dijkstra, 1982] is a principle underlying a technique for achieving modularization by designing software with each concern isolated in its own module or group of modules, thereby maximizing cohesion and minimizing coupling (Chapter 7). However, it is sometimes impossible to achieve such a separation of concerns. In the banking example, interest computations can probably be isolated to one or more modules, but virtually every operation of the banking product has to write information to the audit trail. Cross-cutting concerns are concerns that cut across module boundaries, such as the audit trail concern in the banking product. Cross-cutting can have a deleterious effect on maintenance, because the presence of cross-cutting can lead to regression faults; if a concern has to be implemented in a variety of otherwise unrelated modules, a change to that concern has to be made consistently to all instances of the concern in all relevant modules.

When a part of a software product cross-cuts its core concerns, the principle of separation of concerns is violated. In the banking example, the code for writing to the audit trail will cross-cut many modules. This is illustrated in Figure 18.1(a), which shows three modules, each with one or more pieces of cross-cutting code for writing to the audit trail. A change to the audit trail mechanism requires all six pieces of audit trail code to be consistently changed.

The aim of aspect-oriented programming (AOP) is to isolate such cross-cutting aspects by letting the developer sequester cross-cutting concerns in special modules called aspects. Aspects contain advice, code that is to be linked to specific places in the software. An example of advice is an audit trail routine in the bank software. A pointcut is a place in the code where the cross-cutting concern is to be applied, that is, where the advice is to be executed. An aspect therefore consists of two pieces: the advice and its associated set of pointcuts.
