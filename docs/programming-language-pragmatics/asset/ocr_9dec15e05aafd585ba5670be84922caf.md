```
shared count : integer := n
shared sense : Boolean := true
per-thread private local_sense : Boolean := true

procedure Central_barrier()
    local_sense := not local_sense
    -- each thread toggles its own sense
    if fetch_and_decrement(count) = 1
        -- last arriving thread
        count := n                        -- reinitialize for next iteration
        sense := local_sense              -- allow other threads to proceed
    else
        repeat
            -- spin
        until sense = local_sense
```

Figure 13.9 A simple “sense-reversing” barrier. Each thread has its own copy of local.sense. Threads share a single copy of count and sense.

synchronize with a barrier. The program would halt when no thread found a significant change in any forces during the last iteration.

EXAMPLE 13.27
The "sense-reversing" barrier

The simplest way to implement a busy-wait barrier is to use a globally shared counter, modified by an atomic fetch_and_decrement instruction. The counter begins at n, the number of threads in the program. As each thread reaches the barrier it decrements the counter. If it is not the last to arrive, the thread then spins on a Boolean flag. The final thread (the one that changes the counter from 1 to 0) flips the Boolean flag, allowing the other threads to proceed. To make it easy to reuse the barrier data structures in successive iterations (known as barrier episodes), threads wait for alternating values of the flag each time through. Code for this simple barrier appears in Figure 13.9.

Like a simple spin lock, the “sense-reversing” barrier can lead to unacceptable levels of contention on large machines. Moreover the serialization of access to the counter implies that the time to achieve an n-thread barrier is O(n). It is possible to do better, but even the fastest software barriers require O(log n) time to synchronize n threads [MCS91]. Large multiprocessors sometimes provide special hardware to reduce this bound to close to constant time.

EXAMPLE 13.28
Java 7 phasers

The Java 7 Phaser class provides unusually flexible barrier support. The set of participating threads can change from one phaser episode to another. When the number is large, the phaser can be tiered to run in logarithmic time. Moreover, arrival and departure can be specified as separate operations: in between, a thread can do work that (a) does not require that all other threads have arrived, and (b) does not have to be completed before any other threads depart.