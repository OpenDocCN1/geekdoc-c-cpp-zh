Ensure that no system thread is represented by t;

throw system_error if t.id!=id{}

x=t.get_id()

x is the id of t; noexcept

x=t.native_handle() x is the native handle for t (of native_handle_type)

n=hardware_concurrency() n is the number of hardware processing units (0 means “don’t know”); noexcept

swap(t,t2) t.swap(t2); noexcept

A thread represents a system resource, a system thread, possibly even with dedicated hardware:

# Section 42.2

# Threads

1211

# thread

system thread

Consequently, a thread can be moved but not copied.

After being the source of a move, a thread no longer represents a thread of computation. In particular, it cannot be join(ed).

The thread::hardware_concurrency() operation reports the number of tasks that can simultaneously proceed with hardware support. The exact meaning of that is architecture-dependent, but it is usually less than the number of threads offered by the operating system (e.g., through time multi-plexing or time slicing) and sometimes higher than the number of processors or “cores.” For example, my little two-core laptop reports four hardware threads (it is using what is sometimes called hyper-threading).