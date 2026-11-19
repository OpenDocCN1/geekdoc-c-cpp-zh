| Current State | Input | New State |
|---|---|---|
| 1 | B | 2 |
| 2 | if temp < = 250 | 3 |
| 3 | R | 4 |
| 4 | if temp > = 300 | 5 |
| 5 | H | 5 |
| 5 | if temp > = 300 | 7 |
| 5 | if temp > = 400 | 9 |
| 5 | anything else | 6 |
| 6 | if temp < = 250 | 5 |
| 7 | anything but temp > = 400 | 8 |
| 7 | if temp > = 400 | 9 |
| 8 | P | 9 |
| 8 | S | 1 |
| 9 | Anything | 9 |

# 3.10 SPECIFYING REQUIREMENTS USING PETRI NETS

Many software systems must handle concurrent events, with or without synchronization. Several approaches have been developed to specify how concurrency is to be represented, which processes must be synchronized, and which processes may execute concurrently, without synchronization. One such technique is the Petri net (Petri, 1975).

A Petri net is a graph in which the nodes are called “places” and the arcs are called “transitions.” Each place in the graph is allowed to contain 0 or more “tokens,” which indicate that a computation has reached the place. A transition is said to be “enabled,” or “to fire,” if there is at least one token in each of its input places. When a transition fires, one token is removed from each of the input places, and new tokens are placed in each of the output places. There is no requirement that the number of input tokens be equal to the number of output tokens. This approach enforces software systems adhering to the “happens before relationship.” Examples of Petri nets are given in Figures 3.10 through 3.12. Note that we have used a line between each pair of places to indicate transition. When a transition fires, tokens are put in each of its output places, as illustrated in Figure 3.12.

There are two advantages to the use of a Petri net to describe the operation of concurrent software: it allows a graphical representation and is automatable, so that consistency checks can be made. For nonconcurrent software that executes sequentially in a single process, Petri nets have essentially no advantage over flowchart in their representative power.

# 3.11 ETHICAL ISSUES

There is always a lot of pressure during the requirements portion of the software development process. Every software project manager wants his or her project to produce a high-quality system that is completed on time and within budget. Every commonly used approach to software development depends on obtaining a number of correct requirements