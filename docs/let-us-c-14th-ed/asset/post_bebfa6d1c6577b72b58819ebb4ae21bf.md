
int main()
{
    int i = 2;
    switch (i)
    {
    case 1:
        printf("I am in case 1\n");
        break;
    case 2:
        printf("I am in case 2\n");
        break;
    case 3:
        printf("I am in case 3\n");
        break;
    default:
        printf("I am in default\n");
    }
    return 0;
}

The output of this program would be:

I am in case 2

The operation of switch is shown in Figure 7.1 in the form of a flowchart for a better understanding.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_143_0.png)

Figure 7.1

## The Tips and Traps

A few useful tips about the usage of **switch** and a few pitfalls to be avoided:

- (a) The earlier program that used **switch** may give you the wrong impression that you can use only cases arranged in ascending order, 1, 2, 3 and default. You can, in fact, put the cases in any order you please. Here is an example of scrambled case order:

```
#include <stdio.h>
int main()
{
   int i = 22;
   switch (i)
   {
       case 121:
           printf("I am in case 121\n");
           break;
       case 7:
           printf("I am in case 7\n");
           break;
       case 22:
           printf("I am in case 22\n");
           break;
       default:
           printf("I am in default\n");
   }
   return 0;
}
```

The output of this program would be:

```
I am in case 22
```

- (b) You are also allowed to use char values in case and switch as shown in the following program:

```
#include <stdio.h>
int main()
{
    char c = 'x';

    switch (c)
    {
        case 'v':
            printf("I am in case v\n");
            break;
        case 'a':
            printf("I am in case a\n");
            break;
        case 'x':
            printf("I am in case x\n");
            break;
        default:
            printf("I am in default\n");
    }
    return 0;
}
```

The output of this program would be:

```
I am in case x
```

In fact here when we use 'v', 'a', 'x' they are actually replaced by the ASCII values (118, 97, 120) of these character constants.

- (c) At times we may want to execute a common set of statements for multiple cases. The following example shows how this can be achieved:

```
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter any one of the alphabets a, b, or c ");
    scanf("%c", &ch);
    switch (ch)
    {
        case 'a':
        case 'A':
            printf("a as in ashar\n");
            break;
        case 'B':
        case 'b':
            printf("b as in brain\n");
            break;
        case 'c':
        case 'C':
            printf("c as in cookie\n");
            break;
        default:
            printf("wish you knew what are alphabets\n");
    }
    return 0;
}
```

Here, we are making use of the fact that once a case is satisfied; the control simply falls through the switch till it doesn't encounter a break statement. That is why if an alphabet a is entered, the case 'a' is satisfied and since there are no statements to be executed in this case, the control automatically reaches the next case, i.e., case 'A' and executes all the statements in this case.

- (d) Even if there are multiple statements to be executed in each case, there is no need to enclose them within a pair of braces (unlike if and else).

- (e) Every statement in a switch must belong to some case or the other. If a statement doesn't belong to any case, the compiler won't report an error. However, the statement would never get executed. For example, in the following program, the printf( ) never goes to work:

```
#include <stdio.h>
int main()
{
    int i, j;
    printf("Enter value of i");
    scanf("%d", &i);
    switch (i)
    {
        printf("Hello\n");
        case 1:
            j = 10;
            break;
        case 2:
            j = 20;
            break;
    }
    return 0;
}
```

- (f) If we have no default case, then the program simply falls through the entire switch and continues with the next instruction (if any,) that follows the closing brace of switch.

- (g) Is switch a replacement for if? Yes and no. Yes, because it offers a better way of writing programs as compared to if, and no, because, in certain situations, we are left with no choice but to use if. The disadvantage of switch is that one cannot have a case in a switch which looks like:

```
case i <= 20:
```

All that we can have after the case is an int constant or a char constant or an expression that evaluates to one of these constants. Even a float is not allowed.

The advantage of switch over if is that it leads to a more structured program and the level of indentation is manageable, more so, if there are multiple statements within each case of a switch.

- (h) We can check the value of any expression in a switch. Thus, the following switch statements are legal:

```
switch(i + j * k)
switch(23 + 45 % 4 * k)
switch(a < 4 && b > 7)
```

Expressions can also be used in cases provided they are constant expressions. Thus, case 3 + 7 is correct, however, case a + b is incorrect.

- (i) The break statement when used in a switch takes the control outside the switch. However, use of continue will not take the control to the beginning of switch as one is likely to believe. This is because switch is not a looping statement unlike while, for or do-while.

- (j) In principle, a switch may occur within another, but in practice, this is rarely done. Such statements would be called nested switch statements.

- (k) The switch statement is very useful while writing menu driven programs. This aspect of switch is discussed in the exercise at the end of this chapter.

## switch versus if-else Ladder

There are some things that you simply cannot do with a **switch**. These are:

- (a) A float expression cannot be tested using a **switch**.

- (b) Cases can never have variable expressions (for example, it is wrong to say case a + 3: ).

- (c) Multiple cases cannot use same expressions. Thus the following switch is illegal:

```
switch (a)
{
   case 3:
   ...
   case 1 + 2:
   ...
}
```

(a), (b) and (c) above may lead you to believe that these are obvious disadvantages with a **switch**, especially since there weren't any such limitations with **if-else**. Then why use a **switch** at all? For speed—**switch** works faster than an equivalent **if-else** ladder. How come? This is because the compiler generates a jump table for a **switch** during compilation. As a result, during execution it simply refers the jump table to decide which case should be executed, rather than actually checking which case is satisfied. As against this, **if-elses** are slower because the conditions in them are evaluated at execution time. Thus a **switch** with 10 cases would work faster than an equivalent **if-else** ladder. If the 10th case is satisfied then jump table would be referred and statements for the 10th case would be executed. As against this, in an **if-else** ladder 10 conditions would be evaluated at execution time, which makes it slow. Note that a lookup in the jump table is faster than evaluation of a condition, especially if the condition is complex.

## The goto Keyword

Avoid **goto** keyword! It makes a C programmer's life miserable. There is seldom a legitimate reason for using **goto**, and its use is one of the reasons that programs become unreliable, unreadable, and hard to debug. And yet many programmers find **goto** seductive.

In a difficult programming situation, it seems so easy to use a goto to take the control where you want. However, almost always, there is a more elegant way of writing the same program using if, for, while, do-while and switch. These constructs are far more logical and easy to understand.

The big problem with gotos is that when we do use them we can never be sure how we got to a certain point in our code. They obscure the flow of control. So as far as possible skip them. You can always get the job done without them. Trust me, with good programming skills goto can always be avoided. This is the first and last time that we are going to use goto in this book. However, for sake of completeness of the book, the following program shows how to use goto:

```
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int goals;

    printf("Enter the number of goals scored against India");
    scanf("%d", &goals);

    if (goals <= 5)
        goto sos;
    else
    {
        printf("About time soccer players learnt C\n");
        printf("and said goodbye! adieu! to soccer\n");
        exit(1); /* terminates program execution */
    }

sos:
    printf("To err is human!\n");

    return 0;
}
```

And here are two sample runs of the program...

Enter the number of goals scored against India 3
