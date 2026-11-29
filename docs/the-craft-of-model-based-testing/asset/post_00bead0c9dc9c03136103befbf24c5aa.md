
| Path | Description | Flowchart Symbol Sequence |
| :--- | :--- | :--- |
| 1 | Normal door close | 1, 2, 3, 4, 5, 9, 10, 20 |
| 2 | Normal door close with one intermediate stop | 1, 2, 3, 4, 5, 6, 7, 8, 4, 5, 9, 10, 20 |
| 3 | Normal door open | 1, 2, 11, 12, 13, 14, 15, 20 |
| 4 | Normal door open with one intermediate stop | 1, 2, 11, 12, 13, 12, 17, 18, 19, 12, 13, 14, 15, 20 |
| 5 | Closing door with light beam interruption | 1, 2, 3, 4, 5, 12, 13, 14, 15, 20 |

Table 2.4 contains test case information manually derived from the flowchart in Figure 2.8. The flowchart definition is problematic for the following reasons:

- 1. Input events appear both as decision outcomes and as actions (in process boxes).
- 2. Event contexts (states) appear as actions (again, in process boxes) and as decision outcomes.
- 3. There are two loops that are potentially infinite: the stopping while closing or opening.

There is no support, other than domain experience, to help identify the “next context” that results from an input event/output action pair.

### 2.5 Advantages and Limitations

Flowcharts have several clear advantages. Any notation that has been used for decades must have something going for it. In the case of flowcharts, it is case of comprehension. As text in process and decision boxes can be natural language, flowcharts improve understanding between customers and developers. (Even the U.S. Internal Revenue Service uses flowcharts to explain complicated parts of the tax code.) As noted earlier, flowcharts express the basic structured programming constructs. There is also an implicit, if unstated, use of memory. If a variable is given a value in a process and appears sequentially later, the value is assumed to persist. This is prominent in Figure 2.3 in which the variable “total” is defined and redefined in the looping that may occur. Any “well formed” flowchart can be coded in an imperative and structured programming language. As we have seen in our examples, flowcharts support levels of abstraction; therefore they can scale-up to describe large, complex applications. Another advantage is that they can be used to describe complex computations and algorithms. Finally, some control (or behavior) is represented by the different paths through a flowchart.

| Door Context | Input Event | Output Action | Next Context |
| :--- | :--- | :--- | :--- |
| Open | Control device signal | Start drive motor down | Closing |
| Closing | End of down track reached | Stop motor | Closed |
| Closing | Control device signal | Stop motor | Stopped closing |
| Closing | Light beam interrupted | Reverse motor down to up | Opening |
| Stopped closing | Control device signal | Start drive motor down | Closing |
| Closed | Control device signal | Start drive motor up | Opening |
| Opening | Control device signal | Stop motor | Stopped opening |
| Opening | End of up track reached | Stop motor | Open |
| Stopped opening | Control device signal | Start drive motor up | Opening |

There are limitations to flowcharts. The very nature of sequence makes it extremely difficult to describe event-driven systems in which independent events can occur in any order. Second, there is no simple way to describe the context of external devices in which the system being described operates. (The device-oriented I/O symbols might work for this purpose, but there would be many extensions.) There is very little representation of data, except in process and I/O boxes. The text in process and decision boxes can contain variable names, but this is very redundant. As data representation is scant, there is even less opportunity to express data structure and relationships among data. There is also potential confusion about describing events. In Figure 2.8, the control device signal sometimes appears as a process box, and other times is an outcome of a decision. Table 2.5 relates flowchart descriptive capabilities to the standard list defined in Chapter 1.

Table 2.5 Representation of Behavioral Issues with Flowcharts

| Issue | Represented? | Comment |
| :--- | :--- | :--- |
| Sequence | Yes | Main point of flowcharts |
| Selection | Yes | Main point of flowcharts |
| Repetition | Yes | Main point of flowcharts |
| Enable | No | Must describe as text in a process box |
| Disable | No | Must describe as text in a process box |
| Trigger | No | Must describe as text in a process box |
| Activate | No | Must describe as text in a process box |
| Suspend | No | Must describe as text in a process box |
| Resume | No | Must describe as text in a process box |
| Pause | No | Must describe as text in a process box |
| Conflict | No | |
| Priority | No | Must describe as text in a process box |
| Mutual exclusion | No | Parallel paths after a decision |
| Concurrent execution | No | Must describe as text in a process box |
| Deadlock | No | |
| Context-sensitive input events | No | Must be deduced by careful examination of sequences following a decision |
| Multiple-context output events | Indirectly | Must be deduced by careful examination of sequences following a decision |
| Asynchronous events | No | |
| Event quiescence | No | |
| Memory? | Yes | By reference to previous decisions, inputs, and process boxes |
| Hierarchy? | Yes | Process boxes can be expanded into more detail as needed |

### 2.6 Lessons Learned from Experience

In the late 1960s, a telephone switching systems development laboratory was required to provide flowchart documentation of all switching system source code sent to the operating companies. At the time, the source code for a telephone office was about 300,000 lines of assembly code. The process in place involved a software designer submitting a hand-drawn flowchart to the drafting department, and six weeks later, the nicely drawn, perfectly lettered version was returned to the designer. In the meantime, if the designers made any changes, they could replace the original sketch with a replacement sketch and not lose their place in the drafting department queue.

At about the same time, one of the mathematicians in my supervisory group attended a conference where he saw a program that would draw a discrete component circuit on a CalComp® plotter. We examined the technical material, and decided we could replace the circuit symbols with flowchart symbols. The result was the AELFlow system [Jorgensen and Papendick 1970]. This is where the lessons learned part begins. To get approval for the plotter, we had to show to every department how they could benefit from the plotting machine. After weeks of salesmanship, we finally had approval to buy the smallest plotter. Six months later, we had the biggest plotter. The AELFlow system was remarkably effective, both in terms of reduced turn-around time and overall utility of design documentation. (Flowcharts were a much easier subject of a technical inspection than the associated assembly language code.) In many ways, the AELFlow system was a true CASE tool, long before the term “CASE” was in use.

The main lesson is that change is hard to introduce—it takes time, patience, and knowledge of the needs of the organization. It also takes training, although this was minimal for the AELFlow system. The Gartner Hype cycle is pretty accurate, although the durations of the intervals may vary (Figure 2.11). Organizations that introduce MBT will experience the hype cycle. In my opinion, the Peak of Inflated Expectations is due to the MBT product sales groups, and the Trough of Disillusionment is due to inadequate training/education on the various models. The Slope of Enlightenment begins with appropriate tool selection and good modeling education, and the Plateau of Productivity can continue with measurement and attention to the marketplace.

![](img/0096fa764a08ff27c5cf778d518ab893_54_0.png)

Figure 2.11 Gartner Hype Cycle.

## Reference

[Jorgensen and Papendick 1970]
Jorgensen, Paul C., and David L. Papendick, AELFLOW—An automated drafting system.
Automatic Electric Technical Journal 1970;12(4):172–180.
