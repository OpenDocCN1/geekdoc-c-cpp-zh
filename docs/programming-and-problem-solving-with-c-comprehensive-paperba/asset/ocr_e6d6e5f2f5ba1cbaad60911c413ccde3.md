+   - 14.2.4 What frequently occurring operations are more efficient for a linked list representation? (p. 725)
+   - 14.2.5 What is an external pointer? (p. 726)

# 14.3 Creating a Dynamic Linked List: A Walk-Through Example

In this section we walk through the creation of an example linked list so that we can see how the process works in one specific case. We represent the list as a linked structure whose nodes are dynamically allocated on the free store; the link member of each node contains the memory address of the next dynamic node. In this data representation, called a dynamic linked list, the arrows in the diagram of Figure 14.5 really do represent pointers (and the slash in the last node is the NULL pointer). We access the list with a pointer variable that holds the address of the first node in the list. This pointer variable, named head in Figure 14.5, is called the external pointer or head pointer. Every node after the first node is accessed by using the link member in the node before it.

+   - **Dynamic linked list**: A linked list composed of dynamically allocated nodes that are linked together by pointers.
+   - **External head pointer**: A variable that points to the first node in a dynamic linked list.
+   - **Dynamic data structure**: A data structure that can expand and contract during execution.

Such a list can expand or contract as the program executes. To insert a new item into the list, we allocate more space from the free store. To delete an item, we deallocate the memory assigned to it. We don't have to know in advance how long the list will be (that is, how many items it will hold). The only limitation is the amount of available memory space. Data structures built using this technique are called dynamic data structures.

To create a dynamic linked list, we begin by allocating the first node and saving the pointer to it in the external pointer. We then allocate a second node and store the pointer to it into the link member of the first node. We continue this process—allocating a new node and storing the pointer to it into the link member of the previous node—until we have finished adding nodes to the list.

Let's look at how we can use C++ pointer variables to create a dynamic linked list of float values. We begin with the following declarations:

```
typedef float ItemType;
struct NodeType
{
   ItemType component;
   NodeType* link;
};
typedef NodeType* NodePtr; // External pointer to list
NodePtr head;
NodePtr currPtr; // Pointer to current node
NodePtr newNodePtr; // Pointer to newest node
```

The order of these declarations is important. The Typedef for NodePtr refers to the identifier NodeType, so the declaration of NodeType must come first. (Remember that C++ requires every identifier to be declared before it is used.) Within the declaration of NodeType, we would like to declare link to be of type NodePtr, but we can't because the identifier NodePtr