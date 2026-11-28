```
63 // is empty, and false otherwise. *
64 //***********************************************************
65 bool DynIntQueue::isEmpty() const
66 {
67    if (front == NULL)
68       return true;
69    else
70       return false;
71 }
72
73 //***********************************************************
74 // Function clear dequeues all the elements *
75 // in the queue. *
76 //***********************************************************
77 void DynIntQueue::clear()
78 {
79    int value; // Dummy variable for dequeue
80
81    while(!isEmpty())
82       dequeue(value);
83 }
```

Program 18-6 is a driver that demonstrates the DynIntQueue class.

# Program 18-6

```
1 // This program demonstrates the DynIntQue class.
2 #include <iostream>
3 #include "DynIntQueue.h"
4 using namespace std;
5
6 int main()
7 {
8    DynIntQueue iQueue;
9
10   cout << "Enqueuing 5 items...\n";
11
12   // Enqueue 5 items
13   for (int k = 1; k <= 5; k++)
14      iQueue.enqueue(k*k);
15
16   // Dequeue and retrieve all items in the queue
17   cout << "The values in the queue were:\n";
18   while (!iQueue.isEmpty())
19   {
20      int value;
21      iQueue.dequeue(value);
22      cout << value << " ";
23   }
24   return 0;
25 }
```

# Program Ouput

```
Enqueuing 5 items...
The values in the queue were:
1 4 9 16 25
```