# 3.10.2 Readers–writers

Monitor-based solutions also shine in the context of the readers–writers problem. Assigning priority to one or the other type of thread is much simpler using a monitor than using semaphores. The nature of the problem mandates the use of the second design approach, i.e., each thread will have to acquire a permit to access the resource and then release this permit when all is done.

The threads do not have to be concerned with priorities or about the existence of other threads running in their critical sections. This functionality is embedded in the monitor’s methods.

In all three solutions described in the following sections, the Reader and Writer threads execute a fixed number of operations as shown below:

```
void Reader::operator() () {
for(int i =0;i<NUMOPER;i++)
{
mon->canRead();
// critical section
coord->finishedReading();
}
}
void Writer::operator() () {
for(int i =0;i<NUMOPER;i++)
{
mon->canWrite();
// critical section
coord->finishedWriting();
}
}
```

In the next sections we analyze the details of the monitor’s implementations.

# 3.10.2.1 A solution favoring the readers

In order to assign priority to the reader threads, one has to just keep track of the waiting reader threads readersWaiting and prevent a writer from entering its critical section if readersWaiting > 0.

# Listing 3.34: A monitor implementation favoring the Reader threads.

```
// File : readersFav.cpp
class Monitor
{
private:
mutex l;
condition_variable wq; // for blocking writers
condition_variable rq; // for blocking readers
int readersIn; // how many readers in their
critical section
bool writing; // set if a write is in its critical
section
```