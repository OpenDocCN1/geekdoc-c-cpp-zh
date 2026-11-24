```
return(p); /* p contains float value */
return(p); /* when no value to be returned*/
return 0.0;
```

# Making Functions inline

The new keyword inline is used to optimize the function calls when a program is executed. The inline specifier is used in function definition as follows:

```
inline mul (int x, int y)
{
   return (x*y);
}
```

Such functions are called inline functions: When an inline function is invoked, the function's code is expanded inline, rather than called. This eliminates a significant amount of overhead that is required by the calling and returning mechanisms thus reducing the execution time considerably. However, the expansion "inline" may increase the size of the object code of the program when the function is invoked many times. Due to this, only small functions are made inline.

# 9 RESTRICTED POINTERS

The new keyword restrict has been introduced by C99 as a type qualifier that is applied only to pointers. A pointer qualified with restrict is referred to as a restricted pointer. Restricted pointers are declared as follows.

```
int *restrict p1;
void *restrict p2;
```

A pointer declared 'restricted' is the only means of accessing the object it points to. (However, another pointer derived from the restricted pointer can also be used to access the object).

Pointers with restrict specifier are mainly used as function parameters. They are also used as pointers that point to memory created by malloc( ) function. They are also C99 has added this feature to the prototype of many library functions, both existing and new. For details, you must refer to the functions defined in the C standard library.

# 10 CHANGES TO COMPILER LIMITATIONS

All language compilers have limitations in terms of handling some features such as the length of significant characters, number of arguments in functions, etc. C99 has enhanced many of such limitations. They are listed below:

+   - Significant characters in identifiers: increased from 6 to 31
+   - Levels of nesting of blocks : Increased from 15 to 127
+   - Arguments in a function : Increased from 31 to 127
+   - Members in a structure : Increased from 127 to 1023

# 11 OTHER CHANGES

C99 has also introduced many other changes that include:

+   - New libraries and headers
+   - New built-in macros
+   - Some changes to the preprocessor