# FIGURE 14-10 Contents of the queueimpl.cpp file for the list-based queue (continued)

```
```cpp
/* Implementation notes: enqueue
 *
 * This method allocates a new list cell and chains it in at the tail of
 * the queue. If the queue is currently empty, the new cell must also
 * become the head pointer in the queue.
 */
template <typename ValueType>
void Queue<ValueType>::enqueue(ValueType elem) {
    Cell *cell = new Cell;
    cell->data = elem;
    cell->link = NULL;
    if (head == NULL) {
        head = cell;
    } else {
        tail->link = cell;
    }
    tail = cell;
    count++;
}
```
```

```
```cpp
/* Implementation notes: dequeue, peek
 *
 * These methods must check for an empty queue and report an error if
 * there is no first element. The dequeue method must also check for
 * the case in which the queue becomes empty and set both the head
 * and tail pointers to NULL.
 */
template <typename ValueType>
ValueType Queue<ValueType>::dequeue() {
    if (isEmpty()) error("dequeue: Attempting to dequeue an empty queue");
    Cell *cell = head;
    ValueType result = cell->data;
    head = cell->link;
    if (head == NULL) tail = NULL;
    count--;
    delete cell;
    return result;
}
```
```

```
```cpp
template <typename ValueType>
ValueType Queue<ValueType>::peek() {
    if (isEmpty()) error("peek: Attempting to peek at an empty queue");
    return head->data;
}

#endif
```
```