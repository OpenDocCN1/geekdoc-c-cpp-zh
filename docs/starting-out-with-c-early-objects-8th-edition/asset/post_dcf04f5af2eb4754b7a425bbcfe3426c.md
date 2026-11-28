
To illustrate this more fully, look at Program 4-1.

## Program 4-1

```
1 // This program displays the values C++ uses to represent true and false.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7    bool trueValue, falseValue;
8    int x = 5, y = 10;
9
10    trueValue = (x < y);
11    falseValue = (y == x);
12
13    cout << "True is " << trueValue << endl;
14    cout << "False is " << falseValue << endl;
15    return 0;
16 }
```

## Program Output

```
True is 1
False is 0
```

Let's examine the statements containing the relational expressions a little closer:

```
trueValue = (x < y);
falseValue = (y == x);
```

These statements may seem odd because they are assigning the value of a comparison to a variable. In the first statement, the variable `trueValue` is being assigned the result of `x < y`. Because `x` is less than `y`, the expression is true, and the variable `trueValue` is assigned a nonzero value. In the second statement, the expression `y == x` is false, so the variable `falseValue` is set to 0.

When writing statements such as these, most programmers enclose the relational expression in parentheses, as shown above, to make it clearer.

Parentheses are not actually required, however, because even without them the relational operation is carried out before the assignment operation is performed. This occurs because relational operators have a higher precedence than the assignment operator. Likewise, arithmetic operators have a higher precedence than relational operators.

The statement

```
result = x < y - 8;
```

is equivalent to the statement

```
result = x < (y - 8);
```

In both cases, `y - 8` is evaluated first. Then this value is compared to `x`. Notice, however, how much clearer the second statement is. It is always a good idea to place parentheses around an arithmetic expression when its result will be used in a relational expression.

Table 4-3 shows examples of other statements that include relational expressions.

## Table 4-3 Statements that Include Relational Expressions (Assume x is 10, y is 7, and z is an int or bool.)

| Statement | Outcome |
| :--- | :--- |
| z = x < y | z is assigned 0 because x is not less than y. |
| cout << (x > y); | Displays 1 because x is greater than y. |
| z = (x >= y); | z is assigned 1 because x is greater than or equal to y. |
| cout << (x <= y); | Displays 0 because x is not less than or equal to y. |
| z = (y != x); | z is assigned 1 because y is not equal to x. |
| cout << (x == (y + 3)); | Displays 1 because x is equal to y + 3. |

Relational operators also have a precedence order among themselves. The two operators that test for equality or lack of equality (== and !=) have the same precedence as each other. The four other relational operators, which test relative size, have the same precedence as each other. These four relative relational operators have a higher precedence than the two equality relational operators. Table 4-4 shows the precedence of relational operators.

## Table 4-4 Precedence of Relational Operators (Highest to Lowest)

| Operators |
| :--- |
| > >= < <= |
| == != |

Here is an example of how this is applied. If a = 9, b = 24, and c = 0, the following statement displays a 1.

```
cout << (c == a > b);
```

Because of the relative precedence of the operators in this expression, a > b is evaluated first. Since 9 is not greater than 24, it evaluates to false, or 0. Then c == 0 is evaluated. Because c does equal 0, this evaluates to true, or 1. So a 1 is inserted into the output stream and printed.

In this chapter's remaining sections you will see how to get the most from relational expressions by using them in statements that take action based on the results of the comparison.

## Checkpoint

4.1 Assuming x is 5, y is 6, and z is 8, indicate whether each of the following relational expressions is true or false:

- A) x == 5
- B) 7 <= (x + 2)
- C) z > 4
- D) (2 + x) != y
- E) z != 4
- F) x >= 0
- G) x <= (y * 2)

- Indicate whether each of the following statements about relational expressions is correct or incorrect.
- A) x <= y is the same as y > x.
- B) x != y is the same as y >= x.
- C) x >= y is the same as y <= x.

- Answer the following questions with a yes or no.
- A) If it is true that x > y and it is also true that x < z, does that mean y < z is true?
- B) If it is true that x >= y and it is also true that z == x, does that mean that z == y is true?
- C) If it is true that x != y and it is also true that x != z, does that mean that z != y is true?

```
What will the following program segment display?
int a = 0, b = 2, x = 4, y = 0;
cout << (a == b) << " " << (a != y) << " "
<< (b <= x) << " " << (y > a) << endl;
```

## 4.2 The if Statement

CONCEPT: The if statement can cause other statements to execute only under certain conditions.

![](img/34e6087a6b084e502c9233c5b61bc3ee_186_0.png)

You might think of the statements in a procedural program as individual steps taken as you are walking down a road. To reach the destination, you must start at the beginning and take each step, one after the other, until you reach the destination. The programs you have written so far are like a “path” of execution for the program to follow.

## Figure 4-1

![](img/34e6087a6b084e502c9233c5b61bc3ee_186_1.png)

The type of code in Figure 4-1 is called a sequence structure because the statements are executed in sequence, one after another, without branching off in another direction. Programs often need more than one path of execution, however. Many algorithms require a program to execute some statements only under certain circumstances. This can be accomplished with a decision structure.

In a decision structure’s simplest form an action, or set of actions, is carried out only when a specific condition exists. If the condition does not exist, the actions are not performed. The flowchart in Figure 4-2 shows the logic of a decision structure. The diamond symbol represents a yes/no question or a true/false condition. If the answer to the question is yes (or if the condition is true), the program flow follows one path, which leads to the actions being performed. If the answer to the question is no (or the condition is false), the program flow follows another path, which skips the actions.

## Figure 4-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_187_0.png)

In the flowchart, the actions “Wear a coat”, “Wear a hat”, and “Wear gloves” are performed only when it is cold outside. If it is not cold outside, these actions are skipped. The actions are conditionally executed because they are performed only when a certain condition (cold outside) exists.

We perform mental tests like these every day. Here are some other examples:

- If the car is low on gas, stop at a service station and get gas.
- If it’s raining outside, go inside.
- If you’re hungry, get something to eat.

The most common way to code a decision structure in C++ is with the if statement. Figure 4-3 shows the general format of the if statement and a flowchart visually depicting how it works.

## Figure 4-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_188_0.png)

Notice that the statements inside the body of the if construct are contained within a set of curly braces. This creates what C++ calls a block and lets the compiler know which statements are associated with the if. The opening brace must be located after the if condition and before the first statement in the body. However, while following this requirement, different programmers choose different places to locate it. The two most common placements are shown in Figure 4-3. This book uses the form shown on the left. Your instructor will tell you what form he or she wants you to use.

Program 4-2 illustrates the use of an if statement. The user enters three test scores and the program calculates their average. If the average equals 100, the program congratulates the user on earning a perfect score.

## Program 4-2

```
// This program correctly averages 3 test scores.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int score1, score2, score3;
   double average;

   // Get the three test scores
   cout << "Enter 3 test scores and I will average them: ";
   cin >> score1 >> score2 >> score3;

   // Calculate and display the average score
   average = (score1 + score2 + score3) / 3.0;
   cout << fixed << showpoint << setprecision(1);
   cout << "Your average is " << average << endl;

   // If the average equals 100, congratulate the user
   if (average == 100)
   {  cout << "Congratulations! ";
      cout << "That's a perfect score!\n";
   }

   return 0;
}
