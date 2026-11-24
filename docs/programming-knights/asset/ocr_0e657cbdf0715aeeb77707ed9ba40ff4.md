A swap has occurred, but not between x and y in main, but a and b in the swap function, which are separate variables. When swap finishes, the status of main is identical to when we started:

```
main
x [3]   y [7]
```

Clearly, the issue here is that when an integer parameter is passed into a function, that function does NOT have the ability to change the value of a variable from the calling function.

In order to perform the swap as we'd like, we need for the swap function to have the power to change the values in the boxes labeled x and y in main.

# A Brief Introduction to Pointers

C allows for one function to access the variables in another function through a pointer. A pointer is a type of variable that stores a memory address.

A computer's memory can be visualized as a very long numbered array of bytes. Each byte of memory is numbered with its address. Perhaps a simple analogy would be that each byte of memory is a house on a really long street. Each of these houses is numbered in order. If you ever want to retrieve a value in a house, one way you could do so is use the correct street address. This is what a pointer is—a street address directing you to where some information is stored.

However, this is not how you access or manipulate information usually. Instead, you create a variable through a declaration. Internally, when you declare a variable, what the computer does is find a “house” to store that variable. Once a house is found, it keeps a list of all the declared variables and the houses they live in. Anytime in your program you refer to a variable, it automatically goes to the contents of the house that match the address given on the main list. In some sense, you are referring to the house by who lives there. (The computer takes care of looking up where that person lives.)

What a pointer allows you to do is access a variable, without using a name for it. Instead, a pointer just stores a location in memory, and through that pointer, you are allowed to change the value of the variable stored at that location.

First, let’s go through the basic syntax of how to declare a pointer:

```
int *p;
```

This literally says to create a variable p. The type of the variable p is a “pointer to an integer,” not just a “pointer.” p can not store a value, but it can store a memory address. Though slightly inaccurate, a good way to model this variable declaration is