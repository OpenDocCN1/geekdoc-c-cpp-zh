
class if it provides a new interface for it. The purpose of the new interface is to make it more convenient to use the class for specialized tasks. Because the stack container is used to adapt the list, vector, and deque containers, it is often referred to as a container adapter.

Here are examples of how to declare a stack of ints, implemented as a vector, a list, and a deque.

```
stack< int, vector<int> > iStack; // Vector stack
stack< int, list<int> > iStack; // List stack
stack< int > iStack; // Deque stack (the default)
```

![](img/9245f44394d422ccff065269d9e9978e_1107_0.png)

> NOTE: Be sure to put spaces between the angled brackets that appear next to each other. This will prevent the compiler from mistaking >> for the stream extraction operator, >>.

Table 18-3 lists and describes some of the stack template's member functions.

| Member Function | Examples and Description |
|---|---|
| empty | if (myStack.empty()) The empty member function returns true if the stack is empty. It returns false if the stack has elements. |
| pop | myStack.pop(); The pop function removes the element at the top of the stack. |
| push | myStack.push(x); The push function pushes an element with the value x onto the stack. |
| size | cout << myStack.size() << endl; The size function returns the number of elements currently in the stack. |
| top | x = myStack.top(); The top function returns a reference to the element at the top of the stack. |

> NOTE: The pop function in the stack template does not retrieve the value from the top of the stack, it only removes it. To retrieve the value, you must call the top function first.

Program 18-4 is a driver that demonstrates an STL stack implemented as a vector.

## Program 18-4

```
// This program demonstrates the STL stack
// container adapter.
#include <iostream>
#include <vector>
#include <stack>
using namespace std;
int main()
{
stack<int, vector<int> > iStack;

for (int x = 2; x < 8; x += 2)
{
cout << "Pushing " << x << endl;
iStack.push(x);
}

cout << "The size of the stack is ";
cout << iStack.size() << endl;

// Print items and pop until the stack is empty
while (!iStack.empty())
{
cout << "Popping " << iStack.top() << endl;
iStack.pop();
}

return 0;
}
```

## Program Output

Pushing 2
Pushing 4
Pushing 6
The size of the stack is 3
Popping 6
Popping 4
Popping 2

## Checkpoint

- 18.1 Describe what LIFO means.
- 18.2 What is the difference between static and dynamic stacks? What advantages do dynamic stacks have over static stacks?
- 18.3 What are the two primary stack operations? Describe them both.
- 18.4 What STL types does the STL stack container adapt?

## 18.4 Introduction to the Queue ADT

CONCEPT: A queue is a data structure that stores and retrieves items in a first-in-first-out manner.

### Definition

Like a stack, a queue (pronounced “cue”) is a data structure that holds a sequence of elements. A queue, however, provides access to its elements in *first-in, first-out (FIFO)* order. The elements in a queue are processed like customers standing in a grocery checkout line: The first customer in line is the first one served.

### Application of Queues

Queue data structures are commonly used in computer operating systems. They are especially important in multiuser/multitasking environments where several users or tasks may be requesting the same resource simultaneously. Printing, for example, is controlled by a queue because only one document may be printed at a time. A queue is used to hold print jobs submitted by users of the system, while the printer services those jobs one at a time.

Communications software also uses queues to hold information received over networks and dial-up connections. Sometimes information is transmitted to a system faster than it can be processed, so it is placed in a queue when it is received.

### Static and Dynamic Queues

Queues, like stacks, can be implemented as arrays or linked lists. Dynamic queues offer the same advantages over static queues that dynamic stacks offer over static stacks. In fact, the primary difference between queues and stacks is the way data elements are accessed in each structure.

### Queue Operations

A queue has a front and a rear like a checkout line in a grocery store. This is illustrated in Figure 18-8. When an element is added to a queue, it is added to the rear. When an element is removed from a queue, it is removed from the front. The two primary queue operations are enqueuing and dequeuing. To enqueue means to insert an element at the rear of a queue, and to dequeue means to remove an element from the front of a queue. There are several algorithms for implementing these operations. We will begin by looking at the simplest.

### Figure 18-8

![](img/9245f44394d422ccff065269d9e9978e_1109_0.png)

Suppose we have an empty static integer queue that is capable of holding a maximum of three values. With that queue we execute the following enqueue operations:

```
enqueue(3);
enqueue(6);
enqueue(9);
```

Figure 18-9 illustrates the state of the queue after each of these enqueue operations.

### Figure 18-9

![](img/9245f44394d422ccff065269d9e9978e_1110_0.png)

Notice that the front index (which is a variable holding a subscript or perhaps a pointer) always references the same physical element. The rear index moves in the array as items are enqueued. Now let's see how dequeue operations are performed. Figure 18-10 illustrates the state of the queue after each of three consecutive dequeue operations.

### Figure 18-10

![](img/9245f44394d422ccff065269d9e9978e_1110_1.png)

In the dequeuing operation, the element at the front of the queue is removed. This is done by moving all the elements after it forward by one position. After the first dequeue operation, the value 3 is removed from the queue and the value 6 is at the front. After the second dequeue operation, the value 6 is removed and the value 9 is at the front. Notice that when only one value is stored in the queue, that value is at both the front and the rear.

When the last dequeue operation is performed in Figure 18-10, the queue is empty. An empty queue can be signified by setting both front and rear indices to -1.

The problem with this algorithm is its inefficiency. Each time an item is dequeued, the remaining items in the queue are copied forward to their neighboring element. The more items there are in the queue, the longer each successive dequeue operation will take.

Here is one way to overcome the problem: Make both the front or rear indices move in the array. As before, when an item is enqueued, the rear index is moved to make room for it. But in this design, when an item is dequeued, the front index moves by one element toward the rear of the queue. This logically removes the front item from the queue and eliminates the need to copy the remaining items to their neighboring elements.

With this approach, as items are added and removed, the queue gradually “crawls” toward the end of the array. This is illustrated in Figure 18-11. The shaded squares represent the queue elements (between the front and rear).

### Figure 18-11

![](img/9245f44394d422ccff065269d9e9978e_1111_0.png)

The problem with this approach is that the rear index cannot move beyond the last element in the array. The solution is to think of the array as circular instead of linear. When an item moves past the end of a circular array, it simply wraps around to the beginning. For example, consider the queue depicted in Figure 18-12.

### Figure 18-12

![](img/9245f44394d422ccff065269d9e9978e_1111_1.png)

The value 3 is at the rear of the queue, and the value 7 is at the front of the queue. Now, suppose an enqueue operation is performed, inserting the value 4 into the queue. Figure 18-13 shows how the rear of the queue wraps around to the beginning of the array.

### Figure 18-13

![](img/9245f44394d422ccff065269d9e9978e_1111_2.png)

So, what is the code for wrapping the rear marker around to the opposite end of the array? One straightforward approach is to use an if statement such as

```
if (rear == queueSize - 1)
    rear = 0;
else
    rear++;
```
