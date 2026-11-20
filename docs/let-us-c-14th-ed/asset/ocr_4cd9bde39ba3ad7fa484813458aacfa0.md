# Question 33

How will you declare an array of three function pointers where each function receives two ints and returns a float?

# Answer

```
float ( *arr[ 3 ] )( int, int );
```

# Question 34

Is the NULL pointer same as an uninitialized pointer? [Yes/No]

# Answer

No

# Question 35

In which header file is the NULL macro defined?

# Answer

In files "stdio.h" and "stddef.h".

# Question 36

Is there any difference between the following two statements?

```
char *p = 0;
char *t = NULL ;
```

# Answer

No. NULL is #defined as 0 in the 'stdio.h' file. Thus, both p and t are null pointers.

# Question 37

What is a null pointer?

# Answer

For each pointer type (like say a char pointer) C defines a special pointer value, which is guaranteed not to point to any object or function of that type. Usually, the null pointer constant used for representing a null pointer is the integer 0.

# Question 38

What's the difference between a null pointer, a NULL macro, the ASCII NULL character and a null string?