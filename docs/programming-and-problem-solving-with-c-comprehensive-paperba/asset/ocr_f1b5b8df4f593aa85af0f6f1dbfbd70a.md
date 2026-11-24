topic in computer science. Indeed, entire books have been written and courses developed to cover the subject. A solid understanding of the fundamentals of linked lists is a prerequisite to creating more complex structures.

# Quick Check Answers

14.1.1 new 14.1.2 delete 14.1.3 Variables created during execution of a program by means of special operators. In C++, these operators are new and delete. 14.1.4 It creates an uninitialized variable (or array) and returns the address of this variable. 14.1.5 free store or heap. 14.1.6 It returns allocated memory to the free store. 14.2.1 Because pointers allow us to dynamically create the list to be only as long as necessary, 14.2.2 A pointer to the next node in the list. 14.2.3 A linked list is a collection of items that can be scattered about in memory where each item contains a link to the next item in the list. 14.2.4 A linked list is dynamic. 14.2.5 A pointer that points to the first node in a linked list. 14.3.1 A linked list composed of dynamically allocated nodes that are linked together by pointers. 14.3.2 A data structure that can expand and contract during execution. 14.3.3 The external head pointer. 14.3.4 Set the pointer of the existing node in the linked list to point to the new node. 14.4.1 Allocates a new node. Assign the value from the node pointer of the current node to the node pointer of the new node. Assign the value from the node pointer of the new node to the node pointer of the current node. Assign the value from the new node as appropriate. 14.4.2 Assign the value of the node pointer of the current node to a temporary pointer. Assign the value of the node pointer from the node pointed to by the node pointer current field to the current node to the node pointer field of the current node. (Assign the address of the node following the one to be deleted to the node pointer of the current node.) Delete the data associated with the temporary pointer.

```
while (currPtr != NULL) {
   cout << currPtr->value << endl;
   currPtr = currPtr->link;
}
```

14.4.4 It always returns false because a linked list cannot be full. 14.5.1 Deep copying. 14.5.2 Returning an object as the value of a function. 14.5.3 A copy constructor. 14.5.4 A constructor that is specifically designed to construct a new object based on an old object using deep copy semantics. 14.6.1 When the list is empty, when the value to be inserted is less than the first, and when the value to be inserted is greater than the last.

# Exam Preparation Exercises

+   1. Match the following terms with the definitions given below.
+   a. Pointer type
+   b. Indirect addressing
+   c. Direct addressing
+   d. Reference type
+   e. Shallow copy
+   f. Deep copy

+   i. Accessing a variable using its name
+   ii. Assigning the value of one object to another object, including the duplication of any pointed-to data
+   iii. Accessing a variable using an address stored in a pointer
+   iv. A simple type that can only be initialized with the address of a variable
+   v. A simple type that can be assigned the address of a variable
+   vi. Assigning the value of one object to another without duplicating any pointed-to data

+   2. Match the following terms with the definitions given below.
+   a. Heap
+   b. Memory leak
+   c. Inaccessible object
+   d. Dangling pointer
+   e. Destructor