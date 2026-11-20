
![](img/1efaab5d34a978460f04ec9facb45c1a_649_0.png)

**FIGURE 13.3 Deleting a node from a list**

Another operation that would be helpful in the list ADT would be a delete method to remove a particular node. Recall from our discussion in Chapter 3 that by removing all references to an object, it becomes a candidate for garbage collection. Figure 13.3 shows how references would be updated to delete a node from a list. Care must be taken to accomplish the modifications to the references in the proper order to ensure that other nodes are not lost and that references continue to refer to valid, appropriate nodes in the list.

## Other Dynamic List Representations

You can use different list implementations, depending on the specific needs of the program you are designing. For example, in some situations it may make processing easier to implement a doubly linked list in which each node has not only a reference to the next node in the list but another reference to the previous node in the list. Our generic Node class might be declared as follows:

> KEY CONCEPT
> Many variations on the implementation
> of dynamically linked lists can be defined.

```
class Node
{
   int info;
   Node next, prev;
}
```

Figure 13.4 shows a doubly linked list. Note that, like a single linked list, the next reference of the last node is null. Similarly, the previous node of the first node is null since there is no node that comes before the first one. This type of structure makes it easy to move back and forth between nodes in the list but requires more effort to set up and modify.

![](img/1efaab5d34a978460f04ec9facb45c1a_649_1.png)

**FIGURE 13.4 A doubly linked list**

![](img/1efaab5d34a978460f04ec9facb45c1a_650_0.png)

**FIGURE 13.5 A list with front and rear references**

Another implementation of a linked list could include a header node for the list that has a reference to the front of the list and another reference to the rear of the list. A rear reference makes it easier to add new nodes to the end of the list. The header node could contain other information, such as a count of the number of nodes currently in the list. The declaration of the header node would be similar to the following:

```
class ListHeader
{
   int count;
   Node front, rear;
}
```

Note that the header node is not of the same class as the Node class to which it refers. Figure 13.5 depicts a linked list that is implemented using a header node.

Still other linked list implementations can be created. For instance, the use of a header can be combined with a doubly linked list, or the list can be maintained in sorted order. The implementation should cater to the type of processing that is required. Some extra effort to maintain a more complex data structure may be worthwhile if it makes common operations on the structure more efficient.

- SR 13.4 What is a dynamic data structure?
- SR 13.5 Describe the steps depicted in Figure 13.2 to insert a node into a list. What special cases exist?
- SR 13.6 Describe the steps depicted in Figure 13.3 to delete a node from a list. What special cases exist?
- SR 13.7 Suppose first is a reference to a Node object, and that it refers to the first node in a linked list. Show, in pseudocode, the steps that would count and return the number of nodes on the list.
- SR 13.8 What is a doubly linked list?
- SR 13.9 What is a header node for a linked list?

## 13.3 Linear Data Structures

In addition to lists, some data structures have become classic in that they represent important generic situations that commonly occur in computing. Like lists, a queue and a stack are linear data structures, meaning that the data they represent is organized in a linear fashion. This section explores some linear data structures in more detail.

### Queues

A queue is similar to a list except that it has restrictions on the way you put items in and take items out. Specifically, a queue uses first-in, first-out (FIFO) processing. That is, the first item put in the list is the first item that comes out of the list. Figure 13.6 depicts the FIFO processing of a queue.

> **KEY CONCEPT**
> 
> A queue is a linear data structure that manages data in a first-in, first-out manner.

Any waiting line is a queue. Think about a line of people waiting for a teller at a bank. A customer enters the queue at the back and moves forward as earlier customers are serviced. Eventually, each customer comes to the front of the queue to be processed.

Note that the processing of a queue is conceptual. We may speak in terms of people moving forward until they reach the front of the queue, but the reality might be that the front of the queue moves as elements come off. That is, we are not concerned at this point with whether the queue of customers moves toward the teller, or remains stationary as the teller moves when customers are serviced.

![](img/1efaab5d34a978460f04ec9facb45c1a_651_0.png)

**FIGURE 13.6 A queue data structure**

A queue data structure typically has the following operations:

- enqueue—adds an item to the rear of the queue
- dequeue—removes an item from the front of the queue
- empty—returns true if the queue is empty

### Stacks

A stack is a linear data structure that manages data in a last-in, first-out manner.

A stack is similar to a queue except that its elements go on and come off at the same end. The last item to go on a stack is the first item to come off, like a stack of plates in the cupboard or a stack of hay bales in the barn. A stack, therefore, processes information in a last-in, first-out (LIFO) manner, as shown in Figure 13.7.

A typical stack ADT contains the following operations:

- push—pushes an item onto the top of the stack
- pop—removes an item from the top of the stack
- peek—retrieves information from the top item of the stack without removing it
- empty—returns true if the stack is empty

The java.util package of the API contains a class called Stack that implements a java data structure. It contains methods that correspond to the standard stack operations, plus a method that searches for a particular object in the stack.

The Stack class has a search method that returns an integer corresponding to the position in the stack of the particular object. This type of searching is not usually considered to be part of the classic stack ADT.

![](img/1efaab5d34a978460f04ec9facb45c1a_652_0.png)

**FIGURE 13.7 A stack data structure**

Like ArrayList operations, the Stack operations operate on Object references. Because all objects are derived from the Object class, any object can be pushed onto a stack. If primitive types are to be stored, they must be treated as objects using the corresponding wrapper class. Unlike the Stack class, no class implementing a queue is defined in the Java API.

Let's look at an example that uses a stack to solve a problem. The program in Listing 13.4 accepts a string of characters that represents a secret message. The program decodes and prints the message.

## LISTING 13.4

```
//********************************************************************************
// Decode.java Author: Lewis/Loftus
// Demonstrates the use of the Stack class.
//********************************************************************************
import java.util.*;
public class Decode
{
//------------------------------------------
// Decodes a message by reversing each word in a string.
//------------------------------------------
public static void main (String[] args)
{
Scanner scan = new Scanner (System.in);
Stack word = new Stack();
String message;
int index = 0;
System.out.println ("Enter the coded message:");
message = scan.nextLine();
System.out.println ("The decoded message is:");
while (index < message.length())
{
// Push word onto stack
while (index < message.length() && message.charAt(index) != ' ')
{
word.push (new Character(message.charAt(index)));
index++;
}
}
// Print word in reverse
while (!word.empty())
    System.out.print (((Character)word.pop()).charValue());
System.out.print (" ");
index++;
}
System.out.println();
}
}
```

### OUTPUT

```
Enter the coded message:
artxE esehc esaelp
The decoded message is:
Extra cheese please
```

A message that has been encoded has each individual word in the message reversed. Words in the message are separated by a single space. The program uses the Stack class to push the characters of each word on the stack. When an entire word has been read, each character appears in reverse order as it is popped off the stack and printed.

## SELF-REVIEW QUESTIONS

- SR 13.10 How is a queue different from a list?
- SR 13.11 Show the contents of a queue after the following operations are performed. Assume the queue is initially empty.
  ```
  enqueue (5);
  enqueue (21);
  dequeue();
  enqueue (72);
  enqueue (37);
  enqueue (15);
  dequeue();
  ```
