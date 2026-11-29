
empty queue, wake them up when an enqueue operation occurs. This cannot be done correctly with just locks, which is exactly why condition variables exist.

In Java, just like every object is a lock, every object is also a condition variable. So we will first explain condition variables as extra methods that every object has. (Quite literally, the methods are defined in the `Object` class.) We will see later that while this setup is often convenient, associating (only) one condition variable with each lock (the same object) is not always what you want. There are three methods:

- (1) wait should be called only while holding the lock for the object. (Typically, the call is to `this.wait` so the lock `this` should be held.) The call will atomically (a) block the thread, (b) release the lock, and (c) register the thread as “waiting” to be notified. (This is the step you cannot reasonably implement on your own; there has to be no “gap” between the lock release and registering for notification else the thread might “miss” being notified and never wake up.) When the thread is later woken up, it will reacquire the same lock before `wait` returns. (If other threads also seek the lock, then this may lead to more blocking. There is no guarantee that a notified thread gets the lock next.) Notice the thread then continues as part of a new critical section; the next point is that the state of shared memory has changed in the meantime while it did not hold the lock.

- (2) `notify` wakes up one thread that is blocked on this condition variable (i.e., has called `wait` on the same object). If there are no such threads, then `notify` has no effect, but this is fine. (And this is why there has to be no “gap” in the implementation of `wait`.) If there are multiple threads blocked, there is no guarantee which one is notified.

- (3) `notifyAll` is like `notify` except it wakes up all the threads blocked on this condition variable.

The term “wait” is standard, but the others differ in different languages. Sometimes “notify” is called “signal” or “pulse”. Sometimes “notifyAll” is called “broadcast” or “pulseAll.”

Below is a wrong use of these primitives for our bounded buffer. It is close enough to correct to get the basic idea. Identifying the bugs is essential for understanding how to use condition variables correctly.

```
class Buffer<E> {
    // not shown: an array of fixed size for the queue with two
    // indices for the front and back, along with methods
    // isEmpty() and isFull()
    void enqueue(E elt) {
        synchronized(this) {
            if(isFull()) {
                this.wait();
                ... do enqueue as normal ...
                if(... buffer was empty (i.e., now has 1 element) ...)
                    this.notify();
            }
        }
    }
    E dequeue() {
        synchronized(this) {
            if(isEmpty())
                this.wait();
            E ans = ... do dequeue as normal ...
            if(... buffer was full (i.e., now has room for 1
                element) ...)
                this.notify();
            return ans;
        }
    }
}
```

enqueue waits if the buffer is full. Rather than spinning, the thread will consume no resources until it is awakened. While waiting, it does not hold the lock (per the definition of wait), which is crucial so other operations can finish. On the other hand, if the enqueue puts one item into an empty queue, it needs to call notify in case there are dequeuers waiting for data. dequeue is symmetric. Again, this is the idea—wait if the buffer cannot handle what you need to do and notify other threads that might be blocked after you change the state of the buffer—but this code has two serious bugs. It may not be easy to see them because thinking about condition variables takes some getting used to.

The first bug is that we have to account for the fact that after a thread is notified that it should try again, but before it actually tries again, the buffer can undergo other operations by other threads. That is, there is a "gap" between the notification and when the notified thread actually reacquires the lock to begin its new critical section. Here is an example of a bad interleaving with the enqueue in Thread 1 doing the wrong thing (a symmetric example exists for dequeue):

Initially the buffer is full (so Thread 1 blocks)

| Thread 1 (enqueue) | Thread 2 (dequeue) | Thread 3 (enqueue) |
|---|---|---|
| if(isFull()) | | |
| this.wait(); | | |
| | ... do dequeue ... | |
| | if(... was full ...) | |
| | this.notify(); | |
| | if(isFull()) | |
| | (not full: don't wait) | |
| ... do enqueue ... | | |
| ... do enqueue ... (wrong!) | | |

Thread 3 “snuck in” and refilled the buffer before Thread 1 ran again; hence, Thread 1 adds an object to a full buffer, when what it should do is wait again. The fix is that Thread 1, after (implicitly) reacquiring the lock, must again check whether the buffer is full. A second `if` statement does not suffice because if the buffer is full again, Thread 1 will wait and need to check a third time after being awakened and so on. Fortunately, we know how to check something repeatedly until we get the answer we want: a `while` loop. So this version fixes this bug, but is still `wrong`:

```
class Buffer<E> {
    // not shown: an array of fixed size for the queue with two
    // indexes for the front and back, along with methods
    // isEmpty() and isFull()
    void enqueue(E elt) {
        synchronized(this) {
            while(isFull())
                this.wait();
            ... do enqueue as normal ...
            // if buffer was empty (i.e., now has 1 element) ...
            this.notify();
        }
    }
    E dequeue() {
        synchronized(this) {
            while(isEmpty())
                this.wait();
            E ans = ... do dequeue as normal ...
            if(... buffer was full (i.e., now has room for 1
                element) ...)
                this.notify();
            return ans;
        }
    }
}
```

The only change is using a `while` loop instead of an `if` statement for deciding whether to wait. `Calls to wait should always be inside while loops that recheck the condition.` Not only is this in almost every situation the right thing to do for your program, but technically for obscure reasons Java is allowed to notify (i.e., wake up) a thread even if your program does not! So it is mandatory to recheck the condition since it is possible that nothing changed. This is still much better than the initial spinning version because each iteration of the `while` loop corresponds to being notified, so we expect very few iterations (probably one).

Unfortunately, the version of the code above is still wrong. It does not account for the possibility of multiple threads being blocked due to a full (or empty) buffer. Consider this interleaving:

Initially the buffer is full (so Threads 1 and 2 block)

| Thread 1 (enqueue) | Thread 2 (enqueue) | Thread 3 (two dequeues) |
|---|---|---|
| while(isFull()) | | ... do dequeue ... |
| this.wait(); | | this.notify(); ... |
| | | ... do dequeue ... |
| | | // no notification! |

Sending one notification on the first dequeue was fine at that point, but that still left a thread blocked. If the second dequeue happens before any enqueue, no notification will be sent, which leaves the second blocked thread waiting when it should not wait.

The simplest solution in this case is to change the code to use notifyAll instead of notify. That way, whenever the buffer becomes nonempty, all blocked producers know about it and similarly whenever the buffer becomes nonfull, all blocked consumers wake up. If there are n blocked threads and there are no subsequent operations such as the second dequeue above, then n - 1 threads will simply become blocked again, but at least this is correct. So this is right:

```
class Buffer<E> {
  // not shown: an array of fixed size for the queue with two
  // indices for the front and back, along with methods
  // isEmpty() and isFull()

  void enqueue(E elt) {
    synchronized(this) {
      while(isFull()) {
        this.wait();
      }
      ... do enqueue as normal ...
      if(... buffer was empty (i.e., now has 1 element) ...)
        this.notifyAll();
    }
  }

  E dequeue() {
    synchronized(this) {
      while(isEmpty()) {
        this.wait();
      }
      E ans = ... do dequeue as normal ...
      if(... buffer was full (i.e., now has room for 1
         element) ...)
        this.notifyAll();
    }
  }
}
