differences. In this case, the cost of **thread** creation in the immature implementation of **async()** dominates the effects of concurrency. If I needed significant parallel speedup right now, I would implement my own variant of **async()** based on a pre-created set of **threads** and a work queue, along the lines of a **Sync_queue** (§42.3.4) of **packaged_tasks** (§42.4.3). Note that such a significant optimization can be done without changing my task-based parallel **find()** program. From the application's point of view, replacing the standard-library **async()**) with an optimized version is an implementation detail.

# 42.5 Advice

ptg10564057

+   [1] A **thread** is a type-safe interface to a system thread; §42.2.
+   [2] Do not destroy a running **thread**; §42.2.2.
+   [3] Use **join()** to wait for a **thread** to complete; §42.2.4.
+   [4] Consider using a **guarded_thread** to provide RAII for **threads**; §42.2.4.
+   [5] Do not **detach()** a **thread** unless you absolutely have to; §42.2.4.
+   [6] Use **lock_guard** or **unique_lock** to manage mutexes; §42.3.1.4.
+   [7] Use **lock()** to acquire multiple locks; §42.3.2.
+   [8] Use **condition_variables** to manage communication among **threads**; §42.3.4.
+   [9] Think in terms of tasks that can be executed concurrently, rather than directly in terms of **threads**; §42.4.