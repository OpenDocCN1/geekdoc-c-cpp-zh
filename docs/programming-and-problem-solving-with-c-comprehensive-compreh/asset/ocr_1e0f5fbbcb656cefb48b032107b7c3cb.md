![](bbox=[0.12, 0.08, 0.52, 0.31])

newNodePtr -> link = The special pointer constant NULL is stored into the link member of the last node in the list. When used in the link member of a node, NULL means the end of the list. NULL is shown in the diagram as a slash (/) in the link member.

![](bbox=[0.12, 0.42, 0.42, 0.55])

currPtr = newNodePtr; currPtr is updated to point to the last node in the list (not shown).

We would like to generalize this algorithm so that we can use a loop to create a dynamic linked list of any length. In the algorithm, we used three pointers:

+   1. **head**, which was used in creating the first node in the list and became the external pointer to the list.
+   2. **newNodePtr**, which was used in creating a new node when it was needed.
+   3. **currPtr**, which was updated to always point to the last node in the linked list.

When building any dynamic linked list by adding each new node to the end of