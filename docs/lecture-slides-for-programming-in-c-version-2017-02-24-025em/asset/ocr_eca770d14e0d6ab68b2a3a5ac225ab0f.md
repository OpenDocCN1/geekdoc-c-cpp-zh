```
1 #include <stdio.h>
2
3 int plusOne(); /* no arguments specified */
4
5 int main(int argc, char** argv) {
6     printf("%d\n", plusOne(0));
7     return 0;
8 }
9
10 int plusOne(int i) {
11     return i + 1;
12 }
```

+   In C, a function declaration without arguments implies that the arguments are unspecified.

+   In C++, a function declaration without arguments implies that the function takes no arguments.