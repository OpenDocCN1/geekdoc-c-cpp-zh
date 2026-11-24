program, where it would be difficult to thoroughly test. By separately enclosing it in a test driver, we gain complete control of its environment and can directly supply the module’s inputs and check its outputs to ensure that it is correct. Once it has been tested, the code can be transplanted to its final place in the real program, where we can have confidence that it will work correctly.

![](bbox=[0.06, 0.18, 0.96, 0.38])

# 7.3 The For Statement

The For statement is designed to simplify the writing of count-controlled loops. The following statement prints out the integers from 1 through n:

```
for (count = 1; count <= n; count++)
   cout << count << endl;
```

This For statement means “Initialize the loop control variable count to 1. While count is less than or equal to n, execute the output statement and increment count by 1. Stop the loop after count has been incremented to n + 1.”

In C++, a For statement is merely a compact notation for a While loop. In fact, the compiler essentially translates a For statement into an equivalent While loop as follows:

![](bbox=[0.22, 0.64, 0.68, 0.82])

The syntax template for a For statement is shown here:

```
ForStatement
for (InitStatement Expression1 ; Expression2
   Statement
```