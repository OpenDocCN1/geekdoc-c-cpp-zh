# Figure 4-3

![](bbox=[0.38, 0.13, 0.63, 0.42])

One way to code a decision structure in C++ is with the if statement. Here is the general format of the if statement:

```
if (expression); statement;
```

The if statement is simple in the way it works: If the value of the expression inside the parentheses is true, the very next statement is executed. Otherwise, it is skipped. The statement is conditionally executed because it only executes under the condition that the expression in the parentheses is true. Program 4-2 shows an example of an if statement. The user enters three test scores and the program calculates their average. If the average is greater than 95, the program congratulates the user on obtaining a high score.

# Program 4-2

```
1 // This program averages three test scores
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
5
6 int main()
7 {
8 int score1, score2, score3; // To hold three test scores
9 double average; // To hold the average score
10
```