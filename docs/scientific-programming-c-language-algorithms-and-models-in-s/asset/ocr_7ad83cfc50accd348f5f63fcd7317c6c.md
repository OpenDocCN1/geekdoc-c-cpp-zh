control of the program to the function B, passing on one or more values needed by B to accomplish its task. When the function B has completed its operations, it can return a return value to the calling function A. The return value can be considered the result of calling B, though there exist functions not returning any value. Generally, a function can call another or many other functions, and, as discussed in Chapter 15, it can also call itself.

To ease the discussion on the use of functions in C, let us first introduce some technical terms. In a program, a function first needs to be declared and then defined. The concept of declaration is not new. We already saw that all variables and arrays must be declared before being used in a program. This also applies to functions as they must be known by the compiler for a correct program compilation. Declaring a function is equivalent to signaling the compiler it exists, by specifying its name, its type and the type and number of the arguments. The declaration syntax is

```
type name ( [type argument1] [, type argument2] ... );
```

as in

```
unsigned long long int factorial(int n);
```

where we declared a function with the name factorial, of the type unsigned long long int, taking one single argument, of the int type. Another example is

```
double squareSum(double x, double y);
```

where we declared a function with the name squareSum, of the double type, with two arguments of the double type. The name of a function must be unique throughout a program; two different functions or a variable and a function carrying the same name cannot coexist. The type of a function may be any valid C type. It corresponds to the type of the value the function returns. The arguments serve to communicate input to the function. For example, if factorial computes the factorial of a number, it should know this number. Upon its declaration, we are informing the compiler that factorial takes an argument, of the integer type, which is precisely the number of which we want to compute the factorial.

Let us now consider what is meant by the definition of a function. A function is defined when, after the type, the name, and the argument list,