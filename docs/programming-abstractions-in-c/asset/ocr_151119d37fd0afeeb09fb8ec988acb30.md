# FIGURE A-19 The queue.h interface (page 3 of 3)

```
/* Method: peek
 * Usage: ValueType first = queue_peek();
 *
 * Returns the first value in the queue, without removing it. For
 * compatibility with the STL classes, this method is also exported under
 * the name front, in which case it returns the value by reference.
 */
ValueType peek() const;

/* Method: front
 * Usage: ValueType first = queue.front();
 *
 * Returns the first value in the queue by reference.
 */
ValueType & front();

/* Method: back
 * Usage: ValueType last = queue.back();
 *
 * Returns the last value in the queue by reference.
 */
ValueType & back();

#include "private/queuepriv.h"
};

#include "private/queueimpl.cpp"
#endif
```