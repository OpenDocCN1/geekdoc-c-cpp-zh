# # Relaxed Model

+   - For the relaxed model, all memory operations use the relaxed order (`std::memory_order_relaxed`).

+   - Like in the acquire-release model, *no total order* exists on updates to *all* atomic objects (collectively).

+   - Operations on the same variable *within a single thread* satisfy a happens-before relationship (i.e., within a single thread, accesses to a single atomic variable must follow program order).

+   - Unlike in the acquire-release model, *no inter-thread synchronization* relationship is established.

+   - No requirement exists on the ordering relative to other threads.

+   - The relaxed order is sometime suitable for updating counters (e.g., blind event counters).

+   - Except in very trivial cases, it can be *extremely difficult to reason* about the meaning and/or correctness of code that uses relaxed order.