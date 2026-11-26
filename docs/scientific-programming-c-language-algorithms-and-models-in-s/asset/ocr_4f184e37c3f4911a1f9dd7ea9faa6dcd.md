user libraries are used or various files are compiled together. As in these occasions the function necessarily needs to be declared, it is better to get used to always include it. The second reason is related to the concept of scope discussed in Section 7.1.1. In conclusion, the practice of not explicitly declaring a function by substituting it, when possible, with its definition in a specific point in the code is a bad habit and we strongly disapprove it.

With the introduction of ANSI C [ANSI (1995)] the declaration took on the name of prototype of a function. A prototype necessarily includes information on the returning type and on all arguments of the function itself (type, number and order). Therefore, today it is said that, before we can use a function, we first need to specify its prototype. The prototypes of the system library functions are specified in the header files included by the #include directive, such as <stdio.h>, <stdlib.h>, etc. The prototype is needed to inform the compiler on the nature and the number of arguments of a function. Therefore, it is not necessary, though allowed, to specify the names of the arguments. For example, a valid prototype in case of the factorial is

```
unsigned long long int factorial(int);
```

where we left out the name of the variable n between the parentheses (), or, in the other example,

```
double squareSum(double, double);
```

Having the possibility to specify the argument names in the prototype or not, one may wonder which option is better, considering that it does not make any difference to the compiler. A program is correctly compiled if the compiler has checked the existence of a function by its name; if the function arguments are consistently used, via the number and type of parameters; and if the returned type corresponds to the type of the function. Including the paramter names in the prototype is only useful to the programmer as a mnemonic help or for sake of clarity.

If the return type of the function is not specified, the compiler assumes the function returns an integer value int. In case the function does not return any value, it is declared to be of the void type. This same type is used in the argument list if the function does not receive any external input. For example, the prototype of a function printing a fixed error message is

```
void printError(void);
```