```
(3)         QK_currPrio_ = prioCeiling;          /* raise the QK priority */
             }
(4)         QK_INT_UNLOCK_();
             return mutex;
             /*..........................................................................*/
             void QK_mutexUnlock(QKMutex *mutex) {
             QK_INT_LOCK_KEY_
             QK_INT_LOCK_();
(5)         if (QK_currPrio_ > mutex) {
(6)         QK_currPrio_ = mutex;          /* restore the saved priority */
(7)         QK_SCHEDULE_();
             }
             QK_INT_UNLOCK_();
             }
```

+   (1) Inside a critical section, the current QK priority is saved in the temporary variable mutex to be returned from the QK_mutexLock().

+   (2) If the priority ceiling provided as the function argument exceeds the current QK priority ...

+   (3) The current QK priority is raised to the priority ceiling.

+   (4) The original QK priority is returned to the caller.

+   (5) Inside a critical section, the current QK priority is compared to the mutex argument.

+   (6) If the current priority exceeds the mutex, the current QK priority is reduced to the level of the mutex.

+   (7) Reducing the current QK priority might “expose” some ready-to-run tasks that have a higher priority than the reduced QK_currPrio_ level. The QK scheduler is called to process these potential synchronous preemptions. Note that the scheduler is called with interrupts locked.

As you can see, locking the mutex boils down to raising the current QK priority to the priority ceiling level. Recall that the QK scheduler can only launch tasks with priorities higher than the initial priority with which the scheduler was entered (Listing 10.4(11)). This means that temporarily increasing the current QK priority prevents preemptions from all tasks with priorities lower than or equal to the