

```
b = a * 10 + 5;
```

after substitution, which results in b = 35, due to the fact that the operator # has priority over the operator #. To avoid this type of undesired effects, a useful practical rule is to always enclose expressions in #define directives between parentheses as in

```
#define MY_MAX (10 + 5)
```

The other typical use of definition directives concerns the conditional compilation of certain parts of the code depending on variable contents. To this purpose, let us rewrite Listing 3.5 in a more general way such that it converts from either temperature Fahrenheit into temperature Celsius or vice versa, based on the presence of one unique variable. Obviously the program has to be compiled in two different ways in order to be able to handle these two different cases.

```
1 #include <stdio.h>
2
3 #define TF2TC
4
5 main() {
6   double tc, tf, offset, conv;
7
8   offset = 32.;
9
10 #ifdef TF2TC
11 conv = 5. / 9.;
12 printf("Value in degrees Fahrenheit= ");
13 scanf("%lf",&tf);
14 tc = (tf - offset) * conv;
15 printf("Value in degrees Celsius= %f\n",tc);
16 #endif
17 #ifdef TF2TC
18 conv = 9. / 5.;
19 printf("Value in degrees Celsius= ");
20 scanf("%lf",&tc);
21 tf = tc * conv + offset;
22 printf("Value in degrees Fahrenheit= %f\n",tf);
23 #endif
24 }
```

### Listing 3.7 Use of #define.

In this version, if the variable TF2TC is defined as in the statement on line 3, the program converts from TF into TC; by deleting the statement on line 3, the variable TF2TC is no longer defined and the program executes the inverse conversion. Note the use of the parentheses on line 13, `(tf - offset)`, which enforces the subtraction to be executed before multiplying by the conversion factor and thus changing the natural priority of the operators. Moreover, we have used the `\n` string in the `printf` statements, which stands for `newline` and causes a new line to be used when printing the string argument in `printf`; `\n` is a control string which makes printed messages more easily readable.

If a `#define` directive contains a string with parameters, it is said to define a *macro*. For instance, suppose we would like to define a string associated to the computation of the sum of the squares of two parameters. If we write

```
#define SUMQ(a, b) ((a*a) + (b*b))
```

after this directive, all `SUMQ` strings of the code are substituted by the expression present in the directive before compilation. For instance, the statement

```
c = SUMQ(7, k);
```

is substituted by the statement

```
c = ((7*7) + (k*k));
```

by the preprocessor. As mentioned before, the use of parentheses avoids any operations to be executed in an order different from the desired one, due to the priority rules. Note that, although macros appear useful and handy, they do complicate corrections of the code. In particular, omitting or insufficient parentheses may cause collateral damage to the code which is extremely difficult to identify.

There exist other, less used, preprocessor directives (`#error`, `#pragma`, `#line`) for which we refer the reader to [Kernighan and Ritchie (1988); Kelley and Pohl (1998)].

## 3.6 Notes on library functions

In this section we discuss how to extend the functionalities of a program by making use of possibly complex operations which are available in the so-called library functions of the language itself. These can be mathematical functions, control functions, or variable manipulation functions. The basic mathematical functions of the C language are present in the mathematics library which is included by the preprocessor directive

```
#include <math.h>
```

The header file math.h contains the definition of the basic functions listed in Table 3.9, and many others.

### Table 3.9 Basic mathematical functions.

| Function name | Operation |
| :--- | :--- |
| `sqrt(x)` | \(\sqrt{x}\) |
| `pow(x,y)` | \(x^y\) |
| `exp(x)` | \(e^x\) |
| `log(x)` | ln x |
| `sin(x)` | sin x |
| `cos(x)` | cos x |
| `tan(x)` | tan x |
| `fabs(x)` | \(|x|\) |

All functions listed in Table 3.9 receive an input of the double type and return a result of the double type. Moreover, they verify whether the inserted values are correct from a numerical analysis viewpoint. For instance, the code

```
a = -2;
b = sqrt(a);
```

