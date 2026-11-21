# MORE SOPHISTICATED LINKED LISTS

The linked list discussed in the previous section is a **singly linked list**. The list begins with a reference to the first node, and each node contains a reference to a single next node. The list ends when a node's link is `null`.

> **MORE**
> 
> C# contains a class named `LinkedList<>` that provides linked list functionality for you to use. To understand this class, you must first learn about generic classes, which are covered in the next chapter.

You can also create a **circular, singly linked list** in which the last node holds a reference to the first node, as shown in the diagram in Figure 19-10. This list provides a closed circle.

![](bbox=[0.525, 0.195, 0.973, 0.305])

> **MORE**
> 
> Linked lists were developed in 1955 and 1956 by Allen Newell, Cliff Shaw, and Herbert Simon at RAND Corporation. They were the primary data structure of Information Processing Language (IPL), which has been used in early artificial intelligence programs such as the Logic Theory Machine, the General Problem Solver, and a chess program.

You can design class elements to be part of a **doubly linked list**. In a **doubly linked list**, each node contains two references: one to the next element and one to the previous element. With a doubly linked list, you can look for objects in either direction. For example, when searching for a `Student` with a relatively high ID number, it would be better to start a search from the end of the list and travel backward. Figure 19-11 shows how a doubly linked list looks in memory.

![](bbox=[0.525, 0.335, 0.973, 0.475])

You also can create a **circular, doubly linked list** in which the first node's previous reference points to the last object in the list, and the last node's next reference points to the first object in the list.

# USING A LINKED LIST

After you have placed objects in a linked list, you might want to store them in a data file, or you might want to search through the list to find a specific object. However, linked lists alone are of limited use. Their primary use is in enabling you to better understand two other structures: stacks and queues.

+   **T T F**
+   
+   **TWO TRUTHS AND A LIE: CREATING AND USING LINKED LISTS**
+   
+   1. Each object in a linked list is a node; you typically continue to traverse linked list objects until the link that belongs to the last node is `null`.
+   2. Typically, when you insert a new object into a linked list, the only action required is the reassignment of a single reference.
+   3. Linked lists can be singly linked or doubly linked, and might be circular.
+   
+   *The lie is statement #2. Typically, when you insert a new object into a linked list, the only actions required are the reassignment of two references.*