
![](img/0096fa764a08ff27c5cf778d518ab893_110_0.png)

Figure 5.5 Sequence and repetition in a Petri net.

![](img/0096fa764a08ff27c5cf778d518ab893_110_1.png)

Figure 5.6 Two forms of Petri net selection.

calculation, and leave the results in places p3 and p4. The right net uses an “inhibitor arc” that is denoted by a little circle at the end rather than an arrowhead. Inhibitor arcs contribute to transition enabling in a negative way: if the place is not marked, the inhibitor arc helps enable the transition to which it is connected. So if p1 refers to some proposition p, marking place p1 is interpreted as the proposition p being true, and no marking refers to p being false. Which form of selection is better is really a personal and stylistic choice. I prefer the simpler alternative (as in the left part of Figure 5.6).

## 5.2.2 Enable, Disable, and Activate

### Definition

- Enable: When activity A enables activity B, activity B may execute, but not necessarily immediately.
- Disable: When activity A disables activity B, activity B may not execute. The termination is immediate, which makes disable look like an “untrigger” (defined soon).
- Activate: An enable/disable sequence performed by activity A for/on activity B. Presumably there is a time interval in which B does what it has been enabled to do, and is then disabled.

![](img/0096fa764a08ff27c5cf778d518ab893_111_0.png)

Figure 5.7 Petri nets for Enable, Disable, and Activate.

The task s1 in Figure 5.7 cannot fire unless it has been enabled by the enable task. Once s1 is enabled, it reenables itself every time it fires. The disable task is in Petri net conflict with s1 with respect to the enable place. If the disable transition fires, s1 is disabled.

## 5.2.3 Trigger

Definition: Trigger: When activity A triggers activity B, B immediately executes.

Task s1 in Figure 5.8 is partially enabled. When the trigger transition fires, the trigger place is marked, then s1 can fire. There is no convention regarding how long a transition "remains" triggered. The two-headed arrow in Figure 5.8 lets the transition s1 continue to fire until the other inputs are no longer available. If the connecting arrow were just the usual one, s1 could fire only once.

## 5.2.4 Suspend, Resume, and Pause

Definition:

- Suspend: When activity A suspends activity B, activity B no longer executes, but intermediate work is saved.
- Resume: When activity A resumes activity B, activity B (which has been suspended) starts with the partially completed work that was in progress when it was suspended.
- Pause: A suspend/resume sequence performed by activity A for/on activity B. Presumably there is a time interval in which B does nothing.

![](img/0096fa764a08ff27c5cf778d518ab893_111_1.png)

Figure 5.8 Petri net for the ESML Trigger.

The intent of the ESMU Suspend and Resume prompts is that they interrupt an executing task, and then restart it “where it left off.” Task s1 is subdivided into three (an arbitrary choice) subtasks, as shown in Figure 5.9 to illustrate the “where it left off” part of the problem. Notice that the suspend transition has an interlock (see Figure 5.10) with the resume transition, so the suspend transition must fire first. The suspend transition is in Petri net conflict with some intermediate task. Firing the suspend transition disables the intermediate subtask (s1.2 here), and firing the resume transition reenables s1.2.

The ESMU Activate prompt is just an enable-disable sequence; as with Activate, the ESMU Pause prompt is just a suspend-resume sequence.

![](img/0096fa764a08ff27c5cf778d518ab893_112_0.png)

Figure 5.9 Petri net for the ESMU Suspend, Resume, and Pause.

![](img/0096fa764a08ff27c5cf778d518ab893_112_1.png)

Figure 5.10 Petri net conflict and Interlock.

## 5.2.5 Conflict and Priority

Petri net conflict exhibits an interesting form of interaction between two transitions. Transitions s1 and s2 are both enabled in the left side of Figure 5.10. Firing either transition disables the other. This is the classic form of Petri net conflict. More specifically, we say that transitions s1 and s2 are in conflict with respect to place p3. One way to break a conflict is to use an interlock place that forces transition s2 to wait until transition s1 has fired, as in the right side of Figure 5.10.

