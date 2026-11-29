returns a reference to the removed data. After determining that a List is not empty, the method consists of four steps to remove the first node:

+   1. Assign firstNode.Data (the data being removed from the list) to variable removeItem (line 84).
+   2. If the objects to which firstNode and lastNode refer are the same object, the list has only one element, so the method sets firstNode and lastNode to null (line 89) to remove the node from the list (leaving the list empty).
+   3. If the list has more than one node, the method leaves reference lastNode as is and assigns firstNode.Next to firstNode (line 93). Thus, firstNode references the node that was previously the second node in the List.
+   4. Return the removeItem reference (line 96).

In Fig. 19.8, part (a) illustrates a list before a removal operation. The dashed lines and arrows in part (b) show the reference manipulations.

![](bbox=[0.13, 0.36, 0.85, 0.69])

# Method RemoveFromBack

Method RemoveFromBack (Fig. 19.4, lines 100–130) removes the last node of a list and returns a reference to the removed data. The method throws an EmptyListException (line 104) if the program attempts to remove a node from an empty list. The method consists of seven steps:

+   1. Assign lastNode.Data (the data being removed from the list) to variable removeItem (line 107).
+   2. If firstNode and lastNode refer to the same object (line 110), the list has only one element, so the method sets firstNode and lastNode to null (line 112) to remove that node from the list (leaving the list empty).