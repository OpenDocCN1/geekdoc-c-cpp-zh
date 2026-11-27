![](bbox=[0.02, 0.01, 0.95, 0.21])

At this point, nodePtr->value is greater or equal to number, so the loop terminates. The statement after the loop is executed: previousNodePtr->next = new Node(number, nodePtr); This final state of the list is illustrated in Figure 17-11.

# Figure 17-11

![](bbox=[0.02, 0.42, 0.95, 0.62])

This leaves the list in its final state. If you follow the links, from the head pointer to the NULL, you will see that the nodes are stored in the order of their value members.

# Checkpoint

+   17.5 What is the difference between appending a node to a list and inserting a node into a list?

+   17.6 Which is easier to code, appending or inserting?