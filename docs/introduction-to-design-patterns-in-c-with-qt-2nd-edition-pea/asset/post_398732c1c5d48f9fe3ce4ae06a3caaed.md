
A **thread-safe** object is one that can be accessed concurrently by multiple threads and is guaranteed to be in a “valid” state. QObjects are not thread safe by default. To make an object thread safe, there are a number of approaches to take. Some are listed here, but we recommend the Qt Thread Support documentation¹ for further details.

- 1. QMutex, for mutual exclusion, along with QMutexLocker, enables an individual thread T to protect (lock) an object or a section of code so that no other thread can access it until T releases (unlocks) it.
- 2. QWaitCondition, combined with QMutex, can be used to put a thread into a non-busy block state where it can wait for another thread to wake it up.
- 3. A QSemaphore is a more generalized QMutex for situations where a thread may need to lock more than one resource before doing its work. Semaphores may make it possible to ensure that a thread locks resources only when enough are available for it to do its job.

There are more examples demonstrating how to use QtConcurrent in the Qt examples: $QTDIR/examples/qtconcurrent.

## volatile Correctness

volatile, like const, can be used by the compiler to enforce a certain degree of thread safety in your program. When an object is volatile, only methods marked volatile can be called on it. volatile is used in Qt to implement some atomic operations, which in turn are used to implement higher-level locking structures such as QMutex, QSharedPointer, and QReadWriteLock. More info about volatile can be found in the following two articles.

- • “Using Volatile with User Defined Types”¹²
- • “Volatile Almost Useless for Multithreaded Programming”¹³

## 17.2.2 Parallel Prime Number Calculators

This section presents two different approaches to calculating prime numbers, while sharing work across multiple threads.

The first approach is a producer-consumer model, with a mediator object that is responsible for collecting the results.

Example 17.14 shows a producer class, PrimeServer.

### EXAMPLE 17.14 src/threads/PrimeThreads/primeserver.h

```
{ . . . }
class PrimeServer : public QObject
{
    Q_OBJECT
public:
    explicit PrimeServer(QObject* parent = 0);
    void doCalc(int numThreads, int highestPrime, bool concurrent = false);
    int nextNumberToCheck();
    void foundPrime(int);
    bool isRunning() const;
public slots:
    void cancel();
private slots:
    void handleThreadFinished();
signals:
    void results(QString);
private:
    int m_numThreads;
    bool m_isRunning;
    QList<int> m_primes;
    int m_nextNumber;
    int m_highestPrime;
    QTime m_timer;
    QMutex m_nextMutex;
    QMutex m_listMutex;
    QSet<QObject*> m_threads;
private slots:
    void handleWatcherFinished();
    void doConcurrent();
private:
    bool m_concurrent;
    int m_generateTime;
    QFutureWatcher<void> m_watcher;
};
{ . . . }
```

1 Time spent generating input data.

The PrimeServer creates PrimeThreads (consumers) to do the actual work. Child PrimeThreads are created and started in Example 17.15.

### EXAMPLE 17.15 src/threads/PrimeThreads/primeserver.cpp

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

- 1 Child thread is not started yet.
- 2 Child thread executes run().

PrimeThread, shown in Example 17.16, is a custom QThread that overrides run().

### EXAMPLE 17.16 src/threads/PrimeThreads/primethread.h

```
#ifndef PRIMETHREAD_H
#define PRIMETHREAD_H

#include <QThread>

#include "primeserver.h"

class PrimeThread : public QThread
{
    Q_OBJECT

public:
    explicit PrimeThread(PrimeServer *parent);
    void run();

private:
    PrimeServer *m_server;

};

#endif // PRIMETHREAD_H
```

1 Required override.

The run() method, shown in Example 17.17, is doing a single prime number test between two method calls to the QMutexLocker methods of PrimeServer, in a tight loop.

### EXAMPLE 17.17 src/threads/PrimeThreads/primethread.cpp

```
[ . . . ]
PrimeThread::PrimeThread(PrimeServer *parent)
    : QThread(parent), m_server(parent) { }

void PrimeThread::run() {
    int numToCheck = m_server->nextNumberToCheck();
    while (numToCheck != -1) {
        if (isPrime(numToCheck))
            m_server->foundPrime(numToCheck);
        numToCheck = m_server->nextNumberToCheck();
    }
}

[ . . . ]
```

