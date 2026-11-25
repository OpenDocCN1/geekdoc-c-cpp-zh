```
```cpp
// bad code:

for (int i = 0; i<100; ++i) { // for i in the [0:100) range
    cout << i << " " << square(i) << "\n"; // what's going on here? It smells like an error!
    ++i;
}
```
```

Anyone looking at this loop would reasonably assume that the body would be executed 100 times. However, it isn't. The ++i in the body ensures that i is incremented twice each time around the loop so that we get an output only for the 50 even values of i. If we saw such code, we would assume it to be an error, probably caused by a sloppy conversion from a while-statement. If you want to increment by 2, say so:

```
// calculate and print a table of squares of even numbers in the [0:100) range:
```

```
```cpp
for (int i = 0; i<100; i+=2)
    cout << i << " " << square(i) << "\n";
```
```

AA Please note that the cleaner, more explicit version is shorter than the messy one. That's typical.

> > **TRY THIS**
> > Rewrite the character value example from the previous TRY THIS to use a for-statement. Then modify your program to also write out a table of the integer values for uppercase letters and digits.

There is also a simpler “range-for-loop” for traversing collections of data, such as vectors; see §3.6.

# ## 3.5 Functions

In the program above, what was square(i)? It is a call of a function. In particular, it is a call of the function called square with the argument i. A function is a named sequence of statements. A function can return a result (also called a return-value). The standard library provides a lot of useful functions, such as the square root function sqrt() that we used in §2.4. However, we write many functions ourselves. Here is a plausible definition of square:

```
```cpp
int square(int x) // return the square of x
{
    return x*x;
}
```
```

The first line of this definition tells us that this is a function (that’s what the parentheses mean), that it is called square, that it takes an int argument (here, called x), and that it returns an int (the type of the result comes first in a function declaration); that is, we can use it like this:

```
```cpp
cout << square(2) << " " << square(10) << "\n"; // print 4 100
```
```

We don't have to use the result of a function call, but we do have to give a function exactly the arguments it requires. Consider: