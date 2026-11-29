
![](img/0096fa764a08ff27c5cf778d518ab893_155_0.png)

### Figure 6.8 Closing and opening garage door, and their composition.

![](img/0096fa764a08ff27c5cf778d518ab893_155_1.png)

### Figure 6.9 Intermediate garage door stops, and safety reversal.

to transitions t2, t3, and t4, so all three are in Petri net conflict with respect to place p5. It also enables the same three transitions. Finally, it is a point of event quiescence, because once it is marked by either transitions t1 or t5, no transition is enabled. Any of the events p1, p2, or p4 breaks the conflict.

There are a few ESML prompts in Figure 6.11: The firing sequence t2, t5 is a Pause; t2 disables t4, and t5 enables t4. This is exactly how the safety mechanism should work. Notice that firing transition t3 also disables transition t4. Event p4 (laser beam crossed) acts like a Trigger for t4 when d5 is marked. There are other prompts, but these are the most interesting.

The EDPN in Figure 6.10 still shows the points at which the input events can occur. This is a little artificial; Figure 6.11 shows the same EDPN with single appearances of the input and output events—at the expense of the graphical equivalent of “spaghetti code”. Figures 6.12 through 6.20 show the tokens in the marking sequence described in Table 6.8.

![](img/0096fa764a08ff27c5cf778d518ab893_156_0.png)

### Figure 6.10 Full Garage Door Controller EDPN.

![](img/0096fa764a08ff27c5cf778d518ab893_156_1.png)

### Figure 6.11 Full Garage Door Controller EDPN, no repeated events.

Figures 6.12 through 6.20 show the step level information that supports automatic derivation of a system level use case (and test case). The firing sequence displayed in this sequence of figures is part of the longer use/test case in Table 6.10.

![](img/0096fa764a08ff27c5cf778d518ab893_157_0.png)

### Figure 6.12 Initial marking (door Event Up). This is the pre-condition for the use/test case. At this point, the system is event quiescent. This diagram also shows the extreme context sensitivity of event p1, the control signal—it can occur in six contexts.

![](img/0096fa764a08ff27c5cf778d518ab893_157_1.png)

### Figure 6.13 Event p1 occurs; transition t1 enabled. Since d1 is marked when p1 occurs, the context sensitivity is resolved, and t1 can fire.

![](img/0096fa764a08ff27c5cf778d518ab893_158_0.png)

### Figure 6.14 After t1 fires, d1 is unmarked, d5 is marked, and p5 occurs. Since p5 is a motor event, it is a continuous output event, and remains marked until some other motor event occurs. At this point, the system is event quiescent.

![](img/0096fa764a08ff27c5cf778d518ab893_158_1.png)

### Figure 6.15 Since d5 is marked when p1 occurs, the context sensitivity of event p1 is resolved, thereby enabling t2.

![](img/0096fa764a08ff27c5cf778d518ab893_159_0.png)

### Figure 6.16 After t2 fires, d5 is unmarked, d3 is marked, and p7 occurs. Since p7 is a motor event, it is a continuous output event, and remains marked until some other motor event occurs. This removes the token from continuous output event p5. At this point, the system is event quiescent.

![](img/0096fa764a08ff27c5cf778d518ab893_159_1.png)

### Figure 6.17 Since d3 is marked when p1 occurs, the context sensitivity is resolved, and t5 can fire.

![](img/0096fa764a08ff27c5cf778d518ab893_160_0.png)

### Figure 6.18 Once t5 fires, d5 is marked, p5 is marked, and p7 is unmarked. System is now event quiescent. This marking step is identical to that in Fig. 6.14. Transitions t2, t3, and t4 prompted with an Enable.

![](img/0096fa764a08ff27c5cf778d518ab893_160_1.png)

### Figure 6.19 Event p2 occurs; since d5 is marked when p2 occurs, the context sensitivity is resolved, and t3 can fire. Output event p5 is still marked.

![](img/0096fa764a08ff27c5cf778d518ab893_161_0.png)

### Figure 6.20 Once t3 fires, d2 is marked. p7 is marked, and p5 is unmarked. The garage door is closed at this point of event quiescence.

### Table 6.8 Marking Sequence for Door Closing with an Intermediate Stop

