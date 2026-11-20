
Class StackInheritanceTest’s method main (Fig. 22.11) creates an object of class StackInheritanceTest called stack (lines 10–11). The program pushes integers onto the stack (lines 14, 16, 18 and 20). Autoboxing is used here to insert Integer objects into the data structure. Lines 28–33 pop the objects from the stack in an infinite while loop. If method pop is invoked on an empty stack, the method throws an EmptyListException. In this case, the program displays the exception’s stack trace, which shows the methods on the program-execution stack at the time the exception occurred. The program uses method print (inherited from List) to output the contents of the stack.

```java
// Fig. 22.11: StackInheritanceTest.java
// Stack manipulation program.
import com.deitel.ch22.StackInheritance;
import com.deitel.ch22.EmptyListException;

public class StackInheritanceTest
{
   public static void main( String args[] )
   {
      StackInheritance< Integer > stack =
         new StackInheritance< Integer >();

      // use push method
      stack.push( -1 );
      stack.push( 0 );
      stack.push( 0 );
      stack.push( 1 );
      stack.push( 1 );
      stack.push( 3 );
      stack.push( 5 );
      stack.print();

      // remove items from stack
      try
      {
         int removedItem;

         while ( true )
         {
            removedItem = stack.pop(); // use pop method
            System.out.printf( "\n%d popped\n", removedItem );
            stack.print();
         } // end while
      } // end try

      catch ( EmptyListException emptyListException )
      {
         emptyListException.printStackTrace();
      } // end catch
   } // end main
} // end class StackInheritanceTest
```

The stack is: -1
The stack is: 0 -1
The stack is: 1 0 -1
The stack is: 5 1 0 -1
5 popped
The stack is: 1 0 -1
1 popped
The stack is: 0 -1
0 popped
The stack is: -1
-1 popped
Empty stack
com.deitel.ch22.EmptyListException: stack is empty
at com.deitel.ch22.List.removeFromFront(List.java:81)
at com.deitel.ch22.StackInheritance.pop(StackInheritance.java:22)
at StackInheritanceTest.main(StackInheritanceTest.java:30)

Fig. 22.11 | Stack manipulation program. (Part 2 of 2).

## Stack Class That Contains a Reference to a List

You can also implement a class by reusing a list class through composition. Figure 22.12 uses a private List<T> (line 7) in class StackComposition<T>'s declaration. Composition enables us to hide the List<T> methods that should not be in our stack's public interface. We provide public interface methods that use only the required List<T> methods. In implementing each method as a call to a List<T> method is called delegation—the stack method invoked delegates the call to the appropriate List<T> method. In particular, StackComposition<T> delegates calls to List<T> methods insertAtFront, removeFromFront, isEmpty and print. In this example, we do not show class StackCompositionTest, because the only difference is that we change the type of the stack from StackInheritance to StackComposition (lines 3 and 10–11 of Fig. 22.11).

```java
// Fig. 22.12: StackComposition.java
// StackComposition uses a composed List object.
package com.deitel.ch22;

public class StackComposition< T >
{
   private List< T > stackList;

   // no-argument constructor
   public StackComposition()
   {
      stackList = new List< T >( "stack" );
   } // end StackComposition no-argument constructor

   // add object to stack
   public void push( T object )
   {
      stackList.insertAtFront( object );
   } // end method push

   // remove object from stack
   public T pop() throws EmptyListException
   {
      return stackList.removeFromFront();
   } // end method pop

   // determine if stack is empty
   public boolean isEmpty()
   {
      return stackList.isEmpty();
   } // end method isEmpty

   // output stack contents
   public void print()
   {
      stackList.print();
   } // end method print
} // end class StackComposition
```

Fig. 22.12 | StackComposition uses a composed List object. (Part 2 of 2)

## 22.6 Queues

Another commonly used data structure is the queue. A queue is similar to a checkout line in a supermarket—the cashier services the person at the beginning of the line first. Other customers enter the line only at the end and wait for service. Queue nodes are removed only from the head (or front) of the queue and are inserted only at the tail (or end). For this reason, a queue is a first-in, first-out (FIFO) data structure. The insert and remove operations are known as enqueue and dequeue.

