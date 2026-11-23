# FIGURE A-19 The queue.h interface (page 2 of 3)

```
/*
 * Method: size
 * Usage: int n = queue.size();
 * ------------------------------
 * Returns the number of values in the queue.
 */
int size() const;

/*
 * Method: isEmpty
 * Usage: if (queue.isEmpty()) . . .
 * ------------------------------
 * Returns true if the queue contains no elements.
 */
bool isEmpty() const;

/*
 * Method: clear
 * Usage: queue.clear();
 * ------------------------------
 * Removes all elements from the queue.
 */
void clear();

/*
 * Method: enqueue
 * Usage: queue.enqueue(value);
 * ------------------------------
 * Adds value to the end of the queue.
 */
void enqueue(ValueType value);

/*
 * Method: dequeue
 * Usage: ValueType first = queue.dequeue();
 * ------------------------------
 * Removes and returns the first item in the queue.
 */
ValueType dequeue();
```