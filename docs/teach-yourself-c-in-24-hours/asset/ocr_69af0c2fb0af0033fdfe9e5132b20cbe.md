tail node. Therefore, on line 127 it creates a new InternalNode object, passing in the data and a pointer to itself. This invokes the constructor for the InternalNode object, shown on line 78.

The InternalNode constructor does nothing more than initialize its Data pointer with the address of the Data object it was passed and its next pointer with the node's address it was passed. In this case, the node it points to is the tail node. (The tail node passed in its own this pointer.)

Now that the InternalNode has been created, the address of that internal node is assigned to the pointer dataNode on line 127, and that address is in turn returned from the TailNode::insert() member function.

This returns us to HeadNode::insert(), where the address of the InternalNode is assigned to the HeadNode's next pointer (on line 155). Finally, the HeadNode's address is returned to the linked list on line 183, although this value is not stored in a variable. Nothing is done with it because the linked list already knows the address of the head node.

Why bother returning the address if it is not used? The insert() function is declared in the base class, Node. The return value is needed by the other implementations. If you change the return value of HeadNode::insert(), you get a compiler error; it is simpler just to return the HeadNode and let the linked list do nothing with it.

Let's review what happened: The data was inserted into the list. The list passed it to the head. The head blindly passed the data to whatever the head happened to be pointing to. In this first case, the head was pointing to the tail. The tail immediately created a new internal node, initializing the new node to point to the tail. The tail then returned the address of the new node to the head, which reassigned its next pointer to point to the new node.

Presto! The data is in the list in the right place, as illustrated in Figure 19.3.

After inserting the first data, program control resumes at line 195. Once again, the value is evaluated. For illustration purposes, assume that the value 3 is entered. This causes a new Data object to be created on line 201 and inserted into the list on line 202.

Once again, on line 183 the list passes the data to its HeadNode. The HeadNode::insert() function in turn passes the new value to whatever its next happens to be pointing to. As you know, it is now pointing to the node that contains the Data object whose value is 15. This invokes the InternalNode::insert() function on line 87.