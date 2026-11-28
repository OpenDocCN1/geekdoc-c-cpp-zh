# 12.3.1 The Core Interface

The core interface of priority queues is provided by the member functions push(), top(), and pop():

+   - push() inserts an element into the priority queue.
+   - top() returns the next element in the priority queue.
+   - pop() removes an element from the priority queue.

As for the other container adapters, pop() removes the next element but does not return it, whereas top() returns the next element without removing it. Thus, you must always call both functions to process and remove the next element from the priority queue. And, as usual, the behavior of top() and pop() is undefined if the priority queue contains no elements. If in doubt, you must use the member functions size() and empty().

# 12.3.2 Example of Using Priority Queues

The following program demonstrates the use of class priority_queue<>:

```
// contadapt/priorityqueue1.cpp

#include <iostream>
#include <queue>
using namespace std;

int main()
{
    priority_queue<float> q;

    // insert three elements into the priority queue
    q.push(66.6);
    q.push(22.2);
    q.push(44.4);

    // read and print two elements
    cout << q.top() << ' ';
    q.pop();
    cout << q.top() << endl;
    q.pop();

    // insert three more elements
    q.push(11.1);
    q.push(55.5);
    q.push(33.3);
}
```