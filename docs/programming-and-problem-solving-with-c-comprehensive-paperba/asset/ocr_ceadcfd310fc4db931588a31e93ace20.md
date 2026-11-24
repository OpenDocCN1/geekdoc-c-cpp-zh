Once this code is executed, `patientPtr` will always point to the same location. We can change the values stored in that location by dereferencing `patientPtr`, but we cannot assign a new value to `patientPtr` itself. That is, we cannot make it point to another place in memory. As a result, the location it points to can never become inaccessible. When we apply `delete` to a constant pointer, we can be assured that we are deleting precisely what was originally allocated, thereby preventing a memory leak.

In the next section we look at the use of pointers in another form of list implementation.

+   14.1.1 What is the keyword that we use in writing a C++ allocation expression? (pp. 718–719)
+   14.1.2 What is the keyword that we use in writing a C++ deallocation expression? (pp. 720–721)
+   14.1.3 What is dynamic data? (p. 718)
+   14.1.4 What are the two things the new operator does? (p. 719)
+   14.1.5 Where do variables created by new reside? (p. 719)
+   14.1.6 What does the delete operator do in terms of the free store? (p. 719)

# 14.2 Sequential Versus Linked Structures

As we pointed out in Chapter 13, many problems in computing involve lists of items. In that chapter, we implemented the List ADT using an array to store the items in the list. The size of an array is fixed, but the number of items in the list varies.

If the list we are implementing is a sorted list—one whose components must be kept in ascending or descending order—certain operations are efficiently carried out using an array representation. For example, searching a sorted list for a particular value is done quickly by using a binary search. However, inserting and deleting items from a sorted list are inefficient operations when we are using an array representation. To insert a new item into its proper place in the list, we must shift the array elements down to make room for the new item (see FIGURE 14.4). Similarly, deleting an item from the list requires that we shift up all the array elements following the one to be deleted.

When insertions and deletions will occur frequently, there is a better data representation for a list: the **linked list**. A linked list is a collection of items, called **nodes**, that can be scattered about in memory, not necessarily in consecutive memory locations. Each node, typically represented as a struct, consists of two members:

+   * A component or item member, which contains one of the data values in the list
+   * A link member, which gives the location of the next node in the list

> **Linked list** A list in which the order of the components is determined by an explicit link member in each node, rather than by the sequential order of the components in memory.

| Component (Data) | Link (Location of next node) |
|---|---|