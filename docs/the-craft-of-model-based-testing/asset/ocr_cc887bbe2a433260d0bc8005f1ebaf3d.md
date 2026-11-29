# ## 5.2.5 Conflict and Priority

Petri net conflict exhibits an interesting form of interaction between two transitions. Transitions s1 and s2 are both enabled in the left side of Figure 5.10. Firing either transition disables the other. This is the classic form of Petri net conflict. More specifically, we say that transitions s1 and s2 are in conflict with respect to place p3. One way to break a conflict is to use an interlock place that forces transition s2 to wait until transition s1 has fired, as in the right side of Figure 5.10.

# ## 5.2.6 Mutual Exclusion

In Figure 5.11, the sequence <r1.1, r1.2, r1.3> and the sequence <r2.1, r2.2, r2.3> are mutually exclusive. As t1.1 and t2.1 are in Petri net conflict with the semaphore place (S), firing one disables the other, and the exclusion is continued until the end of the excluded region (at either r1.3 or r2.3). Notice that the semaphore can be understood as a “bidirectional interlock.”

# ## 5.2.7 Synchronization

Tasks 1, 2, and 3 are given a simultaneous start by the “start” task in Figure 5.12. To be truly parallel, the tasks would have to be in separate devices; this is not shown in the Petri net. This is sometimes described as a synchronized start.

![](bbox=[0.2, 0.6, 0.8, 0.88])

Figure 5.11 Petri net for mutual exclusion.