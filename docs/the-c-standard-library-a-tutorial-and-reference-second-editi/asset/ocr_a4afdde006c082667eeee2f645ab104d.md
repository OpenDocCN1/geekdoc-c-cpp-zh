| Operation | Effect |
| :--- | :--- |
| `packaged_task pt` | Default constructor; creates a packaged task with no `shared state` and no stored task |
| `packaged_task pt(f)` | Creates an object for the task `f` |
| `packaged_task pt(alloc, f)` | Creates an object for the task `f` using allocator `alloc` |
| `packaged_task pt(rv)` | Move constructor; moves the packaged task `rv` (task and state) to `pt` (`rv` has no `shared state` afterward) |
| `pt.packaged_task()` | Destroys `*this` (might make `shared state` ready) |
| `pt = rv` | Move assignment; move assigns the packaged task `rv` (task and state) to `pt` (`rv` has no `shared state` afterward) |
| `swap(pt1, pt2)` | Swaps packaged tasks |
| `pt1.swap(pt2)` | Swaps packaged tasks |
| `pt.valid()` | Yields true if `pt` has a `shared state` |
| `pt.get_future()` | Yields a future object to retrieve the `shared state` (outcome of the task) |
| `pt(args)` | Calls the task (with optional arguments) and makes the `shared state` ready |
| `pt.make_ready_at_thread_exit(args)` | Calls the task (with optional arguments) and at thread exit makes the `shared state` ready |
| `pt.reset()` | Creates a new `shared state` for `pt` (might make the old `shared state` ready) |

Table 18.3. Operations of Class `packaged_task<>`

# 18.3.6 Class std::thread in Detail

An object of class std::thread, introduced in Section 18.2.1, page 964, is provided to start and represent a thread. These objects are intended to map one-to-one with threads provided by the operating system. Table 18.4 lists the operations available for class thread.

The association between a thread object and a thread starts by initializing or move copy/assigning a callable object (see Section 4.4, page 54) to it with optional additional arguments. The association ends either with join() (waiting for the outcome of the thread) or with detach() (explicitly losing the association to the thread). One or the other must be called before the lifetime of a thread object ends or a new thread gets move assigned. Otherwise, the program aborts with std::terminate() (see Section 5.8.2, page 162).

If the thread object has an associated thread, it is said to be joinable. In that case, joinable() yields true, and get_id() yields an thread ID that differs from std::thread::id().

Thread IDs have their own type std::thread::id. Its default constructor yields a unique ID representing "no thread." thread::get_id() yields this value if no thread is associated or another unique ID if the thread object is associated with a thread (is joinable). The only supported operations