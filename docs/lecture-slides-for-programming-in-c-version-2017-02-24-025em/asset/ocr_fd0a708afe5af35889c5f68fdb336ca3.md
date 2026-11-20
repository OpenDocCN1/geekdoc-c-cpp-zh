+   - All writes to a particular atomic object M (over its lifetime) occur in some particular total order, called its modification order.
+   - Each atomic object has its own well-defined modification order.
+   - For a particular atomic object M, all threads in a program are guaranteed to see M change in a manner consistent with its modification order.
+   - Essentially, this guarantee ensures that, once a given thread has seen a particular value of an atomic object, a subsequent read by that thread cannot retrieve an earlier value of the object.
+   - If such a guarantee were not made, the memory model would be so weak as to be impractical to use.
+   - Modification order is primarily a conceptual tool that is useful for describing memory-model behavior.
+   - In practice, a thread is unlikely to actually observe every change in the modification order of an object.