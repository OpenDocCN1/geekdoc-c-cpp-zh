# ## Memory Errors analysis options

+   - Detect memory leaks — Detect problems where a block of memory is allocated but never released. Extremely low cost, especially if used only with "Remove duplicates" selected.
+   - Detect resource leaks — Detect problems where a kernel object handle is created but never closed, or where a GDI object is created but never deleted. Useful when analyzing Windows GUI applications. Low cost.
+   - Detect invalid/uninitialized accesses — Detect problems where a read or a write instruction references memory that is logically or physically invalid, or a read instruction accesses an uninitialized memory location. Medium cost.
+   - Analyze stack access — Analyze invalid and uninitialized accesses to thread stacks. High cost.
+   - Enable enhanced dangling pointer check — Detect if an application is trying to access memory after it was logically freed. Medium to high cost.
+   - Byte limit before reallocation — Set the amount of memory Inspector XE defers returning to the pool of available memory.
+   - Enable guard zones — Show offset information if Inspector XE detects memory use beyond the end of an allocated block. Useful when an application exhibits unexpected behavior or when you need more context about heap allocations to interpret invalid memory access problems. Low cost.
+   - Stack frame depth — A high setting is useful when analyzing highly object-oriented applications. A higher number does not significantly cost.
+   - Remove duplicates — When deselected, reports all instances of detected errors on the timeline. Low cost.

# ## Threading Errors analysis options

+   - Detect lock hierarchy violations and deadlocks — Useful when an application has complicated synchronization and it is hard to verify correctness, or when you suspect deadlock problems that are not yet evident. Low cost unless an application has a significant number of locks.
+   - Terminate on deadlock — Stop analysis and application execution if Inspector XE detects a deadlock. Low cost.
+   - Cross-thread stack access detection — Set alert mechanism for when a thread accesses stack memory of another thread. Low cost.
+   - Stack frame depth — A high setting is useful when analyzing highly object-oriented applications. The higher the number, the higher the cost.
+   - Detect data races — Detect problems where multiple threads access the same memory location without proper synchronization and at least one access is a write. High cost.
+   - Memory access byte granularity — Set the byte size of the smallest memory block on which Inspector XE should detect data races.