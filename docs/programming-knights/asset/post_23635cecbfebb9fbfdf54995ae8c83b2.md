
which is 40 subtracted from the total number of hours worked in the week. This portion of their pay must be multiplied by their hourly rate AND the overtime factor, 1.5.

Now that we've done this planning, let's take a look at the completed program:

```
#include <stdio.h>

#define OVERTIME_RATE 1.5
#define REGULAR_WEEK 40

int main() {
    double hourly_pay, week_pay;
    int hours_worked;

    // Get the user input.
    printf("What is your hourly pay?\n");
    scanf("%lf", &hourly_pay);
    printf("How many hours did you work this week (int)?\n");
    scanf("%d", &hours_worked);

    // Overtime case.
    if (hours_worked > REGULAR_WEEK)
        week_pay = hourly_pay*REGULAR_WEEK +
        OVERTIME_RATE*hourly_pay*(hours_worked - REGULAR_WEEK);

    // Regular case.
    else
        week_pay = hourly_pay*hours_worked;

    // Output your result.
    printf("Your total pay for the week is $%.2f\n", week_pay);

    return 0;
}
```

## 7.4 Compound Boolean Expressions

### and, or

Sometimes we might want to stipulate the execution of some code on more than one condition. For example, it might be the case that in order to obtain a license to drive, one must be at least 16 years old AND have a grade point average of 2.0 or higher in school. We can create more complicated Boolean expressions using the logical connectors and and or. Both of these are known as Boolean operators, since both operands are treated as Booleans. Here is a chart showing their symbols in C and their definitions:

| Boolean Operator | C Symbol | Meaning |
|---|---|---|
| AND | && | B1 && B2 is true ONLY if both B1 AND B2 are true. |
| OR | || | B1 || B2 is true so long as AT LEAST ONE OF B1 and B2 are true. |

Often times, a truth table is used to show how && and || work:

| B1 | B2 | B1 && B2 |
|---|---|---|
| 0 (false) | 0 (false) | 0 (false) |
| 0 (false) | 1 (true) | 0 (false) |
| 1 (true) | 0 (false) | 0 (false) |
| 1 (true) | 1 (true) | 1 (true) |

| B1 | B2 | B1 \|\| B2 |
|---|---|---|
| 0 (false) | 0 (false) | 0 (false) |
| 0 (false) | 1 (true) | 1 (true) |
| 1 (true) | 0 (false) | 1 (true) |
| 1 (true) | 1 (true) | 1 (true) |

Both of these follow their intuitive definitions from English. The only confusion that sometimes arises is that in English, when we make a statement of the form, "I will go to the beach OR study", we typically mean that we'll do EXACTLY one of those tasks. Logically however, it is possible to do both tasks while maintaining the truth of your claim. Thus, when we evaluate an or claim in C, if both components are true, the entire expression is deemed to be true. Furthermore, if an operator to && or || is not a Boolean type, all non-zero values are interpreted as true while 0 is interpreted as false.

### Examples of Use

Going back to our old example, imagine that we have an integer variable age and a double variable gpa, which store those respective values. The following code segment prints out whether or not a student with the credentials stored in those variables can drive or not:

```
if (age >= 16 && gpa >= 2.0)
    printf("You may earn a license to drive.\n");
else
    printf("Sorry you don't qualify to drive.\n");
```

Consider a scholarship where the requirements are to either have a GPA of at least 3.5 or to have an SAT score of 1800 (out of 2400) or more. Assume that we have variables gpa (double) and sat (int) declared to store the appropriate values for an individual. The following code segment prints out whether or not the student is qualified for the scholarship:

```
if (gpa >= 3.5 || sat >= 1800)
    printf("You qualify for the scholarship.\n");
else
    printf("Sorry you don't qualify for the scholarship.\n");
```

### Common Mistake with Compound Expressions

Invariably, programs come up where both a lower and upper bound must be checked on a particular variable. For example, it might be the case that a particular baseball league only takes players between the ages of 14 and 16, inclusive. Mathematically, we may even write 14 <= age <= 16. While it is well-known that mathematically this means that age is in between 14 and 16, inclusive, a similar expression does NOT mean that in C. Here is the correct way to write that expression:

