
#pragma omp parallel
{
    ...
#pragma omp sections
}
// OR
#pragma omp parallel sections
{
    ...
}
```

The individual blocks that make up a `sections` directive are defined by embedding one or more `section` directives:

```cpp
#pragma omp parallel sections
{
#pragma omp section
{
    // concurrent block 0
    ...
}
#pragma omp section
{
    // concurrent block M-1
}
}
```

The `sections` directive can have the same optional clauses as the `parallel` directive, e.g., `shared`, `private`, `num_threads`, etc. The included `section` directives cannot have any clauses, so any required clause additions should be done at the `sections` level.

When OpenMP processes a `sections` directive, it starts a number of threads that execute the section blocks concurrently. The assignment of sections to threads is implementation-specific. There is no restriction between the team size and the number of sections. If the team is bigger than the number of sections, some teams will remain idle, whereas if the number of sections exceeds the size of the team, there will be an OpenMP implementation-specific mapping of sections to threads. There is an implicit barrier at the end of a `sections` block, which means that the statements following it will execute only when all individual `section` blocks are complete.

In the following section we solve the producers-consumers problem, as an application of the `sections` directive.

### 8.5.1.1 Producers-consumers in OpenMP

The problem setting is thoroughly established in Section 3.7.1, where we also summarize the semaphore-based solution guidelines (see Table 3.2). OpenMP provides its own implementations of a binary semaphore in the form of the `omp_lock_t` and `omp_nest_lock_t` data types. The two types of locks provided are simple and nestable. The latter is the same as a recursive lock, i.e., a lock that can be locked multiple times by the same thread (for more details see Section 3.6).

A lock can be in three states: uninitialized, locked, and unlocked. OpenMP includes functions for initializing, setting (locking), unsetting (unlocking), testing, and destroying locks⁸:

```cpp
// Initializes an instance of the omp_lock_t structure. It should be
// called prior to any operations with a lock.
void omp_init_lock(omp_lock_t *lock);

// Destroys a lock. Cleanup call at the end of a lock’s use.
void omp_destroy_lock(omp_lock_t *lock);

// Acquires a lock. This is a blocking call.
void omp_set_lock(omp_lock_t *lock);

// Releases a lock. This is a non-blocking call.
void omp_unset_lock(omp_lock_t *lock);

// Acquires the lock and returns true if the lock is unlocked.
// Otherwise, false is returned. This is a non-blocking call.
int omp_test_lock(omp_lock_t *lock);
```

However, the omission of a general/counting semaphore implementation is a weak point of the standard. Fortunately, we can utilize the semaphore class that is discussed in Section 3.9.3.

An alternative is to combine OpenMP with the Qt library. This combination would allow us to use the former for thread management, while taking advantage of the rich library of classes provided by the latter. The only requirement is the inclusion of the `-fopenmp` flag in the compiler switches as specified in the Qt’s project file. The following example, with the addition of the `QMAKE_CXXFLAGS` and `QMAKE_LFLAGS` lines, accomplishes just that:

```
SOURCES += prodcons.cpp
TARGET = prodcons
CONFIG += at
QMAKE_CXXFLAGS += -fopenmp
QMAKE_LFLAGS += -fopenmp
```

The following code presents a single-producer, multiple-consumers-based program for integrating a function. As discussed in Section 3.7.1, a semaphore-based solution requires two counting semaphores for safely counting space and available items in the shared buffer, and one binary semaphore for coordinating consumer access to the “output” index (variable out):

Listing 8.19: Multi-threaded integration of a function using the sections directive. The producer thread uses “messages” to terminate the consumer threads. Each of the “parties” (producer or consumer) to the program has its own dedicated section.

```cpp
// File : prod_cons/prodCons.cpp
// ...
#include <omp.h>
#include <mutex>
#include "semaphore.h"

using namespace std;

const int BUFFSIZE = 10;
const double LOWERLIMIT = 0;
const double UPPERLIMIT = 10;

// const int NUMCONSUMERS = 2;

//
struct Slice
{
double start;
double end;
int divisions;
};

double func (double x)
{
return fabs (sin (x));
}

