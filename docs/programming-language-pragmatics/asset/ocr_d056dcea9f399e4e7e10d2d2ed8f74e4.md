**13.7** We noted in Section 13.3.2 that several processors, including the ARM, MIPS, and Power, provide an alternative to `compare_and_swap` (CAS) known as `load_linked`/`store_conditional` (`LL`/`SC`). A `Load_linked` instruction loads a memory location into a register and stores certain bookkeeping information into hidden processor registers. A `Store_conditional` instruction stores the register back into the memory location, but only if the location has not been modified by any other processor since the `load_linked` was executed. Like `compare_and_swap`, `store_conditional` returns an indication of whether it succeeded or not.

(a) Rewrite the code sequence of Example 13.29 using `LL`/`SC`.
(b) On most machines, an `SC` instruction can fail for any of several "spurious" reasons, including a page fault, a cache miss, or the occurrence of an interrupt in the time since the matching `LL`. What steps must a programmer take to make sure that algorithms work correctly in the face of such failures?
(c) Discuss the relative advantages of `LL`/`SC` and `CAS`. Consider how they might be implemented on a cache-coherent multiprocessor. Are there situations in which one would work but the other would not? (Hints: Consider algorithms in which a thread may need to touch more than one memory location. Also consider algorithms in which the contents of a memory location might be changed and then restored, as in the previous exercise.)

**13.8** Starting with the `test-and-test_and_set` lock of Figure 13.8, implement busy-wait code that will allow readers to access a data structure concurrently. Writers will still need to lock out both readers and other writers. You may use any reasonable atomic instruction(s) (e.g., `LL`/`SC`). Consider the issue of fairness. In particular, if there are always readers interested in accessing the data structure, your algorithm should ensure that writers are not locked out forever.

**13.9** Assuming the Java memory model,

(a) Explain why it is not sufficient in Figure 13.11 to label X and Y as `volatile`.
(b) Explain why it _is_ sufficient, in that same figure, to enclose C's reads (and similarly those of D) in a synchronized block for some common shared object O.
(c) Explain why it is sufficient, in Example 13.31, to label both `inspected` and `X` as `volatile`, but not to label only one.

(Hint: You may find it useful to consult Doug Lea's Java Memory Model "Cookbook for Compiler Writers," at gee.cs.oswego.edu/dl/jmm/cookbook.html.)

**13.10** Implement the nonblocking queue of Example 13.30 on an x86. (Complete pseudocode can be found in the paper by Michael and Scott [MS98].)