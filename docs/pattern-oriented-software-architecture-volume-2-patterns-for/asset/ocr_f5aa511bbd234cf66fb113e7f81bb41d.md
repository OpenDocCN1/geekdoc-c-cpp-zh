Each synchronized method is then modified as shown by the following empty() method:

```
template <class SYNCH_STRATEGY>
bool Message_Queue<SYNCH_STRATEGY>::empty () const {
    Guard<SYNCH_STRATEGY::Mutex> guard (monitor_lock_);
    return empty_i ();
}
```

To parameterize the synchronization aspects associated with a Message_Queue, we can define a pair of classes, MT_Synch and NULL_SYNCH that typedefine the appropriate C++ traits:

```
class MT_Synch {
public:
    // Synchronization traits.
    typedef Thread_Mutex Mutex;
    typedef Thread_Condition Condition;
};
```

```
class Null_Synch {
public:
    // Synchronization traits.
    typedef Null_Mutex Mutex;
    typedef Null_Thread_Condition Condition;
};
```

To define a thread-safe Message_Queue, therefore, we simply parameterize it with the MT_Synch strategy:

```
Message_Queue<MT_Synch> message_queue;
```

Similarly, to create a non-thread-safe Message_Queue, we can parameterize it with the following Null_Synch strategy:

```
Message_Queue<Null_Synch> message_queue;
```

Note that when using the Strategized Locking pattern in C++ it may not be possible for a generic component class to know what type of synchronization strategy will be configured for a particular application. It is important therefore to apply the Thread-Safe Interface pattern (345) as described in implementation activity 4.2 (411), to ensure that intra-object method calls, such as put() calling full(), and put_i(), avoid self-deadlock and minimize locking overhead.

Multiple Roles. If a monitor object implements multiple roles, each of which is used by different types of clients, an interface can be introduced for each role. Applying the Extension Interface pattern (141) allows clients to obtain the interface they need. This design