```
```text
10    printf("2 to the 8^th power is %f\n",p);
11
12    return(0);
13  }
14```
```

The pow function appears at line 8. It also required the math.h header file, which is shown in line 2. The pow function uses two arguments, both of which are floating point values. The first value is the base, the second is the exponent. So here, 2.0 is being raised to the 8^th power. The result is saved in floating point variable p, and then it is printed in line 10. Build and run the code.

2 to the 8^th power is 256. Generally speaking, all C language math functions require the inclusion of the math.h header file. They all work with real numbers. We used floating point numbers in our previous example, but officially they should be double-type variables. The double carries twice the precisions of a float. That means, it is more accurate. But it should really be used only when a greater degree of precision is required.

Another popular math function, although it is not a true math function, is *rand*. It generates pseudo-random numbers. It is called "pseudo" because they can be predicted. However, they're still good enough to be random in a general sense. The *rand* function requires the stdlib.h, or standard library header file, for its definition. This is the most common header file after stdio.h. Take a look at the code below:

```
```c
1  #include <stdio.h>
2  #include <stdlib.h>
3
4  int main()
5  {
6      int r;
7
8      r = rand();
9
10     printf("%d is a random number.\n",r);
11
12     return(0);
13  }
14```
```

The function itself requires no arguments. It simply generates a random integer value. That value is stored in variable *r* at line 8 of the above code. The *printf* function at line 10 displays the result. Build and run the code.

For the rand function to work best, you must 'seed' the randomizer. That's a software machine that generates random numbers. The random seeding function is called *srand*, which is also defined in the stdlib.h header file. In the code, insert the *srand* function in the line above *rand* like so: