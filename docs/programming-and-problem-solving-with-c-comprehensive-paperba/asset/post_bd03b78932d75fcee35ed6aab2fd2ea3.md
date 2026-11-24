
## Problem-Solving Case Study

```
while (list.HasNext())
{
    entry1 = list.GetNextItem();
    cout << entry1.GetNameStr() << " * " << entry1.GetTimeStr() << endl;
}
return 0;
```

![](img/072322c3be4443731901ac3fb2a79d1a_787_0.png)

## Testing and Debugging

One common error—leaving inaccessible objects on the free store—usually results from either a shallow copy operation or incorrect use of the new operator. In Figure 14.6, we showed how the built-in assignment operator causes a shallow copy: the dynamic data object originally pointed to by one pointer variable remains allocated but is inaccessible. Misuse of the new operator also can leave dynamic data inaccessible. For example, execution of the code fragment

```
float* floatPtr;
floatPtr = new float;
*floatPtr = 38.5;
floatPtr = new float;
```

creates an inaccessible object: the dynamic variable containing 38.5. The problem is that we assigned a new value to floatPtr in the last statement without first deallocating the variable it pointed to. To guard against this kind of error, examine every use of the new operator in your code. If the associated variable currently points to data, delete the pointed-to data before executing the new operation.

Finally, dangling pointers are a source of errors and can be difficult to detect. One cause of dangling pointers is the deallocation of a dynamic data object that is pointed to by more than one pointer. Figures 14.2d and 14.2e picture this situation. A second cause of dangling pointers is returning a pointer to an automatic variable from a function. The following function, which returns a function value of type int*, is erroneous:

```
int* Func()
{
    int n;
    .
    .
    .
    return &n;
}
```

Remember that automatic variables are implicitly created at block entry and implicitly destroyed at block exit. The preceding function returns a pointer to the local variable n, but n disappears as soon as control exits the function. The caller of the function, therefore, receives a dangling pointer. Dangling pointers are hazardous for the same reason that uninitialized pointers are hazardous: When your program dereferences incorrect pointer values, it will access memory locations whose contents are unknown.

Testing and debugging a linked structure are complicated by the fact that each item in the structure contains not only a data portion but also a link to the next item. Algorithms must correctly account for both the data and the link.

### Testing and Debugging Hints

- 1. A function must not return a pointer to automatic local data; otherwise, a dangling pointer will result.
- 2. If ptrA and ptrB point to the same dynamic data object, the statement `delete ptrA;` makes ptrB become a dangling pointer. You should now assign the value NULL to ptrB rather than leave it dangling.
- 3. Deallocate dynamic data when it is no longer needed. Memory leaks can cause you to run out of memory space.
- 4. Inaccessible objects—another cause of memory leaks—are caused by
  - a. Shallow copying of pointers that point to dynamic data. When designing C++ classes whose data members point to dynamic data, be sure to provide a deep copy operation and a copy constructor.
  - b. Using the new operation when the associated variable already points to dynamic data. Before executing new, use delete to deallocate the data that is currently pointed to.
- 5. Make sure that the link member in the last node of a dynamic linked list has been set to NULL.
- 6. When visiting the components in a dynamic linked list, test for the end of the list in such a way that you don’t try to dereference the NULL pointer. On many systems, dereferencing the NULL pointer will cause a run-time error.
- 7. Be sure to initialize the external pointer to each dynamic data structure.
- 8. Do not use `currPtr++;` to make currPtr point to the next node in a dynamic linked list. The list nodes are not necessarily in consecutive memory locations on the heap.
- 9. Keep close track of pointers. Changing pointer values prematurely may cause problems when you try to access the pointed-to variable.
- 10. If a C++ class that points to dynamic data has a class destructor but not a copy-constructor, do not pass a class object to a function using pass by value. A shallow copy will occur, and both the parameter and the argument will point to the same dynamic data. When the function returns, the parameter's destructor is executed, destroying the argument's dynamic data.
- 11. The delete operator must be applied to a pointer whose value was previously returned by new. Also, the delete operation leaves the value of the pointer variable undefined; do not use the variable again until you have assigned a new value to it.
- 12. A function must not return a pointer to automatic local data; otherwise, a dangling pointer will result.

## Summary

A powerful use of pointers is to create dynamic variables. While a pointer variable can be declared at compile time, the data to which the pointer points is only created at run time. The built-in operator new creates a variable on the free store (heap) and returns the address of that variable, for storage in a pointer variable. A dynamic variable is not given a name, but rather is accessed through a pointer variable.

