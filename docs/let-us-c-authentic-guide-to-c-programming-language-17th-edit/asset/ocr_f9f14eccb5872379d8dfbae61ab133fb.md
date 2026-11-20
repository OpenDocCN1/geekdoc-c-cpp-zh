# Answer:

There are three different types of linkages—external, internal and none. External linkage means global, non-static variables and functions, internal linkage means static variables and functions with file scope, and no linkage means local variables.

# Question 13

# What is size_t ?

# Answer

It is the type of the result of the sizeof operator. size_t is used to express the size of something or the number of characters in something. For example, it is the type that you pass to malloc() to indicate how many bytes you wish to allocate. Or it is the type returned by strlen() to indicate the number of characters in a string.

Each implementation chooses a type like unsigned int or unsigned long (or something else) to its size_t, depending on what makes most sense. Each implementation publishes its own choice of size_t in several header files like 'stdio.h', 'stdlib.h', etc. In most implementations size_t is defined as:

```
typedef unsigned int size_t;
```

This means that on this particular implementation size_t is an unsigned int. Other implementations may make other choices.

What is important is that you should not worry about what size_t looks like for a particular implementation; all you should care about is that it is the right type for representing object sizes and count.

# Question 14

# What is more efficient, a switch statement or an if-else chain?

# Answer

As far as efficiency is concerned there would hardly be any difference, if at all. If the cases in a switch are sparsely distributed the compiler may internally use the equivalent of an if-else chain instead of a compact jump table. However, one should use switch where one can. It is definitely a cleaner way to program and certainly is not any less efficient than the if-else chain.

# Question 15

# Can we use a switch statement to switch on strings?