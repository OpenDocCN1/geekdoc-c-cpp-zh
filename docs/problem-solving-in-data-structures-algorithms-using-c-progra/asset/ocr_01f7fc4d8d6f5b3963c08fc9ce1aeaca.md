Line 12. We keep track of the capacity of an array in a max variable of a stack structure.

Line 10: in init() function, we are passing the stack pointer and the size of memory that need to be allocated to the stack.

Line 12: we are allocating the memory sufficient to store "size" number of integer s. Moreover, this memory location is stored in the data field of a stack structure. Max is set to the size of the stack passed.

Line 19-20: Stack variable is created and initialized, a stack is initialized so that it will be able to contain at most 10 elements.

Line 22: push is used to add elements to the stack.

Line 24: pop is used to read and remove the top element of the stack.

Note: All the other function like, StackPush(), StackPop(), StackIsEmpty(), StackSize() and StackTop() will work for dynamically allocated stack array too.