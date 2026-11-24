![](bbox=[0.286, 0.063, 0.638, 0.273])

FIGURE 5.2 Selection (Branching) Control Structure

The LeapYear program in Chapter 1 shows the selection process at work. The computer must decide whether a year is a leap year. It does so by testing the assertion that the year is not divisible by 4. If the assertion is true, the computer follows the instructions to return false, indicating that the year is not a leap year. If the assertion is false, the computer goes on to check the exceptions to the general rule. In Chapter 1, we said that this construct is like a fork in a road.

![](bbox=[0.086, 0.476, 0.293, 0.606])

Before we examine selection control structures in C++, let's look closely at how we get the computer to make decisions.

+   5.1.1 What does a branch allow the computer to do? (pp. 190–191)
+   5.1.2 What does "flow of control" mean? (p. 190)
+   5.1.3 What is the "normal" flow of control for a program? (p. 190)
+   5.1.4 What control structure do we use when we want a computer to choose between alternative actions? (p. 190)

# 5.2 Conditions and Logical Expressions

To ask a question in C++, we don't phrase it as a question; we state it as an assertion. If the assertion we make is true, the answer to the question is yes. If the statement is not true, the answer to the question is no. For example, if we want to ask, "Are we having spinach for dinner tonight?" we would say, "We are having spinach for dinner tonight." If the assertion is true, the answer to the question is yes. If not, the answer is no.