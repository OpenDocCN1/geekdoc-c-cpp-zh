```
int dequeueInteger; // store dequeued integer

// dequeue integers from intQueue
while ( !intQueue.isEmpty() )
{
   intQueue.dequeue( dequeueInteger );
   cout << dequeueInteger << " dequeued" << endl;
   intQueue.printQueue();
} // end while

// enqueue double > doubleQueue; // create Queue of doubles
double value = 1.1;

cout << "processing a double Queue" << endl;

// enqueue floating-point values onto doubleQueue
for ( int j = 0; j < 3; ++j )
{
   doubleQueue.enqueue( value );
   doubleQueue.printQueue();
   value += 1.1;
} // end for

double dequeueDouble; // store dequeued double
// dequeue floating-point values from doubleQueue
while ( !doubleQueue.isEmpty() )
{
   doubleQueue.dequeue( dequeueDouble );
   cout << dequeueDouble << " dequeued" << endl;
   intQueue.printQueue();
} // end while
} // end main
```

```
processing an integer Queue
The list is: 0
The list is: 0 1
The list is: 0 1 2
0 dequeued
The list is: 1 2
1 dequeued
The list is: 2
2 dequeued
The list is empty
processing a double Queue
The list is: 1.1
The list is: 1.1 2.2
The list is: 1.1 2.2 3.3
```