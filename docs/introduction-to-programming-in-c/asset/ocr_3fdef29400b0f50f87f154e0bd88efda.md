evaluates to true, and terminating when the condition evaluates to false. This purpose is different from that of the if statement. However, there is some similarity in their form. All of these statements contain a conditional clause that is evaluated to determine whether or not to continue executing the scope of the iteration. The available conditional clauses are of the same types that are available for if statements, and they include simple conditionals, including abbreviated conditionals and arithmetic expressions (including calls to functions), and compound conditionals. The scope of the iteration is enclosed in curly brackets if it is composed of several C++ statements, or it is not so enclosed if it contains only one statement within its scope. Note that one special case of the for statement allows its subordinate scope to contain no statements at all.

# 3.6.1 The while Statement

The while statement is the simplest of these iterative statements and will be discussed first. The do statement includes the while statement and is only slightly more complex. The most complex of these statements is the for statement. Each of these statements will be discussed in turn.

The general form of the while statement is shown below.

```
while (conditional clause)
{ // scope to be iterated }
```

The conditional clause is the same type as the conditional clause in an if statement and is evaluated in the same way. This general format tells us that the conditional clause is