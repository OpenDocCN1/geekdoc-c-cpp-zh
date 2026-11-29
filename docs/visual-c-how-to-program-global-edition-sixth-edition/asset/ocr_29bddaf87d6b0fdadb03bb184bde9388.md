by a type-parameter list (line 5) and, optionally, one or more constraints on its type parameter. Type parameter T represents the element type the Stack will manipulate. As with generic methods, the type-parameter list of a generic class can have one or more type parameters separated by commas. (You’ll create a generic class with three type parameters in Exercise 20.11.) Type parameter T is used throughout the Stack class declaration (Fig. 20.5) to represent the element type. Class Stack declares variable elements as an array of type T (line 8). This array (created at line 25) will store Stack’s elements. [Note: This example implements a Stack as an array. As you’ll see in Chapter 19, Stacks also are commonly implemented as constrained versions of linked lists.]

```
1 // Fig. 20.5: Stack.cs
2 // Generic class Stack.
3
4 using System;
5
6 public class Stack<T>
7 {
8    private int top; // location of the top element
9    private T[] elements; // array that stores stack elements
10
11    // parameterless constructor creates a stack of the default size
12    public Stack()
13    : this(10) // default stack size
14    {
15    // empty constructor; calls constructor at line 18 to perform init
16    }
17
18    // constructor creates a stack of the specified number of elements
19    public Stack(int stackSize)
20    {
21    if (stackSize < 0) // validate stackSize
22    {
23    throw new ArgumentException("Stack size must be positive.");
24    }
25
26    elements = new T[stackSize]; // create stackSize elements
27    top = -1; // stack initially empty
28    }
29
30    // push element onto the stack; if unsuccessful,
31    public void Push(T pushValue)
32    {
33    if (top == elements.Length - 1) // stack is full
34    {
35    throw new FullStackException(
36    "Stack is full, cannot push {pushValue}");
37    }
38
39    ++top; // increment top
40    elements[top] = pushValue; // place pushValue on stack
41    }
```