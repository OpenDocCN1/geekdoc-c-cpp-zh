
```
// Notify any thread waiting in <put> that the
// queue has room for at least one <Message>.
not_full_.notify ();
return m;
// Destructor of <guard> releases <monitor_lock>.
}
```

As before, note how the synchronized `get()` interface method performs the synchronization and scheduling logic, while forwarding the dequeuing functionality to the `get_i()` implementation method.

## Example Resolved

Internally, our gateway contains instances of two classes, Supplier_Handler and Consumer_Handler. These act as local proxies [Gof95] [POSA1] for remote suppliers and consumers, respectively. Each Consumer_Handler contains a thread-safe Message_Queue object implemented using the Monitor Object pattern. This design decouples supplier handler and consumer handler threads so that they run concurrently and block independently. Moreover, by embedding and automating synchronization inside message queue monitor objects, we can protect their internal state from corruption, maintain invariants, and shield clients from low-level synchronization concerns.

The Consumer_Handler is defined below:

```
class Consumer_Handler {
public:
    // Constructor spawns a thread and calls <svc_run>.
    Consumer_Handler ();

    // Put <Message> into the queue monitor object,
    // blocking until there's room in the queue.
    void put (const Message &msg)
    {
        message_queue_.put (msg);
    }

private:
    // Message queue implemented as a monitor object.
    Message_Queue message_queue_;

    // Connection to the remote consumer.
    SOCK_Stream connection_;

    // Entry point to a distinct consumer handler thread.
    static void *svc_run (void *arg);
};
```

Each Supplier_Handler runs in its own thread, receives messages from its remote supplier and routes the messages to the designated remote consumers. Routing is performed by inspecting an address field in each message, which is used as a key into a routing table that maps keys to Consumer_Handlers.

![](img/684ff3675353cc8b1d0fe86cb788627a_446_0.png)

Each Consumer_Handler is responsible for receiving messages from suppliers via its put() method and storing each message in its Message_Queue monitor object:

```
void Supplier_Handler::route_message (const Message &msg)
{
    // Locate the appropriate <Consumer_Handler> based
    // on address information in the <Message>.
    Consumer_Handler *consumer_handler =
        routing_table_.find (msg.address ());

    // Put <Message> into the <Consumer_Handler>, which
    // stores it in its Message_Queue monitor object.
    consumer_handler->put (msg);
}
```

To process the messages placed into its message queue by Supplier_Handlers, each Consumer_Handler spawns a separate thread of control in its constructor using the Thread_Manager class defined in the Wrapper Facade pattern (47), as follows:

```
Consumer_Handler::Consumer_Handler ()
{
    // Spawn a separate thread to get messages from the
    // message queue and send them to the remote consumer.
    Thread_Manager::instance ()->spawn (svc_run, this);
}
```

This new Consumer_Handler thread executes the svc_run() entry point. This is a static method that retrieves routing messages placed into its message queue by Supplier_Handler threads and sends them over its TCP connection to the remote consumer:

```
void *Consumer_Handler::svc_run (void *args) {
    Consumer_Handler *this_obj =
        static_cast<Consumer_Handler *> (args);
    for (;;) {
        // Blocks on get() until next <Message> arrives.
        Message msg = this_obj->message_queue_.get ();
        // Transmit message to the consumer.
        this_obj->connection_->send (msg, msg.length ());
    }
}
```

The SOCK_Stream's send() method can block in a Consumer_Handler thread. It will not affect the quality of service of other Consumer_Handler or Supplier_Handler threads, because it does not share any data with the other threads. Similarly, Message_Queue::get() can block without affecting the quality of service of other threads, because the Message_Queue is a monitor object. Supplier_Handlers can thus insert new messages into the Consumer_Handler's Message_Queue via its put() method without blocking indefinitely.

## Variants

### 'Timed Synchronized Method Invocations.

Certain applications require 'timed' synchronized method invocations. This feature allows them to set bounds on the time they are willing to wait for a synchronized method to enter its monitor object's critical section. The Balking pattern described in [Lea99a] can be implemented using timed synchronized method invocations.

- The Message_Queue monitor object interface defined earlier can be modified to support timed synchronized method invocations:

```
class Message_Queue {
public:
    // Wait up to the <timeout> period to put <Message>
    // at the tail of the queue.
    void put
    (const Message &msg, Time_Value *timeout = 0);

    // Wait up to the <timeout> period to get <Message>
    // from the head of the queue.
    Message get (Time_Value *timeout = 0);
};
```

If timeout is 0 then both get() and put() will block indefinitely until a message is either inserted into or removed from a Message_Queue monitor object. If the time-out period is non-zero and it expires, the Timedout exception is thrown. The client must be prepared to handle this exception.

The following illustrates how the put() method can be implemented using the timed wait feature of the Thread_Condition condition variable wrapper outlined in implementation activity 3 (408):

```
void Message_Queue::put
    (const Message &msg, Time_Value *timeout)
// ... throw (Timedout) */
// ... before ...
while (full_)
    not_full_.wait (timeout);
// ... Same as before ...
}
```

While the queue is full this 'timed' put() method releases monitor_lock_ and suspends the calling put thread, to wait for space to become available in the queue or for the timeout period to elapse. The monitor_lock_ will be re-acquired automatically when wait() returns, regardless whether a time-out occurred or not.

### Strategized Locking

The Strategized Locking pattern (333) can be applied to make a monitor object implementation more flexible, efficient, reusable, and robust. Strategized Locking can be used, for example, to configure a monitor object with various types of monitor locks and monitor conditions.

The following template class uses generic programming techniques [Aus98] to parameterize the synchronization aspects of a Message_Queue:

```
template <class SYNCH_STRATEGY> class Message_Queue {
private:
    typename SYNCH_STRATEGY::Mutex monitor_lock_;
    typedef SYNCH_STRATEGY::Condition not_empty_;
    typedef SYNCH_STRATEGY::Condition not_full_;
};
// ...
```

Each synchronized method is then modified as shown by the following empty() method:

```
template <class SYNCH_STRATEGY>
bool Message_Queue<SYNCH_STRATEGY>::empty () const {
    Guard<SYNCH_STRATEGY::Mutex> guard (monitor_lock_);
    return empty_i ();
}
```

To parameterize the synchronization aspects associated with a Message_Queue, we can define a pair of classes, MT_Synch and Null_Synch that define the appropriate C++ traits:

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

### Multiple Roles

If a monitor object implements multiple roles, each of which is used by different types of clients, an interface can be introduced for each role. Applying the Extension Interface pattern (141) allows clients to obtain the interface they need. This design