## 5.2.6 Mutual Exclusion

In Figure 5.11, the sequence <r1.1, r1.2, r1.3> and the sequence <r2.1, r2.2, r2.3> are mutually exclusive. As t1.1 and t2.1 are in Petri net conflict with the semaphore place (S), firing one disables the other, and the exclusion is continued until the end of the excluded region (at either r1.3 or r2.3). Notice that the semaphore can be understood as a “bidirectional interlock.”

## 5.2.7 Synchronization

Tasks 1, 2, and 3 are given a simultaneous start by the “start” task in Figure 5.12. To be truly parallel, the tasks would have to be in separate devices; this is not shown in the Petri net. This is sometimes described as a synchronized start.

![](img/0096fa764a08ff27c5cf778d518ab893_113_0.png)

Figure 5.11 Petri net for mutual exclusion.

![](img/0096fa764a08ff27c5cf778d518ab893_114_0.png)

Figure 5.12 Synchronized start and stop.

In the lower part of Figure 5.12, the “stop” task cannot execute until each of its prerequisite tasks (tasks 1, 2, and 3) is complete. The Two-Phase Commit protocol for updates in a distributed database is exactly represented by the synchronized starts and stops as shown in Figure 5.12.

## 5.2.8 Some Consequences of Marking and Enabling

Marking places in a Petri net is a graphical/numerical way to represent various possible execution sequences of an unmarked Petri net. In Figure 5.13, we revisit the producer portion of the producer–consumer problem in Figure 5.15.

As place p1 is marked (left net), transition t1 is enabled. If we fire t1, place p1 is no longer marked, but place p2 is marked (center net). Now transition t2 is enabled.

![](img/0096fa764a08ff27c5cf778d518ab893_114_1.png)

Figure 5.13 The Producer Petri net.

### Table 5.1 A Sample Execution Table of the Producer Petri Net

| Execution Step | Marking <p1,p2,p3> | Enabled Transitions | Fired Transition |
| :--- | :--- | :--- | :--- |
| m0 | <1, 0, 0> | t1 | t1 |
| m1 | <0, 1, 0> | t2 | t2 |
| m2 | <1, 0, 1> | t1 | t1 |
| m3 | <0, 1, 1> | t2 | t2 |
| m4 | <1, 0, 2> | t1 | t1 |
| m5 | <0, 1, 2> | t2 | t2 |

If we fire t2, place p2 is no longer marked, but places p1 and p3 are marked. We could continue firing t1 and t2, and after each cycle, p3 would have an additional marking token. Table 5.1 shows a few time steps of this.

First observation: Either t1 or t2 is always enabled, so we could execute this Petri net forever.

- Definition: A live Petri net is one in which some transition is always enabled.
- Definition: In a Petri net, deadlock occurs when no transition is enabled.
- Definition: A Petri net is conservative if the sum of all tokens in the net is constant.

Liveness depends on the initial marking. In our example, if the initial marking was just p3, no transition would be enabled. If we removed place p3 from the Petri net in Figure 5.13, there would always be exactly one token in the net.

## 5.2.9 Petri Nets and Finite State Machines

Finite state machines are a special case of Petri nets in which every Petri net transition has exactly one input place and exactly one output place (see Figure 5.14). To make a Petri net out of a finite state machine, consider the states to be places, and the transitions to be Petri net transitions. “Transitions” is an overloaded term: in a finite state machine they are caused by something, and can generate outputs. In the finite state machine notation, this is the “fraction” that annotates a state transition. In a Petri net, the states of a finite state machine become Petri net places, and the events and actions on finite state machine transitions become Petri net transitions, with the special property that the Petri net transitions have exactly one input place and one output place. States s1, s2, s3, and s4 from the finite state machine are mapped to places s1, s2, s3, and s4 in the Petri net. We can add places in the Petri net that serve as memory, in this case, the places labeled “from s2” and “from s3.” The transitions from place s4 to places s5 and s6 now use the memory, so everything is correct.
