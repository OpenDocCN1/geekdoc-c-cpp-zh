```
public Node(int data)
{
 Data = data;
}
```

# Fig. 19.1 | Self-referential Node class declaration. (Part 2 of 2.)

Self-referential objects can be linked together to form useful data structures, such as lists, queues, stacks and trees. Figure 19.2 illustrates two self-referential objects linked together to form a linked list. A backslash (representing a null reference) is placed in the link member of the second self-referential object to indicate that the link does not refer to another object. The backslash is for illustration purposes; it does not correspond to the backslash character in C#. A null link normally indicates the end of a data structure.

Common Programming Error 19.1 Not setting the link in the last node of a list to null is a logic error.

![](bbox=[0.38, 0.455, 0.61, 0.5])

# Fig. 19.2 | Self-referential class objects linked together.

Creating and maintaining dynamic data structures requires dynamic memory allocation—a program's ability to obtain more memory space at execution time to hold new nodes and to release space no longer needed. As you learned in Section 10.8, C# programs do not explicitly release dynamically allocated memory—rather, the CLR performs automatic garbage collection.

The new operator is essential to dynamic memory allocation. Operator new takes as an operand the type of the object to be dynamically allocated and returns a reference to an object of that type. For example, the statement

```
var nodeToAdd = new Node(null);
```

allocates the appropriate amount of memory to store a Node, initializes it and stores a reference to this object in nodeToAdd. If no memory is available, new throws an OutOfMemoryException. The constructor argument 10 specifies the Node object's data.

The following sections discuss lists, stacks, queues and trees. These data structures are created and maintained using dynamic memory allocation and self-referential classes.

# 19.4 Linked Lists

A linked list is a linear collection (i.e., a sequence) of self-referential class objects, called nodes, connected by reference links—hence, the term “linked” list. A program accesses a linked list via a reference to the first node of the list. Each subsequent node is accessed via