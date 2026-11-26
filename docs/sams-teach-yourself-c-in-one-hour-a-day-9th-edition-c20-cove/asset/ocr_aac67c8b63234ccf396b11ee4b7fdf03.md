| Function | Description | Example |
|---|---|---|
| push() | Inserts an element at the top of the stack | numsInStack.push(25); |
| pop() | Removes the element at the top of the stack | numsInStack.pop(); |
| empty() | Tests whether the stack is empty; returns bool | if (numsInStack.empty()) DoSomething(); |
| size() | Returns the number of elements in the stack | size_t numElements = numsInStack.size(); |
| top() | Gets a reference to the topmost element in the stack | cout << "Element at the top = " << numsInStack.top(); |

As the table indicates, the public member functions of the stack expose only methods that allow insertion and removal at positions that are compliant with a stack's behavior. That is, even though the underlying container might be a deque, a vector, or a list, the functionality of that container has not been revealed to enforce the behavioral characteristics of a stack.

# Insertion and Removal at the Top, Using push() and pop()

Insertion of elements is done by using the member method stack<T2>::push():

```
numsInStack.push(25); // 25 is atop the stack
```

The stack, by definition, allows access to elements at the top. You use the member method top():

```
cout << numsInStack.top() << endl;
```