```
if (age >= 14 && age <= 16)
    printf("You can play in the league.\n");
else
    printf("Sorry, you can't play in the league.\n");
```

Often times, students write the following INCORRECT expression:

```
14 <= age <= 16
```

akin to a similar statement from mathematics class.

Here is how the C compiler evaluates this expression:

Since the two signs are the same, by precedence, it evaluates the expression 14 <= age first.

No matter what age is equal to, this expression is either true (1) or false (0). In either case, the expression must simplify to one of the two following:

0 <= 16   1 <= 16

As you might have noticed, both of these expressions are ALWAYS true. Thus, if you ran the code segment

```
if (14 <= age <= 16)
    printf("You can play in the league.\n");
else
    printf("Sorry, you can't play in the league.\n");
```

Regardless of the value of age, “You can play in the league,” will always print out.

### Operator Precedence

Though it’s not common, you can check even more than two conditional expressions and string them along with && and ||. In doing so, it’s important to keep in mind the precedence of these operators. In particular, && has a higher precedence than ||.

Thus, if we assume that A, B and C are all conditional expressions,

A || B && C is equivalent to A || (B && C), and

A && B || C is equivalent to (A && B) || C.

### Not Operator

Both && and || are binary operators, meaning that they take in two operands. The other common Boolean operator, NOT, which is represented by an exclamation point (!), takes one operator, to its right. As the English language would indicate, this operator negates the value of the expression it precedes. For example, the expression

!(age >= 16) is logically equivalent to the expression

age < 16

Since not is a unary operator, its precedence is higher than both && and ||.

Here is a program that uses the not operator:

```c
#include <stdio.h>

int main() {
    int hr, min;
    int penalty = 0;

    // Get the turn in time.
    printf("What time (hr, min) did you turn in your homework?\n");
    scanf("%d%d", &hr, &min);

    // Assess the penalty if the homework wasn't turned in by 8:30.
    if ((hr < 8 || (hr == 8 && min <= 30)))
        penalty = 15;

    // Print out penalty points.
    printf("You had %d penalty points on your homework.\n",
        penalty);

    return 0;
}
```

For this program, homework is considered on-time if it's turned in at or before 8:30. We can check for this condition by seeing if hr is less than eight, OR if hr is exactly eight AND min is less than or equal to 30. But, if we want the requirements for the homework to be late, we simply want the logical opposite of this, which is achieved by placing not (!) in front of the boolean condition that checks to see if the homework was on time. This expression can be written without not, but in certain situations you may find it easier to craft a Boolean expression using not.

## 7.5 Compound Statement/Block of Statements

### Motivation

It may also be the case that if some condition is true, we want to execute a set of statements, as opposed to just one statement. Technically, however, C only allows one statement inside the if clause and the else clause of an if statement. To “get around” this rule, another C construct allows us to treat a group of statements as one. This is known as either a compound statement or a block of statements. To designate a block of statements, simply place an open brace ({) at the beginning of the block and a close brace (}) at the end of the block of statements.

### Age Example

Consider the following situation: when you turn sixteen, you get to drive AND your curfew extends to 10pm. The following code implements this idea with a block of statements:

```
int curfew = 8, drive = 0, age;
printf("How old are you?\n");
scanf("%d", &age);
if (age >= 16) {
    drive = 1;
    curfew = 10;
}
```

In this code segment, if the user enters an age 16 or greater, then the if statement triggers, and each statement in the corresponding block will get executed, setting drive to 1 and curfew to 10. Also note that the two statements inside the block are indented. Though this is not required syntactically, it's good style and enhances the readability of the code. More will be made about this point at the end of the chapter.

Similarly, if there were an else tied to this if, that else could also have its own block of statements. Note that this isn't required. The else is also allowed to have a single statement inside of it.

### What Happens When You Forget the Braces?

The regular syntax rules of C dictate the answer to this question. Let's take the previous example without braces:

```
if (age >= 16)
    drive = 1;
    curfew = 10;
```

In this code segment, the statement curfew = 10; is NOT inside the if statement. Rather, it is the first statement AFTER the if statement is finished. In particular, it will ALWAYS get executed, no matter what. Here are the two separate flow charts of the two segments of code:
