# Answer

In Static memory allocation during compilation arrangements are made to facilitate memory allocation memory during execution. Actual allocation is done only at execution time. In Dynamic memory allocation no arrangement is done at compilation time. Memory allocation is done at execution time.

# Question 70

Which header file should be included to dynamically allocate memory using functions like malloc() and calloc()?

# Answer

stdlib.h

# Question 71

When we dynamically allocate memory is there any way to free memory during run time?

# Answer

Yes. Memory can be freed using free() function.

# Question 72

Is it necessary to cast the address returned by malloc()?

# Answer

It is necessary to do the typecasting if you are using TC / TC++ / Visual Studio compilers. If you are using gcc there is no need to typecast the returned address. Note that ANSI C defines an implicit type conversion between void pointer types (the one returned by malloc() ) and other pointer types.

# Question 73

Mention any variable argument-list function that you have used and its prototype.

# Answer

```
int printf ( const char *format, ... );
```

# Question 74

How can %f be used for both float and double arguments in printf()?