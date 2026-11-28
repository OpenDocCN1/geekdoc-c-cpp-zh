# Figure 18-3

![](bbox=[0.3, 0.13, 0.65, 0.23])

As you can see from Figure 18-3, the last pop operation leaves the stack empty.

For a static stack (one with a fixed size), we will need a Boolean isFull operation. The isFull operation returns true if the stack is full and false otherwise. This operation is necessary to prevent a stack overflow in the event a push operation is attempted when all the stack's elements have values stored in them.

For both static and dynamic stacks we will need a Boolean isEmpty operation. The isEmpty operation returns true when the stack is empty and false otherwise. This prevents an error from occurring when a pop operation is attempted on an empty stack.

# A Static Stack Class

Now we examine a class IntStack that stores a static stack of integers and performs the stack operations we have discussed. The class has the member variables described in Table 18-1.

# Table 18-1 Members Variables of the Stack Class

| Member Variable | Description |
|---|---|
| stackArray | A pointer to int. When the constructor is executed, it uses stackArray to dynamically allocate an array for storage. |
| capacity | An integer that holds the size of the stack. This is the maximum number of elements the stack can hold, not the number of elements currently in the stack. |
| top | An integer that is used to mark the top of the stack. It specifies the position of the next item that will be added to the stack. |

The class's member functions are listed in Table 18-2.

# Table 18-2 Members Functions of the Stack Class

| Member Functions | Description |
|---|---|
| Constructor | The class constructor accepts an integer argument, which specifies the size of the stack. An integer array of this size is dynamically allocated and assigned to stackArray. Also, the variable top is initialized to 0 to indicate that the stack is currently empty. |
| push | The push function accepts an integer argument, which is pushed onto the top of the stack. |
| pop | The pop function uses an integer reference parameter. The value at the top of the stack is removed and copied into the reference parameter. |
| isEmpty | Returns true if the stack is empty, and false otherwise. The stack is empty when top is set to 0. |