
This algorithm can be coded directly as the following function:

```
void RevPrint(NodePtr listPtr)
// Pre:  listPtr points to a list node or is NULL
// Post: If listPtr is not NULL, all nodes after listPtr have
//       been printed followed by the contents of listPtr;
//       else no action has been taken.
{
   if (listPtr != NULL)
   {
      RevPrint(listPtr->link);   // Recursive call
      cout << listPtr->component << endl;
   } // Empty else-clause is the base case
}
```

This algorithm seems complex enough to warrant a code walk-through. We use the following list:

![](img/072322c3be4443731901ac3fb2a79d1a_1005_0.png)

- Call 1: listPtr points to the node containing 45 and is not NULL. Execution of this call pauses until the recursive call with the argument listPtr->link has been completed.
- Call 2: listPtr points to the node containing 78 and is not NULL. Execution of this call pauses until the recursive call with the argument listPtr->link has been completed.
- Call 3: listPtr points to the node containing 1066 and is not NULL. Execution of this call pauses until the recursive call with the argument listPtr->link has been completed.
- Call 4: listPtr points to the node containing 1492 and is not NULL. Execution of this call pauses until the recursive call with the argument listPtr->link has been completed.
- Call 5: listPtr is NULL. Execution of this call is complete. Control returns to the preceding call.
- Call 4: listPtr->component (which is 1492) is printed. Execution of this call is complete. Control returns to the preceding call.
- Call 3: listPtr->component (which is 1066) is printed. Execution of this call is complete. Control returns to the preceding call.
- Call 2: listPtr->component (which is 78) is printed. Execution of this call is complete. Control returns to the preceding call.
- Call 1: listPtr->component (which is 45) is printed. Execution of this call is complete. Because this is the nonrecursive call, execution continues with the statement immediately following RevPrint(listPtr).

FIGURE 18.5 shows the execution of the RevPrint function. The parameters are pointers (memory addresses), so we use --> 45 to mean the pointer to the node whose component is 45.

![](img/072322c3be4443731901ac3fb2a79d1a_1006_0.png)

### FIGURE 18.5 Execution of RevPrint

## Copying a Dynamic Linked List

When working with linked lists, we sometimes need to create a duplicate copy (sometimes called a *clone*) of a linked list. For example, in Chapter 14, we wrote a copy-constructor for the `List` class. This copy-constructor creates a new class object that is a copy of another class object, including its dynamic linked list.

Suppose that we want to write a value-returning function that receives the external pointer to a linked list (`ListPtr`), makes a clone of the linked list, and returns the external pointer to the new list as the function value. A typical call to the function would be the following:

```
NodePtr listPtr;
NodePtr newListPtr;
.
.
.
newListPtr = PtrToCopy(listPtr);
```

Using iteration to copy a linked list is rather complicated. The following algorithm is essentially the same as the one used in the `List` copy-constructor.

```
PtrToCopy (in: listPtr) // Iterative algorithm
Out: Function value

If listPtr is NULL
    Return NULL

// Copy first node
Set fromPtr = listPtr
Set copyPtr = new NodeType
Set copyPtr->component = fromPtr->component

// Copy remaining nodes
Set toPtr = copyPtr
Set fromPtr = fromPtr->link
WHILE fromPtr is not NULL
    Set toPtr->link = new NodeType
    Set toPtr = toPtr->link
    Set toPtr->component = fromPtr->component
    Set fromPtr = fromPtr->link

Set toPtr->link = NULL
Return copyPtr
```

A recursive solution to this problem is far simpler, but it requires us to think recursively. To copy the first node of the original list, we can allocate a new dynamic node and copy the component value from the original list to the new node. However, we cannot yet fill in the link member of the new node: We must wait until we have copied the second node, so that we can store its address into the link member of the first node. Likewise, the copying of the second node cannot complete until we have finished copying the third node. Eventually, we copy the last node of the original list and set the link member of the copy node to NULL. At this point, the last node returns its own address to the next-to-last node, which stores the address into its link member. The next-to-last node returns its own address to the node before it, and so forth. The process is complete when the first node returns its address to the first (nonrecursive) call, yielding an external pointer to the new linked list.

```
PtrToCopy (in: fromPtr) // Recursive algorithm
Out: Function value

If fromPtr is NULL
    Return NULL
ELSE
    Set toPtr = new NodeType
    Set toPtr->component = fromPtr->component
    Set toPtr->link = PtrToCopy(fromPtr->link)
    Return toPtr
```

