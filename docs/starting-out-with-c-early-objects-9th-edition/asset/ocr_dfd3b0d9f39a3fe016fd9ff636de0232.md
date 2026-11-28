# Figure 18-1

![](bbox=[0.33, 0.12, 0.65, 0.2])

The LIFO characteristic of a stack of plates in a cafeteria is also the primary characteristic of a stack data structure. The last data element placed on the stack is the first data retrieved from the stack.

# Applications of Stacks

Stacks are useful data structures for algorithms that work first with the last saved element of a series. For example, computer systems use stacks while executing programs. When a function is called, the computer system stores the program's return address, the parameters to the function, and the function's local variables on a stack. When the function returns, the local variables, parameters, and return address are removed from the stack.

# Static and Dynamic Stacks

There are two types of stack data structure: static and dynamic. Static stacks have a fixed size and are implemented as arrays. Dynamic stacks grow in size as needed and are implemented as linked lists. In this section you will see examples of both static and dynamic stacks.

# Stack Operations

A stack has two primary operations: push and pop. The push operation causes a value to be stored, or pushed onto the stack. For example, suppose we have an empty integer stack that is capable of holding a maximum of three values. With that stack we execute the following push operations.

```
push(5) ;
push(10) ;
push(15) ;
```

Figure 18-2 illustrates the state of the stack after each of these push operations.

# Figure 18-2

![](bbox=[0.33, 0.76, 0.65, 0.83])

The pop operation retrieves (and hence, removes) a value from the stack. Suppose we execute three consecutive pop operations on the stack shown in Figure 18-2. Figure 18-3 depicts the results.