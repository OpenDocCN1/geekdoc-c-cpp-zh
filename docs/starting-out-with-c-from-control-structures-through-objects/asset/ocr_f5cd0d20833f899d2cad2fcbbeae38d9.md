# Program 18-11 (continued)

# Program Output

```
I will now enqueue items...
Pushing 2
Pushing 4
Pushing 6
I will now dequeue items...
Popping 2
Popping 4
Popping 6
```

# The queue Container Adapter

The queue container adapter can be built upon vectors, lists, or deques. By default, it uses deque as its base.

The insertion and removal operations supported by queue are the same as those supported by the stack ADT: push, pop, and top. There are differences in their behavior, however. The queue version of push always inserts an element at the rear of the queue. The queue version of pop always removes an element from the structure's front. The top function returns the value of the element at the front of the queue.

Program 18-12 demonstrates a queue. Because the definition of the queue does not specify which type of container is being adapted, the queue will be built on a deque.

# Program 18-12

```
// This program demonstrates the STL queue container adapter.
#include <iostream>
#include <queue>
using namespace std;

int main()
{
   const int MAX = 8; // Max value
   int count; // Loop counter

   // Define a queue object.
   queue<int> iQueue;

   // Enqueue a series of numbers.
   cout << "I will now enqueue items...\n";
   for (count = 2; count < MAX; count += 2)
   {
      cout << "Pushing " << count << endl;
      iQueue.push(count);
   }

   // Dequeue and display the numbers.
   cout << "I will now dequeue items...\n";
   for (count = 2; count < MAX; count += 2)
```