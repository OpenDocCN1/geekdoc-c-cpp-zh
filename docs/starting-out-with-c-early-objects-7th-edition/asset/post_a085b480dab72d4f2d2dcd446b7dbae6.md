
```cpp
#include <iostream>
#define TRUE 1
#define FALSE 0
class DynIntQueue
{
private:
    struct QueueNode
    {
        int value;
        QueueNode *next;
    };
    QueueNode *front;
    QueueNode *rear;
public:
    // Constructor and Destructor.
    DynIntQueue();
    ~DynIntQueue();
    // Member functions.
    void enqueue(int);
    void dequeue(int &);
    bool isEmpty() const;
    void clear();
};
```

```cpp
Contents of SyntaxQueue.cpp
#include <iostream>

using namespace std;
#include "SyntaxQueue.h"
// *****************************
// Constructors ****************
// *****************************
SyntaxQueue::SyntaxQueue()
{
    front = NULL;
    rear = NULL;
}
// *****************************
// Destructors *****************
// *****************************
SyntaxQueue::~SyntaxQueue()
{
    clear();
}
// *****************************
// Function enqueue inserts the value in num
// at the rear of the queue. *****************
void SyntaxQueue::enqueue(int num)
{
    if (isEmpty())
    {
        front = new QueueNode(num);
        rear = front;
    }
    else
    {
        rear->next = new QueueNode(num);
        rear = rear->next;
    }
}
```

```cpp
// Function dequeue removes the value at the
// front of the queue and copies it into num. *
void DynIntQueue::dequeue(int &num)
{
   QueueNode *temp;
   if (isEmpty())
   {
      cout << "The queue is empty.\n";
      exit(1);
   }
   else
   {
      num = front->value;
      temp = front;
      front = front->next;
      delete temp;
   }
}
// Function isEmpty returns true if the queue *
// is empty, and false otherwise. *
bool DynIntQueue::isEmpty() const
{
   bool status;
   if (front == NULL)
      status = true;
   else
      status = false;
   return status;
}
// Function clear dequeues all the elements *
// in the queue. *
void DynIntQueue::clear()
{
   int value;   // Dummy variable for dequeue
   while(!isEmpty())
      dequeue(value);
}
```

Program 18-5 is a driver that demonstrates the DynIntQueue class.

### Program 18-6

```cpp
// Fig. 18.12: fig18_12.cpp
// Demonstrating the Queue class.
#include <iostream>
using std::cout;
using std::endl;

#include <queue> // Queue class definition

int main()
{
   queue< int > intQueue; // create Queue of ints

   cout << "Pushing 5 elements: "; // push 5 ints

   // use push to insert elements into the queue
   for ( int x = 0; x <= 50; x += 25 )
      intQueue.push( x );

   // display and remove all items in the queue
   cout << "\nPopping 'em in this order:";

   while ( !intQueue.empty() ) // while Queue is not empty
   {
      int value = intQueue.front(); // get front value
      cout << ' ' << value << ' '; // display value
      intQueue.pop(); // remove front value
   } // end while

   cout << endl;

   return 0; // indicates success
} // end main
```

![](img/c9f24889fd2f47832bbfd58a740f2229_1666_0.png)

## 18.6 The STL deque and queue Containers

### CONTAINERS

CONCEPT: The Standard Template Library provides two containers, deque and queue, for implementing queue-like data structures.

In this section we will examine two ADTs defined by the Standard Template Library: deque and queue. A deque (pronounced “deck” or “deek”) is a double-ended queue. It is similar to a vector, but allows efficient access to values at both the front and the rear. The queue ADT is like the stack ADT; it is essentially a container adapter.

### The deque Container:

Think of the deque container as a vector that provides quick access to the element at its front as well as at the back. (Like vector, deque also provides access to its elements with [])

Programs that use the deque ADT must include the deque header. Since we are concentrating on its queue-like characteristics, we will focus our attention on the push_back, pop_front, and member functions. Table 18-4 describes them.

### Table 18-4 deque Member Functions

