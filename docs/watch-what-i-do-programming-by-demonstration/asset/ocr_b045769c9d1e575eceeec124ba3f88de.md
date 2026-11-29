![](bbox=[0.04, 0.11, 0.64, 0.32])

Figure 3. The dialog between an AIDE-based application and the AideEvent manager in macro execution mode.

The AideEvent Manager also supplies a VCR-like interface (see the figure at the beginning of the chapter) in order to browse the user's trace and to undo/redo commands across applications.

# The generalization process

When generalizing a trace to create a macro, the AideEvent Manager first tries to find loops by coalescing enriched high-level events. Two events can be coalesced if they have the same name (i.e. they represent the same command) and the same sender, and if this does not create a branch exiting a loop. The second step consists of generalizing arguments — i.e. finding variables and constants. To do so, the system tries to infer various sequences, based on previous arguments' values. The sequences that are recognized include numeric sequences (constant, linear, increasing, decreasing), string sequences (common substrings, days, months), point sequences (consisting of two numeric sequences), and class sequences. The set of sequences can be easily extended to accommodate other objects.

Much of the inference engine power resides in the way sequences are handled, which is inspired by Eager [Cypher 91a] and by Michalski's descriptors (Michalski 83). A sequence is created by giving its two first values, then adding other values. For example, in the case of a _linear descriptor_, giving 4 and 9 as first and second values would create the linear sequence 4 to 9 by 5. Adding 14 as a third value would update this sequence to 4 to 14 by 5. Now if 15 was the fourth value, the sequence would become an increasing sequence from 4 to 15. For class sequences, the class attribute is a _structured descriptor_ and the rule used is the _climbing generalization tree_ rule. Moreover, sequences can be matched with other sequences, allowing generalization between two generalized