# Program 12.7 To Illustrate the Token Pasting Operator ##

```
#include <iostream.h>
#define DISPLAY(i) cout << "b" #i = " << b##i

int main(void)
{
   int b1 = 10, b2 =20;

   DISPLAY(1);
   DISPLAY(2);

   return 0;
}
```

Input-Output:
b1 = 10
b2 = 20

Explanation In Program 12.7, the macro DISPLAY has been defined with an argument. The replacement string contains a cout statement which in turn contains both the stringizing operator # and the token pasting operator ## within the control string and the argument respectively. As a result, DISPLAY(1) is expanded to cout << "b1 = " << b1; and similarly DISPLAY(2) also is expanded to cout << "b2 = " << b2;

# 12.3.6 The #undef Directive

The #undef directive is used to remove a macro which has been previously defined using #define. The syntax of its usage is as follows:

```
#undef MACRO_NAME
```

# EXAMPLE

```
#undef COUNT
```

As a result of this directive, the macro COUNT loses its existence.

# 12.4 Conditional Compilation Directives

[#ifdef, #ifndef, #endif, #if, #else]

Conditional compilation, as the name itself indicates, offers us a way for compiling only the required sections of code in a source program. Conditional compilation of source programs is necessitated by the following reasons:

+   1. To make the programs portable so that they can be compiled according to the machines being used.

+   2. To make the programs suit different situations without the need for rewriting the programs from scratch.