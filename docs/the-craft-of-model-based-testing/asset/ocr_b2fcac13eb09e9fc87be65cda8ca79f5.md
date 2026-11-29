two output events. We can assume that train arrivals and departures are sensed in a timely way so no safety issues need to be considered. Here we take a closer look at the Railroad Crossing Gate Controller. The port input and port output events from the decision table formulation in Chapter 3 are

| Port Input Events | Port Output Events | Data |
| :--- | :--- | :--- |
| p1. train arrival | p3. lower crossing gate | d1. the number of trains in the crossing |
| p2. train departure | p4. raise crossing gate | |

As a finite state machine, we use states to act as the memory of how many trains are in the crossing. The four states replace the data condition of the decision table formulation (see Figure 4.11).

Refer to Figure 4.7 for the finite state machine of the Railroad Crossing Gate Controller. The states act as memory, and they align exactly with the MEDT (Mixed Entry Decision Table) formulation (Table 3.10) in Chapter 3. As a decision table, we used impossible rules to refer to proscribed possibilities, for example, how could a train depart when there are no trains in the intersection? In Chapter 3, there are 16 rules in the Mixed Entry Decision Table for the Railroad Crossing Gate Controller. Four of these are noted as impossible: Rules 1 and 3 refer to a train departure from an empty intersection. Rules 13 and 14 refer to train arrivals at an already full intersection. (We would hope that this could not happen...) One could argue that Rule 13 should be a “do nothing” rule, not an impossible one, with the understanding that as one train departed, the arriving one took its place in the intersection. BUT this presumes an order on the conditions, which contradicts the declarative nature of decision tables. Rules 5 and 9 also refer to “simultaneous” train arrivals and departures, but they occur when there is at least one unoccupied track. In a sense, they “cancel each other out” because the net effect is that the train count (State) is unchanged.

The finite state machine in Figure 4.11 removes these awkward possibilities by only showing prescribed behaviors. Table 4.8 maps the rules from the Mixed Entry Decision Table for the Railroad Crossing Gate Controller to both state sequences and event sequences in the Railroad Crossing Gate Controller finite state machine.

![](bbox=[0.115, 0.775, 0.885, 0.895])

# Figure 4.11 Finite State Machine for the Railroad Crossing Gate Controller.