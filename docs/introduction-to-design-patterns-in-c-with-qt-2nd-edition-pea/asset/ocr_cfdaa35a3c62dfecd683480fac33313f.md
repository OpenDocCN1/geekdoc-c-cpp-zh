The other line marked QtConcurrent shows almost optimal speedup factors (1:1) as we reach 4 threads on a 4-core system, and no noticable degradation as we increase the number of threads beyond that. This is from using the same isPrime() function concurrently, in Example 17.22.

This graph is focused on relative speedup factors compared to the same algorithm running with a single thread, but what it does show is the absolute speeds. If you try running the example, you will find that the QtConcurrent approach runs at least 10 times faster overall, in all tests.

The efficiency of a parallel algorithm depends on keeping all cores busy doing calculations, rather than waiting for each other to synchronize. The more relative time is spent in synchronization points, the worse an algorithm performs as you add more threads.

# QtConcurrent Approach

Instead of creating and managing your own threads, you can use the QtConcurrent filter() algorithm to filter non-primes from a list of numbers. QtConcurrent algorithms automatically distribute the work across an arbitrary number of threads, as specified by the global QThreadPool. The algorithms accept a container and function pointer, or a functor, which gets performed on each item in the container.

Example 17.21 shows the data members used by the concurrent algorithm in PrimeServer. You can use a QFutureWatcher to perform non-busy waiting for the end of the calculation.

```
EXAMPLE 17.21 src/threads/PrimeThreads/primeserver.h

[ . . . ]

private slots:
    void handleWatcherFinished();
    void doConcurrent();

private:
    bool m_concurrent;
    int m_generateTime;   1
    QFutureWatcher<void> m_watcher;
};
```

1 Time spent generating input data.