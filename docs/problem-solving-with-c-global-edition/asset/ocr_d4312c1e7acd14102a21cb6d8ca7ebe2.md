Hence, the following three lines of program code will output the number 9.0 to the screen, because (3.0)^2.0 is 9.0:

```
double result, x = 3.0, y = 2.0;
result = pow(x, y);
cout << result;
```

Notice that the above call to pow returns 9.0, not 9. The function pow always returns a value of type double, not of type int. Also notice that the function pow requires two arguments. A function can have any number of arguments. Moreover, every argument position has a specified type and the argument used in a function call should be of that type. In many cases, if you use an argument of the wrong type, then some automatic type conversion will be done for you by C++. However, the results may not be what you intended. When you call a function, you should use arguments of the type specified for that function. One exception to this caution is the automatic conversion of arguments from type int to type double. In many situations, including calls to the function pow, you can safely use an argument of type int when an argument of type double is specified.

Many implementations of pow have a restriction on what arguments can be used. In these implementations, if the first argument to pow is negative, then the second argument must be a whole number. Since you probably have enough other things to worry about when learning to program, it might be easiest and safest to use pow only when the first argument is nonnegative.

# Random Number Generation

Games and simulation programs often require the generation of random numbers. C++ has a predefined function to generate pseudorandom numbers. A pseudorandom number is one that appears to be random but is really determined by a predictable formula. For example, here is the formula for a very simple pseudorandom number generator that specifies the ith random number Ri, based on the previously generated random number Ri-1:

```
Ri = (Ri-1 x 7) % 11
```

![](bbox=[0.06, 0.68, 0.15, 0.75])

Let's set the initial "seed," R0 = 1. The first time we fetch a "random" number we compute R1 with the formula:

```
R1 = (R0 x 7) % 11 = (1 x 7) % 11 = 7 % 11 = 7
```

The second time we fetch a "random" number we compute R1 with:

```
R2 = (R1 x 7) % 11 = (7 x 7) % 11 = 49 % 11 = 5
```

The third time we fetch a "random" number we compute R3 with:

```
R3 = (R2 x 7) % 11 = (5 x 7) % 11 = 35 % 11 = 2
```

and so on.