| Member Function | Example and Description |
|---|---|
| push_back | deque.push_back(val) Inserts a copy of val at the back of the deque. |
| pop_back | deque.pop_back() Removes the last element (pushed onto the back of the deque). |
| push_front | deque.push_front(val) Inserts a copy of val at the front of the deque. |
| pop_front | deque.pop_front() Removes the first element (pushed onto the back of the deque). |
| front | const <deque_reference> front() const Returns a reference to the first element of the deque. |

Program 18-7 demonstrates the deque container.

```cpp
// This program demonstrates the STL queue
// container.
#include <iostream>
#include <queue>
using namespace std;

int main()
{
   queue<int> iQueue;

   cout << "Pushing\n";
   cout << "Pushing 5\n";
   iQueue.push(5);
   cout << "Pushing 10\n";
   iQueue.push(10);
   cout << "Pushing 15\n";
   iQueue.push(15);
   cout << "Pushing 20\n";
   iQueue.push(20);

   cout << "\nNow popping...\n";
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();

   return 0;
}
```

> Program Output
> I will now push items...
> Pushing 5
> Pushing 10
> Pushing 15
> Pushing 20
> 
> Now popping...
> Popping 5
> Popping 10
> Popping 15
> Popping 20

### The queue Container Adapter

The queue container adapter can be built upon any sequence container that supports front, back, push_back, and pop_front operations. By default, it uses a deque as its base.

The insertion and removal operations supported by queue are similar to those supported by the stack ADT: push, pop, and front. There are two versions of front and back. One version returns a reference so push always inserts an element at the rear of the queue. The queue version of pop always removes an element from the front of the queue. The queue version of front returns a reference to the element at the front of the Queue.

### Storing Objects in an STL Queue

### Program 18-8

```cpp
// This program demonstrates the STL queue.
#include <iostream>
#include <queue> // Container adapter.
#include <string> // For string objects.
using namespace std;

int main()
{
   queue<string> inventory;

   // Enqueue inventory items.
   cout << "I will now enqueue items...\n";
   for (int x = 1; x <= 5; x += 2)
   {
      cout << "Pushing " << x << endl;
      inventory.push(to_string(x));
   }

   // Dequeue all items in the queue.
   cout << "I will now dequeue items...\n";
   while (!inventory.empty())
   {
      cout << "Popping " << inventory.front() << endl;
      inventory.pop();
   }

   return 0;
}
```

> Program Output
> I will now enqueue items...
> Pushing 1
> Pushing 3
> Pushing 5
> I will now dequeue items...
> Popping 1
> Popping 3
> Popping 5

## 18.7 Focus on Problem Solving and Program Design: Eliminating Recursion

Although recursion is a very useful programming technique, it carries the overhead of multiple method calls. Recursive calls during the process of solving the problem. The efficiency of a recursive solution can often be greatly improved by converting it to an equivalent algorithm that eliminates the recursion. In this section, we look at how a stack can be used to eliminate recursion from the Quicksort algorithm.

The main problem in Quicksort is that of partitioning an array or segment of an array into two subarrays between two indices start and end. Naturally, this has to be done only if start is less than end. The main method of Quicksort is accomplished by calling a procedure partition, which determines an integer pivot such that all array elements in the segment to the left of the pivot are less than the element at the pivot; that is,

- 
```
arr[k] < arr[pivot] for all k in the range start ... pivot-1.
```
- All array items in the segment to the right of the pivot are greater than or equal to the element at the pivot: that is,
  ```
  arr[k] >= arr[pivot] for all k in the range pivot+1 ... end
  ```

Once this is done, the array item at the pivot is in its sorted position. Thus an important effect of the partition procedure is that it partitions the array into three parts: the left subarray, the pivot item itself, and the right subarray. By keeping track of the left and right subarrays when we call partition, and then partitioning the left and right subarrays, we can sort the entire array without using recursion. We need to keep track of the left and right subarrays that remain to be sorted in the order in which the recursive calls to Quicksort would have done them. Because the recursive calls to Quicksort are invoked and return in LIFO (last-in-first-out) order, we
