
```cpp
void IntQueue::dequeue(int &num)
{
    if (isEmpty())
        cout << "The queue is empty.\n";
    else
    {
        // Move front
        front = (front + 1) % queueSize;
        // Retrieve the front item
        num = queueArray[front];
        // Update item count
        numItems--;
    }
}
```

```cpp
////////////////////////////////////////////////
// isEmpty returns true if the queue is empty, otherwise false. *
////////////////////////////////////////////////
bool IntQueue::isEmpty() const
{
    bool status;
    if (numItems)
        status = false;
    else
        status = true;
    return status;
}
```

```cpp
////////////////////////////////////////////////
// isFull returns true if the queue is full, otherwise false. *
////////////////////////////////////////////////
bool IntQueue::isFull() const
{
    bool status;
    if (numItems < queueSize)
        status = false;
    else
        status = true;
    return status;
}
```

```cpp
////////////////////////////////////////////////
// clear sets the front and rear indices, and sets numItems to 0. *
////////////////////////////////////////////////
void IntQueue::clear()
{
   front = queueSize - 1;
   rear = queueSize - 1;
   numItems = 0;
}
```

Program 18-7 is a driver that demonstrates the IntQueue class.

## Program 18-7

```cpp
// This program demonstrates the IntQueue class.
#include <iostream>
#include "IntQueue.h"
using namespace std;

int main()
{
   const int MAX_VALUES = 5; // Max number of values

   // Create an IntQueue to hold the values.
   IntQueue iQueue(MAX_VALUES);

   // Enqueue a series of items.
   cout << "Enqueuing " << MAX_VALUES << " items...\n";
   for (int x = 0; x < MAX_VALUES; x++)
      iQueue.enqueue(x);

   // Attempt to enqueue just one more item.
   cout << " Now attempting to enqueue again...\n";
   iQueue.enqueue(MAX_VALUES);

   // Dequeue and retrieve all items in the queue
   cout << " The values in the queue were:\n";
   while (!iQueue.isEmpty())
   {
      int value;
      iQueue.dequeue(value);
      cout << value << endl;
   }
   return 0;
}
```

## Program Output

```
Enqueuing 5 items...
Now attempting to enqueue again...
The queue is full.
The values in the queue were:
0
1
2
3
4
```

## A Static Queue Template

The queue class shown previously works only with integers. A queue template can be easily designed to work with any data type, as shown by the following example:

## Contents of Queue.h

```cpp
1 #ifndef QUEUE_H
2 #define QUEUE_H
3 #include <iostream>
4 using namespace std;
5 
6 // Stack template
7 template <class T>
8 class Queue
9 {
10 private:
11 T *queueArray; // Points to the queue array
12 int queueSize; // The queue size
13 int front; // Subscript of the queue front
14 int rear; // Subscript of the queue rear
15 int numItems; // Number of items in the queue
16 public:
17 // Constructor
18 Queue(int);
19 
20 // Copy constructor
21 Queue(const Queue &);
22 
23 // Destructor
24 ~Queue();
25 
26 // Queue operations
27 void enqueue(T);
28 void dequeue(T &);
29 bool isEmpty() const;
30 bool isFull() const;
31 void clear();
32 };
33 
34 /********************************************************************
35 * This constructor creates an empty queue of a specified size. *
36 ********************************************************************/
37 template <class T>
38 Queue<T>::Queue(int s)
39 {
40 queueArray = new T[s];
41 queueSize = s;
42 front = -1;
43 rear = -1;
44 numItems = 0;
45 }
46 
47 //**********************************************************************
48 // Copy constructor *
49 //**********************************************************************
50 template <class T>
51 Queue<T>::Queue(const Queue &obj)
52 {
53 // Allocate the queue array.
54 queueArray = new T[obj.queueSize];
55 // Copy the other object's attributes.
56 queueSize = obj.queueSize;
57 front = obj.front;
58 rear = obj.rear;
59 numItems = obj.numItems;
60 // Copy the other object's queue array.
61 for (int count = 0; count < obj.queueSize; count++)
62     queueArray[count] = obj.queueArray[count];
63 }
64 //**********************************************************************
65 // Destructor *
66 //**********************************************************************
67 template <class T>
68 Queue<T>::~Queue()
69 {
70 delete [] queueArray;
71 }
72 //**********************************************************************
73 // Function enqueue inserts a value at the rear of the queue. *
74 //**********************************************************************
75 template <class T>
76 void Queue<T>::enqueue(T item)
77 {
78 if (isFull())
79 cout << "The queue is full.\n";
80 else
81 {
82 // Calculate the new rear position
83 rear = (rear + 1) % queueSize;
84 // Insert new item
85 queueArray[rear] = item;
86 // Update item count
87 numItems++;
88 }
89 //**********************************************************************
90 // Function dequeue removes the value at the front of the queue *
91 // and copies t into num. *
92 //**********************************************************************
93 template <class T>
94 void Queue<T>::dequeue(T &item)
101 {
102     if (isEmpty())
103         cout << "The queue is empty.\n";
104     else
105     {
106         // Move front
107         front = (front + 1) % queueSize;
108         // Retrieve the front item
109         item = queueArray[front];
110         // Update item count
111         numItems--;
112     }
113 }
114 
115 //******************************
116 // isEmpty returns true if the queue is empty, otherwise false. *
117 //******************************
118 template <class T>
119 bool Queue<T>::isEmpty() const
120 {
121     bool status;
122 
123     if (numItems == 0)
124         status = false;
125     else
126         status = true;
127 
128     return status;
129 }
130 
131 //******************************
132 // isFull returns true if the queue is full, otherwise false. *
133 //******************************
134 template <class T>
135 bool Queue<T>::isFull() const
136 {
137     bool status;
138 
139     if (numItems < queueSize)
140         status = false;
141     else
142         status = true;
143 
144     return status;
145 }
146 
147 //******************************
148 // clear sets the front and rear indices, and sets numItems to 0. *
149 //******************************
150 template <class T>
151 void Queue<T>::clear()
152 {
153     front = queueSize - 1;
154     rear = queueSize - 1;
155     numItems = 0;
156 }
157 #endif
```

