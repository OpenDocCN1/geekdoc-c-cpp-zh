useful feature of the language. They aren't actually that complicated in reality, but it's easy to get confused when using them, so let's try to avoid that...

Remember when we looked at the declaration of variables? Declaring a variable – telling the compiler what type it is and what it's called – before you can use it is necessary in C, because the declaration enables the compiler to allocate a block of memory to store the variable. So for every variable you declare, there's a block of memory which is set aside by the compiler for that variable, and the compiler remembers which particular block of memory is used for each variable.

# What is a pointer?

A pointer is just the address of a block of memory with a variable in it; that's all there is to it. So if you declare a variable and a pointer to that variable, you can access the value in that block of memory in two ways; either with the variable name, or with the pointer. Let's look at a simple example:

```
#include <stdio.h>

void main (void) {
int a;
int *ptr_to_a;

ptr_to_a = &a;
a = 5;
printf ("The value of a is %d\n", a);
*ptr_to_a = 6;
printf ("The value of a is %d\n", a);

printf ( "The value of ptr_to_a is %d\n", ptr_to_a); printf ("It stores the value %d\n", *ptr_to_a); printf ("The address of a is %d\n", &a);
}
```

Taking it line by line, the first line is one we're already familiar with: we