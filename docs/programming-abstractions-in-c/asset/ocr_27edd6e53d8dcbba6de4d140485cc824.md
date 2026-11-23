# FIGURE 12-5 Implementation of the CharStack class

```
/*
 * File: charstack.cpp
 *
 * This file implements the CharStack class.
 */
#include "charstack.h"
#include "error.h"
#include "namespace.h";
/*
 * Constant: INITIAL_CAPACITY
 *
 * This constant defines the initial allocated size of the dynamic
 * array used to hold the elements. If the stack grows beyond its
 * capacity, the implementation doubles the allocated size.
 */
const int INITIAL_CAPACITY = 10;
/*
 * Implementation notes: CharStack constructor
 * ------------------------------------------
 * The constructor must allocate the array storage for the stack elements
 * and initialize the fields of the object.
 */
CharStack::CharStack() {
 capacity = INITIAL_CAPACITY;
 array = new char[capacity];
 count = 0;
}
/*
 * Implementation notes: ~CharStack
 * -------------------------------
 * The destructor frees any heap memory allocated by the class, which
 * is just the dynamic array of elements.
 */
CharStack::~CharStack() {
 delete[] array;
}
int CharStack::size() {
 return count;
}
bool CharStack::isEmpty() {
 return count == 0;
}
void CharStack::clear() {
 count = 0;
}
```