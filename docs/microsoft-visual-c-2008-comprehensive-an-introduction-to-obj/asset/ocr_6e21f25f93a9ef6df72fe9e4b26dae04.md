# # USING STACKS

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

The Stack class is designed to stack Objects. Therefore, it can hold any type of object (because all C# classes derive from Object), and the types can even be mixed. For example, Figure 19-12 shows a StackDemo class. The statement using System.Collections;

> > **NOTE**
> > Perhaps you have seen dishes in a spring-loaded stack in a cafeteria. The last dish is added to the top of the stack by pushing it onto the stack. The last dish added is the first one removed by the next cafeteria customer.

> > **NOTE**
> > In Chapter 9, you learned how Exceptions are traced through the method call stack.