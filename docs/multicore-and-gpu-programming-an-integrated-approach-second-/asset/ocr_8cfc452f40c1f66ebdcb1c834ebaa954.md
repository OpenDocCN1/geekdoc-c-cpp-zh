The important points of the solution shown in Listing 3.34 are:

+   - The monitor incorporates two condition variables: wq for queuing up waiting writers and rq for waiting readers.
+   - A running count of the readers inside their critical sections is maintained. It is incremented at line 28 and decremented at line 47 once a reader leaves. If the count reaches 0, a signal is sent to any waiting writer (line 49).
+   - A writer thread blocks if readers are inside their critical section or they are waiting to enter it (line 37).
+   - The last part which completes the shift in priority to readers is the management of the condition variable queued in the finishedWriting method: a writer is woken up only if there are no readers waiting (lines 57–60).

# 3.10.2.2 Giving priority to the writers

In order to assign priority to the writer threads, one has to just keep track of the waiting writer threads writersWaiting and prevent a reader from entering its critical section if writersWaiting > 0.

The two monitor classes in Listings 3.34 and 3.35 are nearly identical. Their differences are concentrated at the lines that control entry to the critical section and queue management upon exit from the critical section. In Listing 3.35, line 24 forces readers to block if there are writers waiting to enter their critical section. Handling priority over to writers is completed by lines 58–61, where a writer leaving its critical section picks a writing reader if there is one over the readers. However, if there are no waiting writers, all readers are woken up (line 61).

# Listing 3.35: A monitor implementation favoring the writer threads.

```
// File : writersFav.cpp
class Monitor
{
private:
    mutex l;
    condition_variable wq; // for blocking writers
    condition_variable rq; // for blocking readers
    int readersIn; // how many readers in their
    critical section
    bool writerIn; // set if a write is in its critical
    section
    int writersWaiting; // how many writers are waiting to
    enter
public:
    Monitor ():readersIn (0), writerIn (0), writersWaiting (0) {
    void canRead ();
    void finishedReading ();
    void canWrite ();
    void finishedWriting ();
};
```