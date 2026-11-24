# 5.3 The If Statement

Now that we've seen how to write logical expressions, let's use them to alter the normal flow of control in a program. The If statement is the fundamental control structure that allows branches in the flow of control. With it, we can ask a question and choose a course of action: If a certain condition exists, then perform one action, else perform a different action.

At run time, the computer performs just one of the two actions, depending on the result of the condition being tested. Yet we must include the code for both actions in the program. Why? Because, depending on the circumstances, the computer can choose to execute either of them. The If statement gives us a way of including both actions in a program and gives the computer a way of deciding which action to take.

![](bbox=[0.267, 0.453, 0.731, 0.633])

FIGURE 5.3 If-Then-Else Flow of Control

# The If-Then-Else Form

In C++, the IF statement comes in two forms: the If-Then-Else form and the If-Then form. Let's look first at the If-Then-Else. Here is its syntax template: If Statement (the If-Then-Else form)

```
if ( Expression )
    Statement1A
else
    Statement1B
```