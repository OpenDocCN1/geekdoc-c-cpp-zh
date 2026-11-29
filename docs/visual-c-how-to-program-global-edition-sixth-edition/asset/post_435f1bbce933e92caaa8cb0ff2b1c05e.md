
public Node(int data)
{
 Data = data;
}

# Fig. 19.1 | Self-referential Node class declaration. (Part 2 of 2.)

Self-referential objects can be linked together to form useful data structures, such as lists, queues, stacks and trees. Figure 19.2 illustrates two self-referential objects linked together to form a linked list. A backslash (representing a null reference) is placed in the link member of the second self-referential object to indicate that the link does not refer to another object. The backslash is for illustration purposes; it does not correspond to the backslash character in C#. A null link normally indicates the end of a data structure.

Common Programming Error 19.1 Not setting the link in the last node of a list to null is a logic error.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_815_0.png)

# Fig. 19.2 | Self-referential class objects linked together.

Creating and maintaining dynamic data structures requires dynamic memory allocation—a program's ability to obtain more memory space at execution time to hold new nodes and to release space no longer needed. As you learned in Section 10.8, C# programs do not explicitly release dynamically allocated memory—rather, the CLR performs automatic garbage collection.

The new operator is essential to dynamic memory allocation. Operator new takes as an operand the type of the object to be dynamically allocated and returns a reference to an object of that type. For example, the statement

```
var nodeToAdd = new Node(null);
```

allocates the appropriate amount of memory to store a Node, initializes it and stores a reference to this object in nodeToAdd. If no memory is available, new throws an OutOfMemoryException. The constructor argument 10 specifies the Node object's data.

The following sections discuss lists, stacks, queues and trees. These data structures are created and maintained using dynamic memory allocation and self-referential classes.

## 19.4 Linked Lists

A linked list is a linear collection (i.e., a sequence) of self-referential class objects, called nodes, connected by reference links—hence, the term “linked” list. A program accesses a linked list via a reference to the first node of the list. Each subsequent node is accessed via the link-reference member stored in the previous node. By convention, the link reference in the last node of a list is set to null to mark the end of the list. Data is stored in a linked list dynamically—that is, each node is created as needed. A node can contain data of any type, including references to objects of other classes. Stacks and queues are also linear data structures—in fact, they may be viewed as constrained versions of linked lists. Trees are nonlinear data structures.

Lists of data can be stored in arrays, but linked lists provide several advantages. A linked list is appropriate when the number of data elements to be represented in the data structure is unpredictable. Unlike a linked list, the size of a conventional C# array cannot be altered, because the array size is fixed at creation time. Conventional arrays cannot become full, but linked lists become full only when the system has insufficient memory to satisfy dynamic memory allocation requests.

Performance Tip 19.1 An array can be declared to contain more elements than the number of items expected, possibly wasting memory. Linked lists provide better memory utilization in these situations, because they can grow and shrink at execution time.

Programmers can maintain linked lists in sorted order simply by inserting each new element at the proper point in the list (locating the proper insertion point does take time). They do not need to move existing list elements.

Performance Tip 19.2 The elements of an array are stored contiguously in memory to allow immediate access to any array element—the addresses of any element can be calculated directly from its index. Linked lists do not afford such immediate access to their elements—an element can be accessed only by traversing the list.

Normally linked-list nodes are not stored contiguously in memory. Rather, the nodes are logically contiguous. Figure 19.3 illustrates a linked list with several nodes. Note that the reference lastNode is not required to implement a linked list—it's an optimization that enables fast access to a linked list's last element.

Performance Tip 19.3 Using linked data structures and dynamic memory allocation (instead of arrays) for data structures that grow and shrink at execution time can save memory. Keep in mind, however, that reference links occupy space, and dynamic memory allocation incurs the overhead of method calls.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_816_0.png)

Fig. 19.3 | Linked list graphical representation.

### Linked-List Implementation

Figures 19.4–19.5 use an object of our List class to manipulate a list of miscellaneous object types. Class ListTest’s Main method (Fig. 19.5) creates a list of objects, inserts objects at the beginning of the list using List method InsertAtFront, inserts objects at the end of the list using List method InsertAtBack, deletes objects from the front of the list using List method RemoveFromFront and deletes objects from the end of the list using List method RemoveFromBack. After each insert and delete operation, the program invokes List method Display to output the current list contents. If an attempt is made to remove an item from an empty list, an EmptyListException occurs. A detailed discussion of the program follows.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_817_0.png)

Performance Tip 19.4 Insertion and deletion in a sorted array can be time consuming—all the elements following the inserted or deleted element must be shifted appropriately.

The program consists of four classes—ListNode (Fig. 19.4, lines 8–27), List (lines 30–161), EmptyListException (lines 164–176) and ListTest (Fig. 19.5). The classes in Fig. 19.4 create a linked-list library (defined in namespace LinkedListLibrary) that can be reused throughout this chapter. You should place the code of Fig. 19.4 in its own class library project, as we described in Section 15.13.

```
// Fig. 19.4: LinkedListLibrary.cs
// ListNode, List and EmptyListException class declarations.
using System;

namespace LinkedListLibrary
{
   // class to represent one node in a list
   class ListNode
   {
      // automatic read-only property Data
      public object Data { get; private set; }

      // automatic property Next
      public ListNode Next { get; set; }

      // constructor to create ListNode that refers to dataValue
      // and is last node in List
      public ListNode(object dataValue) : this(dataValue, null) { }

      // constructor to create ListNode that refers to dataValue
      // and refers to next ListNode in List
      public ListNode(object dataValue, ListNode nextNode)
      {
         Data = dataValue;
         Next = nextNode;
      } 
   }
}
```

Fig. 19.4 | ListNode, List and EmptyListException class declarations. (Part 1 of 4.)

```
29 // class List declaration
30 public class List
31 {
32 private ListNode firstNode;
33 private ListNode lastNode;
34 private string name; // string like "list" to display
35
36 // construct empty List with specified name
37 public List(string ListName)
38 {
39 name = ListName;
40 firstNode = lastNode = null;
41 }
42
43 // construct empty List with "list" as its name
44 public List() : this("list") { }
45
46 // Insert object at front of List. If List is empty,
47 // firstNode and lastNode will refer to same object.
48 // Otherwise, firstNode refers to new node.
49 public void InsertAtFront(object insertItem)
50 {
51 if (IsEmpty())
52 firstNode = lastNode = new ListNode(insertItem);
53 else
54 {
55 firstNode = new ListNode(insertItem, firstNode);
56 }
57 }
58
59 // Insert object at end of List. If List is empty,
60 // firstNode and lastNode will refer to same object.
61 // Otherwise, lastNode's Next property refers to new node.
62 public void InsertAtBack(object insertItem)
63 {
64 if (IsEmpty())
65 {
66 firstNode = lastNode = new ListNode(insertItem);
67 }
68 else
69 {
70 lastNode = lastNode.Next = new ListNode(insertItem);
71 }
72 }
73
74 // remove first node from List
75 public object RemoveFromFront()
76 {
77 if (IsEmpty())
78 {
79 {
80 }
```
