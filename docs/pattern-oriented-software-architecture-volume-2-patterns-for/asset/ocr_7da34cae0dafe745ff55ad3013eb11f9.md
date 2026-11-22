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

Strategized Locking. The Strategized Locking pattern (333) can be applied to make a monitor object implementation more flexible, efficient, reusable, and robust. Strategized Locking can be used, for example, to configure a monitor object with various types of monitor locks and monitor conditions.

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