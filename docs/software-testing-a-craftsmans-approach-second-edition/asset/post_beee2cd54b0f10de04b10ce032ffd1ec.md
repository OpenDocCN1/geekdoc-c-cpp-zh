
### Table 15.5 Marking for Sample Scenario

| m | d1 | d2 | d3 | d4 | d5 | d6 | d7 | p1 | p2 | p3 | p4 | p5 | p6 | p7 | p8 | p9 | p10 | Description |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | | | | | | | | | | | | | | | | | Off 1 |
| 1 | 1 | | | | 1 | | | 1 | | | | | | | | | | Lever up, s1 enabled |
| 2 | 1 | | | | 1 | | | | | | | | | | | | | s1 fired, s11 enabled |
| 3 | 1 | | | | 1 | | | | | | | | | | | | | s11 fired, s1 enabled |
| 4 | 1 | | | | 1 | | | 1 | | | | | | | | | | Lever up, s2 and s11 enabled |
| 5 | | | 1 | | 1 | | | | | | | | | | | | | s2 fired |
| 6 | | | 1 | | 1 | | | | | 1 | | | | | | | | Dial up, s7 enabled |
| 7 | | | 1 | | 1 | | | | | 1 | | | | | | | | s7 fired |
| 8 | | | 1 | | 1 | | | | 1 | | | | | | | | | Lever down, s5 enabled |
| 9 | 1 | | | | 1 | | | | 1 | | | | | | | | | s5 fired, s12 enabled |
| 10 | 1 | | | | 1 | | | | 1 | | | | | | | | | s12 fired |
| 11 | 1 | | | | 1 | | | | 1 | | 1 | | | | | | | Lever down, s6 enabled |
| 12 | 1 | | | | 1 | | | | | | 1 | | | | | | | s6 fired |

fires, it marks its input places (d2 and d5) and executes p6 (six strokes per minute). Because no other transition is enabled, we can picture s11 as continuously firing until something else (an event) happens. This is a strange form of event quiescence, but it is clearly a steady state of the system. The other form is shown at marking step m5, where transition s2 has fired, resulting in port output p9 (30 strokes per minute). Here, we picture p9 as having a duration that lasts as long as d3 is marked. While p9 is operating, the user can cause dial port events (steps 6 and 7) with no effect on the wiper strokes. The possible markings, then, give us additional insight into the complexity of these interactions.

The role of time adds the last increment of complexity. Consider the time interval between port input events and what we might call the reaction time of the system. The highest wiper speed is 60 strokes per minute, and a driver can easily move the lever from the OFF position to the H1 position in less than one second. What happened to the intervening port events (p9 and one of p6, p7, and p8)? The model is incomplete on this detail. Markings let us deal with simultaneity: if two events (or transitions) occur at exactly the same point in time, we can easily show this by marking their corresponding positions in the marking vector. We can also amend the firing rules to allow simultaneous transition firings as long as the transitions are in different processors. We can represent all of this with diagrams similar to the timing diagrams used to describe electronic circuits. (They are also similar to music notation, in which each voice has its own clef. Music also has a notion of time steps, the measures of equal time duration.) Tables 15.6 and 15.7 show two possible ways to present the concurrent behavior of the marking in Table 15.5.

## 15.3 Interaction, Composition, and Determinism

The question of nondeterminism looms as a backdrop to deep questions in science and philosophy. Einstein did not believe in nondeterminism; he once commented that he doubted that God would play dice with the universe. Nondeterminism generally refers to consequences of random events, asking, in effect, if there are truly random events (inputs), can we ever predict their consequences? The logical extreme of this debate ends in the philosophical/theological question of free will versus predestination. Fortunately for testers, the software version of nondeterminism is less severe. You might want to consider this section to be a technical editorial. It is based on my experience and analysis using the EDPN framework. I find it yields reasonable answers to the problem of nondeterminism; you may too.

Let us start with a working definition of determinism; here are two possibilities:

- A system is deterministic if, given its inputs, we can always predict its outputs.
- A system is deterministic if it always produces the same outputs for a given set of inputs.

The second view (repeatable outputs) is less stringent than the first (predictable outputs), therefore, we will use it as our working definition. Then a nondeterministic system is one in which there is at least one set of inputs that results in two distinct sets of outputs. It is easy to devise a nondeterministic finite state machine; Figure 15.12 is one example.

