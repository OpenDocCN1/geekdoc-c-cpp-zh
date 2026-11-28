7.33 Write a function that uses a `Rectangle` structure reference variable as its parameter and stores the user's input in the structure's members.

7.34 Write a function that returns a `Rectangle` structure. The function should create a local `Rectangle` variable, store the user's input in its members, and then return it.

# Unions

A union is like a structure, except all the member variables occupy the *same* memory area, so only one member can be used at a time. A union might be used in an application where the program needs to work with two or more values (of different data types), but only needs to use one of the values at a time. Unions conserve memory by storing all of their members in the same memory location.

Unions are declared just like structures, except the key word `union` is used instead of `struct`. Here is an example:

```
union PaySource
{
    short hours;
    float sales;
};
```

A union variable of the data type shown can then be defined like this:

```
PaySource employee1;
```

The `PaySource` union variable defined here has two members: `hours` (a `short`) and `sales` (a `float`). The entire variable will only take up as much memory as the largest member (in this case, a `float`). The way this variable is stored on a typical computer is illustrated in Figure 7-9.

# Figure 7-9

![](bbox=[0.29, 0.69, 0.7, 0.8])

As shown in Figure 7-9, this union uses four bytes on a typical computer. It can store a `short` or a `float`, depending on which member is used. When a value is stored in the `sales` member, all four bytes are needed to hold the data. When a value is stored in the `hours` member, only the first two bytes are used. Obviously, both members can't hold values at the same time. This union is demonstrated in Program 7-16.