| Marking Step | Marked Elements | Event Quiescent? | Enabled Transitions | Transition to Be Fired | Figure |
|---|---|---|---|---|---|
| 0 | d1 | Yes | None | None | 6.12 |
| 1 | d1, p1 | No | t1 | t1 | 6.13 |
| 2 | d5, p5 | Yes | None | None | 6.14 |
| 3 | d5, p1, p5 | No | t2, t3, t4 | t2 | 6.15 |
| 4 | d3, p7 | Yes | None | None | 6.16 |
| 5 | d5, p1, p5 | No | t5 | t5 | 6.17 |
| 6 | d5, p5 | Yes | None | None | 6.18 |
| 7 | d5, p2, p5 | No | t2, t3, t4 | t3 | 6.19 |
| 8 | d2, p7 | Yes | | | 6.20 |

Once t3 fires, d2 is marked. p7 is marked and p5 is unmarked. The garage door is closed at this point of event quiescence. The firing sequence displayed in this sequence of figures is part of the longer use/test case in Table 6.10.

The paths in Table 6.9 correspond directly to those derived from the decision table formulation in Table 3.15 and to those in Table 5.7 from Chapter 5.

Table 6.10 illustrates the detailed use case for a “soap opera” path (one that is as long as possible). The transition sequence is <t1, t2, t5, t4, t7, t8, t9>. This path covers all but one of the places and all but two of the input events.

### Table 6.9 Sample Garage Door Controller Paths

| Path | Description | Transition Sequence |
|---|---|---|
| 1 | Normal door close | t1, t3 |
| 2 | Normal door close with one intermediate stop | t1, t2, t5, t3 |
| 3 | Normal door open | t6, t9 |
| 4 | Normal door open with one intermediate stop | t6, t7, t8, t9 |
| 5 | Closing door with light beam interruption | t1, t4, t9 |

### Table 6.10 Soap Opera Use Case for a Long Path in Figure 6.10

| | Input Event (place) | Output Event (place) |
|---|---|---|
| Use Case Name: | Garage Door Controller Soap Opera Use Case (from a Petri net) | |
| Use Case ID: | GDC-UC-1 | |
| Description: | Use case for the EDPN transition sequence <t1, t2, t5, t4, t7, t8, t9>. | |
| Preconditions: | 1. Garage Door is Up (d1) | |
| Event Sequence: | Input Event (place) | Output Event (place) |
| | 1. p1: Control signal | 2. p5: Start drive motor down |
| | 3. p1: Control signal | 4. p7: Stop drive motor |
| | 5. p1: Control signal | 6. p5: Start drive motor down |
| | 7. p4: Laser beam crossed | 8. p8: Reverse motor down to up |
| | 9. p1: Control signal | 10. p7: Stop drive motor |
| | 11. p1: Control signal | 12. p6: Start drive motor up |
| | 13. p3: End of up track hit | 14. p7: Stop drive motor |
| Postconditions: | 1. Garage door is up (d1) | |

## 6.5 Lessons Learned from Experience

The most important lesson is that, even for examples as small as the Garage Door Controller, Event-Driven Petri Nets do not scale up well. The EDPN database in Figure 6.3 is the best answer to the scale-up problem. Tables 6.11 through 6.13 show the populated entities and relations of the EDPN database for the Garage Door Controller.

The EDPN database is also an excellent answer to the question of Petri net and EDPN composition. Both forms suffer in the drawing mode, but both can be exactly represented in their respective databases, with no loss of information. With the database formulation, the only limit to scaling up is in database storage. The important information easily seen (in small examples) visually can be obtained by well-chosen database queries. For example, input event p1 (the controller signal) is a context-dependent event with six contexts. This can be seen (with a little difficulty) in the figures, and can also be learned from a projection on the EventInput relation that is joined to the DataInput relation.

Figure 6.21 shows the spaghetti-like EDPN diagrams that quickly result, even for small examples.

| Input Event | | Output Event | | Data Place | |
| --- | --- | --- | --- | --- | --- |
| Event | Name | Event | Name | Place | Name |
| p1 | Control signal | p5 | Start drive motor down | d1 | Door up |
| p2 | End of down track hit | p6 | Start drive motor up | d2 | Door down |
| p3 | End of up track hit | p7 | Stop drive motor | d3 | Door stopped going down |
| p4 | Laser beam crossed | p8 | Reverse motor down to up | d4 | Door stopped going up |
| | | | | d5 | Door closing |
| | | | | d6 | Door opening |
