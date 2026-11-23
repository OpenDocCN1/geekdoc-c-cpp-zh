# FIGURE 14-7 Contents of the queuepriv.h file for the array-based queue

```
/* File: queuepriv.h
 * This file contains the private section of the array-based queue.
 */

/* Implementation notes: Queue data structure
 * The array-based queue stores the elements in successive index
 * positions in an array, just as a stack does. What makes the
 * queue structure more complex is the need to avoid shifting
 * elements as the queue expands and contracts. In the array
 * model, this goal is achieved by keeping track of both the
 * head and tail indices. The tail index increases by one each
 * time an element is enqueued, and the head index increases by
 * one each time an element is dequeued. Each index therefore
 * marches steadily through the allocated array and will
 * eventually reach the end. Rather than allocate new memory,
 * this implementation lets each index wrap around back to the
 * beginning as if the ends of the array of elements were joined
 * to form a circle. This representation is called a ring buffer.
 * The elements of the queue are stored in a dynamic array of
 * the specified element type. If the space in the array is ever
 * exhausted, the implementation reallocates the array capacity.
 * Note that the queue capacity is always one more than there will
 * ever be stored elements in the array. If the queue is allowed to
 * fill completely, the head and tail indices will have the same
 * value, and the queue will appear empty.
 */

private:
    static const int INITIAL_CAPACITY = 10;

/* Instance variables */
    ValueType *array;         /* A dynamic array of the elements     */
    int capacity;             /* The allocated size of the array     */
    int head;                 /* The index of the head of the queue  */
    int tail;                 /* The index of the tail of the queue  */

/* Private method prototypes */
    void expandCapacity();

/* Make it illegal to copy queues */
    Queue(const Queue & value) { }
    const Queue & operator=(const Queue & rhs) { return *this; }
```