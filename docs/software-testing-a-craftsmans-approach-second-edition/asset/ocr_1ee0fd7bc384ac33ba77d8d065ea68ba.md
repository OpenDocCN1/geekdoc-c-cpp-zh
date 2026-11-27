# ## 15.2.2 Static Interactions in Multiple Processors

The location of data helps resolve the contraries in the telephone system examples. We would expect that the data for call waiting and data line conditioning are located in the same processor because both refer to the same subscriber line. Thus, the software that controls calls for that line could check for contrary line data. This is an unreasonable expectation for the calling party identification problem, however. Suppose the calling party is a line in an office remote from the office that serves the line with calling party identification. Because these data are in separate locations (processors), neither knows about the other; so their contrary nature can only be detected when they are connected by a thread. To be very precise, we can say that the contrary relationship exists as a static interaction across multiple processors, and it becomes a failure when executing threads in the two telephone offices (processors) interact.

Call forwarding provides a better example of a static, distributed interaction. Suppose we have three telephone subscribers in separate cities:

+   - Subscriber A is in Grand Rapids, Michigan.
+   - Subscriber B is in Phoenix, Arizona.
+   - Subscriber C is in Baltimore, Maryland.

We further suppose that each subscriber has call forwarding service, and that calls are forwarded as follows: calls to A are forwarded to B, calls to B are forwarded to C, and calls to C are forwarded to A.

This call forwarding data is contrary — they cannot all be true. Call forwarding data is local to the telephone office that provides the service; it is set by a thread when a subscriber defines a new forwarding destination. This means that none of the offices knows of call forwarding data in the other offices; we have distributed contraries. This is a fault, but it does not become a failure until someone (other than A, B, or C) places a call to any phone in this call forwarding loop. Such a call, say to subscriber B, generates a call forwarding thread in B's local telephone office, which results in a call to C's directory number. This generates another thread in C's telephone office, and so on. For now, please note that the existence of the connecting threads moves us out of the static quadrants and into dynamic interactions. The potential failure still exists; it is just in a different part of our taxonomy.

The bottom line is that static interactions are essentially the same, whether they are centralized into a single processor or distributed among multiple processors. (They are harder to detect when they are distributed, however.) Another common form of static interactions occurs with weak relationships and functional dependencies in a database (centralized or distributed). Both of these interactions are forms of subalternation.

# ## 15.2.3 Dynamic Interactions in a Single Processor

Moving to the dynamic quadrants means we consider the implications of time for interactions. Among other things, this means we must expand from the data-only interactions to interactions among data, events, and threads. We also must shift from the strictly declarative relationships in the square of opposition to a more imperative view. The notion of n-connectedness in a directed graph (see Chapter