Program 18-8 demonstrates the Queue template. It creates a queue that can hold strings, and then prompts the user to enter a series of names that are enqueued. The program then dequeues all of the names and displays them.

## Program 18-8

```cpp
// This program demonstrates the Queue template.
#include <iostream>
#include <string>
#include "queue.h"
using namespace std;

const int QUEUE_SIZE = 5;

int main()
{
   string name;

   // Create a Queue.
   Queue<string> queue(QUEUE_SIZE);

   // Enqueue some names.
   for (int count = 0; count < QUEUE_SIZE; count++)
   {
      cout << "Enter a name: ";
      getline(cin, name);
      queue.enqueue(name);
   }

   // Dequeue the names and display them.
   cout << "\nHere are the names you entered:\n";
   for (int count = 0; count < QUEUE_SIZE; count++)
   {
      queue.dequeue(name);
      cout << name << endl;
   }
   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter a name: Chris [Enter]
Enter a name: Kathryn [Enter]
Enter a name: Alfredo [Enter]
Enter a name: Lori [Enter]
Enter a name: Kelly [Enter]

Here are the names you entered:
Chris
Kathryn
Alfredo
Lori
Kelly

## 18.5 Dynamic Queues

**CONCEPT:** A queue may be implemented as a linked list, and expand or shrink with each enqueue or dequeue operation.

Dynamic queues, which are built around linked lists, are much more intuitive to understand than static queues. A dynamic queue starts as an empty linked list. With the first enqueue operation, a node is added, which is pointed to by the front and rear pointers. As each new item is added to the queue, a new node is added to the rear of the list, and the rear pointer is updated to point to the new node. As each item is dequeued, the node pointed to by the front pointer is deleted, and front is made to point to the next node in the list. Figure 18-14 shows the structure of a dynamic queue.

## Figure 18-14

![](img/cb50af9c16179642c9b2f83307a76847_1112_0.png)

A dynamic integer queue class is listed here.

## Contents of DynIntQueue.h

```cpp
1 #ifndef DYNINTQUEUE_H
2 #define DYNINTQUEUE_H
3
4 class DynIntQueue
5 {
6 private:
7 // Structure for the queue nodes
8 struct QueueNode
9 {
10 int value; // Value in a node
11 QueueNode *next; // Pointer to the next node
12 };
13
14 QueueNode *front; // The front of the queue
15 QueueNode *rear; // The rear of the queue
16 int numItems; // Number of items in the queue
17
18 public:
19 // Constructor
20 DynIntQueue();
```
