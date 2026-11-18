# Program 75: Quick Exit

The ABORT macro is designed to issue an error message and exit.
The program should abort when something goes wrong.

The program does exit when we have an error. It also exits when we don't have an error. In fact, it exits no matter what.

Why?

```
1 /********************************************************************
2 * Test the square_root function. *
3 ********************************************************************/
4 #include <iostream>
5 #include <math.h>
6
7 /********************************************************************
8 * ABORT -- print an error message and abort. *
9 ********************************************************************/
10 #define ABORT(msg) \
11 std::cerr << msg << std::endl;exit(8);
12 /********************************************************************
13 * square_root -- Find the square root of the *
14 * value. *
15 * *
16 * Returns: *
17 * The square root. *
18 ********************************************************************/
19 static int square_root(
20 const int value
21 ) {
22 if (value < 0)
23 ABORT("Illegal square root");
24
25 return ((int(sqrt(float(value)))));
26 }
27
28 int main() {
29 int square; // A number that's square
30 int root; // The square root of the number
31
32 square = 5 * 5;
33 root = square_root(square);
34 }
```