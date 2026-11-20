The base container can be any sequence container that supports the operations back(), push_back(), and pop_back(). You could define a stack base on a list like this:

```
stack<string, list<string>> names;
```

The first template type argument is the element type, as before, and the second is the container type to be used as a base for the stack.

There are only five operations available with a stack<T> container, and they are shown in the following table.

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| top() | Returns a reference to the element at the top of the stack. If the stack is empty, then the value returned is undefined. You can assign the reference returned to a const or non-const reference and if it is assigned to the latter, you can modify the object in the stack. |
| push() | Adds the element specified by the argument to the top of the stack. |
| pop() | Removes the element at the top of the stack. |
| size() | Returns the number of elements in the stack. |
| empty() | Returns true if the stack is empty and false otherwise. |

As with the other containers provided through container adapters, you cannot use iterators to access the contents of a stack.

Let's see a stack working in another example.

# TRY IT OUT Using a Stack Container

This example stores Person objects in a stack. The Person class is the same as in the previous example, so I won't repeat the code here.

![](bbox=[0.1, 0.72, 0.15, 0.78])

```
// Ex10_09.cpp
// Exercising a stack container
#include <iostream>
#include <istream>
#include <stack>
#include <list>
#include "Person.h"
using std::cin;
using std::cout;
using std::endl;
using std::stack;
using std::list;

int main()
```