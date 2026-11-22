queue is empty, full, or neither. The internal queue representation is manipulated only by the put_i(), get_i(), empty_i(), and full_i() implementation methods.

+   • Monitor lock data member. The monitor_lock_ is used by a Message_Queue's synchronized methods to serialize their access to the state of the queue's internal representation. A monitor object's lock must be held whenever its state is being changed to ensure that its invariants are satisfied. This monitor lock is implemented using the platform-independent Thread_Mutex class defined in the Wrapper Facade pattern (47).

+   • Monitor condition data members. The monitor conditions is_full_ and is_empty_ are used by the put() and get() synchronized methods to suspend and resume themselves when a Message_Queue leaves its full and empty boundary conditions, respectively. These monitor conditions are implemented using the platform-independent Thread_Condition class defined in the Wrapper Facade pattern (47).

+   4 Implement all the monitor object's methods and data members. The following two sub-activities can be used to implement all the monitor object methods and internal state defined above.

+   4.1 Initialize the data members. This sub-activity initializes object-specific data members, as well as the monitor lock and any monitor conditions.

+   • The constructor of Message_Queue creates an empty queue and initializes the monitor conditions not_empty_ and not_full_:

```
Message_Queue::Message_Queue (size_t max_messages)
    : not_full_ (monitor_lock_),
      not_empty_ (monitor_lock_),
      max_messages_ (max_messages),
      message_count_ (0) { /* ... */ }
```

In this example, both monitor conditions share the same monitor_lock_. This design ensures that Message_Queue state, such as the message_count_, is serialized properly to prevent race conditions from violating invariants when multiple threads try to put() and get() messages on a queue simultaneously.