shell is the use of the && and || operators. In C, they perform short-circuit evaluation of a logical expression. In short, they behave similarly and can provide conditional execution of a program. Evaluating the shell expression a && b, where a and b are programs, executes the program a. If the execution succeeds, then b is executed; if it fails, b is not executed. Similarly, a || b executes a and then executes b only if the execution of a is failed.

The connection between C and UNIX was more obvious to the average user in the days when most computer interfaces were text-based. The rise of graphical user interfaces has hidden the connection from most users, except systems programmers. With a graphical interface, user-level programs have very little syntax in the usual sense: most input is provided by moving and clicking a mouse rather than by typing text. The C syntax that manifests itself in many UNIX utilities is irrelevant to these programs.

Many of the user-level programs available under UNIX systems are now written in languages such as Perl,

Python, and TCL/TK. These languages generally view the machine at a higher, more abstract level than C. They are not appropriate for lower-level programming such as the code required for the UNIX kernel, but they work very well for graphical programs.

Moreover, with the almost universal use of C and its derivative C++ for writing other operating systems and with the C and C++ compilers available for those systems, one can no longer assume that C code is being written in a UNIX environment. The universality of C, C++, and systems-programming languages, generally, has several implications that half of the discussion between C and UNIX. The result of all these developments is that the UNIX connection to C, while of great historical importance and still vital to systems programmers, is no longer as visible as it once was.

Many thanks to Paul Abrams, author of UNIX for the Impatient and a past president of the Association for Computing Machinery, for contributing his UNIX insights to this article.

# EXERCISES FOR SECTION 4.8

# Self-Check

+   1. What will be printed by this carelessly constructed switch statement if the value of color is 'R'?

```
switch (color) { /* break statements missing */
 case 'R':
 printf("red\n");
 case 'B':
 printf("blue\n");
 case 'Y':
 printf("yellow\n");
 }
```

+   2. Why can't we rewrite our multiple-alternative if statement code from Examples 4.16 and 4.17 using switch statements?

# Programming

+   1. Write a switch statement that assigns to the variable lumens the expected brightness of an incandescent light bulb whose wattage has been stored in watts. Use this table: