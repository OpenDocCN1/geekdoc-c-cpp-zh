# Conditional compilation

Conditional compilation directives instruct the compiler to compile different parts of the program under different conditions in order to produce different object code files

Figure 6.12: Definition of conditional compilation.

compilation directives so that some parts of the program would not be compiled unless the conditions are met.

# 6.4.1 Format of conditional compilation 1

There are three commonly used forms of conditional compilation. Figure 6.13 shows the first one, where #ifdef, else, and endif are the keywords. Code segments 1 and 2 consist of preprocessing directives and statements. The conditional compilation here works as follows: if #define directive has defined the identifier, then code segment 1 will be compiled; otherwise, segment 2 will be compiled.

# Format of conditional compilation 1

```
#ifdef identifier
code segment 1
#else
code segment 2
#endif
```

# Syntax of identifier definition

```
#define identifier
```

Figure 6.13: Format of conditional compilation 1.

The #else in this form is optional, so it can also be written as follows:

```
#ifdef Identifier
Code segment
#endif
```

# Example 6.8 Example of conditional compilation 1

```
1 #include <stdio.h>
2 #define TIME
3 int main(void)
4 {
5     //#undef TIME Uncomment this line when we want to cancel the definition
6 #ifdef TIME
7     printf("Now begin to work\n");
```