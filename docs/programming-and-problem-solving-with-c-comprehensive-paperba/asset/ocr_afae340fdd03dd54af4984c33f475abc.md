![](bbox=[0.14, 0.06, 0.78, 0.37])

FIGURE 17.1 The Array and List as Linear Structures

![](bbox=[0.1, 0.44, 0.73, 0.75])

FIGURE 17.2 A Linked Implementation of a Sparsely Filled Array Conserves Space

Something else to keep in mind is that any implementation of a data structure is representing a corresponding ADT. For example, a List class has an interface that represents a list ADT. Because of this, when we look at a library of implementations such as the STL, it is tempting to automatically use the provided linked List type to implement the abstract list in a problem. But what if the problem requirements specify that the list is built from file data at the start of the run, with few subsequent deletions and additions? That argues for an array-based implementation.