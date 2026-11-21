
## USING STACKS

A **stack** is a specialized form of linked list in which nodes are added or removed only from the top of the list. For this reason, a stack is referred to as a **last-in-first-out (LIFO)** data structure. With a stack, you do not need to manipulate the object-connecting links; they are maintained for you as you add or remove list objects.

The primary operations to manipulate a stack are push, pop, and peek. When you add a new node to the top of a stack, you **push** it; when you remove a data item from the top of a stack, you **pop** it. When you examine the item at the top of a stack without removing it, you **peek** at it.

You have witnessed a stack in action when you have called nested methods in C# programs. For example, if you write a program in which method A calls method B, the memory address to which the logic should return when method B is done is stored in a stack. If method B calls method C before returning, the memory address in B to which C should return is pushed onto the stack “on top of” the first return address. When method C ends, the last return address pushed onto the stack (the address within method B) is popped off and used. When method B ends, the next address in the stack is popped off and used to return to method A.

You could write an application that employs a stack by creating a linked list and allowing additions or removals only at the top of the list. Consider the linked list of Students implemented in the example earlier in this chapter. When you add a new Student to the list, you want this new, last Student to be at the start of the list. You would make the new Student become firstStudent, and you would set its link to the Student who used to be firstStudent. However, there is no need to write your own stack logic to accomplish this chain of events because C#’s System.Collections namespace includes a Stack class. Table 19-2 lists some useful methods and a property of the Stack class.

| Method or property | Description |
|---|---|
| Clear() | Removes all objects from the Stack |
| Contains() | Determines whether an element is in the Stack |
| Peek() | Returns the object at the top of the Stack without removing it |
| Pop() | Returns and removes the object at the top of the Stack |
| Push() | Inserts an object at the top of the Stack |
| Count | Gets the number of elements in the Stack |

Table 19-2 Useful Stack class methods and a property

The Stack class is designed to stack Objects. Therefore, it can hold any type of object (because all C# classes derive from Object), and the types can even be mixed. For example, Figure 19-12 shows a StackDemo class. The statement using System.Collections; is added because that namespace contains the Stack class. A Stack is created and then a Student is created using the class defined in Figure 19-1. Then, five values of diverse types are pushed onto the stack—two integers, a double, a string, and a Student. The program displays a count of the objects, then pops each one in turn and displays it.

```
using System;
using System.Collections;
public class StackDemo
{
    public static void Main()
    {
        Stack aStack = new Stack();
        Student aStudent = new Student();
        aStudent.IdNumber = 333;
        aStudent.Name = "Brooke";
        aStudent.PhoneNumber = "555-9191";
        aStack.Push(19);
        aStack.Push(6.8);
        aStack.Push("Hello");
        aStack.Push(aStudent);
        aStack.Push(100);
        int times = aStack.Count;
        Console.WriteLine("Number of items: {0}", aStack.Count);
        for (int x = 0; x < times; ++x)
            Console.WriteLine("{0} {1}", x, aStack.Pop());
    }
}
```

Figure 19-12 The StackDemo program

Each of the simple data types (the integers and double) that are pushed onto the stack are implicitly boxed to become their reference types. Therefore, they have a ToString() method that is called automatically when they are written in the WriteLine() statement in the loop at the end of the program. The string and Student values are objects, so they are references and do not need to be boxed. When the Student object is displayed in the loop at the end of the program, its ToString() method that overrides the Object class method is used to produce the formatted display. Figure 19-13 shows the output of the program. The objects are popped from the stack in reverse order of their entry.

> > **NOTE**
> > Perhaps you have seen dishes in a spring-loaded stack in a cafeteria. The last dish is added to the top of the stack by pushing it onto the stack. The last dish added is the first one removed by the next cafeteria customer.

> > **NOTE**
> > In Chapter 9, you learned how Exceptions are traced through the method call stack.

NOTE C# also supports a Stack<T> class that uses generics. You will learn about generics in Chapter 20.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_887_0.png)

Figure 19-13 Output of the StackDemo application

### TWO TRUTHS AND A LIE: USING STACKS

- 1. A stack is a FIFO structure.
- 2. When you use a stack, the object-connecting links are maintained automatically as you add or remove list objects.
- 3. When you add a new node to the top of a stack, you push it; when you remove a data item from the top of a stack, you pop it.

The false statement is A stack is a LIFO structure.

## USING QUEUES

A **queue** is a form of linked list in which nodes are inserted at the end but removed from the beginning. In other words, a queue is a **first-in first-out (FIFO)** data structure. When you stand in line for a concert, you are in a queue; the first person in line is the first one to leave the line to enter the auditorium. When you insert an object into a queue, you **enqueue** it; the queue method is `Enqueue()`. When you remove an object from a queue, you **dequeue** it; the corresponding method is `Dequeue()`. Table 19-3 shows some useful methods and a property of the `Queue` class that you can use to create queues.

| Method or property | Description |
|---|---|
| `Clear()` | Removes all objects from the `Queue` |
| `Contains()` | Determines whether an element is in the `Queue` |
| `Peek()` | Returns the object at the top of the `Queue` without removing it |
| `Dequeue()` | Returns and removes the object at the front of the `Queue` |
| `Enqueue()` | Inserts an object at the end of the `Queue` |
| `Count` | Gets the number of elements in the `Queue` |

Table 19-3 Useful `Queue` class methods and a property

Queues have many uses in computer systems. For example, many computers on a network might share a printer. When you send a job to the printer, it gets a place in a queue; other jobs that arrived prior to yours will be processed first.

Figure 19-14 shows a program that demonstrates a `Queue` of different objects. Figure 19-15 displays the output. Notice that the first object enqueued is the first object dequeued.

```
```csharp
using System;
using System.Collections;
public class QueueDemo
{
   public static void Main( )
   {
      Queue aQueue = new Queue( );
      Student aStudent = new Student( );
      aStudent.IDNumber = 333;
      aStudent.Name = "Brooke";
      aStudent.PhoneNumber = "555-9191";
      aQueue.Enqueue(19);
      aQueue.Enqueue(6.8);
      aQueue.Enqueue("Hello");
      aQueue.Enqueue(aStudent);
      aQueue.Enqueue(100);
      int times = aQueue.Count;
      Console.WriteLine("Number of items: {0}", aQueue.Count);
      for(int x = 0; x < times; ++x)
         Console.WriteLine("{0} {1} ", x, aQueue.Dequeue( ));
   }
}
```
```

Figure 19-14 The QueueDemo class

![](img/eb7f478c8faf5839c481ed4df6f56c8b_889_0.png)

Figure 19-15 Output of the QueueDemo class

> > **NOTE:**
> > C# also supports a Queue<T> class. Queue<T> class works similarly to generics. You will learn more about generics in Chapter 20.

### TWO TRUTHS AND A LIE: USING QUEUES

- 1. A queue is a FIFO structure.
- 2. The queue insert method is Enqueue( ) and the removal method is Dequeue( ).
- 3. The Queue Peek( ) method removes an item from the bottom of the queue.
