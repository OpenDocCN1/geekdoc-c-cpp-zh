(b) **Internal linkage**: Internal linkage can be specified using `static` keyword. If a variable or function in a translation unit has internal linkage, then it is only visible to the linker within that translation unit.

(c) **External linkage**: The external linkage can be specified using the `extern` keyword. If a variable or function has external linkage, the linker can also see it when processing other translation units.

By default, following entities would have external linkage:

+   (a) All functions
+   (b) Variables that are defined outside all functions

# Storage Classes of Variables

Variables are stored in memory. Storage classes associated with them determine their ‘storage duration’ or ‘lifetime’. There are two possible lifetimes—static and automatic. Thus, strictly speaking there are only two storage classes—static and automatic. Variables that have static storage class exist throughout the execution of the program. Unlike this, variables that have automatic storage class are allocated new storage when control reaches the block in which they are defined and die when control goes out of the block. Since such variables come and go automatically when control reaches and exit from the block, they are called automatic variables.

C language provides 4 storage class specifiers—`auto`, `register`, `static`, `extern`. Of these, the last two can be used with functions too. When used with a variable they determine:

+   (a) Where the variable would be stored
+   (b) What will be its default initial value
+   (c) What will be the scope (visibility) of the variable
+   (d) What will be the life of the variable

We have already covered these properties in Chapter 11. But let me present them in a new light based on whether the variable is defined—as function parameter, or inside a function or outside all functions. We would also examine how a function behaves, when a storage class specifier is applied to it.