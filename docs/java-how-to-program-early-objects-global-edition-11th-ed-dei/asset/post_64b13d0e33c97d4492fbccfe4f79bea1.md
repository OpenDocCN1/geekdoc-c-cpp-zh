
tion carefully walks you through the specifications of the high-level language and describes the algorithms you'll need to convert each high-level language statement into machine-language instructions. If you enjoy being challenged, you might attempt the enhancements to both the compiler and the Simpletron Simulator suggested in the exercises.

## 21.2 Self-Referential Classes

A self-referential class contains an instance variable that refers to another object of the same class type. For example, the generic Node class declaration

```
class Node<E> {
   private E data;
   private Node<E> nextNode; // reference to next linked node
   public Node( E data ) { /* constructor body */ }
   public void setData( E data ) { /* method body */ }
   public E getData() { /* method body */ }
   public void setNextNode( Node<E> next ) { /* method body */ }
   public Node<E> getNext() { /* method body */ }
}
```

has two private instance variables—data (of the generic type E) and Node<E> variable nextNode. Variable nextNode references a Node<E> object, an object of the same class being declared here—hence the term “self-referential class.” Field nextNode is a link—it “links” an object of type Node<E> to another object of the same type. Type Node<E> also has five methods: a constructor that receives a value to initialize data, a setData method to set the value of data, a getData method to return the value of data, a setNext method to set the value of nextNode and a getNext method to return a reference to the next node.

Programs can link self-referential objects together to form such useful data structures as lists, queues, stacks and trees. Figure 21.1 illustrates two self-referential objects linked together to form a list—15 and 10 are the data values in Node<Integer> objects. A backslash (\)—representing a null reference—is placed in the link member of the second self-referential object to indicate that the link does not refer to another object. The backslash is illustrative; it does not correspond to the backslash character in Java. By convention, in code we use null to indicate the end of a data structure.

![](img/4280821619cd5e3c795c4b5e26f298e0_900_0.png)

Fig. 21.1 | Self-referential-class objects linked together.

## 21.3 Dynamic Memory Allocation

Creating and maintaining dynamic data structures requires dynamic memory allocation—allowing a program to obtain more memory space at execution time to hold new nodes and to release space no longer needed. Remember that Java does not require you to explicitly release dynamically allocated memory. Rather, Java performs automatic garbage collection of objects that are no longer referenced in a program.

The limit for dynamic memory allocation can be as large as the amount of available physical memory in the computer or the amount of available disk space in a virtual-memory system. Often the limits are much smaller, because the computer's available memory must be shared among many applications.

The declaration and class-instantiation expression

```
// 10 is nodeToAdd's data
Node<Integer> nodeToAdd = new Node<Integer>(10);
```

allocates a Node<Integer> object and returns a reference to it, which is assigned to nodeToAdd. If insufficient memory is available, the preceding expression throws an OutOfMemoryError. The sections that follow discuss lists, stacks, queues and trees—all of which use dynamic memory allocation and self-referential classes to create dynamic data structures.

## 21.4 Linked Lists

A linked list is a linear collection (i.e., a sequence) of self-referential-class objects, called nodes, connected by reference links—hence, the term "linked" list. Typically, a program accesses a linked list via a reference to its first node. The program accesses each subsequent node via the link reference stored in the preceding node. By convention, the link reference in the last node of the list is set to null to indicate "end of list." Data is stored in and removed from linked lists dynamically—the program creates and deletes data nodes as necessary. Stacks and queues are also linear data structures and, as we'll see, are constrained versions of linked lists. Trees are nonlinear data structures.

Lists of data can be stored in conventional Java arrays, but linked lists provide several advantages. A linked list is appropriate when the number of data elements to be represented in the data structure is unpredictable. Linked lists are dynamic, so the length of a list can increase or decrease as necessary, whereas the size of a conventional Java array cannot be altered—it's fixed when the program creates the array. [Of course, ArrayLists can grow and shrink.] Conventional arrays can become full. Linked lists become full only when the system has insufficient memory to satisfy dynamic storage allocation requests. Package java.util contains class LinkedList (discussed in Chapter 16) for implementing and manipulating linked lists that grow and shrink during program execution.

