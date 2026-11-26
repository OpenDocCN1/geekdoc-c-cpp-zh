

template <
    class elementType,
    class Container = deque<elementType>
> class Stack;

The parameter `elementType` is the type of object that is collected by the stack. The second template parameter, `Container`, is the stack's default underlying container implementation class. `std::deque` is the default for the stack's internal data storage and can be replaced by `std::vector` or `std::list`. Thus, the instantiation of a stack of integers looks like this:

```
std::stack<int> numsInStack;
```

If you want to create a stack of objects of any type, such as in the `Tuna`, you would use the following:

```
std::stack<Tuna> tunasInStack;
```

To create a stack that uses a different underlying container, use

```
std::stack<double, vector<double>> doublesStackedInVec;
```

Listing 24.1 demonstrates different instantiation techniques.

### Input

### Listing 24.1 Instantiating an STL Stack

```
0: #include <stack>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // A stack of integers
8:     stack<int> numsInStack;
9:
10:    // A stack of doubles
11:    stack <double> dblsInStack;
12:
13:    // A stack of doubles contained in a vector
14:    stack<double, vector<double>> doublesStackedInVec;
15:
16:    // initializing one stack to be a copy of another
17:    stack<int> numsInStackCopy(numsInStack);
18:
19:    return 0;
20: }
```

### Output

This code snippet produces no output

### Analysis

This example produces no output but demonstrates the template instantiation of the STL stack container. Lines 8 and 11 instantiate two stack objects to hold elements of type int and double, respectively. Line 14 also instantiates a stack of doubles but specifies a second template parameter—the type of collection class that the stack should use internally, a vector. If this second template parameter is not supplied, the stack automatically defaults to using std::deque instead. Finally, Line 17 demonstrates that one stack object can be constructed as a copy of another.

## Stack Member Functions

The stack, which adapts another container, such as a deque, list, or vector, implements its functionality by restricting the manner in which elements can be inserted or removed to supply a behavior that is expected strictly from a stack-like mechanism. Table 24.1 describes the public member functions of the stack class and demonstrates their use for a stack of integers.

Table 24.1 Popular Member Functions of std::stack

| Function | Description | Example |
|---|---|---|
| push() | Inserts an element at the top of the stack | numsInStack.push(25); |
| pop() | Removes the element at the top of the stack | numsInStack.pop(); |
| empty() | Tests whether the stack is empty; returns bool | if (numsInStack.empty()) DoSomething(); |
| size() | Returns the number of elements in the stack | size_t numElements = numsInStack.size(); |
| top() | Gets a reference to the topmost element in the stack | cout << "Element at the top = " << numsInStack.top(); |

As the table indicates, the public member functions of the stack expose only methods that allow insertion and removal at positions that are compliant with a stack's behavior. That is, even though the underlying container might be a deque, a vector, or a list, the functionality of that container has not been revealed to enforce the behavioral characteristics of a stack.

### Insertion and Removal at the Top, Using push() and pop()

Insertion of elements is done by using the member method stack<T2>::push():

```
numsInStack.push(25); // 25 is atop the stack
```

The stack, by definition, allows access to elements at the top. You use the member method top():

```
cout << numsInStack.top() << endl;
```

### Input

### Listing 24.2 Working with a Stack of Integers

```
0: #include <stack>
1: #include <iostream>
2: 
3: int main()
4: {
5:     using namespace std;
6:     stack<int> numsInStack;
7:     // push: insert values at top of the stack
8:     cout << "Pushing (25, 10, -1, 5) on stack in that order:\n";
9:     numsInStack.push(25);
10:    numsInStack.push(10);
11:    numsInStack.push(-1);
12:    numsInStack.push(5);
13:    
14:    cout << "Stack contains " << numsInStack.size() << " elements\n";
15:    while(numsInStack.size() != 0)
16:    {
17:        cout << "Popping topmost element: " << numsInStack.top() << endl;
18:        numsInStack.pop(); // pop: removes topmost element
19:    }
20:    
21:    if(numsInStack.empty()) // true: due to previous pop()s
22:        cout << "Popping all elements empties stack!\n";
23:    
24:    return 0;
25: }
```

### Output

Pushing (25, 10, -1, 5) on stack in that order:
Stack contains 4 elements
Popping topmost element: 5
Popping topmost element: -1
Popping topmost element: 10
Popping topmost element: 25
Popping all elements empties stack!

### Analysis

This example first inserts numbers into a stack of integers, numsInStack, by using the stack::push() function in Lines 9 through 13. It then proceeds to delete elements by using stack::pop(). As stack permits access to only the topmost element, an element at the top can be accessed using the member method stack::top(), as shown in Line 18. Elements can be deleted from the stack one at a time by using stack::pop(), as shown in Line 19. The while loop around it ensures that the pop() operation is repeated until the stack is empty. As you can see from the order of the elements that were popped, the element inserted last was popped first, demonstrating the typical LIFO behavior of a stack.

Listing 24.2 demonstrates five member functions of the stack class. Note that push_back() and insert(), which are available with all STL sequential containers used as underlying containers by the stack class, are not available as public member functions of a stack. The same is true of iterators that help you peek at elements that are not at the top of the container. The stack exposes only the element at the top and nothing else.

## Using the STL queue Class

In the STL, queue is a template class that requires the inclusion of the header <queue>. It is a generic class that allows insertion only at the end and removal of elements only at the front. A queue does not permit any access or inspection of elements in the middle; however, elements at the beginning and the end can be accessed. In a sense, std::queue is quite similar in behavior to a queue of people at the cashier in a supermarket.

## Instantiating a Queue

std::queue is defined as

```
template <
    class elementType,
    class Container = deque<elementType>
> class queue;
```

Here, elementType is the type of elements collected by the queue object. Container is the type of collection that the std::queue class uses to maintain its data. The std::list, vector, and deque are possible candidates for this template parameter, and deque is the default.

The simplest instantiation of a queue of integers would be the following:

```
std::queue<int> numsInQ;
```

If you want to create a queue containing elements of type double inside a std::list (instead of a deque, which is the default), use the following:

```
std::queue<double, list<double>> dblsQInList;
```

Just like a stack, a queue can also be instantiated as a copy of another queue:

```
std::queue<int> copyQ(numsQ);
```

### Input

### Listing 24.3 Instantiating an STL Queue

```
0: #include <queue>
1: #include <list>
2:
3: int main()
4: {
5: using namespace std;
6:
7: // A queue of integers
8: queue<int> numsQ;
9:
10: // A queue of doubles
11: queue <double> dblsQ;
12:
13: // A queue of doubles stored internally in a list
14: queue <double, list<double>> dblsQInList;
15:
16: // one queue created as a copy of another
17: queue<int> copyQ(numsQ);
18:
19: return 0;
20: }
```

### Output

This code snippet produces no output

### Analysis

This example demonstrates how the generic STL class `queue` can be instantiated to create a queue of integers, as shown in Line 8, or a queue for objects of type `double`, as shown in Line 11. `dblsQInList`, as instantiated in Line 14, is a queue that has explicitly specified in the second template parameter that the underlying container to be adapted should be a `std::list`. In the absence of the second template parameter, as in the first two queues, `std::deque` is used as the default underlying container for the contents of the queue.

