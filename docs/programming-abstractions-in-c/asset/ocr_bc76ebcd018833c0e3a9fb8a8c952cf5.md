# FIGURE 14-3 Contents of the stackImp1.cpp file for the polymorphic stack (continued)

```
/*
 * Implementation notes: push
 *
 * This function must first check to see whether there is enough room for
 * the value and expand the array storage if necessary.
 */
template <typename ValueType>
void Stack<ValueType>::push(ValueType ch) {
    if (count == capacity) expandCapacity();
    array[count++] = ch;
}

/*
 * Implementation notes: pop, peek
 *
 * These functions must check for an empty stack and report an
 * error if there is no top element.
 */
template <typename ValueType>
ValueType Stack<ValueType>::pop() {
    if (isEmpty()) error("pop: Attempting to pop an empty stack");
    return array[--count];
}

template <typename ValueType>
ValueType Stack<ValueType>::peek() {
    if (isEmpty()) error("peek: Attempting to peek at an empty stack");
    return array[count - 1];
}

/*
 * Implementation notes: expandCapacity
 *
 * This private method doubles the capacity of the elements array whenever
 * it runs out of space. To do so, it must copy the pointer to the old
 * array, allocate a new array with twice the capacity, copy the values
 * from the old array to the new one, and finally free the old storage.
 */
template <typename ValueType>
void Stack<ValueType>::expandCapacity() {
    ValueType *oldArray = array;
    capacity *= 2;
    array = new ValueType[capacity];
    for (int i = 0; i < count; i++) {
        array[i] = oldArray[i];
    }
    delete[] oldArray;
}
#endif
```