//
void integCalc (shared_ptr < vector < Slice > > buffer, semaphore & buffSlots, semaphore & avail, mutex & l, int &out, mutex & resLock, double &res)
{
while (1)
{
avail.acquire (); // wait for an available item
l.lock ();
// take the item out
double st = buffer->at (out).start;
double en = buffer->at (out).end;
double div = buffer->at (out).divisions;
out = (out + 1) % BUFFSIZE; // update the out index
l.unlock ();
buffSlots.release (); // signal for a new empty slot

if (div == 0)
break; // exit

// calculate area
double localRes = 0;
double step = (en - st) / div;
double x;
// st;
x = localRes = func (st) + func (en);
localRes /= 2;
for (int i = 1; i < div; i++)
{
x += step;
localRes += func (x);
}
localRes *= step;

// add it to result
resLock.lock ();
res += localRes;
resLock.unlock ();
}

//________________________________________________
int main (int argc, char **argv)
{
if (argc == 1)
{
cerr << "Usage " << argv[0] << " #jobs\n";
exit (1);
}

int J = atoi (argv[1]);
shared_ptr < vector < Slice > > buffer = make_shared < vector < Slice > > (BUFFSIZE);
int S = 0, out = 0;
semaphore avail, buffSlots (BUFFSIZE);
mutex integralLock;
double integral = 0;
#pragma omp parallel sections default(none) \
shared(buffer, in, out, \
avail, buffSlots, \
integralLock, integral, J)
{
// producer part
#pragma omp section
{
// producer thread, responsible for handing out 'jobs'
double divlen = (UPPERLIMIT - LOWERLIMIT) / J;
double st, end = LOWERLIMIT;
for (int i = 0; i < J; i++)
{
st = end;
end += divlen;
if (i == J - 1)
end = UPPERLIMIT;

buffSlots.acquire ();
buffer->at(in).start = st;
buffer->at(in).end = end;
buffer->at(in).divisions = 1000;
in = (in + 1) % BUFFSIZE;
avail.release ();
}

// put termination sentinels in buffer
for (int i = 0; i < NUMCONSUMERS; i++)
{
buffSlots.acquire ();
buffer->at(in).divisions = 0;
in = (in + 1) % BUFFSIZE;
avail.release ();
}
}

// 1st consumer part
#pragma omp section
{
integCalc (buffer, buffSlots, avail, l, out, integralLock, integral);
}

// 2nd consumer part
#pragma omp section
{
integCalc (buffer, buffSlots, avail, l, out, integralLock, integral);
}

cout << "Result is : " << integral << endl;
return 0;
}
```

The above program follows the same guidelines for load assignment/balancing and termination as Listing 3.15, allowing direct comparison between the C++ and OpenMP solutions. The key points of the above program are:

- The parallel region is enclosed in the block between lines 85 and 129, headed by the sections directive. The items to be shared between the producer and consumer threads are explicitly listed in the shared clause of line 82. This would include even std::cout, if it were to be used.

- As in Listing 3.15, we have a producer thread that generates a sequence of `Slice` structure instances, each representing a part of the integration range. These are deposited in a shared buffer. The producer thread runs the block between lines 87 and 115. The producer thread also flags the end of the computation to the consumer threads, by enqueuing `Slice` instances with the number of divisions set to 0.

- In the C++ program of Listing 3.15, the main thread also serves as a producer. In the above program, the OpenMP runtime selects the team thread that will execute the producer section.

- The consumer threads have to be explicitly listed as separate `section`-headed blocks. As such, we do not have the flexibility of dynamically specifying the number of consumer threads, as we did in the C++ version.

- To shorten the consumer section parts, the consumer code is delegated to the `integCalc()` function of lines 28–65. All the data items that need to be shared between the threads (e.g., semaphores, indices, the data buffer, etc.) are passed by reference to the function.

- The code in function `integCalc()` is an almost verbatim copy of the consumer thread code of Listing 3.15. The consumer threads keep retrieving `Slice` instances from the shared buffer, calculating the corresponding area (lines 47–58) and accumulating the results in a shared variable that is accessed inside a critical section (lines 61–63). The function terminates upon retrieving a `Slice` structure with the number of divisions set to zero (lines 43–44).

- The critical section of lines 61–63 could also be established with a `critical` directive as:

```cpp
#pragma omp critical
 res += localRes;
```

- The shared buffer is allocated as a `shared_ptr` to a vector of `Slice` instances (line 76). The vector size is fixed upon construction to `BUFFSIZE` elements.

The need to have multiple `section` blocks, even if the desired threads are supposed to execute the same code, is a shortcoming of the `sections` work-sharing construct. A solution to this problem exists, and it is described in the next section.

## 8.5.2 The task directive

The `task` directive was originally introduced as part of the OpenMP 3.0 standard. OpenMP has been always working internally with “tasks,” the name referring to entities consisting of:

- Code: a block of statements designated to be executed concurrently.
- Data: a set of variables/data owned by the task (e.g., local variables).
- Thread reference: references the thread (if any) executing the task.

OpenMP performs two activities related to tasks:
