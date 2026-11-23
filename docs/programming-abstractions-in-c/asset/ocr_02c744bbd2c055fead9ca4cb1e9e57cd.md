# FIGURE A-26 The thread.h interface (page 2 of 4)

```
/* Method: toString
 * Usage: string str = thread.toString();
 * ------------------------------
 * Converts the thread to a string.
 */
std::string toString();

#include "private/threadpriv.h"
};

/* Function: fork
 * Usage: Thread child = fork(fn);
 *        Thread child = fork(fn, data);
 * ------------------------------
 * Creates a child thread that calls fn in an address space shared with the
 * current thread.  The second form makes it possible to pass an argument
 * to fn, which may be of any type.
 */
Thread fork(void (*fn)());

template <typename ClientType>
Thread fork(void (*fn)(ClientType & data), ClientType & data);

/* Function: join
 * Usage: join(thread);
 * ------------------------------
 * Waits for the specified thread to finish before proceeding.
 */
void join(Thread & thread);

/* Function: yield
 * Usage: yield();
 * ------------------------------
 * Yields the processor to allow another thread to run.
 */
void yield();

/* Function: getCurrentThread
 * Usage: Thread self = getCurrentThread();
 * ------------------------------
 * Returns the currently executing thread.
 */
Thread getCurrentThread();
```