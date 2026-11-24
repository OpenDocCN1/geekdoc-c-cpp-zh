![](bbox=[0.28, 0.05, 0.65, 0.32])

not divisible by 4. If the assertion is true, the computer follows the instructions to return false, indicating that the year is not a leap year. If the assertion is false, the computer goes on to check the exceptions to the general rule. In Chapter 1, we said that this construct is like a fork in a road.

![](bbox=[0.08, 0.42, 0.29, 0.55])

Before we examine selection control structures in C++, let's look closely at how we get the computer to make decisions.

+   QUICK CHECK
+   
+   - 5.1.1 What does "flow of control" mean? (p. 186)
+   - 5.1.2 What is the "normal" flow of control for a program? (p. 186)
+   - 5.1.3 What control structure do we use when we want a computer to choose between alternative actions? (p. 186)
+   - 5.1.4 What does a branch allow the computer to do? (pp. 186–187)

# ## 5.2 Conditions and Logical Expressions

To ask a question in C++, we don't phrase it as a question; we state it as an assertion. If the assertion we make is true, the answer to the question is yes. If the statement is not true, the answer to the question is no. For example, if we want to ask, “Are we having spinach for dinner tonight?” we would say, “We are having spinach for dinner tonight.” If the assertion is true, the answer to the question is yes. If not, the answer is no.

So, asking questions in C++ means making an assertion that is either true or false. The computer evaluates the assertion, checking it against some internal condition (the values stored in certain variables, for instance) to see whether it is true or false.