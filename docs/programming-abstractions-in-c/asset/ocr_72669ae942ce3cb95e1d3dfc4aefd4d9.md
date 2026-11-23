# FIGURE 14-8 Contents of the queueImpl.cpp file for the array-based queue (continued)

```
/*
 * Implementation notes: isEmpty
 *
 * The queue is empty whenever the head and tail pointers are equal.  Note
 * that this interpretation means that the queue cannot be allowed to fill
 * the capacity entirely and must always leave one unused space.
 */

template <typename ValueType>
bool Queue<ValueType>::isEmpty() {
   return head == tail;
}

/*
 * Implementation notes: clear
 *
 * The clear method need not take account of where in the ring buffer any
 * existing data is stored and can simply reset the head and tail indices.
 */

template <typename ValueType>
void Queue<ValueType>::clear() {
   head = tail = 0;
}

/*
 * Implementation notes: enqueue
 *
 * This method must first check to see whether there is enough room for
 * the element and expand the array storage if necessary.  Because it is
 * otherwise impossible to differentiate the case when a queue is empty
 * from when it is completely full, this implementation expands the
 * queue when the size is one less than the capacity.
 */

template <typename ValueType>
void Queue<ValueType>::enqueue(ValueType elem) {
   if (size() == capacity - 1) expandCapacity();
   array[tail] = elem;
   tail = (tail + 1) % capacity;
}
```