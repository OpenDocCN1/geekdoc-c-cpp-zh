Sometimes you want one of the two alternatives in an if-else statement to do nothing at all. In C++ this can be accomplished by omitting the else part. These sorts of statements are referred to as **if statements** to distinguish them from if-else statements. For example, the first of the following two statements is an if statement:

```
```cpp
if (sales >= minimum)
    salary = salary + bonus;
cout << "salary = $" << salary;
```
```

If the value of sales is greater than or equal to the value of minimum, the assignment statement is executed and then the following cout statement is executed. On the other hand, if the value of sales is less than minimum, then the embedded assignment statement is not executed, so the if statement causes no change (that is, no bonus is added to the base salary), and the program proceeds directly to the cout statement.

# ## The "or" Operator ||

You can form a more elaborate Boolean expression by combining two simple tests using the "or" operator ||.

# ### SYNTAX (FOR A BOOLEAN EXPRESSION USING ||)

```
```
((Comparison_1) || (Comparison_2)
```
```

# ### EXAMPLE (WITHIN an if-else STATEMENT)

```
```cpp
if ( (x == 1) || (x == y) )
    cout << "x is 1 or x equals y.\n";
else
    cout << "x is neither 1 nor equal to y.\n";
```
```

If the value of x is equal to 1 or the value of x is equal to the value of y (or both), then the first cout statement will be executed; otherwise, the second cout statement will be executed.

# ## PITFALL Strings of Inequalities

Do not use a string of inequalities such as the following in your program:

```
```cpp
if (x < z < y)  <-- Do not do this!
    cout << "z is between x and y.";
```
```