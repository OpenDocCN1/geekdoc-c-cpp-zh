**Locksets** — The set of locks (*lockset*) that is held by a task at an instant of execution is all the locks that have been acquired without yet being released. If two tasks reference the same object, the tasks can execute in parallel (any way from the tree), and one of the references is a write, then there *may* be a data-sharing error. If at the time of the two references the tasks hold a lock in common (`lockset(task1) & lockset(task2) := NULL`), then that lock will prevent them from executing the references at the same instant — thus, no error. However, if the intersection of the locksets is `NULL` (that is, the locks are disjoint), a data-sharing problem could occur in a parallel execution.

**Modeling** — As the serial program runs, for each load or store, the Correctness tool stores the following information into the model's database associated with the object's address:

+   - The object's address and size
+   - Whether it is a read or write
+   - The current task identity
+   - The task's lockset

The Correctness modeler then examines other references to this same object in the database, looking for other tasks that:

+   - Can execute at the same time as the current task.
+   - Has a disjoint lockset.
+   - Has at least one reference that is a write.

If these conditions hold, then this data-sharing *error observation* is passed to the Correctness Report. Actually, only a small number of entries need to be kept in the database for each object; data-sharing errors will still be found. In spite of this optimization, the sheer number of loads and stores to be processed can cause Correctness modeling to take up to 100 times longer than the original program.

**Correctness Report** — Correctness Report processing combines similar observations into single *problems* that are displayed. For example, there may be multiple observations with different object addresses and task instances, but the referencing instructions have the same line number. This is probably a case of a “parallel” loop iterating through a data structure — you want this reported by only a single problem to be fixed.

**References** — The first paper describes the Intel Thread Checker, a tool similar to Advisor’s Correctness analysis that models parallelism while executing a serial program. It uses the compiler to insert instrumentation code, whereas Correctness instruments the program as it runs. The second paper describes the use of locksets for finding race conditions.

+   - P. Petersen and S. Shah. OpenMP Support in the Intel Thread Checker. *Proceedings of WOMPAT 2003*, LCNS Springer Lecture Notes in Computer Science, 2716:1–12, 2003.
+   - S. Savage, M. Burrows, G. Nelson, P. Sobalvarro, and T. Anderson. Eraser: A Dynamic Race Detector for Multithreaded Programs. *ACM Transactions on Computer Systems (TOCS)*, 15(4): 391–411, November 1997.