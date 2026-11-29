want to stop running the producer threads since we would rather use our processors to run the consumer threads, which are clearly not running enough or are taking longer. So we really do want waiting threads to stop using computational resources so the threads that are not stuck can get useful work done.

With just locks, we can write a version of a bounded buffer that never results in a wrong answer, but it will be inexcusably inefficient because threads will not stop using resources when they cannot proceed. Instead they keep checking to see if they can proceed:

```
class Buffer<E> {
    // not shown: an array of fixed size for the queue with two
    // indices for the front and back, along with methods
    // isEmpty() and isFull()
    void enqueue(E elt) {
        while(true) {
            synchronized(this) {
                if(!isfull()) {
                    ... do enqueue as normal ...
                    return;
                }
            }
        }
    }
    E dequeue() {
        while(true) {
            synchronized(this) {
                if(!isEmpty()) {
                    ... do dequeue as normal ...
                    return ans;
                }
            }
        }
    }
}
```

The purpose of condition variables is to avoid this spinning, meaning threads checking the same thing over and over again until they can proceed. This spinning is particularly bad because it causes contention for exactly the lock that other threads need to acquire in order to do the work before the spinners can do something useful. Instead of constantly checking, the threads could “sleep for a while” before trying again. But how long should they wait? Too little waiting slows the program down because of wasted spinning. Too much waiting slows the program down because threads that could proceed are still sleeping.

It would be best to have threads “wake up” (unblock) exactly when they might usefully continue. In other words, if producers are blocked on a full queue, wake them up when a dequeue operation occurs, and if consumers are blocked on an