+   - An atomic type provides guarantees regarding:
+     1. atomicity; and
+     2. ordering.

+   - An ordering guarantee specifies the manner in which memory operations can become visible to threads.

+   - Several memory ordering schemes are supported by atomic types.

+   - The default memory order is sequentially consistent (`std::memory_order_seq_cst`).

+   - Initially, only this default will be considered.