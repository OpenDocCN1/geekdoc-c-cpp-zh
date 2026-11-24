```
printf("Rate of interest=%5.2f\n",rate);
printf("Period of deposit=%5.2f\n", time);
printf("Interest=%7.2f\n", interest);
}
```

Execute the above program and observe the result.

# 3.10 Summary

Floating point(or real) numbers are stored in 32 bit (on all 16 bit and 32 bit machines), with 6 digits of precision. Floating point numbers are defined in C by the keyword **float**. When the accuracy provided by a **float** number is not sufficient, the type **double** can be used to define the number. Characters are usually stored in 8 bits (one byte) of internal storage. Like integer data type other data types also offer extended data types such as **long double** and **signed char**. C permits mixing of constants and variables of different types in an expression, but during evaluation it adheres to very strict rules of type conversion. When one of the operands is real and the other is integer, the expression is called a mixed-mode arithmetic expression. There are instances when we want to force a type conversion in a way that is different from the automatic conversion. That is, by using type cast operator. All keywords have fixed meanings and these meanings cannot be changed.

**getchar()**, **putchar()**, **scanf()**, **printf()**, **gets()** and **puts()** are the commonly used input/output functions in C. These functions are used to transfer of information between the computer and the standard input/output devices. **getchar()** and **putchar()** are the two functions to read and write single character. **scanf()** and **printf()** are the two formatted input/output functions. These functions can handle characters, numerical values and strings as well. **gets()** and **puts()** functions are used to handle strings. **scanf()**, **printf()**, **gets()** and **puts()** functions are used in interactive programming.