The use of dynamic data saves memory space because a variable is created only when it is needed at run time. When a dynamic variable is no longer needed, it can be deallocated (using delete) and the memory space can be reused. Use of dynamic data can also save machine (computing) time when large structures are being sorted. With this approach, we simply rearrange the pointers to the large structures, rather than the large structures themselves.

When C++ class objects point to data on the free store, it is important to distinguish between shallow copy and deep copy operations. A shallow copy of one class object to another copies only the pointers and results in two class objects pointing to the same dynamic variable. A deep copy results in two distinct copies of the pointed-to data. Classes that manipulate dynamic data usually require a complete collection of support routines: one or more constructors, a destructor (for cleaning up the free store), a deep copy operation, and a copy-constructor (for deep copying during initialization of one class object by another).

Dynamic data structures grow and contract during run time. They are made up of nodes that contain two kinds of members: (1) the component and (2) one or more pointers to nodes of the same type. The pointer to the first node is saved in a variable called the external pointer to the structure.

A linked list is a data structure in which the components are logically next to each other, rather than physically next to each other as they are in an array. A linked list can be represented as a collection of dynamic nodes, linked together by pointers. The end of a dynamic linked list is indicated by the special pointer constant NULL. Common operations on linked lists include inserting a node, deleting a node, and traversing the list (visiting each node from first to last).

In this chapter, we used linked lists to implement lists. Linked lists are also used to implement many data structures other than lists. The study of data structures forms a major topic in computer science. Indeed, entire books have been written and courses developed to cover the subject. A solid understanding of the fundamentals of linked lists is a prerequisite to creating more complex structures.

## Quick Check Answers

14.1.1 new 14.1.2 delete 14.1.3 Variables created during execution of a program by means of special operators. In C++, these operators are new and delete. 14.1.4 It creates an uninitialized variable (or array) and returns the address of this variable. 14.1.5 free store or heap. 14.1.6 It returns allocated memory to the free store. 14.2.1 Because pointers allow us to dynamically create the list to be only as long as necessary, 14.2.2 A pointer to the next node in the list. 14.2.3 A linked list is a collection of items that can be scattered about in memory where each item contains a link to the next item in the list. 14.2.4 A linked list is dynamic. 14.2.5 A pointer that points to the first node in a linked list. 14.3.1 A linked list composed of dynamically allocated nodes that are linked together by pointers. 14.3.2 A data structure that can expand and contract during execution. 14.3.3 The external head pointer. 14.3.4 Set the pointer of the existing node in the linked list to point to the new node. 14.4.1 Allocates a new node. Assign the value from the node pointer of the current node to the node pointer of the new node. Assign the value from the node pointer of the new node to the node pointer of the current node. Assign the value from the new node as appropriate. 14.4.2 Assign the value of the node pointer of the current node to a temporary pointer. Assign the value of the node pointer from the node pointed to by the node pointer current field to the current node to the node pointer field of the current node. (Assign the address of the node following the one to be deleted to the node pointer of the current node.) Delete the data associated with the temporary pointer.

```
while (currPtr != NULL) {
   cout << currPtr->value << endl;
   currPtr = currPtr->link;
}
```

14.4.4 It always returns false because a linked list cannot be full. 14.5.1 Deep copying. 14.5.2 Returning an object as the value of a function. 14.5.3 A copy constructor. 14.5.4 A constructor that is specifically designed to construct a new object based on an old object using deep copy semantics. 14.6.1 When the list is empty, when the value to be inserted is less than the first, and when the value to be inserted is greater than the last.

## Exam Preparation Exercises

- 1. Match the following terms with the definitions given below.
  - a. Pointer type
  - b. Indirect addressing
  - c. Direct addressing
  - d. Reference type
  - e. Shallow copy
  - f. Deep copy

  - i. Accessing a variable using its name
  - ii. Assigning the value of one object to another object, including the duplication of any pointed-to data
  - iii. Accessing a variable using an address stored in a pointer
  - iv. A simple type that can only be initialized with the address of a variable
  - v. A simple type that can be assigned the address of a variable
  - vi. Assigning the value of one object to another without duplicating any pointed-to data

- 2. Match the following terms with the definitions given below.
  - a. Heap
  - b. Memory leak
  - c. Inaccessible object
  - d. Dangling pointer
  - e. Destructor
