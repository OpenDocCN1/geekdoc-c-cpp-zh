
- 3. If the list is not empty, the new node is “linked” into the list by setting firstNode to a new ListNode object and initializing that object with insertItem and firstNode (line 65). When the ListNode constructor (lines 20–24) executes, it sets instance variable data to refer to the insertItem passed as an argument and performs the insertion by setting the nextNode reference of the new node to the ListNode passed as an argument, which previously was the first node.

In Fig. 22.6, part (a) shows a list and a new node during the insertAtFront operation and before the program links the new node into the list. The dotted arrows in part (b) illustrate Step 3 of the insertAtFront operation that enables the node containing 12 to become the new first node in the list.

![](img/7bdfb16b216e105fe58410de9f72b932_951_0.png)

**Fig. 22.6** | Graphical representation of operation insertAtFront.

### List Method insertAtBack

Method insertAtBack (lines 69–75 of Fig. 22.3) places a new node at the back of the list.

The steps are:

- 1. Call isEmpty to determine whether the list is empty (line 71).
- 2. If the list is empty, assign to firstNode and lastNode the ListNode that was initialized with insertItem (line 72). The ListNode constructor at lines 13–16 calls the constructor at lines 20–24 to set instance variable data to refer to the insertItem passed as an argument and to set reference nextNode to null.
- 3. If the list is not empty, line 74 links the new node into the list by assigning to lastNode.nextNode the reference to the new ListNode that was initialized with insertItem. ListNode's constructor (lines 13–16) sets instance variable data to refer to the insertItem passed as an argument and sets reference nextNode to null, because this is the last node in the list.

In Fig. 22.7, part (a) shows a list and a new node during the insertAtBack operation and before linking the new node into the list. The dotted arrows in part (b) illustrate Step 3 of method insertAtBack, which adds the new node to the end of a list that's not empty.

![](img/7bdfb16b216e105fe58410de9f72b932_952_0.png)

Fig. 22.7 | Graphical representation of operation insertAtBack.

### List Method removeFromFront

Method removeFromFront (lines 78–92 of Fig. 22.3) removes the first node of the list and returns a reference to the removed data. If the list is empty when the program calls this method, the method throws an EmptyListException (lines 80–81). Otherwise, the method returns a reference to the removed data. The steps are:

- 1. Assign firstNode.data (the data being removed) to removedItem (line 83).
- 2. If firstNode and lastNode refer to the same object (line 86), the list has only one element at this time. So, the method sets firstNode and lastNode to null (line 87) to remove the node from the list (leaving the list empty).
- 3. If the list has more than one node, then the method leaves reference lastNode as is and assigns the value of firstNode.nextNode to firstNode (line 89). Thus, firstNode references the node that was previously the second node in the list.
- 4. Return the removedItem reference (line 91).

In Fig. 22.8, part (a) illustrates the list before the removal operation. The dashed lines and arrows in part (b) show the reference manipulations.

![](img/7bdfb16b216e105fe58410de9f72b932_953_0.png)

Fig. 22.8 | Graphical representation of operation removeFromFront.

### List Method removeFromBack

Method removeFromBack (lines 95–118 of Fig. 22.3) removes the last node of a list and returns a reference to the removed data. The method throws an EmptyListException (lines 97–98) if the list is empty when the program calls this method. The steps are:

- 1. Assign lastNode.data (the data being removed from the list) to removedItem (line 100).
- 2. If the firstNode and lastNode refer to the same object (line 103), the list has only one element at this time. So, line 104 sets firstNode and lastNode to null to remove that node from the list (leaving the list empty).
- 3. If the list has more than one node, create the `ListNode` reference `current` and assign it `firstNode` (line 107).
- 4. Now “walk the list” with `current` until it references the node before the last node. The while loop (lines 110–111) assigns `current.nextNode` to `current` as long as `current.nextNode` (the next node in the list) is not `lastNode`.
- 5. After locating the second-to-last node, assign `current` to `lastNode` (line 113) to update which node is last in the list.
- 6. Set the `current.nextNode` to `null` (line 114) to remove the last node from the list and terminate the list at the current node.
- 7. Return the `removedItem` reference (line 117).

