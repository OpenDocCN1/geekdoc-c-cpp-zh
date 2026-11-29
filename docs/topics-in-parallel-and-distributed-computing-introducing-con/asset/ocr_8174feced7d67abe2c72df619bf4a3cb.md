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