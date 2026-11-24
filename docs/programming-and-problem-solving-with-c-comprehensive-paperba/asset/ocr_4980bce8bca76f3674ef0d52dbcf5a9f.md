![](bbox=[0.326, 0.055, 0.865, 0.313])

![](bbox=[0.333, 0.343, 0.853, 0.508])

> External pointer: A pointer that points to the first node in a linked list.

FIGURE 14.5 shows an abstract diagram of a linked list. An arrow is used in the link member of each node to indicate the location of the next node. The slash (/) in the link member of the last node signifies the end of the list. A separate named variable points to the first node in the list; this pointer is called the external pointer to the list. This variable is not a pointer within the linked list; rather, its purpose is to give the location of the first node. The identifier “head” is sometimes used to refer to the external pointer to a list.

Accessing the items in a linked list is a little like playing the children’s game of treasure hunt—each child is given a clue to the hiding place of the next clue, and the chain of clues eventually leads to the treasure.

As you look at Figure 14.5, you should observe two things. First, we have deliberately arranged the nodes in random positions. We have done so to emphasize the fact that the items in a linked list are not necessarily in adjacent memory locations (as they are in the array representation of Figure 14.4). Second, you may already be thinking of pointers when you see the arrows in the figure—and you would be right.

+   - 14.2.1 Why is it often more space efficient to implement a list using pointers rather than with an array? (p. 708)
+   - 14.2.2 Which member do we need in addition to the data members of a struct to use the struct as a node in a linked list? (p. 709)
+   - 14.2.3 What is the primary difference between an array and a linked list? (pp. 708–709)