returns the value NaN which is an abbreviation for Not a Number, since the C compiler does not work with imaginary numbers. The mathematics library <math.h> is an example of the case quoted in Section 3.4 where including the header file is not enough to link the user's code to the system code. In fact, in this case one needs to add the -lm option to the compilation command on a Linux operating system, thus writing

```
gcc -lm -o program.exe program.c
```

The directive

```
#include <stdlib.h>
```

allows the use of functions such as exit(), where a number or an integer variable can be included between the parentheses. When the program encounters an exit() function, it is immediately interrupted and the value included between parentheses is returned. The following functions are also defined in <stdlib.h>: malloc and calloc which directly allocate memory and are discussed in Chapter 10, the random number generating functions which are treated in Chapter 5, and, finally, the conversion functions between character strings and numerical strings.

There exist many more system libraries, which become available upon inclusion of the corresponding header files, and supply the programmer with a vast set of useful functions. A systematic overview of these libraries is beyond the scope of this book. However, all library functions which appear throughout this text are described and discussed in detail.

## 3.7 First applications

We are now ready to consider a first, less trivial problem which uses mathematical functions and performs some more complicated computations. However, we are not yet equipped to write a real complex program as we did not yet introduce logical constructs allowing to perform cyclic or conditional operations. These constructs are discussed in Chapter 4. However, we are able to perform sequential numerical computations by including parameters in the problem which represent data given by the user.

Consider the problem of launching a mass in presence of gravity and absence of friction. This is a two-dimensional kinematics problem where the x-component of the velocity is constant, while the y-component is uniformly accelerated with acceleration -g. The position (x, y) of the mass can be calculated as a function of t, at each moment t. The concept of how to solve this problem is quite simple, though solving it manually is quite tedious. The program in Listing 3.8 asks for the initial parameters of the motion, the launching angle theta, the initial velocity v0 and the time t that has passed since the beginning of the motion, at which to compute the position of the mass. The latter is then printed out as a result.

Note that the measurement units are not mentioned in Listing 3.8, though they clearly are relevant to perform a computation which makes sense. It is the programmer's responsibility to inform the user about what measurement units are used in the program (in the example the gravity acceleration g is in m/s^2, and thus the velocity has to be in m/s). We also introduced comments in the program, i.e. statements which are ignored by the compiler, but are useful to whomever gets in touch with the source code to clarify the meaning of the variables, algorithms, or, as we just mentioned, add information on how to execute and use the program.

```
1 #include <stdio.h>
2 #include <math.h>
3 #include <stdlib.h>
4 
5 #define G 9.82
6 /* this program computes the coordinates x,y of a mass
7 launched at an angle theta with the x-axis, and initial v
8 v0. All quantities are in the MKS system */
9 main() {
10 double t = 0; /* time */
11 double theta; /* launching angle */
12 double v0, vx, vy; /* initial v */
13 double xt, yt, vx, vy;
14 
15 printf(" Insert the launching angle in radians: ");
16 scanf("%lf", &theta);
17 printf("\n Insert the initial velocity in m/sec: ");
18 scanf("%lf", &v0);
19 printf("\n Insert the time value t: ");
20 scanf("%lf", &t);
21 /* Compute the components of v */
22 vx = v0 * cos(theta);
23 vy0 = v0 * sin(theta);
24 vx = v0x;
25 vy = vy0 - G * t;
26 /* now compute the coordinates */
27 xt = vx * t;
28 yt = vy0 * t - 0.5 * G * pow(t, 2.0);
29 printf("\n the coordinates at time t: If x = %lf,
30 y = %lf\n", t, xt, yt);
31 exit(0);
32 
33 }
```

### Listing 3.8 Launching a mass.

The format of the comment in C are

```
/* ... comment ... */
```

Everything that is enclosed between /* and */, even if spread over several lines of code or immediately after a C statement is considered to be a comment.

The Listing 3.8 has a linear structure: preprocessor directives, declaration of all required variables, I/O messages to acquire the necessary parameters such as theta, v0 and t, computation of the intermediate variables v0x, v0y, vx and vy and finally, computation of the desired coordinates xt and yt at time t and the printing out of this final result. Note that the

