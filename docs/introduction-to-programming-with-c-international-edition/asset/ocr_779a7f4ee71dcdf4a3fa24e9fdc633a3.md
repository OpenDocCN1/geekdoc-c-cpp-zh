# 10.9 Case Study: The StackOfIntegers Class

This section designs a class for modeling stacks.

Recall that a stack is a data structure that holds data in a last-in, first-out fashion, as shown in Figure 10.15.

![](bbox=[0.35, 0.18, 0.75, 0.34])

FIGURE 10.15 A stack holds data in a last-in, first-out fashion.

Stacks have many applications. For example, the compiler uses a stack to process function invocations. When a function is invoked, its parameters and local variables are placed in an activation record that is pushed into a stack. When a function calls another function, the new function's parameters and local variables are placed in a new activation record that is pushed into the stack. When a function finishes its work and returns to its caller, its activation record is released from the stack.

You can define a class to model stacks. For simplicity, assume the stack holds the int values. So, name the stack class StackOfIntegers. The UML diagram for the class is shown in Figure 10.16.

| Member | Description |
|---|---|
| -elements[100]: int | An array to store integers in the stack. |
| -size: int | The number of integers in the stack. |
| +StackOfIntegers() | Constructs an empty stack. |
| +isEmpty(): bool const | Returns true if the stack is empty |
| +peek(): int const | Returns the integer at the top of the stack without removing it from the stack. |
| +push(value: int): void | Stores an integer into the top of the stack. |
| +pop(): int | Removes the integer at the top of the stack and returns it. |
| +getSize(): int const | Returns the number of elements in the stack. |

FIGURE 10.16 The StackOfIntegers class encapsulates the stack storage and provides the operations for manipulating the stack.

Suppose that the class is available, as defined in Listing 10.14. Let us write a test program in Listing 10.15 that uses the class to create a stack (line 7), stores ten integers 0, 1, 2, ..., and 9 (lines 9-10), and displays them in reverse order (lines 12-13).

# LISTING 10.14 StackOfIntegers.h

```
#ifndef STACK_H
#define STACK_H


```