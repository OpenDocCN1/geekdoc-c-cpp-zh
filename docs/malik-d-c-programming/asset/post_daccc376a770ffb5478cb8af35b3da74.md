
For a better understanding of this notation, suppose that the first node is at memory location 1200, and the second node is at memory location 1575. We thus have Figure 16-3.

![](img/aa84ba351d82a9d82a66bc1df372151c_1123_0.png)

### FIGURE 16-3 Linked list and values of the links

The value of the head is 1200, the data part of the first node is 45, and the link component of the first node contains 1575, the address of the second node. If no confusion arises, then we will use the arrow notation whenever we draw the figure of a linked list.

For simplicity and for the ease of understanding and clarity, Figures 16-3 through 16-6 use decimal integers as the values of memory addresses. However, in computer memory, the memory addresses are in binary.

Because each node of a linked list has two components, we need to declare each node as a class or struct. The data type of each node depends on the specific application—that is, what kind of data is being processed. However, the link component of each node is a pointer. The data type of this pointer variable is the node type itself. For the previous linked list, the definition of the node is as follows. (Suppose that the data type is int.)

```cpp
struct nodeType
{
   int info;
   nodeType *link;
};
```

The variable declaration is:

```cpp
nodeType *head;
```

## Linked Lists: Some Properties

To help you better understand the concept of a linked list and a node, some important properties of linked lists are described next.

Consider the linked list in Figure 16-4.

![](img/aa84ba351d82a9d82a66bc1df372151c_1123_1.png)

### FIGURE 16-4 Linked list with four nodes

This linked list has four nodes. The address of the first node is stored in the pointer head. Each node has two components: info, to store the info, and link, to store the address of the next node. For simplicity, we assume that info is of type int.

Suppose that the first node is at location 2000, the second node is at location 2800, the third node is at location 1500, and the fourth node is at location 3600. Therefore, the value of head is 2000, the value of the component link of the first node is 2800, the value of the component link of the second node is 1500, and so on. Also, the down arrow in the component link of the last node indicates that this value is nullptr. The number at the top of each node is the address of that node. The following table shows the values of head and some other nodes in the list shown in Figure 16-4.

| | Value | Explanation |
|---|---|---|
| head | 2000 | |
| head->info | 17 | Because head is 2000 and the info of the node at location 2000 is 17 |
| head->link | 2800 | |
| head->link->info | 92 | Because head->link is 2800 and the info of the node at location 2800 is 92 |

Suppose that current is a pointer of the same type as the pointer head. Then, the statement:

```
current = head;
```

![](img/aa84ba351d82a9d82a66bc1df372151c_1124_0.png)

### FIGURE 16-5 Linked list after the statement current = head; executes

Clearly, in Figure 16-5:

| | Value |
|---|---|
| current | 2000 |
| current->info | 17 |
| current->link | 2800 |
| current->link->info | 92 |

Now consider the statement:

```
current = current->link;
```

This statement copies the value of current->link, which is 2800, into current. Therefore, after this statement executes, current points to the second node in the list. (When working with linked lists, we typically use these types of statements to advance a pointer to the next node in the list.) See Figure 16-6.

![](img/aa84ba351d82a9d82a66bc1df372151c_1125_0.png)

### FIGURE 16-6 List after the statement current = current->link; executes

In Figure 16-6:

| Variable | Value |
|---|---|
| current | 2800 |
| current->info | 92 |
| current->link | 1500 |
| current->link->info | 63 |

Finally, note that in Figure 16-6:

| Expression | Value |
|---|---|
| head->link->link | 1500 |
| head->link->link->info | 63 |
| head->link->link->link | 3600 |
| head->link->link->link->link->info | 45 |
| current->link->link | 3600 |
| current->link->link->info | 45 |
| current->link->link->link | nullptr |
| current->link->link->link->info | Does not exist |

From now on, when working with linked lists, we will use only the arrow notation.

