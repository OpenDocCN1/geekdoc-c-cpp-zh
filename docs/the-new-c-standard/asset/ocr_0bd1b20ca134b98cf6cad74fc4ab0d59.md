# Common Implementations

Most implementations use the same representation for pointers to objects and pointers to functions (the pointer value being the address of the function or program's address space). The C compiler for the Unixys e-ctron Application Development Solutions[1429] returns the value 32 when `sizeof` is applied to a pointer-to-function and 8 when it is applied to a pointer-to-object.

Although pointers to different function types usually have the same representation and alignment requirements, the same cannot be said for their argument-passing conventions. Some implementations represent a pointer-to-function type as an index into a table. This approach is sometimes used to provide a form of memory management, in software, when this is not provided by the target host hardware. Accessing functions via an index into a table, rather than jumping directly to their address in memory, provides the hook for a memory manager to check if the machine code for a function needs to be swapped into memory because it has been called (and potentially another function machine code swapped out).

The IAR PICMICRO compiler[622] offers four different storage banks that pointers to functions can refer to. Part of the information needed to deduce the address of a function is the storage bank that contains it (the translator obtains this information from the declaration of each pointer type). The value of a pointer-to-function may be assigned to another object having a pointer-to-function type, but information on the bank it refers to is not part of the value representation. If two pointers to function refer to different storage banks, it is not possible to call a function referred to by one via the other. This compiler also provides a mechanism for specifying which storage bank is to be used to pass the arguments in a call to a particular function.

# Coding Guidelines

Pointers to functions are usually converted to another pointer type for the same reasons as pointer-to-object types are converted to pointer to void; the desire for a single function accepting arguments that have different pointer-to-function types. Manipulation of functions as pointer values is not commonly seen in code and developers are likely to have had little practice in reading or writing the types involved. The abstract declarator that is the pointer-to-function type used in the conversion tends to be more complex than most other types, comprising both the return type and the parameter information. This type also needs to be read from the inside out, not left-to-right.

Is there a pointer-to-function type equivalent to the pointer to void type for pointer-to-function conversions? The keyword `void` is an explicit indicator that no information is available. In the case of pointer-to-function conversions either the return type, or the parameter type, or both could be unknown.

# Example

```
extern int f_1(int (*)(void));
extern int f_2(void (*)(int, char));

extern int g_1a(int);
extern int g_1b(long);
extern long g_2a(int, char);
extern float g_2b(int, char);

void f(void)
{
    f_1((int (*)(void))g_1a);
    f_1((int (*)(void))g_1b);

    f_2((void (*)(int, char))g_2a);
    f_2((void (*)(int, char))g_2b);
}
```