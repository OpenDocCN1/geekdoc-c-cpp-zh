![](bbox=[0.206, 0.13, 0.893, 0.446])

FIGURE 17-5 UML class diagram of the class stackType

> NOTE
> Because C++ arrays begin with the index 0, we need to distinguish between the value of stackTop and the array position indicated by stackTop. If stackTop is 0, the stack is empty; if stackTop is nonzero, then the stack is nonempty and the top element of the stack is given by stackTop - 1.
> 
> Notice that the function copyStack is included as a private member. This is because we want to use this function only to implement the copy constructor and overloaded assignment operator. To copy a stack into another stack, the program can use the assignment operator.

Figure 17-6 shows this data structure, wherein stack is an object of type stackType. Note that stackTop can range from 0 to maxStackSize. If stackTop is nonzero, then stackTop - 1 is the index of the stackTop element of the stack. Suppose that maxStackSize = 100.