# FIGURE 14-3 Contents of the stackImpl.cpp file for the polymorphic stack

```
```cpp
/* 
 * File:   stackImpl.cpp 
 * 
 * This file contains the array-based implementation of the 
 * Stack class. 
 */
#ifndef _stack_h
#include "error.h"
/* 
 * Implementation notes: Stack constructor 
 * The constructor must allocate the array storage for the stack elements 
 * and initialize the fields of the object. 
 */
template <typename ValueType>
Stack<ValueType>::Stack() {
    capacity = INITIAL_CAPACITY;
    array = new ValueType[capacity];
    count = 0;
}
/* 
 * Implementation notes: ~Stack 
 * The destructor frees any heap memory allocated by the class, which 
 * is just the dynamic array of elements. 
 */
template <typename ValueType>
Stack<ValueType>::~Stack() {
    delete[] array;
}
template <typename ValueType>
int Stack<ValueType>::size() {
    return count;
}
template <typename ValueType>
bool Stack<ValueType>::isEmpty() {
    return count == 0;
}
template <typename ValueType>
void Stack<ValueType>::clear() {
    count = 0;
}
```
```