
### Figure 18-13

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| rear | 4 | | | | | | | | | |
| front | | | | | | | | | | |

So what is the code for wrapping the rear index when it reaches the opposite end of the array? One straightforward approach is to use an if statement such as

```
if (rear == QUEUESIZE - 1)
    rear = 0;
else
    rear++;
```

Another approach is with modular arithmetic:

```
rear = (rear + 1) % QUEUESIZE;
```

This statement causes the % operator to adjust the value in rear to the proper position. Although this approach appears more elegant, the choice of which code to use is yours.

## Detecting Full and Empty Queues with Circular Arrays

In our implementation of a queue using a circular array, we have adopted the convention that an empty queue is one in which both the front and rear indices will both be set to -1. Indices front and rear will both be set to -1 to indicate an empty queue. To test whether the queue is full, we must determine whether an element must set both front and rear to -1 after removing an element from a queue with only one item by testing whether front is equal to rear. To avoid confusing the condition for an empty queue, the enqueuing must first check that the queue is not already full before adding another element. We can check to see if the queue is full by testing the expression

(rear + 1) % queuesize == front

to see if it is true.

There is another way for detecting full and empty queues: A counter variable can be used to keep track of the number of items currently stored in the queue. With this convention, the counter is incremented with each enqueue operation and decremented with each dequeue operation. The queue is empty when the counter equals zero, and is full when the counter equals the size allocated for the queue.

Because it might be helpful to keep a count of items in the queue anyway, we will use the second method in our implementation. Accordingly, we introduce the variables

```
int *queueArray;
int queueSize;
int rear;
int front;
int numItems;
```

with numItems being the counter variable, and queueArray being the pointer to a dynamically allocated array of size queueSize. We adopt the following two conventions: rear points to the place in the queue holding the item that was last added to the queue. front points to the place in the queue that used to hold the item that was last removed from the queue.

Because of the convention on where the rear index is pointing to, the enqueue operation must first (circularly) move rear one place to the right before adding a new item num.

```
rear = (rear + 1) % queueSize;
queueArray[rear] = num;
numItems++;
```

Similarly, because whatever is at front has already been removed, the dequeue operation must first move front before retrieving a queue item.

## A Static Queue Class

The declaration of the IntQueue class is as follows:

```
1: class IntQueue
2: {
3: private:
4:    int *queueArray;
5:    int queueSize;
6:    int front;
7:    int rear;
8:    int numItems;
9: public:
10:    IntQueue(int);
11:    ~IntQueue();
12:    void enqueue(int);
13:    void dequeue(int &);
14:    bool isFull() const;
15:    bool isEmpty() const;
16:    void clear();
17: };
```

Notice that in addition to the operations declared in this section, the class also declares a member function named clear. This function clears the queue by resetting the front and rear indices, and setting the number of elements in the queue to zero. The member function definitions are listed here.

