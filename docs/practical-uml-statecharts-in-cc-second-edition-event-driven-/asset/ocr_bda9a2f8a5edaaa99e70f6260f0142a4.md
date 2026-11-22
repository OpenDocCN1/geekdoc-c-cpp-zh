```
(10) /* QF_INT_KEY_TYPE not defined, "unconditional interrupt locking" policy */
(11) #define QF_INT_LOCK(dummy) pthread_mutex_lock(&QF_pthreadMutex_)
(12) #define QF_INT_UNLOCK(dummy)pthread_mutex_unlock(&QF_pthreadMutex_)

(13) #include <pthread.h> /* POSIX-thread API */
(14) #include "qep_port.h" /* QEP port */
(15) #include "qequeue.h" /* Linux needs event-queue */
(16) #include "qepoo.h" /* Linux needs memory-pool */
(17) #include "qf.h" /* QF platform-independent public interface */
/*..........................................................................
 * interface used only inside QF, but not in applications
 */
/*..........................................................................
 * OS-object implementation for Linux */
(18) #define QACTIVE_QUEUE_WAIT_(me_) \
    while ((me_)->eQueue_.frontBvt_ == (QEvent * 0) ) \
    pthread_cond_wait(&(me_)->condVar_, &QF_pthreadMutex_)

(19) #define QACTIVE_QUEUE_SIGNAL_(me_) \
    pthread_cond_signal(&(me_)->condVar_)

(20) #define QACTIVE_QUEUE_ONEMPTY_(me_) \
    (void)()

(21) #define QF_EPOOL_TYPE_ QMPool /* native QF event pool operations */
(22) #define QF_EPOOL_INIT_(p_, poolSto_, poolSize_, evtSize_) \
    QF_EPOOL_INIT_(p_, poolSto_, poolSize_, evtSize_)
(23) #define QF_EPOOL_EVENT_SIZE_(p_) \
    ((p_).blockSize)
(24) #define QF_EPOOL_GET_(p_, e_) \
    ((e_) = (QEvent *)QMPool_get((p_)))
(25) #define QF_EPOOL_PUT_(p_, e_) \
    (QMPool_put((p_), e_))

(26) extern pthread_mutex_t QF_pthreadMutex_; /* mutex for QF critical section */
```

+   1. The Linux port employs the QF native QEqueue as the event queue for active objects.
+   2. The Pthread condition variable is used for blocking the QF native event queue. Note that each active object has its own private condition variable.
+   3. Each active object also holds a handle to its Pthread.
+   4. The Linux port is configured to use the maximum allowed number of active objects.
+   5-9. Linux requires a 32-bit CPU, so I configure all sizes of internal QF objects to 4 bytes.