Queues have many uses in computer systems. Each CPU in a computer can service only one application at a time. Each application requiring processor time is placed in a queue. The application at the front of the queue is the next to receive service. Each application gradually advances to the front as the applications before it receive service.

Queues are also used to support print spooling. For example, a single printer might be shared by all users of a network. Many users can send print jobs to the printer, even when the printer is already busy. These print jobs are placed in a queue until the printer becomes available. A program called a spooler manages the queue to ensure that, as each print job completes, the next one is sent to the printer.

Information packets also wait in queues in computer networks. Each time a packet arrives at a network node, it must be routed to the next node along the path to the packet’s final destination. The routing node routes one packet at a time, so additional packets are enqueued until the router can route them.

A file server in a computer network handles file-access requests from many clients throughout the network. Servers have a limited capacity to service requests from clients. When that capacity is exceeded, client requests wait in queues.

Figure 22.13 creates a Queue<T> class that contains a List<T> (Fig. 22.3) object and provides methods enqueue, dequeue, isEmpty and print. Class List<T> contains some methods (e.g., insertAtFront and removeFromBack) that we'd rather not make accessible through Queue<T>'s public interface. Using composition enables us to hide class List<T>'s other public methods from clients of class Queue<T>. Each Queue<T> method calls an appropriate List<T> method—method enqueue calls List<T> method insertAtBack, method dequeue calls List<T> method removeFromFront, method isEmpty calls List<T> method isEmpty and method print calls List<T> method print. For reuse, class Queue<T> is declared in package com.deitel.ch22.

Class QueueTest's (Fig. 22.14) main method creates and initializes Queue<T> variable queue (line 10). Lines 13, 15, 17 and 19 enqueue four integers, taking advantage of autoboxing to insert Integer objects into the queue. Lines 27–32 use an infinite loop to dequeue the objects in first-in, first-out order. When the queue is empty, method dequeue throws an EmptyListException, and the program displays the exception's stack trace.

```java
// Fig. 22.13: Queue.java
// Queue uses class List.
package com.deitel.ch22;

public class Queue< T >
{
   private List< T > queueList;

   // no-argument constructor
   public Queue()
   {
      queueList = new List< T >( "queue" );
   } // end Queue no-argument constructor

   // add object to queue
   public void enqueue( T object )
   {
      queueList.insertAtBack( object );
   } // end method enqueue

   // remove object from queue
   public T dequeue() throws EmptyListException
   {
      return queueList.removeFromFront();
   } // end method dequeue

   // determine if queue is empty
   public boolean isEmpty()
   {
      return queueList.isEmpty();
   } // end method isEmpty

   // output queue contents
   public void print()
   {
      queueList.print();
   } // end method print
} // end class Queue
```

```java
// Fig. 22.14: QueueTest.java
// Class QueueTest.
import com.deitel.ch22.Queue;
import com.deitel.ch22.EmptyListException;

public class QueueTest
{
   public static void main( String[] args )
   {
      Queue< Integer > queue = new Queue< Integer >();

      // use enqueue method
      queue.enqueue( -1 );
      queue.print();
      queue.enqueue( 0 );
      queue.print();
      queue.enqueue( 1 );
      queue.print();
      queue.enqueue( 5 );
      queue.print();

      // remove objects from queue
      try
      {
         int removedItem;

         while ( true )
         {
            removedItem = queue.dequeue(); // use dequeue method
            System.out.printf( "%d dequeued\n", removedItem );
            queue.print();
         } // end while
      } // end try
      catch ( EmptyListException emptyListException )
      {
         emptyListException.printStackTrace();
      } // end catch
   } // end main
} // end class QueueTest
```

The queue is: -1
The queue is: -1 0
The queue is: -1 0 1
The queue is: -1 0 1 5
-1 dequeued
The queue is: 0 1 5