Like the solution to the Towers of Hanoi problem, this scheme looks too simple—yet it is the full algorithm. Because the argument that is passed to each recursive call is fromPtr->link, the number of nodes left in the original list becomes smaller with each call. The base case occurs when the pointer into the original list becomes NULL. Following is the C++ function that implements this algorithm.

```
NodePtr PtrToCopy(NodePtr fromPtr)
// Pre: fromPtr points to a list node or NULL
// Post: If fromPtr is not NULL, a copy of the entire sublist
//       starting with *fromPtr is on the free store and
//       function value is the pointer to front of this sublist
//       else
//       Return value is NULL

{
   NodePtr toPtr;      // Pointer to newly created node

   if (fromPtr == NULL)
      return NULL;     // Base case
   else
   {                   // Recursive case
      toPtr = new NodeType;
      toPtr->component = fromPtr->component;
      toPtr->link = PtrToCopy(fromPtr->link);
      return toPtr;
   }
}
```

Let's perform a code walk-through of the function call

```
newListPtr = PtrToCopy(listPtr);
```

using the following list:

![](img/072322c3be4443731901ac3fb2a79d1a_1008_0.png)

- Call 1: fromPtr points to the node containing 49 and is not NULL. A new node is allocated and its component value is set to 49.

![](img/072322c3be4443731901ac3fb2a79d1a_1008_1.png)

Execution of this call pauses until the recursive call with the argument fromPtr->link has been completed.

- Call 2: fromPtr points to the node containing 50 and is not NULL. A new node is allocated and its component value is set to 50.

![](img/072322c3be4443731901ac3fb2a79d1a_1009_0.png)

Execution of this call pauses until the recursive call with the argument fromPtr->link has been completed.

- Call 3: fromPtr points to the node containing 58 and is not NULL. A new node is allocated and its component value is set to 58.

![](img/072322c3be4443731901ac3fb2a79d1a_1009_1.png)

Execution of this call pauses until the recursive call with the argument fromPtr->link has been completed.

- Call 4: fromPtr is NULL. The list is unchanged.

![](img/072322c3be4443731901ac3fb2a79d1a_1009_2.png)

Execution of this call is complete. NULL is returned as the function value to the preceding call.

- Call 3: Execution of this call resumes by assigning the returned function value (NULL) to toPtr->link.

![](img/072322c3be4443731901ac3fb2a79d1a_1009_3.png)

Execution of this call is complete. The value of toPtr is returned to the preceding call.

- Call 2: Execution of this call resumes by assigning the returned function value (the address of the third node) to toPtr->link.

![](img/072322c3be4443731901ac3fb2a79d1a_1010_0.png)

Execution of this call is complete. The value of toPtr is returned to the preceding call.

- Call 1: Execution of this call resumes by assigning the returned function value (the address of the second node) to toPtr->link.

![](img/072322c3be4443731901ac3fb2a79d1a_1010_1.png)

Execution of this call is complete. Because this is the nonrecursive call, the value of toPtr is returned to the assignment statement containing the original call. The variable newListPtr now points to a copy of the original list.

QUICK CHECK 18.5.1 In writing a recursive algorithm that outputs the values in a linked list in reverse order, what would you use as the base case? What would be the general case? (pp. 977–978)

## 18.6 Recursion or Iteration?

Recursion and iteration are alternative ways of expressing repetition in a program. When iterative control structures are used, processes are made to repeat by embedding code in a looping structure such as a While, For, or Do-While. In recursion, a process is made to repeat by having a function call itself; a selection statement is used to control the repeated calls.

Which is the better approach—recursion or iteration? There is no simple answer to this question. The choice usually depends on two issues: efficiency and the nature of the problem being solved.

Historically, the quest for efficiency, in terms of both execution speed and memory usage, has favored iteration over recursion. Each time a recursive call is made, the system must allocate stack space for all parameters and (automatic) local variables. The overhead involved in any function call is time-consuming. On early, slow computers with limited memory capacity, recursive algorithms were visibly—sometimes painfully—slower than the iterative versions. By contrast, on modern, fast computers, the overhead of recursion is often so small that the increase in computation time is almost unnoticeable to the user. Except in cases where efficiency is absolutely critical, then, the choice between recursion and iteration more often depends on the second issue—the nature of the problem being solved.
