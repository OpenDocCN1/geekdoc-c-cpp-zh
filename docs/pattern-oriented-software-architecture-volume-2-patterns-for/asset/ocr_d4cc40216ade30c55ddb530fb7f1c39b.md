events on handle sets. A more general reactor implementation can integrate the demultiplexing of timer events and I/O events.

A reactor's timer mechanism should allow applications to register time-based concrete event handlers. This mechanism then invokes the handle_timeout() methods of the event handlers at an application-specified future time. The timer mechanism in a reactor can be implemented using various strategies, including heaps [BaLee98], delta-lists [CoSte91], or timing wheels [Vala97]:

+   - A heap is a 'partially-ordered, almost-complete binary tree' that ensures the average- and worst-case complexity for inserting or deleting a concrete event handler is O(log n).
+   - Delta-lists store time in 'relative' units represented as offsets or 'deltas' from the earliest timer value at the front of the list.
+   - Timing wheels use a circular buffer that makes it possible to start, stop, and maintain timers within the range of the wheel in constant O(1) time.

Several changes are required to the Reactor interface defined in implementation activity 2 (189) to enable applications to schedule, cancel, and invoke timer-based event handlers:

```
class Reactor {
public:
  // ... same as in implementation activity 2 ...

  // Schedule a <handler>: to be dispatched at
  // the <future_time>. Returns a timer id that
  // be used to cancel the timer.
  timer_id schedule (Event_Handler *handler,
                     const void *act,
                     const Time_Value &future_time);

  // Cancel the <Event_Handler> matching the <timer_id>
  // value returned from <schedule>.
  void cancel (timer_id id, const void **act = 0);

  // Expire all timers <= <expire_time>. This
  // method must be called manually since it
  // is not invoked asynchronously.
  void expire (const Time_Value &expire_time);

private:
  // ...
};
```