### Table 15.6 Concurrent Behavior of the Sample Scenario

| Time | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Lever | | | | | | | | | | | | | |
| d1 | | 1 | 1 | | | | | | | | | | |
| d2 | | | | 1 | 1 | | | | | | | | |
| d3 | | | | | | | 1 | 1 | 1 | 1 | 1 | | 1 |
| d4 | | | | | | | | | | | | | |
| s1 | | | 1 | | | | | | | | | | |
| s2 | | | | | | | | | | | | | |
| s3 | | | | | | 1 | | | | | | | |
| s4 | | | | | | | | | | | | | |
| s5 | | | | | | | | | | | | | |
| s6 | | | | | | | | | | | | 1 | |
| p1 | | 1 | | | 1 | | | | | | | | |
| p2 | | | | | | | | | | | 1 | | |
| Dial | | | | | | | | | | | | | |
| d5 | | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | | | | |
| d6 | | | | | | | | | | 1 | 1 | 1 | 1 |
| d7 | | | | | | | | | | | | | |
| s7 | | | | | | | | | 1 | | | | |
| s8 | | | | | | | | | | | | | |
| s9 | | | | | | | | | | | | | |
| s10 | | | | | | | | | | | | | |
| p3 | | | | | | | | 1 | | | | | |
| p4 | | | | | | | | | | | | | |
| Wiper | | | | | | | | | | | | | |
| s11 | | | | | | | | | | | | | |
| s12 | | | | | | | | | | | | | |
| s13 | | | | | | | | | | | | | |
| p5 | | | | | | | | | | | | | |
| p6 | | | | 1 | 1 | 1 | | | | | | | |
| p7 | | | | | | | | | | | | | 1 |
| p8 | | | | | | | | | | | | | |
| p9 | | | | | | | 1 | 1 | 1 | 1 | 1 | 1 | |
| p10 | | | | | | | | | | | | | |

When the machine in Figure 15.12 is in state d1, if event e1 occurs, a transition takes place either to state d2 or to d3.

If it is so easy to create a nondeterministic finite state machine, why all the fuss about determinism in the first place? Recall that in Chapter 12 we took great pains to separate the reality of a system from models of the system's behavior. Finite state machines are models of reality; they only approximate the behavior of a real system. This is why it is so important to choose an appropriate model — we would like to use the best approximation. Roughly speaking, decision tables are the model of choice for static interactions, finite state machines suffice

| Time | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Lever Data | d1 | d1 | | d2 | d2 | | d3 | d3 | d3 | d3 | d3 | | d2 |
| Trans | | | s1 | | | s2 | | | | | | s5 |
| Input | | p1 | | | p1 | | | | | | p2 |
| Output | | | | | | | p9 | p9 | p9 | p9 | p9 | p9 |
| Dial Data | d5 | d5 | d5 | d5 | d5 | d5 | d5 | d5 | d5 | d6 | d6 | d6 | d6 |
| Trans | | | | | | | | | s7 | | | |
| Input | | | | | | | | p3 | | | | |
| Output | | | | | | | | | | | | |
| Wiper Data | | | | | | | | | | | | | |
| Wiper Trans | | | | | | | | | | | | | |
| Wiper Input | | | | | | | | | | | | | |
| Wiper Output | | | | p6 | p6 | p6 | | | | | | p7 |

![](img/7c7320dd48da670d4f4cad64e5051f36_303_0.png)

### Figure 15.12 A nondeterministic finite state machine.

for dynamic interactions in a single processor, and some form of Petri nets is needed for dynamic interactions in multiple processors. Before going on, we should indicate instances of nondeterminism in the other two models. A multiple-hit decision table is one in which the inputs (variables in the condition subset) are such that more than one rule is selected. In Petri nets, nondeterminism occurs when more than one transition is enabled. The choice of which rule executes or which transition fires is made by an external agent. (Notice that the choice is actually an input.)

Our question of nondeterminism reduces to threads in an EDPN; and this is where interactions, composition, and determinism come together. To ground our discussion in something real, consider the SATM threads we used earlier:

- T1: withdraw $40.00
- T2: withdraw $60.00
- T3: deposit $30.00

Threads T1, T2, and T3 interact via a data place for the account balance, and they may be executed in different processors. The initial balance is $50.00.

Begin with thread T1; if no other thread executes, it will execute correctly, leaving a balance of $10.00. Suppose we began with thread T2; we should really