PrimeServer locks a QMutex via a QMutexLocker, which safely locks and unlocks its QMutex as the program enters and leaves the enclosing block scope, as shown in Example 17.18. Originally, this program used a single mutex to protect both methods, but because the data accessed is independent, you can increase parallelism possibilities by using independent mutexes for each method.

### EXAMPLE 17.18 src/threads/PrimeThreads/primeserver.cpp

```
[ . . . ]

int PrimeServer::nextNumberToCheck() {
    QMutexLocker locker(&m_nextMutex);
    if (m_nextNumber >= m_highestPrime) {
        return -1;
    }
    else {
        m_nextNumber += 2;
        return m_nextNumber;
    }
}

void PrimeServer::foundPrime(int pn) {
    QMutexLocker locker(&m_listMutex);
    m_primes << pn;
}
```

- 1 Scope-based mutex works from multiple return points.
- 2 This method also must be made thread safe.

These methods are thread safe because simultaneous calls from multiple threads block one another. This is one way of serializing access to critical shared data.

### EXAMPLE 17.19 src/threads/PrimeThreads/primeserver.cpp

```
[ . . . ]

void PrimeServer::cancel() {
    QMutexLocker locker(&m_nextMutex);
    m_nextNumber = m_highestPrime+1;
}
```

The cancel method, shown in Example 17.19 is meant to be called in a non-blocking way, so that a GUI can continue responding to events while the PrimeThread safely exits its loop and returns from run().

In Example 17.20, the server cleans up each finished thread and reports the results when all of them have finished. It uses QObject::sender() to obtain the signal sender and deletes it safely with deleteLater(). This is a recommended and safe way to terminate and clean up threads.

### EXAMPLE 17.20 src/threads/PrimeThreads/primeserver.cpp

```
void PrimeServer::handleThreadFinished() {
    QObject* pt = sender();
    m_threads.remove(pt);
    pt->deleteLater();
    if (m_threads.isEmpty()) {
        int numPrimes = m_primes.length();
        QString result = QString::tr("%1 mutex'd %2 primes in %3"
            ".%1 seconds.").arg(m_numThreads)
            .arg(numPrimes).arg(m_timer.elapsed());
        QString r2 = QString::tr(" %1 kp/s")
            .arg(numPrimes / m_timer.elapsed());
        qDebug() << result << r2;
        emit results(result + r2);
        m_isRunning = false;
    }
}
```

- 1. The QThread is our sender.
- 2. Others are still running.

Some results from testing 100,000,000 numbers are summarized in Figure 17.6. The line marked `mutex'd` shows the speedup factor observed from running the producer-consumer algorithm above with n worker threads. As you can see, the best speedup factor we have is at 3, and the performance goes down after that. This could because there is also a producer thread that could be quite busy and not counted in the graph.

![](img/12fdd2321a174fc4308428425c32fe0d_560_0.png)

FIGURE 17.6 Speedup Factor of PrimeThreads

The other line marked QtConcurrent shows almost optimal speedup factors (1:1) as we reach 4 threads on a 4-core system, and no noticeable degradation as we increase the number of threads beyond that. This is from using the same isPrime() function concurrently, in Example 17.22.

This graph is focused on relative speedup factors compared to the same algorithm running with a single thread, but what it does show is the absolute speeds. If you try running the example, you will find that the QtConcurrent approach runs at least 10 times faster overall, in all tests.

The efficiency of a parallel algorithm depends on keeping all cores busy doing calculations, rather than waiting for each other to synchronize. The more relative time is spent in synchronization points, the worse an algorithm performs as you add more threads.

## QtConcurrent Approach

Instead of creating and managing your own threads, you can use the QtConcurrent filter() algorithm to filter non-primes from a list of numbers. QtConcurrent algorithms automatically distribute the work across an arbitrary number of threads, as specified by the global QThreadPool. The algorithms accept a container and function pointer, or a functor, which gets performed on each item in the container.

Example 17.21 shows the data members used by the concurrent algorithm in PrimeServer. You can use a QFutureWatcher to perform non-busy waiting for the end of the calculation.

### EXAMPLE 17.21 src/threads/PrimeThreads/primeserver.h

```
[ . . . ]

private slots:
    void handleWatcherFinished();
    void doConcurrent();

private:
    bool m_concurrent;
    int m_generateTime;
    QFutureWatcher<void> m_watcher;
};
```

1 Time spent generating input data.
