Called without the predicate, both wait_for() and wait_until() return the following enumeration class (see Section 3.1.13, page 32) values:

+   - `std::cv_status::timeout` if the absolute timeout happened
+   - `std::cv_status::no_timeout` if a notification happened

Called with a predicate as third argument, wait_for() and wait_until() return the result of the predicate (whether the condition holds).

The global function notify_all_at_thread_exit(cv, l) is provided to call notify_all() when the calling thread exits. For this, it temporarily locks the corresponding lock l, which must use the same mutex all waiting threads use. To avoid deadlocks, the thread should be exited directly after calling notify_all_at_thread_exit(). Thus, this call is only to cleanup before notifying waiting threads, and this cleanup should never block.25

# Class condition_variable_any

Besides class std::condition_variable, the C++ standard library also provides a class std::condition_variable_any, which does not require using an object of class std::unique_lock as lock. As the C++ standard library notes: “If a lock type other than one of the standard mutex types or a unique_lock wrapper for a standard mutex type is used with condition_variable_any, the user must ensure that any necessary synchronization is in place with respect to the predicate associated with the condition_variable_any instance.” In fact, the object has to fulfill the so-called BasicLockable requirements, which require providing synchronized lock() and unlock() member functions.