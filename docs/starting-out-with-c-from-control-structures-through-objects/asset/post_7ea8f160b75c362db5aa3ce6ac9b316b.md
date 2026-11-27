
and to dequeue means to remove an element from the front of a queue. There are several different algorithms for implementing these operations. We will begin by looking at the most simple.

Suppose we have an empty static integer queue that is capable of holding a maximum of three values. With that empty queue we execute the following enqueue operations.

```
enqueue(3);
enqueue(6);
enqueue(9);
```

Figure 18-9 illustrates the state of the queue after each of these enqueue operations.

### Figure 18-9

![](img/cb50af9c16179642c9b2f83307a76847_1101_0.png)

Notice in this example that the front index (which is a variable holding a subscript or perhaps a pointer) always references the same physical element. The rear index moves forward in the array as items are enqueued. Now let's see how dequeue operations are performed. Figure 18-10 illustrates the state of the queue after each of three consecutive dequeue operations.

### Figure 18-10

![](img/cb50af9c16179642c9b2f83307a76847_1101_1.png)

In the dequeuing operation, the element at the front of the queue is removed. This is done by moving all the elements after it forward by one position. After the first dequeue operation, the value 3 is removed from the queue and the value 6 is at the front. After the second dequeue operation, the value 6 is removed and the value 9 is at the front. Notice that when only one value is stored in the queue, that value is at both the front and the rear.

When the last dequeue operation is performed in Figure 18-10, the queue is empty. An empty queue can be signified by setting both front and rear indices to -1.

The problem with this algorithm is its inefficiency. Each time an item is dequeued, the remaining items in the queue are copied forward to their neighboring element. The more items there are in the queue, the longer each successive dequeue operation will take.

Here is one way to overcome the problem: Make both the front and rear indices move in the array. As before, when an item is enqueued, the rear index is moved to make room for it. But in this design, when an item is dequeued, the front index moves by one element toward the rear of the queue. This logically removes the front item from the queue and eliminates the need to copy the remaining items to their neighboring elements.

With this approach, as items are added and removed, the queue gradually “crawls” toward the end of the array. This is illustrated in Figure 18-11. The shaded squares represent the queue elements (between the front and rear).

### Figure 18-11

![](img/cb50af9c16179642c9b2f83307a76847_1102_0.png)

The problem with this approach is that the rear index cannot move beyond the last element in the array. The solution is to think of the array as circular instead of linear. When an item moves past the end of a circular array, it simply “wraps around” to the beginning. For example, consider the queue depicted in Figure 18-12.

### Figure 18-12

![](img/cb50af9c16179642c9b2f83307a76847_1102_1.png)

```
rear = 8
front = 5
```

The value 3 is at the rear of the queue, and the value 7 is at the front of the queue. Now, suppose an enqueue operation is performed, inserting the value 4 into the queue. Figure 18-13 shows how the rear of the queue wraps around to the beginning of the array.

### Figure 18-13

![](img/cb50af9c16179642c9b2f83307a76847_1103_0.png)

So, what is the code for wrapping the rear marker around to the opposite end of the array? One straightforward approach is to use an if statement such as

```
if (rear == queueSize - 1)
    rear = 0;
else
    rear++;
```

Another approach is with modular arithmetic:

```
rear = (rear + 1) % queueSize;
```

This statement uses the % operator to adjust the value in rear to the proper position. Although this approach appears more elegant, the choice of which code to use is yours.

## Detecting Full and Empty Queues with Circular Arrays

One problem with the circular array algorithm is that, because both the front and rear indices move through the array, detecting whether the queue is full or empty is a challenge. When the rear index and the front index reference the same element, does it indicate that only one item is in the queue, or that the queue is full? A number of approaches are commonly taken, two of which are listed below.

- When moving the rear index backward, always leave one element empty between it and the front index. The queue is full when the rear index is within two positions of the front index.
- Use a counter variable to keep a total of the number of items in the queue.

Because it might be helpful to keep a count of items in the queue anyway, we will use the second method in our implementation.

## A Static Queue Class

The declaration of the IntQueue class is as follows:

### Contents of IntQueue.h

```
1  // Specification file for the IntQueue class
2  #ifndef INTQUEUE_H
3  #define INTQUEUE_H
4
class IntQueue
{
   private:
      int *queueArray;     // Points to the queue array
      int queueSize;       // The queue size
      int front;           // Subscript of the queue front
      int rear;            // Subscript of the queue rear
      int numItems;        // Number of items in the queue
   public:
      // Constructor
      IntQueue(int);
      // Copy constructor
      IntQueue(const IntQueue &);
      // Destructor
      ~IntQueue();
      // Queue operations
      void enqueue(int);
      void dequeue(int &);
      bool isEmpty() const;
      bool isFull() const;
      void clear();
}; //endif
```

Notice that in addition to the operations discussed in this section, the class also declares a member function named clear. This function clears the queue by resetting the front and rear indices, and setting the numItems member to 0. The member function definitions are listed below.

### Contents of IntQueue.cpp

```
// Implementation file for the IntQueue class
#include <iostream>
#include "IntQueue.h"
using namespace std;

//************************************************************
// This constructor creates an empty queue of a specified size. *
//************************************************************

IntQueue::IntQueue(int s)
{
   queueArray = new int[s];
   queueSize = s;
   front = -1;
   rear = -1;
   numItems = 0;
}

//**********************************************************************
// Copy constructor               *
//**********************************************************************

IntQueue::IntQueue(const IntQueue &obj)
{
  // Allocate the queue array.
  queueArray = new int[obj.queueSize];

  // Copy the other object's attributes.
  queueSize = obj.queueSize;
  front = obj.front;
  rear = obj.rear;
  numItems = obj.numItems;

  // Copy the other object's queue array.
  for (int count = 0; count < obj.queueSize; count++)
     queueArray[count] = obj.queueArray[count];
}

//**********************************************************************
// Destructor                     *
//**********************************************************************

IntQueue::~IntQueue()
{
  delete [] queueArray;
}

//**********************************************************************
// Function enqueue inserts a value at the rear of the queue.   *
//**********************************************************************

void IntQueue::enqueue(int num)
{
  if (isFull())
     cout << "The queue is full.\n";
  else
  {
     // Calculate the new rear position
     rear = (rear + 1) % queueSize;
     // Insert new item
     queueArray[rear] = num;
     // Update item count
     numItems++;
  }
}

//**********************************************************************
// Function dequeue removes the value at the front of the queue *
// and copies it into num.                                       *
//**********************************************************************

