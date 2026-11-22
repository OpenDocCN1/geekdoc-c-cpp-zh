```
// Wait while the queue is full.
while (full_i ()) {
    // Release <monitor_lock> and suspend the
    // calling thread waiting for space in the queue.
    // The <monitor_lock> is reacquired
    // automatically when <wait> returns.
    not_full_.wait ();
}
```

```
// Enqueue the <Message> at the tail.
put_i (msg);
    // Notify any thread waiting in <get> that
    // the queue has at least one <Message>.
    not_empty_.notify ();
```

```
} // Destructor of <guard> releases <monitor_lock>.
```

Note how this public synchronized put() method only performs the synchronization and scheduling logic needed to serialize access to the monitor object and wait while the queue is full. Once there is room in the queue, put() forwards to the put_i() implementation method. This inserts the message into the queue and updates its book-keeping information. Moreover, the put_i() is not synchronized because the put() method never calls it without first acquiring the monitor_lock_. Likewise, the put_i() method need not check to see if the queue is full because it is not called as long as full_i() returns true.

The get() method removes the message at the front of the queue and returns it to the caller:

```
MessageQueue::get () {
    // Use the Scoped Locking idiom to
    // acquire/release the <monitor_lock> upon
    // entry/exit to the synchronized method.
    Guard<Thread_Mutex> guard (monitor_lock_);
```

```
// Wait while the queue is empty.
while (empty_i ()) {
    // Release <monitor_lock> and suspend the
    // calling thread waiting for a new <Message> to
    // be put into the queue. The <monitor_lock> is
    // reacquired automatically when <wait> returns.
    not_empty_.wait ();
}
```

```
// Dequeue the first <Message> in the queue
// and update the <message_count>.
Message m = get_i ();
```