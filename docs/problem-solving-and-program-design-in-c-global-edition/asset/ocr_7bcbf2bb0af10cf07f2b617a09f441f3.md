# FIGURE 2.19 A Program That Produces Incorrect Results Due to & Omission

```
```c
1. #include <stdio.h>
2.
3. int
4. main(void)
5. {
6.    int first, second, sum;
7.
8.    printf("Enter two integers> ");
9.    scanf("%d%d", first, second); /* ERROR! should be &first, &second */
10.   sum = first + second;
11.   printf("%d + %d = %d\n", first, second, sum);
12.
13.   return (0);
14. }
```
```

Enter two integers> 14 3
5971289 + 5971297 = 11942586

comparing its output to calculated results. You can prevent logic errors by carefully desk checking the algorithm and the program before you type it in.

Because debugging can be time-consuming, plan your program solutions carefully and desk check them to eliminate bugs early. If you are unsure of the syntax for a particular statement, look it up in the text or in the syntax guide printed on the inside back covers. Following this approach will save time and avoid trouble.

# Chapter Review

+   1. Every C program has preprocessor directives and a main function. The main function contains variable declarations and executable statements.
+   2. Variable names must begin with a letter or an underscore (the latter is not recommended) and consist of letters, digits, and underscore symbols. A reserved word cannot be used as an identifier.
+   3. C's data types enable the compiler to determine how to store a particular value in memory and what operations can be performed on that value. Three standard data types are int, double, and char. The data type of each variable must be declared.
+   4. The executable statements are derived from the algorithm and are translated into machine language. Assignment statements are used to perform computations and store results in memory. Function calls are used to get data (function scanf) and to display values stored in memory (function printf).