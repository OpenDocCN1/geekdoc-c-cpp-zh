# FIGURE 13.4
Dynamic Allocation of Variables for an int, a char, and a Five-Component planet_t Structure

![](bbox=[0.36, 0.11, 0.79, 0.41])

stack region of memory in which function data areas are allocated and reclaimed

storage area is separate from the stack, the region of memory in which function data areas are allocated and reclaimed as functions are entered and exited.

Values may be stored in the newly allocated memory using the indirection operator (*), the same operator we used to follow pointers representing function output parameters. The statements to follow pointers representing function output parameters:

```
*nump = 307;
*letp = 'Q';
*planetp = blank_planet;
```

would lead to the memory snapshot in Fig. 13.5 if we assume the following declaration of blank_planet:

```
planet_t blank_planet = {"", 0, 0, 0, 0};
```

# Accessing a Component of a Dynamically Allocated Structure

In Chapter 10, we saw that a component of a structure accessed through a pointer could be referenced using a combination of the indirection (*) and direct component selection (.) operators such as

```
(*planetp).name
```

We also met C's single operator that combines the function of these two operators. This indirect component selection operator is represented by the character sequence -> (a minus sign followed by a greater-than symbol). Thus, these two expressions are equivalent.

```
(*structp).component	structp->component
```