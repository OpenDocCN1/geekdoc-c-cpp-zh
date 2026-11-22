
the handle set during this interval, it could demultiplex the event a second time, which is erroneous because the dispatch is already in progress. After the event is processed, the handle is reactivated in the handle set, which allows the leader thread to wait for an event to occur on it or any other activated handles in the set.

- In our OLTP example, a handle deactivation and reactivation protocol can be provided by extending the Reactor interface defined in implementation activity 2 of the Reactor pattern (179):

```cpp
class Reactor {
public:
  // Temporarily deactivate the <HANDLE>
  // from the internal handle set.
  void deactivate_handle (HANDLE, Event_Type);
  // Reactivate a previously deactivated
  // <Event_Handler> to the internal handle set.
  void reactivate_handle (HANDLE, Event_Type);
  ...
};
```

- 3 Implement the thread pool. To promote a follower thread to the leader role, as well as to determine which thread is the current leader, an implementation of the Leader/Followers pattern must manage a pool of threads. A straightforward way to implement this is to have all the follower threads in the set simply wait on a single synchronizer, such as a semaphore or condition variable. In this design, it does not matter which thread processes an event, as long as all threads in the pool that share the handle set are serialized.

- For example, the LF_Thread_Pool class shown below can be used for the back-end database servers in our OLTP example:

```cpp
class LF_Thread_Pool {
public:
  // Constructor.
  LF_Thread_Pool (Reactor *r) : reactor_ (r) { }
  // Threads call <-join> to wait on a handle set and
  // demultiplex events to their event handlers.
  void join (Time_Value *timeout = 0);
  // Promote a follower thread to become the
  // leader thread.
  void promote_new_leader ();
  // Support the <HANDLE> (de)activation protocol.
  void deactivate_handle (HANDLE, Event_Type et);
  void reactivate_handle (HANDLE, Event_Type et);
private:
  // Pointer to the event demultiplexer/dispatcher.
  Reactor *reactor_;
  // The thread id of the leader thread, which is
  // set to NO_CURRENT_LEADER if there is no leader.
  Thread_Id leader_thread_;
  // Follower threads wait on this condition
  // variable until they are promoted to leader.
  Thread_Condition followers_condition_;
  // Serialize access to our internal state.
  Thread_Mutex mutex_;
};
```

The constructor of LF_Thread_Pool caches the reactor passed to it. By default, this reactor implementation uses select(), which supports iterative handle sets. Therefore, LF_Thread_Pool is responsible for serializing multiple threads that take turns calling select() on the reactor's handle set.

Application threads invoke join() to wait on a handle set and demultiplex new events to their associated event handlers. As shown in implementation activity 4 (462), this method does not return to its caller until the application terminates or join() times out. The promote_new_leader() method promotes one of the follower threads in the set to become the new leader, as shown in implementation activity 5.2 (464).

The deactivate_handle() method and the reactivate_handle() method deactivate and reactivate handles within a reactor's handle set. The implementations of these methods simply forward to the same methods defined in the Reactor interface shown in implementation activity 2 (459).

Note that a single condition variable synchronizer followers_condition_ is shared by all threads in this thread pool. As shown in implementation activities 4 (462) and 5 (463), the implementation of LF_Thread_Pool uses the Monitor Object pattern [399].

## 4 Implement a protocol to allow threads to initially join (and later rejoin) the thread pool.

This protocol is used in the following two cases:

- After the initial creation of a pool of threads that retrieve and process events; and
- After a processing thread completes and is available to handle another event.

If no leader thread is available, a processing thread can become the leader immediately. If a leader thread is already available, a thread can become a follower by waiting on the thread pool's synchronizer.

Our back-end database servers can implement the following join() method of the LF_Thread_Pool to wait on a handle set and demultiplex new events to their associated event handlers:

