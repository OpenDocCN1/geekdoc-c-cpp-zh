```
listPtr = new Node;
listPtr->name = "Emily";
tempPtr = new Node;
tempPtr->name = "James";
listPtr->link = tempPtr;
tempPtr->link = new Node;
tempPtr = tempPtr->link;
tempPtr->name = "Joules";
tempPtr->link = NULL;
return 0;
}
```

Add code to the main function that:

+   a. Outputs in order all names in the list.
+   b. Inserts the name "Joshua" in the list after "James" then outputs the modified list.
+   c. Deletes the node with "Joules" then outputs the modified list.
+   d. Deletes all nodes in the list.

+   2. Redo Practice Program 1, but instead of struct, use a named class Node. Your class should have appropriate member functions to set data and the link. Define and implement an appropriate constructor together with methods for inserting data to the head, and deleting all data from the list.

# PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways.

+   1. Write a void function that takes a linked list of integers and interchanges data in the first node with that in the last node. The function will take a pointer to the head of the list. After the function is called, it will retrieve data stored in it, then find and retrieve data stored in the last node. The function will then interchange the data of the first node with that of the last node. Note that your function will neither create nor destroy any nodes. It will simply interchange the data stored between the head and tail nodes. Place your function in a suitable test program.

+   2. Write a function called list_intersect that takes two call-by-reference arguments that are pointer variables pointing to the heads of two linked lists of values of type int. The function creates a new list that tracks and stores data that exists in both lists. Any data that does not