# FIGURE A-26 The thread.h interface (page 1 of 4)

```
/* File: thread.h
 * This interface exports a simple, platform-independent thread
 * abstraction, along with simple tools for concurrency control.
 */
#ifndef _thread_h
#define _thread_h

#include <string>

/* Forward definition * /
class Lock;

/* Class: Thread
 * The Thread class encapsulates a lightweight process running in the same
 * address space as the creator.  The class itself is opaque and is
 * manipulated by top-level functions as illustrated in the following
 * paradigm:
 *
 *   Thread child = fork(fn);
 *   ... code for the parent thread . . .
 *   join(child);
 *
 * This code calls fn so that it runs in parallel with the parent code.
 */
class Thread {
public:
/* Constructor: Thread
 * Usage: Thread thread;
 * ------------------
 * Creates an inactive thread variable that will typically be overwritten
 * by the result of a fork call.
 */
Thread();

/* Destructor: ~Thread
 * Usage: (usually implicit)
 * --------------------------
 * Frees any dynamic storage associated with the thread.
 */
~Thread();
```