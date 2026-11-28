# Figure 18-14

![](bbox=[0.26, 0.13, 0.74, 0.25])

A dynamic integer queue class is listed here:

```
Contents of DynIntQueue.h
1 #ifndef DYNINTQUEUE_H
2 #define DYNINTQUEUE_H
3
4
5 class DynIntQueue
6 {
7 private:
8 class QueueNode
9 {
10 friend class DynIntQueue;
11 int value;
12 QueueNode *next;
13 QueueNode(int valuel, QueueNode *next1 = NULL)
14 {
15 value = valuel;
16 next = next1;
17 }
18 };
19 // These track the front and rear of the queue
20 QueueNode *front;
21 QueueNode *rear;
22 public:
23 // Constructor and Destructor
24 DynIntQueue();
25 ~DynIntQueue();
26
27 // Member functions
28 void enqueueInt(int);
29 void dequeueInt(int &);
30 bool isEmpty() const;
31 void clear();
32 };
33 #endif
```

```
Contents of DynIntQueue.cpp
1 #include <iostream>
2 #include "DynIntQueue.h"
3 using namespace std;
4
5 /*************************
6 // Constructor. *
```