The statement ‘case label should be a constant expression of integral type’ is correct but incomplete. A further refinement states that ‘Case label should be a compile-time constant expression of integral type’. This means that the value of the expression should be known at the compile time. In the mentioned code, the initialization is a run time initialization, so the value of initializer can only be determined at the run time. This is not allowed for case labels and hence leads to a compilation error.

# 23. Do all the variables need to be initialized explicitly?

No, all the variables need not be initialized explicitly. The variables that are defined outside all functions (i.e. in file/global scope with either external or internal linkage) and the variables defined inside a function with internal linkage (i.e. with static storage class specifier) are implicitly initialized with a base value, if not initialized explicitly. For example, integers are implicitly initialized with 0, float with 0.0, char with ‘\0’, if explicit initializers are not given. It is important to note that even if static variables are present inside Block/local scope, they are initialized only once.

The variables defined inside a function with no linkage (i.e. auto variables or register variables) will have undefined values (i.e. garbage values), if they are not explicitly initialized. If they are not initialized, the user should make sure that they are assigned some value before they are used.

# 24. Where are the variables stored in the memory?

Depending upon their lifetime, variables are stored in one of the following three memory regions:

+   1. Variables that are defined outside all the functions (i.e. in file/global scope with an external or an internal linkage) and the variables defined inside a function with internal linkage (i.e. with static storage class specifier) exist for the lifetime of a program’s execution. These variables are stored in a data segment. A data segment is a fixed size area in the memory set aside for these variables.

![](bbox=[0.7, 0.49, 0.93, 0.76])

+   2. Variables that are defined inside the block/local scope without using the static storage class specifier (i.e. auto variables) come into existence when the program control enters the block of code containing them and they cease to exist when the program control leaves that block of code. These variables are stored in a stack. A stack is an area of memory that starts out small and grows automatically up to some predefined limit. The stack is kept in the region of memory known as the stack segment.

+   3. The third type of memory area is used not to actually store the variables but to store the objects pointed to by pointer variables. This type of memory area is used to store the objects that have allocated lifetime. This memory area is known as a heap. A heap is another area that starts out small and grows, but it grows only when there is an explicit call to some memory allocation functions like malloc, calloc or realloc. The heap, like the stack, has a limit on how much it can grow. The heap can share memory segment either with the stack or the data segment or can have its own segment (i.e. extra segment).