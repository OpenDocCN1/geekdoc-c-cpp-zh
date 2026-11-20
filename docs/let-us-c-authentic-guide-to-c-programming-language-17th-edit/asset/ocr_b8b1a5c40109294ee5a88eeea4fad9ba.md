(c) Ideally, we should #include a file only once. But if by mistake we end up including it twice, it should get included only once. This can be achieved using #ifndef as shown below:

```
#ifndef myfile.h)
   #include "myfile.h"
   #define __myfile_h
   /* some declarations */
   #endif
```

First time the file 'myfile.h' gets included, the preprocessor checks whether a macro called __myfile_h has been defined or not. If it has not been, then it gets defined and the rest of the code gets included. Next time we attempt to include the same file, the inclusion is prevented since __myfile_h already stands defined.

# #if and #elif Directives

The #if directive can be used to test whether an expression evaluates to a non-zero value or not. If the result of the expression is non-zero, then subsequent lines upto a #else, #elif or #endif are compiled, otherwise they are skipped. A simple example of #if directive is shown below:

```
#if ( mode ) )
   {
   # if TEST <= 5
   statement 1 ;
   # else
   statement 2
   # endif
   }
```

If the expression, TEST <= 5 evaluates to true, then statement 1 is compiled, otherwise statement 2 is compiled. In place of the expression TEST < 5, other expressions like ( LEVEL == HIGH || LEVEL == LOW ) or ADAPTER == SVGA can also be used. If required, we can even use nested conditional compilation directives.

# Miscellaneous Directives

There are two more preprocessor directives available, though they are not very commonly used. They are:

+   (a) #undef