```cpp
void LF_Thread_Pool::join (Time_Value *timeout) {
    // Use Scoped Locking idiom to acquire mutex
    // automatically in the constructor.
    Guard<Thread_Mutex> guard (mutex_);

    for (;;) {
        while (leader_thread_ == NO_CURRENT_LEADER)
            // Sleep and release <mutex> atomically.
            followers_condition_.wait (timeout);

        // Assume the leader role.
        leader_thread_ = Thread::self ();

        // Leave monitor temporarily to allow other
        // follower threads to join the pool.
        guard.release ();

        // After being the leader, the thread uses
        // the reactor to wait for an event.
        reactor_->handle_events ();

        // Reenter monitor to serialize the test
        // for <leader_thread_> in the while loop.
        guard.acquire ();
    }
}
```

Within the for loop, the calling thread alternates between its role as a leader, processing, and follower thread. In the first part of this loop, the thread waits until it can be a leader, at which point it uses the reactor to wait for an event on the shared handle set. When the reactor detects an event on a handle, it will demultiplex the event to its associated event handler and dispatch its handle_event() method to process a new leader and process the event. After the reactor demultiplexes one event, the thread re-assumes its follower role. These steps continue looping until the application terminates or a timeout occurs.

- 5 Implement the follower promotion protocol. Immediately after a leader thread detects an event, but before it demultiplexes the event to its event handler and processes the event, it must promote a follower thread to become the new leader. Two sub-activities can be used to implement this protocol:

- 5.1 Implement the handle set synchronization protocol. If the handle set is iterative and we blindly promote a new leader thread, it is possible that the new leader thread will attempt to handle the same event that was detected by the previous leader thread that is in the midst of processing the event. To avoid this race condition, we must remove the handle from consideration in the handle set before promoting a follower to new leader and dispatching the event to its concrete event handler. The handle must be reactivated in the handle set after the event has been dispatched and processed.

An application can implement concrete event handlers that subclass from the Event_Handler class defined in implementation activity 1.2 of the Reactor pattern (179). Likewise, the Follower/ Followers implementation can use the Decorator pattern [GoF95] to create an LF_Event_Handler class that decorates Event_Handler. This decorator promotes a new leader thread and activates/deactivates the handler in the reactor's handle set transparently to the concrete event handlers.

```cpp
class LF_Event_Handler : public Event_Handler {
public:
    LF_Event_Handler (Event_Handler *eh,
                        LF_Thread_Pool *tp)
    : concrete_event_handler_ (eh),
          thread_pool_ (tp) {}
    virtual void handle_event (HANDLE h, Event_Type et) {
    // Temporarily deactivate the handler in the
    // reactor to prevent race conditions.
    thread_pool_->deactivate_handle (h, et);

    // Promote a follower thread to become leader.
    thread_pool_->promote_new_leader ();

    // Dispatch application-specific event
    // processing code.
    concrete_event_handler_->handle_event (h, et);

    // Reactivate the handle in the reactor.
    thread_pool_->reactivate_handle (h, et);
}

private:
  // This use of <Event_Handler> plays the
  // <ConcreteComponent> role in the Decorator
  // pattern, which is used to implement
  // the application-specific functionality.
  Event_Handler *concrete_event_handler_;

  // Instance of an <LF_Thread_Pool>.
  LF_Thread_Pool *thread_pool_;
};
```

### 5.2 Determine the promotion protocol ordering.

Several ordering strategies can be used to determine which follower thread to promote:

- LIFO order. In many applications, it does not matter which of the follower threads is promoted next because all threads are equivalent peers. In this case, the leader thread can promote follower threads in last-in, first-out (LIFO) order. The LIFO protocol maximizes CPU cache affinity [SKT96] [MB91] by ensuring that the thread waiting the shortest time is promoted first [Soi98], which is an example of the Fresh Work Before Stale pattern [Mes96].

Cache affinity can improve system performance if the thread that blocked most recently executes essentially the same code and data when it is scheduled to run again. Implementing a LIFO promotion protocol requires an additional data structure, however, such as a stack of waiting threads, rather than just using a native operating system synchronization object, such as a semaphore.

- Priority order. In some applications, particularly real-time applications, threads may run at different priorities. In this case, therefore, it may be necessary to promote follower threads according to their priority. This protocol can be implemented using some type of priority queue, such as a heap [BaLe98]. Although this protocol is more complex than the LIFO protocol, it may be
