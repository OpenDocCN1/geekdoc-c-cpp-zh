The alternative is to have inconsistent copies, but construct the program logic so that such differences can be tolerated without influencing the correctness of the program. This is where “memory ordering” comes into play. We can specify alternative ways of handling change propagation to other threads, based on the operation performed on an atomic variable. This way a programmer can fine-tune what kind of mechanism is sufficient while incurring the minimum amount of overhead.

The C++11 standard established the following memory orderings:

+   - memory_order_relaxed: there are no synchronization or ordering constraints imposed on other threads’ reads or writes.

+   - memory_order_acquire: used in a load operation, to make sure that all writes in other threads to the concerned atomic variable are visible in the current thread.

+   - memory_order_consume: this is identical in functionality to memory_order_acquire, but it may be more efficient in certain hardware platforms. The gain in performance is achieved by having data dependencies that ensure change propagation from other threads, instead of requiring a memory fence operation to ensure all changes become available.

+   - memory_order_release: used in a store operation to ensure that the changes from the current thread become visible in other threads that acquire/read the same atomic variable.

+   - memory_order_acq_rel: used in read-modify-write operation (e.g., compare_exchange_), where both an acquire operation is performed for the read part and a release operation is performed for the write part. Hence changes from other threads become visible before the read, and the change from the current thread becomes visible to other threads after the write.

+   - memory_order_seq_cst: short for “sequentially consistent,” i.e., a load operation performs an acquire and a write operation performs a release. This is the most strict ordering, and it is the default one in order to ensure program correctness.

These settings can be used to establish three different modes of operation:

+   1. Relaxed: using the memory_order_relaxed setting, the changes are not forcefully propagated to the other cores, allowing each thread to see different values and value sequences of a variable. This is akin to maintaining a linear list of values for each variable/memory location. Each thread can “see/read” from the list when trying to read the variable, either the last value was wrote (existing in its cache) or any of the values that were subsequently written to that variable by other threads (signifying that change in the value reached its CPU cache).

+   2. Acquire-release: by using memory_order_acquire and memory_order_release, changes are propagated between pairs of threads. The thread that does the writing needs to use memory_order_release, and the thread that does the reading needs to use memory_order_acquire. memory_order_acq_rel and memory_order_consume belong to this mode as well, utilized by methods other than store and load.

+   3. Sequentially consistent: using memory_order_seq_cst all threads see the same values of a variable by forcing change propagation. This is the default operation,