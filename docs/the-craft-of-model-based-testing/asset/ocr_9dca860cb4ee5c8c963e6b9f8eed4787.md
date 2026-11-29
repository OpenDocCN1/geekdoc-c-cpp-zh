resolves the scale-up problem but the resolution is at the expense of visual clarity. Closely related to this, most users find that they use a key (or legend) to give short names to Petri net places and transitions, thereby improving communication.

Also, they do not deal with selection in a convenient way: outcomes of a decision must be input places to two transitions that are in conflict. Another disadvantage (resolved by Event Driven Petri Nets) is that they do not represent event-driven systems well. In an execution table, or with an engine, there is no way to mark a place that corresponds to an input event. Also, once places that correspond to output events are marked, they remain marked. Finally, Petri nets are dismal at describing mathematical calculations. Technically, Event-Driven Petri nets do not represent concurrency—only one transition can be fired at a time. As with ordinary Petri nets, this can be circumvented by assigning subnets to separate devices. This deficiency will be elegantly resolved with Statecharts.

This chapter concludes with the continuing comparison of behavioral issues modeled by EDPNs (Table 6.14).

| Behavioral Issue | Represented in EDPNs? |
| :--- | :--- |
| Sequence | Yes |
| Selection | Yes, but awkward |
| Repetition | Yes |
| Enable | Yes |
| Disable | Yes |
| Trigger | Yes |
| Activate | Yes |
| Suspend | Yes |
| Resume | Yes |
| Pause | Yes |
| Priority | Yes |
| Mutual exclusion | Yes |
| Concurrent execution | No |
| Deadlock | Yes |
| Context-sensitive input events | Yes |
| Multiple-context output events | Yes |
| Asynchronous events | Yes |
| Event quiescence | Yes |