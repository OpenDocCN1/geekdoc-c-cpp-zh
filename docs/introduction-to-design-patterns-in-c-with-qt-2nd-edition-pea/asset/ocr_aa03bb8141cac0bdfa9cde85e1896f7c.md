# 1 Time spent generating input data.

The PrimeServer creates PrimeThreads (consumers) to do the actual work. Child PrimeThreads are created and started in Example 17.15.

# EXAMPLE 17.15 src/threads/PrimeThreads/primeserver.cpp

```
void PrimeServer::
doCalc(int numThreads, int highestPrime, bool concurrent) {
    m_isRunning = true;
    m_numThreads = numThreads;
    m_concurrent = concurrent;
    m_highestPrime = highestPrime;
    m_primes.clear();
    m_primes << 2 << 3;
    m_threads.clear();
    m_nextNumber = 3;
    m_timer.start();
    if (concurrent) {
        for (int i = 0; i < m_numThreads; ++i) {
            PrimeThread *pt = new PrimeThread(this);
            connect(pt, SIGNAL(finished()), this,
                    SLOT(handleThreadFinished()));
            m_threads << pt;
            pt->start();
        }
    } else doConcurrent();
}
```

+   1 Child thread is not started yet.
+   2 Child thread executes run().

PrimeThread, shown in Example 17.16, is a custom QThread that overrides run().

# EXAMPLE 17.16 src/threads/PrimeThreads/primethread.h

```
#ifndef PRIMETHREAD_H
#define PRIMETHREAD_H

#include <QThread>

#include "primeserver.h"
```