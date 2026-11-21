```
readerslock.unlock();
writerCountlock.unlock();
}
```

At first glance, the readers part is identical to the one shown in Listing 3.18, with the sole addition of a seemingly inconsequential lock-unlock pair on a readerslock mutex. It is actually this mutex that allows the writers to exercise control over readers entry. Going into more detail:

+   - The readerlock has no other purpose but to inhibit reader threads from entering the critical section. That is why readers release it almost immediately (line 16). Writers exercise this control when they first start running (line 32).
+   - Only the first writer needs to block the readers, hence the line 31 condition. The last of the writers to leave unlocks the readers (lines 41 and 42).
+   - The need to enumerate the waiting writers via the numWriters variable also necessitates the use of a mutex (writerCountLock) to prevent race conditions.
+   - The readers that start execution before the arrival of the first writer operate in the same fashion as in the previous solution.
+   - It may seem that having both readerlock and countLock (and the way they are used in the Reader class) is redundant. Would it be possible for a writer to just acquire countLock instead? Could that solve the priority problem without the need for one more lock? Well, the answer is no: if countLock is acquired by a writer, any reader inside its critical section will be unable to proceed past line 20. The result would be a deadlock as pictured in Fig. 3.10!

# 3.7.4.3 A fair solution

A fair solution dictates the application of a strict FIFO policy on the queue of waiting threads. This means that threads are allowed in their critical section in the order they request entry, while always abiding by the two conditions set in Section 3.7.4.

The trick that we can use to solve the problem fairly is to use one more semaphore that all the threads will have to acquire once they start running. Both types of threads should release this semaphore once they are allowed to enter their critical section. As long as we use a strong semaphore, the order is FIFO and there is no danger of starvation.

The pseudocode of the fair solution is shown in Listing 3.20:

```
Listing 3.20: A fair solution to the readers-writers problem.
1 mutex writerlock;
2 mutex fairlock;
3 mutex countlock;
4 int numReaders=0;
5 int numWriters=0;
6
7 void Reader::run()
8 {
```