```
Contents of IntQueue.cpp
1 #include <iostream>
2 #include "IntQueue.h"
3 using namespace std;
4
5
6 //****************************
7 // Constructor.
8 //****************************
9 IntQueue::IntQueue(int s)
10 {
11 queueArray = new int[s];
12 queueSize = s;
13 front = -1;
14 rear = -1;
15 numItems = 0;
16 }
17
18 //****************************
19 // Destructor.
20 //****************************
21 IntQueue::~IntQueue()
22 {
23 delete [] queueArray;
24 }
24 ////////////////////////////////////////////////////////////////
25 // Function enqueue inserts the value in num *
26 // at the rear of the queue. *
27 ////////////////////////////////////////////////////////////////
28 void IntQueue::enqueue(int num)
29 {
30 if (isFull())
31 {
32 cout << "The queue is full.\n";
33 exit(1);
34 }
35 else
36 {
37 // Calculate the new rear position.
38 rear = (rear + 1) % queueSize;
39 // Insert new item.
40 queueArray[rear] = num;
41 // Update item count.
42 numItems++;
43 }
44 }
45 
46 ////////////////////////////////////////////////////////////////
47 // Function dequeue removes the value at the *
48 // front of the queue, and copies it into num. *
49 ////////////////////////////////////////////////////////////////
50 void IntQueue::dequeue(int &num)
51 {
52 if (isEmpty())
53 {
    cout << "The queue is empty.\n";
    exit(1);
}
else
{
    // Move front.
    front = (front + 1) % queueSize;
    // Retrieve the front item.
    num = queueArray[front];
    // Update item count.
    numItems--;
}
}

//----------------------------------------------
// Function isEmpty returns true if the queue *
// is empty, and false otherwise. *
//----------------------------------------------
bool IntQueue::isEmpty() const
{
if (numItems > 0)
    return false;
else
    return true;
}

// Function isFull returns true if the queue *
// is full, and false otherwise.            *
******************************************************************
bool IntQueue::isFull() const
{
   if (numItems == queueSize)
      return false;
   else
      return true;
}

//******************************************************************
// Function clear resets the front and rear *
// indices, and sets numItems to 0.         *
//******************************************************************
void IntQueue::clear()
{
   front = -1;
   rear = -1;
   numItems = 0;
}
```

Program 18-5 is a driver that demonstrates the IntQueue class.

Program 18-5

```
// This program demonstrates the IntQueue class
#include <iostream>
#include "IntQueue.h"
using namespace std;

int main()
{
    IntQueue iQueue(5);

    cout << "Enqueuing 5 items...\n";
    // Enqueue 5 items.
    for (int x = 0; x < 5; x++)
        iQueue.enqueue(x);

    // Dequeue and retrieve all items in the queue.
    cout << "The values in the queue were: ";
    while (!iQueue.isEmpty())
    {
        int value;
        iQueue.dequeue(value);
        cout << value << " ";
    }
    cout << endl;
    return 0;
}
```

```
Program Output:
Enqueuing 5 items...
The values in the queue were: 1 2 3 4 5
```

## Overflow and Underflow Exceptions in a Static Queue

The enqueue and dequeue functions in our queue class terminate the calling program when they encounter overflow or underflow. This is not always the best course of action. But terminating the caller is not always the right thing to do. A better course of action might be to let the calling program decide what to do when an exception occurs. To handle such an exception, the calling program must take appropriate action. Upon catching such an exception, the calling program can decide whether to terminate the program. Other callers, however, may be able to recover and continue execution. For example, a program that catches a queue overflow exception might ask the user for a bigger queue and switch to the new queue.

A better design for a static queue is to have enqueue and dequeue throw overflow and underflow exceptions. Having enqueue throw underflow eliminates the need for a public isFull function because the caller can use a try/catch block to handle the exception when they occur. By putting all calls to enqueue within the try block, the caller is able to put the code to handle an exception in one place. The advantage of this approach is simple: the catch block. Without exception handling, every call to enqueue would have to be followed by an if statement that checks whether it was attached to it to recover in the event that isFull returns true. One of the programming challenges at the end of this chapter asks you to modify the given class to use exceptions.

## 18.5 Dynamic Queues

### CONCEPT: A queue may be implemented as a linked list, and expand or shrink with each enqueue and dequeue operation.

Dynamic queues, which are built around linked lists, are much more intuitive to understand than static queues. A dynamic queue starts as an empty linked list. Nodes are added to the empty linked list as needed, which are pointed to by the front and rear pointers. As each new item is added to the queue, a new node is created to hold the value. The rear pointer is updated to point to the new node. As each item is dequeued, front is made to point to the node that is next in line after the node that was previously at the front of the list is deleted. Figure 18-14 shows the structure of a dynamic queue.

![](img/c9f24889fd2f47832bbfd58a740f2229_1662_0.png)

A dynamic integer queue class is listed here:
