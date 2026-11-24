
5. A C program has the following declarations

```c
#include <stdio.h>
int main()
{
    int a = 124;
    int b = 250;
    float f = 1.25;
    float e = 1.25E+1;
    char r = 1;
    char s = 'p';
}
```

Find the value of x when x = expression; by substituting the following for expression, one at a time. Every time you substitute, assume that no other operations have taken place before and the initial values remain as they were:

- (a) +++
- (c) b--
- (e) a += b
- (g) f/e
- (i) a * b
- (k) r == s
- (m) f += e
- (o) f * e
- (q) 3 + a / 4 + b / 25 - 10
- (s) a < b
- (u) a * 2 + 2 * a / b
- (w) r + 32
- (y) (a > b) || (b > 200)
- (i) (b > a) && (e >= f) && (s >= r)
- (iii) !(b > a)
- (v) a * a + b * b + 2 * a * b
- (vii) 2 * (r *= s) * a = a.

- (b) --a
- (d) - b
- (f) a -= b
- (h) f % e
- (j) a / b
- (l) r != s
- (n) f -= e
- (p) a * b * 10
- (r) f + 3.5 / 0.7 - 2.1 * e / 10
- (t) a != b
- (v) r != s
- (x) (a > b) && (b > 200)
- (z) (e >= f) && (s != 's')
- (ii) (e == f) || ((b == a)) || ((s == 'p'))
- (iv) !(r == 1)
- (vi) (r - s)

6. (a) Write a program to find the roots of a quadratic equation ax² + bx + c = 0

Hint : Root1 = (-b + (b² - 4ac ) / 2a Root2 = (-b - (b² - 4ac) / 2a

- (b) To find whether the roots of a quadratic equation are real or not.
- (c) To find whether an equation has only imaginary roots or not.
- (d) To find when the equation has two equal roots.

- 7. Write a program to find whether a given unsigned integer less than 11 is prime or not.
- 8. Write a program to find whether a given integer is evenly divisible by another integer or not.
- 9. Write a program which will find whether a number is divisible by 2, 3, 4, 5 and 6 or not.
- 10. Write a program to multiply two floating point numbers and print the product as a double in exponential notation.

## CHAPTER 6 Decision Control Structures

### Chapter Objectives

In this chapter we will learn the following:

- [ ] if statement
- [ ] if...else statement
- [ ] Nesting of if...else statements
- [ ] Combining with logical operators
- [ ] Conditional or ternary operator

Selection pattern of instruction flow was discussed in Chapter 1. It is in contrast to execution of instructions strictly in a sequence. While solving some problems, depending on the occurrence of a particular event or outcome, we may follow different paths for program execution. The if and else keywords are quite handy in branching to different segments of the program. The syntax of C language is clear and unambiguous for handling branching operations. We will now discuss the branching constructs provided by the C language. Relational and logical operators may be used in conjunction with branching constructs. In this chapter we will also learn the ternary operator.

### if STATEMENT

The syntax of if statement is given below.

```
if (condition)
{statements}
```

If the condition is true then a single statement or group of statements following the if will be executed. If more than one statement is to be executed, then the statements are grouped within braces. If it is a single statement, then curly braces are not required. Note that the condition should be enclosed in parentheses. If the condition turns out to be false, then the next statement after those belonging to the `if` statement will be executed. Example E6x1 will make the concept clear. When the program is executed, input two integers from the keyboard. If they are equal, then the program will print "you typed equal numbers", otherwise it will print nothing.

```c
/*Example E6x1
This program demonstrates the use of if*/
#include <stdio.h>
int main()
{
    unsigned int a,b;
    printf ("enter two integers\n");
    scanf("%u %u", &a, &b);
    if (a==b)
    {
        printf("you typed equal numbers\n");
    }
}
```

Each opening curly brace has to have a matching closing curly brace. In Example above, the first closing curly brace corresponds to the `if` statement, and the second one to the `main` function. Execute the program by first keying in two equal valued unsigned integers. You will get the following output.

```
enter two integers
56 56
you typed equal numbers
```

After you are satisfied, you may try the program with unequal numbers. You will not get any message.

### if...else STATEMENT

We did not get any message when the numbers are unequal in the above program; this can be avoided by using the `else` statement.

The usage of `if...else` is shown below.

```
if (condition true)
{
statements s1
}
else
{
statements s2
}
statements s3;
```

The statement `else` is always associated with an `if`.

If the condition is true then statements `s1` will be executed. After executing them, the program will skip the `else` block and the control goes to statement `s3` that follows the `else` block.

If the condition is false, then the statements in the `else` block, i.e., s2, will be executed, followed by the statement s3.

Statements s1 will not be executed at all when the condition becomes false. The usage of braces clearly brings out which statements belong to the `if` block and which to the `else` block.

Example E6x2 brings out the usage of if... else.

```c
/*Example E6x2
This program demonstrates use of if... else*/
#include <stdio.h>
int main()
{
    unsigned int a,b;
    printf ("enter two integers\n");
    scanf("%u%u", &a, &b);
    if (a==b)
    {
        printf("you typed equal numbers\n");
    }
    else
    {
        printf("numbers not equal\n");
    }
}
```

> The output of the program when unequal numbers were keyed in, is as given below:
> enter two integers
> 17 13
> numbers not equal

### NESTING OF if...else STATEMENTS

We witnessed the use of a single `if` statement in the two examples seen so far. We saw `if` followed by `else` in the previous example. However, there is no restriction to the number of times `if` can be used in a program. This applies to `else` as well, but `else` can only follow an `if` statement.

Thus, we can have the following in a program:

```
{
if (condition)
{
if (condition2)
{statements-s1}
else
if (condition3)
{statements-s2,}
}
else
{statements-s4}
statements-s5
}
```

This is called a nested if and else statement. As the level of nesting increases, it will be difficult to analyze and logical mistakes become more frequent.

In the above example, when condition1 is false, statements-s4 will be executed. If condition1 is true and condition2 is also true then statements-s1 will be executed.

If condition1 is true and condition2 and condition3 are false, statements-s5 will be executed directly. See the complexity of nesting of if/loops. As a good programming practice, this should be avoided as far as possible.

- To execute statements-s2
- Condition1 has to be true;
- Condition2 has to be false,
- And condition3 has to be true.

Try to analyze yourself. There are better methods to solve the above problem, which will be discussed later.

Example: Three unequal integers are keyed in; these are called x, y and z. Write a program to find the greatest of the three numbers.

Before writing a program, we must write the algorithm. We should not get down to programming straightaway.

### ALGORITHM 6.1

Algorithm for finding the greatest of three integers.

- Step 1. Print a message to enter three integers
- Step 2. Get the three numbers and store them at &x, &y and &z.
- Step 3. Check if x>y
- Step 4. If false, go to step 9
- Step 5. If true
- Step 6. Check if x>z
- Step 7. If true, write x is greatest; End
- Step 8. If false, write z is greatest; End
- Step 9. Check if y>z
- Step 10. If true, write y is greatest; End
- Step 11. If not, write z is greatest. End

Let us now code these steps into a C program, which is Example E6x3.

```c
/*Example E6x3
This program demonstrates the use of the nested if... else*/
#include <stdio.h>
int main()
{
int x,y,z;
printf("enter three unequal integers\n");
scanf("%d%d%d", &x, &y, &z);
```
