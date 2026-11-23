```
for (int index = 0; index < 10; index++)
 if (a[index] > a[index + 1])
 cout << "Array elements " << index << " and "
 << "(index + 1) << " are out of order.";
```

9. Write some C++ code that will fill an array with 20 values of type int read
in from the keyboard. You need not write a full program, just the code to do
this, but do give the declarations for the array and for all variables.

10. Suppose you have the following array declaration in your program:

```
int your_array[7];
```

Also, suppose that in your implementation of C++, variables of type int use
2 bytes of memory. When you run your program, how much memory will
this array consume? Suppose that when you run your program, the system
assigns the memory address 1000 to the indexed variable your_array[0].
What will be the address of the indexed variable your_array[3]?

# 7.2 ARRAYS IN FUNCTIONS

You can use both array indexed variables and entire arrays as arguments to
functions. We first discuss array indexed variables as arguments to functions.

# Indexed Variables as Function Arguments

An indexed variable can be an argument to a function in exactly the same
way that any variable can be an argument. For example, suppose a program
contains the following declarations:

```
int i, n, a[10];
```

If my_function takes one argument of type int, then the following is legal:

```
my_function(n);
```

Since an indexed variable of the array a is also a variable of type int, just like n,
the following is equally legal:

```
my_function(a[3]);
```

There is one subtlety that does apply to indexed variables used as
arguments. For example, consider the following function call:

```
my_function(a[i]);
```

If the value of i is 3, then the argument is a[3]. On the other hand, if the
value of i is 0, then this call is equivalent to the following:

```
my_function(a[0]);
```