# Release Semantics for Memory Operations

+   - Release semantics is a property that can only apply to operations that *write to memory* (i.e., read-modify-write operations or plain writes).
+   - A write operation that has release semantics is called a *write release*.
+   - A write release operation W cannot be reordered with any read or write operation that *precedes* W in program order (i.e., memory operations cannot be moved from before W to after W).
+   - The term release semantics originates from mutexes.
+   - In the context of mutexes, the operations prior to a mutex release operation, which correspond to operations in a critical section, must not be moved after the mutex release operation, as operations after the mutex release operation are not protected by the mutex.

![](bbox=[0.15, 0.72, 0.95, 0.9])