In Fig. 22.9, part (a) illustrates the list before the removal operation. The dashed lines and arrows in part (b) show the reference manipulations.

![](img/7bdfb16b216e105fe58410de9f72b932_954_0.png)

Fig. 22.9 | Graphical representation of operation removeFromBack.

### List Method print

Method print (lines 127–146) first determines whether the list is empty (lines 129–133). If so, print displays a message indicating that the list is empty and returns control to the calling method. Otherwise, print outputs the list's data. Line 136 creates `ListNode` `current` and initializes it with `firstNode`. While `current` is not `null`, there are more items in the list. Therefore, line 141 outputs a string representation of `current.data`. Line 142 moves to the next node in the list by assigning the value of reference `current.nextNode` to `current`. This printing algorithm is identical for linked lists, stacks and queues.

## 22.5 Stacks

A stack is a constrained version of a list—new nodes can be added to and removed from a stack only at the top. For this reason, a stack is referred to as a last-in, first-out (LIFO) data structure. The link member in the bottom node is set to null to indicate the bottom of the stack. A stack is not required to be implemented as a linked list—it can also be implemented using an array.

The primary methods for manipulating a stack are push and pop, which add a new node to the top of the stack and remove a node from the top of the stack, respectively. Method pop also returns the data from the popped node.

Stacks have many interesting applications. For example, when a program calls a method, the called method must know how to return to its caller, so the return address of the calling method is pushed onto the program-execution stack (discussed in Section 6.6). If a series of method calls occurs, the successive return addresses are pushed onto the stack in last-in, first-out order so that each method can return to its caller. Stacks support recursive method calls in the same manner as they do conventional nonrecursive method calls.

The program-execution stack also contains the memory for local variables on each invocation of a method during a program's execution. When the method returns to its caller, the memory for that method's local variables is popped off the stack, and those variables are no longer known to the program. If the local variable is a reference and the object to which it is referenced has no other variables referring to it, the object can be garbage collected.

Compilers use stacks to evaluate arithmetic expressions and generate machine-language code to process them. The exercises in this chapter explore several applications of stacks, including using them to develop a complete working compiler. Also, package java.util contains class Stack (see Chapter 20) for implementing and manipulating stacks that can grow and shrink during program execution.

In this section, we take advantage of the close relationship between lists and stacks to implement a stack class by reusing the List<T> class of Fig. 22.3. We demonstrate two different forms of reusability. First, we implement the stack class by extending class List. Then we implement an identically performing stack class through composition by including a reference to a List object as a private instance variable. The list, stack and queue data structures in this chapter are implemented to store references to objects of any type to encourage further reusability.

### Stack Class That Inherits from List<T>

Figures 22.10 and 22.11 create and manipulate a stack class that extends the List<T> class of Fig. 22.3. We want the stack to have methods push, pop, isEmpty and print. Essentially, these are the List<T> methods insertAtFront, removeFromFront, isEmpty and print. Of course, class List<T> contains other methods (such as insertAtBack and removeFromBack) that we would rather not make accessible through the public interface to the stack class. It's important to remember that all methods in List<T>'s public interface class also are public methods of the subclass StackInheritance<T> (Fig. 22.10). Each method of StackInheritance<T> calls the appropriate List<T> method—for example, method push calls insertAtFront and method pop calls removeFromFront. StackInheritance<T> clients can call methods isEmpty and print because they're inherited from List<T>. Class StackInheritance<T> is declared in package com.deitel.ch22 (line 3) for reuse. StackInheritance<T> does not import List<T>—the classes are in the same package.

```
 // Fig. 22.10: StackInheritance.java
 // StackInheritance extends class List.
 package com.deitel.ch22;

 public class StackInheritance<T> extends List<T>
 {
    // no-argument constructor
    public StackInheritance()
    {
       super( "Stack" );
    } // end StackInheritance no-argument constructor

    // add object to stack
    public void push(T object)
    {
       insertAtFront( object );
    } // end method push

    // remove object from stack
    public T pop() throws EmptyListException
    {
       return removeFromFront();
    } // end method pop
 } // end class StackInheritance
```

![](img/7bdfb16b216e105fe58410de9f72b932_955_0.png)
