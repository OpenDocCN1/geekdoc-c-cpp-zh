```
8 #else
9 printf("You can have a rest\n");
10 #endif
11 return 0;
12 }
```

Because conditional compilation directives are used in this example, which printf is compiled depends on whether TIME has been defined using #define. If it has been defined, "printf("Now begin to work\n");" on line 6 will be compiled, otherwise "printf("You can have a rest\n");" on line 8 will be compiled. TIME has been defined in this example, so the output is:

> Now begin to work

If we want to change the compilation condition, for example, we want to output "You can have a rest," we do not have to write the program again. It can be done by commenting line 2, which makes TIME undefined, or by canceling the definition of TIME using #undef as shown on line 5 of the program.

# 6.4.2 Format of conditional compilation 2

The second format is shown in Figure 6.14.

| Format of conditional compilation 2 |
|---|
| #ifdef identifier |
| Code segment 1 |
| #else |
| Code segment 2 |
| #endif |

Figure 6.14: Format of conditional compilation 2.

The only difference between the first two formats is that the keyword #ifdef is replaced with #ifndef. In this case, code segment 1 is compiled if a #define directive has not defined the identifier; otherwise, segment 2 is compiled. This is exactly the opposite of the first form. Let us take a look at the following example:

```
#ifndef NULL
#define NULL ((void *)0)
#endif
```