## TRAVERSING A LINKED LIST

The basic operations of a linked list are as follows: search the list to determine whether a particular item is in the list, insert an item in the list, and delete an item from the list.

These operations require the list to be traversed. That is, given a pointer to the first node of the list, we must step through the nodes of the list.

Suppose that the pointer head points to the first node in the list, and the link of the last node is nullptr. We cannot use the pointer head to traverse the list because if we use head to traverse the list, we would lose the nodes of the list. This problem occurs because the links are in only one direction. The pointer head contains the address of the first node, the first node contains the address of the second node, the second node contains the address of the third node, and so on. If we move head to the second node, the first node is lost (unless we save a pointer to this node). If we keep advancing head to the next node, we will lose all of the nodes of the list (unless we save a pointer to each node before advancing head), which is impractical because it would require additional computer time and memory space to maintain the list.

Therefore, we always want head to point to the first node. It now follows that we must traverse the list using another pointer of the same type. Suppose that current is a pointer of the same type as head. The following code traverses the list:

```
current = head;

while (current != nullptr)
{
    //Process the current node
    current = current->link;
}
```

For example, suppose that head points to a linked list of numbers. The following code outputs the data stored in each node:

```
current = head;

while (current != nullptr)
{
    cout << current->info << " ";
    current = current->link;
}
```

## ITEM INSERTION AND DELETION

This section discusses how to insert an item into, and delete an item from, a linked list. Consider the following definition of a node. (For simplicity, we assume that the info type is int. The next section, which discusses linked lists as an abstract data type (ADT) using templates, uses the generic definition of a node.)

```
struct NodeType
{
    int info;
    NodeType *link;
};
```

We will use the following variable declaration:

```
nodeType *head, *p, *q, *newNode;
```

### INSERTION

Consider the linked list shown in Figure 16-7.

![](img/aa84ba351d82a9d82a66bc1df372151c_1127_0.png)

### FIGURE 16-7 Linked list before item insertion

Suppose that p points to the node with info 65, and a new node with info 50 is to be created and inserted after p. Consider the following statements:

```
newNode = new nodeType; //create newNode
newNode->info = 50;     //store 50 in the new node
newNode->link = p->link;
p->link = newNode;
```

Table 16-1 shows the effect of these statements.

### TABLE 16-1 Inserting a Node in a Linked List

| Statement | Effect |
| :--- | :--- |
| `newNode = new nodeType;` | Diagram showing head, p, and newNode as separate nodes |
| `newNode->info = 50;` | Diagram showing newNode containing value 50 |
| `newNode->link = p->link;` | Diagram showing newNode linking to node 34 |
| `p->link = newNode;` | Diagram showing p linking to newNode, completing insertion |

Note that the sequence of statements to insert the node is very important because to insert newNode in the list, we use only one pointer, p, to adjust the links of the node of the linked list. Suppose that we reverse the sequence of the statements and execute the statements in the following order:

```
p->link = newNode;
newNode->link = p->link;
```

Figure 16-8 shows the resulting list after these statements execute.

![](img/aa84ba351d82a9d82a66bc1df372151c_1128_0.png)

### FIGURE 16-8 List after the execution of the statement p->link = newNode; followed by the execution of the statement newNode->link = p->link;

From Figure 16-8, it is clear that newNode points back to itself and the remainder of the list is lost.

Using two pointers, we can simplify the insertion code somewhat. Suppose q points to the node with info 34 (see Figure 16-9).

![](img/aa84ba351d82a9d82a66bc1df372151c_1128_1.png)

### FIGURE 16-9 List with pointers p and q

The following statements insert newNode between p and q.

```
newNode->link = q;
p->link = newNode;
```

The order in which these statements execute does not matter. To illustrate this, suppose that we execute the statements in the following order:

```
p->link = newNode;
newNode->link = q;
```

Table 16-2 shows the effect of these statements.
