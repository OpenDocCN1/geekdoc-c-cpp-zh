Conditional compilation is accomplished with the help of the following conditional compilation directives:

# **12.4.1 The #ifdef-#endif Directives**

The #ifdef - #endif directives check for the definition of a macro. The syntax of their usage is as follows:

```
```
#ifdef MACRO_NAME
statements
#endif
```
```

Here, the statements will be considered for compilation only when MACRO_NAME has been defined. Otherwise the statements will be ignored by the compiler.

# **12.4.2 The #ifdef-#else-#endif Directives**

```
```
syntax:
#ifdef MACRO_NAME
statements-1
#else
statements-2
#endif
```
```

Here, if MACRO_NAME has been defined previously, statements-1 will be compiled. Otherwise, statements-2 will be compiled.

# **Program 12.8 To Illustrate Conditional Compilation: Usage of #ifdef - #else - #endif**

```
```
#include <iostream.h>
#define SUM
int main(void)
{
int a = 1, b = 5, r;
#ifdef SUM
r = a + b;
cout << " Sum = " << r << "\n";
else
r = a - b;
cout << "Difference = " << r << "\n";
#endif
return 0;
}
```
```

Input-Output:

Sum = 6