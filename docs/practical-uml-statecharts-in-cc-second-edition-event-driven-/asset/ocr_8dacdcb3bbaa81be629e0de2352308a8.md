(10) The QF_INT_KEY_TYPE macro is not defined. This means that the interrupt status is not preserved across the QF critical section.

(11) The QF critical section is implemented with a single global Pthread mutex QF_pthreadMutex_. The mutex is locked upon entry to a critical section.

(12) The global mutex QF_pthreadMutex_ is unlocked upon exit from a critical section.

**NOTE**

The global mutex QF_pthreadMutex_ is configured as a normal “fast” Pthread mutex that cannot handle nested locks. Consequently, the QF port to Linux does _not_ support nesting of critical sections. This QF port is designed to never nest critical sections internally, but you should be careful not to call QF services from critical sections at the application level.

(13) The system header file <pthread.h> contains the Pthread API.

(14) This QF port uses the QEP event processor.

(15) This QF port uses the native QF event queue QEQueue.

(16) This QF port uses the native QF memory pool QMPool.

(17) The platform-independent qf.h header file must be always included.

The following three macros QACTIVE_EQUEUE_WAIT_(), QACTIVE_EQUEUE_SIGNAL_(), and QACTIVE_EQUEUE_ONEMPTY_() customize the native QF event queue to use the Pthread condition variable for blocking and signaling the active object’s thread. (See Section 7.8.3 in Chapter 7 for the context in which QF calls these macros.)

(18) As long as the queue is empty, the private condition variable osObject blocks the calling thread. Note that the macro ACTIVE_EQUEUE_WAIT_() is called from critical section, that is, with the global mutex QF_pthreadMutex_ locked.

The behavior of the pthread_cond_wait() function requires explanation. Here is the description from the POSIX-thread standard: