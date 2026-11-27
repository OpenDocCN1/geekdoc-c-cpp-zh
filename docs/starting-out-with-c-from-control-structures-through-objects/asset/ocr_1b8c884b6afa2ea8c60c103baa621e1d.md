# # 18.3 The STL stack Container

**CONCEPT:** The Standard Template Library offers a stack template, which may be implemented as a vector, a list, or a deque.

VideoNote Storing Objects in an STL stack

So far, the STL containers you have learned about are vectors and lists. The STL stack container may be implemented as a vector or a list. (It may also be implemented as a deque, which you will learn about later in this chapter. Because the stack container is used to adapt these other containers, it is often referred to as a container adapter.

Here are examples of how to define a stack of ints, implemented as a vector, a list, and a deque.

```
stack <int, vector<int> > iStack; // Vector stack
stack <int, list<int> > iStack; // List stack
stack <int > iStack; // Default – deque stack
```

> **NOTE:** Be sure to put spaces between the angled brackets that appear next to each other. This will prevent the compiler from mistaking >> for the stream extraction operator, >>.

Table 18-3 lists and describes some of the stack template's member functions.

| Member Function | Examples and Description |
| :--- | :--- |
| empty | `if ( myStack.empty() )` The empty member function returns true if the stack is empty. If the stack has elements, it returns false. |
| pop | `myStack.pop();` The pop function removes the element at the top of the stack. |
| push | `myStack.push( x );` The push function pushes an element with the value x onto the stack. |
| size | `cout << myStack.size() << endl;` The size function returns the number of elements in the list. |
| top | `x = myStack.top();` The top function returns a reference to the element at the top of the stack. |

> **NOTE:** The pop function in the stack template does not retrieve the value from the top of the stack, it only removes it. To retrieve the value, you must call the top function first.

Program 18-6 is a driver that demonstrates an STL stack implemented as a vector.