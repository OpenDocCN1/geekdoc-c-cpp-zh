The way these rules are connected is very important. If they were consulted individually, we might go out of the house wearing the wrong jacket or, possibly, more than one jacket. For instance, if it is windy, the third rule says to wear a windbreaker. What if it is both windy and very cold? Will we wear a windbreaker? A heavy coat? Both? Because of the order that the rules are consulted in, the first rule will determine that a heavy coat is needed. The third rule will not be consulted, and we will go outside wearing the most appropriate garment.

VideoNote
Using an if/
else if
Statement

This type of decision making is also very common in programming. In C++ it can be accomplished through the if/else if statement. Figure 4-5 shows its format and a flowchart visually depicting how it works.

# Figure 4-5

![](bbox=[0.25, 0.3, 0.75, 0.62])

This construction is like a chain of if/else statements. The else part of one statement is linked to the if part of another. When put together this way, the chain of if/elses becomes one long statement. Program 4-7 shows an example. The user is asked to enter a numeric test score, and the program displays the letter grade earned.

# Program 4-7

```
1 // This program uses an if/else if statement to assign a
2 // letter grade of A, B, C, D, or F to a numeric test score.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    // Create named constants to hold minimum
9    // scores required for each letter grade.
```