> Performance Tip 21.1 After locating the insertion point, insertion into a linked list is fast—only two references have to be modified. All existing node objects remain at their current locations in memory.

Linked lists can be maintained in sorted order simply by inserting each new element at the proper point in the list. (It does, of course, take time to locate the proper insertion point.) Existing list elements do not need to be moved.

> Performance Tip 21.2 Insertion and deletion in a sorted array can be time consuming—all the elements following the inserted or deleted element must be shifted appropriately.

### 21.4.1 Singly Linked Lists

Linked list nodes normally are not stored contiguously in memory. Rather, they're logically contiguous. Figure 21.2 illustrates a linked list with several nodes. This diagram presents a singly linked list—each node contains one reference to the next node in the list. Often, linked lists are implemented as doubly linked lists—each node contains a reference to the next node in the list and a reference to the preceding one.

Performance Tip 21.3 The elements of an array are contiguous in memory. This allows immediate access to any array element, because its address can be calculated directly as an offset from the beginning of the array. Linked lists do not afford such immediate access—an element can be accessed only by traversing the list from the front (or the back in a doubly linked list).

![](img/4280821619cd5e3c795c4b5e26f298e0_902_0.png)

Fig. 21.2 | Linked-list graphical representation.

### 21.4.2 Implementing a Generic List Class

The program of Figs. 21.3–21.4 uses an object of our generic List class to manipulate a list of miscellaneous objects. The program consists of three classes—ListNode (Fig. 21.3, lines 8–28), List (Fig. 21.3, lines 31–132) and ListTest (Fig. 21.4). Encapsulated in each List object is a linked list of ListNode objects.

[Note: The List and ListNode classes are placed in the package com.deitel.datastructures, so that they can be reused throughout this chapter. In Section 21.4.10, we discuss the package statement (line 3 of Fig. 21.3) and show how to compile and run programs that use classes in your own packages.]

```
1 // Fig. 21.3: List.java
2 // ListNode and List class declarations.
3 package com.deitel.datastructures;
4 
5 import java.util.NoSuchElementException;
6 
7 // class to represent one node in a list
8 class ListNode<E> 
9 { // package access members; List can access these directly
10 E data; // data for this node
11 ListNode<E> nextNode; // reference to the next node in the list
12 
13 // constructor creates a ListNode that refers to object
14 ListNode( E object ) { this( object, null ); }
15
```

Fig. 21.3 | ListNode and List class declarations. (Part 1 of 4.)

```
// constructor creates ListNode that refers to the specified
// object and to the next ListNode
ListNode(E object, ListNode<E> node) {
data = object;
nextNode = node;
}

// return reference to data in node
E getData() { return data; }

// return reference to next node in list
ListNode<E> getNext() { return nextNode; }
}

// class List definition
public class List<E> {
private ListNode<E> firstNode;
private ListNode<E> lastNode;
private String name; // string like "list" used in printing

// constructor creates empty List with "list" as the name
public List() { this("list"); }

// constructor creates an empty List with a name
public List(String name) {
name = name;
firstNode = lastNode = null;
}

// insert item at front of List
public void insertAtFront(E insertItem) {
if (isEmpty()) { // firstNode and lastNode refer to same object
firstNode = lastNode = new ListNode<E>(insertItem);
}
else { // firstNode refers to new node
firstNode = new ListNode<E>(insertItem, firstNode);
}
}

// insert item at end of List
public void insertAtBack(E insertItem) {
if (isEmpty()) { // firstNode and lastNode refer to same object
firstNode = lastNode = new ListNode<E>(insertItem);
}
else { // lastNode's next refers to new node
lastNode = lastNode.nextNode = new ListNode<E>(insertItem);
}
}

// remove first node from List
public E removeFromFront() throws NoSuchElementException {
if (isEmpty()) { // throw exception if List is empty
```

Fig. 21.3 | ListNode and List class declarations. (Part 2 of 4.)
