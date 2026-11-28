# FIGURE 19.3 The linked list after the first node is inserted.

![](bbox=[0.225, 0.145, 0.815, 0.35])

On line 90, the InternalNode uses its data pointer to tell its Data object (the one whose value is 15) to call its compare() member function, passing in the new Data object (whose value is 3). This invokes the compare() function shown on line 31.

The two values are compared; and, because value is 15 and otherData.value is 3, the returned value is kIsLarger. This causes program flow to jump to line 97.

A new InternalNode is created for the new Data object. The new node points to the current InternalNode object, and the new InternalNode's address is returned from the InternalNode::insert() function to the HeadNode. Thus, the new node, whose object's value is smaller than the current node's object's value, is inserted into the list, and the list now looks like Figure 19.4.

# FIGURE 19.4 The linked list after the second node is inserted.

![](bbox=[0.225, 0.59, 0.815, 0.78])

In the third invocation of the loop, the customer adds the value 8. This is larger than 3 but smaller than 15, and so should be inserted between the two existing nodes. Progress is exactly like the previous example except that when the node whose object's value is 3 does the compare, rather than returning kIsLarger, it returns kIsSmaller (meaning that the object whose value is 3 is smaller than the new object, whose value is 8).