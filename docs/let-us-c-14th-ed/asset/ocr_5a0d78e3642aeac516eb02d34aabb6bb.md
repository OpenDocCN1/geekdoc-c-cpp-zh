# Question 21

In what form are the library functions provided?

# Answer

Library functions are never provided in source code form. They are always made available in object code form obtained after compilation.

# Question 22

What is the type of the variable b in the following declaration?

```
#define FLOATPTR float *
FLOATPTR a, b ;
```

# Answer

float and not a pointer to a float, since on expansion the declaration becomes:

```
float *a, b ;
```

# Question 23

Is it necessary that the header files should have a .h extension?

# Answer

No. However, traditionally they have been given a .h extension to identify them as something different than the .c program files.

# Question 24

What do the header files usually contain?

# Answer

Header files contain Preprocessor directives like #define, structure, union and enum declarations, typedef declarations, global variable declarations and external function declarations. You should not write the actual code (i.e., function bodies) or global variable definition (that is defining or initializing instances) in header files. The #include directive should be used to pull in header files, not other '.c files.

# Question 25

Will it result into an error if a header file is included twice? [Yes/No]

# Answer

Yes, unless the header file has taken care to ensure that if already included it doesn't get included again.