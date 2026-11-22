![](bbox=[0.246, 0.126, 0.915, 0.477])

Figure 4-5: The Debugger Console after building your program.

Now that you have gone through coding your first real program, I want to show you some things about the other arithmetic operators.

Start with an empty main function (delete the code that you typed) and do the following:

+   1. Type the following lines of code between the first curly brace and the return 0; statement:

```
int a;
int b;
int c;

a = 2;
b = 3;

c = a % b;
NSLog (@"a %% b = %i", c);
c = b % a;
NSLog (@"b %% a = %i", c);
c = a % a;
NSLog (@"a %% a = %i", c);
c = a % b;
NSLog (@"a %% b = %i", c);
c = b + a;
NSLog (@"b + a = %i", c);
c = b - a;
NSLog (@"b - a = %i", c);
c = a - b;
```