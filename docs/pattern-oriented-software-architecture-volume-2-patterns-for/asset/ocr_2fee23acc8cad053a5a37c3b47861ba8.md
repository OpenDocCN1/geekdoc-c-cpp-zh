As mentioned above, a condition variable is always used in conjunction with a mutex that the client thread must acquire before evaluating the condition expression. If the condition expression is false the client suspends itself on the condition variable and releases the mutex atomically, so that other threads can change the shared data. When a cooperating thread changes this data it can notify the condition variable, which resumes a thread atomically that had suspended itself previously on the condition variable. The thread then re-acquires the mutex associated with the condition variable.

After re-acquiring its mutex a newly-resumed thread next re-evaluates its condition expression. If the shared data has attained the desired state, the thread continues. Otherwise it suspends itself on the condition variable again until it is resumed. This process can repeat until the condition expression becomes true.

In general, when complex condition expressions or scheduling behaviors are required, combining a mutex with a condition variable is more appropriate than just using a mutex. For example, condition variables can be used to implement synchronized message queues, as shown in the Monitor Object pattern example (399). In this situation a pair of condition variables are employed to block supplier threads cooperatively when a message queue is full, and to block consumer threads when the queue is empty.

The following Thread_Condition class is a wrapper facade that is implemented using the Solaris condition variable API:

```
class Thread_Condition {
  public:
    // Initialize the condition variable and
    // associate it with the <mutex_>.
    Thread_Condition (const Thread_Mutex &m) : mutex_ (m)
      { cond_init (&cond_, USYNC_THREAD, 0); }

    // Destroy the condition variable.
    ~Thread_Condition () { cond_destroy (&cond_); }

    // Wait for the <Thread_Condition> to be notified
    // or until <timeout> has elapsed. If <timeout> == 0
    // then wait indefinitely.
    void wait (Time_Value &timeout = 0) {
      cond_timedwait (&cond_, &mutex_.mutex_,
                      ? 0 : timeout->msec ());
    }
}
```