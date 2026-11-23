# FIGURE 14-1 Interface for the polymorphic stack abstraction

```
/*
 * File: stack.h
 *
 * This interface exports the Stack class, which implements a collection
 * that processes values in a last-in/first-out (LIFO) order.
 */

#ifndef _stack_h
#define _stack_h

/*
 * Class: Stack<ValueType>
 *
 * This class models a linear structure called a stack in which values are
 * added and removed only from one end. This discipline gives rise to a
 * last-in/first-out behavior (LIFO) that is the defining feature of
 * stacks. The fundamental stack operations are push (add to top) and pop
 * (remove from top).
 */

template <typename ValueType>
class Stack {
   public:
/*
 * Constructor: Stack
 * Usage: Stack<ValueType> stack;
 * ------------------------------
 * Initializes a new empty stack.
 */

   Stack();

/*
 * Destructor: ~Stack
 * Usage: (usually implicit)
 * --------------------------
 * Frees any heap storage associated with this stack.
 */

   ~Stack();

/*
 * Method: size
 * Usage: int n = stack.size();
 * ------------------------------
 * Returns the number of values in this stack.
 */

   int size();
```