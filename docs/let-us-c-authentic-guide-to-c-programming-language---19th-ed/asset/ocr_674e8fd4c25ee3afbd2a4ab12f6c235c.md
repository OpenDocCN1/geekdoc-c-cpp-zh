Which feature of C do beginners find most difficult to understand? The answer is easy: pointers. Other languages have pointers but few use them as frequently as C does. This chapter is devoted to pointers and their usage in function calls. Let us begin with the function calls.

# ## Call by Value and Call by Reference

By now, we are well familiar with how to call functions. But, if you observe carefully, whenever we called a function and passed something to it, we always passed the 'values' of variables or expressions to the called function. Such function calls are called 'calls by value'. The examples of call by value are shown below:

```
sum = calsum ( a, b, c );
f = factr ( a );
```

Instead of passing the value of a variable, we can pass the location number (also called address) of the variable to a function. Such a call is known as 'call by reference'. To understand 'call by reference' and its utility, we must first equip ourselves with knowledge of a concept called 'pointers'.

# ## An Introduction to Pointers

The difficulty beginners have with pointers has much to do with the pointer terminology than the actual concept. So, in our discussion of pointers, we will try to understand pointers in terms of programming concepts that we already know.

Consider the declaration,

```
int i = 3 ;
```

This declaration tells the C compiler to:

+   - (a) Reserve space in memory to hold the integer value.
+   - (b) Associate the name i with this memory location.
+   - (c) Store the value 3 at this location.

We may represent f's location in memory by the memory map shown in Figure 9.1. We can see that the computer has selected memory location 65524 as the place to store the value 3. The location number 65524 is not a number to be relied upon, because some other time the computer