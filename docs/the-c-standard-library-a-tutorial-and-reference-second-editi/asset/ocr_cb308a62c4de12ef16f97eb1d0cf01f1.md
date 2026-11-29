| Operation | Effect |
| :--- | :--- |
| `thread t` | Default constructor; creates a `nonjoinable` thread object |
| `thread t(f,...)` | Creates a thread object, representing `f` started as thread (with additional args), or throws `std::system_error` |
| `thread t(rv)` | Move constructor; creates a new thread object, which gets the state of `rv`, and makes `rv nonjoinable` |
| `t.~thread()` | Destroys *this; calls `std::terminate()` if the object is `joinable` |
| `t = rv` | Move assignment; move assigns the state of `rv` to `t` or calls `std::terminate()` if `t` is `joinable` |
| `t.joinable()` | Yields true if `t` has an associated thread (is `joinable`) |
| `t.join()` | Waits for the associated thread to finish (throws `std::system_error` if the thread is not `joinable`) and makes the object `nonjoinable` |
| `t.detach()` | Releases the association of `t` to its thread while the thread continues (throws `std::system_error` if the thread is not `joinable`) and makes the object `nonjoinable` |
| `t.get_id()` | Returns a unique `std::thread::id` if `joinable` or `std::thread::id()` if not |
| `t.native_handle()` | Returns a platform specific type `native_handle_type` for nonportable extensions |

# Table 18.4. Operations of Objects of Class thread

for thread IDs are to compare them or to write them to an output stream. In addition, a hash function is provided to manage thread IDs in unordered containers (see Section 7.9, page 356). A thread ID of a terminated thread might be reused again. Don't make any other assumptions about thread IDs other than that, especially regarding their values. See Section 18.2.1, page 968, for details.

Note that detached threads should not access objects whose lifetimes have ended. This implies the problem that when ending the program, you have to ensure that detached threads don't access global/static objects (see Section 18.2.1, page 967).

In addition, class std::thread provides a static member function to query a hint for the possible number of parallel threads:

```
unsigned int std::thread::hardware_concurrency ()
```

+   - Returns the number of possible threads.
+   - This value is just a hint and does not guarantee to be exact.
+   - Returns 0 if the number is not computable or well defined.