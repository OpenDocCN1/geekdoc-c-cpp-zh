
- If there are several statements in if and else blocks, they must be enclosed within { }

```c
if ( condition )
{
   statement1 ; statement2 ;
}
else
{
   statement3 ; statement4 ;
}
```

- The default scope of if and else statement is only the next statement. So, to execute multiple statements they must be written in a pair of braces.

- Condition is built using relation operators <, >, <=, >=, ==, !=

- An if need not always be associated with an else. However, an else must always be associated with an if

- An if-else statement can be nested inside another if-else statement

- a = b is assignment. a == b is comparison

- In if ( a == b == c ) result of a == b is compared with c

- If a condition is true it is replaced by 1, if it false it is replaced by 0

- Any non-zero number is true, 0 is false

- ; is a null statement. It doesn't do anything on execution

## More Complex Decision Making

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_70_0.png)

> "Life is complex, so are decisions in life..."

If I get good marks in my final year and if my GRE and TOEFL scores are good and if I get good recommendations or if I do not get a job with good prospects and if my family conditions permit me, then I would think of doing MS in US. How can such complex decision making be implemented in C? This chapter will show you how...

## C Contents

- Use of Logical Operators - Checking Ranges
  - The else if Clause
- Use of Logical Operators - Yes / No Problem
- The ! Operator
- Hierarchy of Operators Revisited
- The Conditional Operators
- Programs
- Exercises
- KanNotes

We all face situations where the action that we carry out is based on multiple conditions. For example, I will join a company if the company allocates a metro location, gives me a good pay package and permits a joining period of 4 weeks. In programming too, action performed may be based on the result of multiple conditions. Such programming situations can be handled elegantly using Logical Operators. This chapter explores the use of logical operators and one more type of operators called conditional operators.

## Use of Logical Operators - Checking Ranges

C allows usage of three logical operators, namely, &&, || and !. These should be read as ‘AND’, ‘OR’ and ‘NOT’ respectively. Of these, && and || operators allow two or more conditions to be. Let us see how they are used in programs. Consider the following example:

Example 4.1: The marks obtained by a student in 5 different subjects are input through the keyboard. The student gets a division as per the following rules:

- Percentage above or equal to 60 - First division
- Percentage between 50 and 59 - Second division
- Percentage between 40 and 49 - Third division
- Percentage less than 40 - Fail

Write a program to calculate the division obtained by the student.

There are two ways in which we can write a program for this example. These methods are given below.

```c
/* Method – 1 */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) * 100 / 500;
    if (per >= 60)
        printf("First division\n");
    else
    {
        if (per >= 50)
            printf("Second division\n");
        else
        {
            if (per > 40)
                printf("Third division\n");
            else
                printf("Fail\n");
        }
    }
    return 0;
}
```

This is a straight-forward program. Observe that the program uses nested if-elses. Though the program works fine, it has three disadvantages:

- (a) As the number of conditions go on increasing the level of indentation also goes on increasing. As a result, the whole program creeps to the right. So much so, that entire program is not visible on the screen. So, if something goes wrong with the program, locating what is wrong where becomes difficult.
- (b) It is difficult to match the corresponding ifs and elses.
- (c) It is difficult to match the corresponding pair of braces.

All these three problems can be eliminated by usage of 'Logical Operators'. The following program illustrates this:

```c
/* Method - II */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) / 500 * 100;
    if (per >= 60)
        printf("First division\n");
    if ((per >= 50) && (per < 60))
        printf("Second division\n");
    if ((per >= 40) && (per < 50))
        printf("Third division\n");
    if (per < 40)
        printf("Fail\n");
    return 0;
}
```

In the second if statement, the && operator is used to combine two conditions. ‘Second division’ gets printed only if both the conditions evaluate to true.

All the three disadvantages cited above have been overcome in this program. However, there is a negative side to the program too. Even if the first condition turns out to be true, all other conditions are still checked. This will increase the time of execution of the program. This can be avoided using the **else if** clause discussed in the next section.

## The else if Clause

Let us now rewrite program for Example 4.1 using else if blocks.

```c
/* else if ladder demo */
if (per >= 60)
    printf("First division\n");
else if (per >= 50)
    printf("Second division\n");
else if (per >= 40)
    printf("Third division\n");
else
    printf("Fail\n");
```

Using if - else if - else reduces the indentation of the statements. Here the last else goes to work only if all conditions fail. Thus, the last **else** handles the ‘none of the above’ case.

Also, if a condition is satisfied, other conditions below it are not checked. If there is no explicit action to be taken if all conditions fail then else statement can be omitted.

## Use of Logical Operators - Yes / No Problem

Another place where logical operators are useful is when we want to write programs for complicated logics that ultimately boil down to only two answers—yes or no. The following example illustrates this:

Example 4.2: A company insures its drivers in the following cases:

- If the driver is married.
- If the driver is unmarried, male & above 30 years of age.
- If the driver is unmarried, female & above 25 years of age.

In all other cases, the driver is not insured. If the marital status, sex and age of the driver are the inputs, write a program to determine whether the driver should be insured or not.

The final outcome of the program would be—either the driver should be insured or the driver should not be insured. So, the program can be conveniently written using logical operators. For this let us first identify those cases in which the driver is insured. They are—Driver is married, Driver is an unmarried male above 30 years of age, and Driver is an unmarried female above 25 years of age. Since all these cases lead to the driver being insured, they can be combined together using && and || as shown in the program below.

```c
/* Insurance of driver - using logical operators */
#include <stdio.h>
int main()
{
    char sex, ms;
    int age;
    printf("Enter age, sex, marital status");
    scanf("%d %c %c", &age, &sex, &ms);
    if ((ms == 'M') || (ms == 'U' && sex == 'M' && age > 30) ||
         (ms == 'U' && sex == 'F' && age > 25))
        printf("Driver should be insured\n");
    else
        printf("Driver should not be insured\n");
    return 0;
}
```

In this program, it is important to note that:

- The driver will be insured only if one of the conditions enclosed in parentheses evaluates to true.
- For the expression in second pair of parentheses to evaluate to true, each condition in the expression separated by && must evaluate to true.
- Even if one of the conditions in the second parentheses evaluates to false, then the whole expression evaluates to false.
- The last two of the above arguments apply to third pair of parentheses as well.
