Definition: A discrete event, either input or output, is one that has a very short, possibly instantaneous, duration.

Definition: A continuous event, either input or output, is one that has a measurable duration.

In the Garage Door Controller, the input events are all discrete, and the output events (motor) are all continuous and mutually exclusive.

How long does a continuous output event remain marked? This is very dependent on the application, but there are two clear cases:

+   1. When a continuous output event occurs as a result of a transition firing that leaves the net in a state of event quiescence.

+   2. When continuous output events are mutually exclusive.

In the event quiescence case (case 1), we can think of the duration of the continuous event as the duration of the event quiescent interval. When output events are mutually exclusive, the duration reduces to the next time a transition causes a different member of the mutually exclusive set of events.

When we make EDPN markings, we will put the input event places first, followed by the data places and then the output event places. An EDPN may have any number of marking sequences; each corresponds to an execution of the net. Table 6.1 shows a sample marking sequence of the EDPN in Figure 6.2.

The rules for transition enabling and firing in an EDPN are exact analogs of those for traditional Petri nets; a transition is enabled if there is at least one token in each input place, and when an enabled transition fires, one token is removed from each of its input places, and one token is placed in each of its output places. The “Time Step” column in Table 6.1 needs some explanation. Recall our refined definition of states in a finite state machine: an interval of time in which a certain proposition is true. The same definition applies to data places in an EDPN when they refer to states or conditions.

Definition: A transition in an Event Driven Petri Net is enabled if there is at least one token in each of its inputs (places or events).

Definition: When an enabled Event Driven Petri Net transition fires, one token is removed from each of its inputs, and one token is added to each of its outputs.

One important difference between EDPNs and traditional Petri nets is that event quiescence can be broken by creating a token in a port input event place. In traditional Petri nets, when no transition is enabled, we say that the net is deadlocked. In EDPNs, when no transition is enabled, the net may be at a point of event quiescence. (Of course, if no event occurs, this is the same as deadlock.) Event quiescence occurs five times in the thread in Table 6.1: at steps m0, m2, m4, m6, and m8.