# More Assignment Statements

There is a shorthand notation that combines the assignment operator (=) and an arithmetic operator so that a given variable can have its value changed by adding, subtracting, multiplying by, or dividing by a specified value. The general form is

```
Variable Op= Expression
```

which is equivalent to

```
Variable = Variable Op (Expression)
```

Op is an operator such as +, -, *, or /. The Expression can be another variable, a constant, or a more complicated arithmetic expression. Following are examples:

| Example | Equivalent to: |
| :--- | :--- |
| count += 2; | count = count + 2; |
| total -= discount; | total = total - discount; |
| bonus *= 2; | bonus = bonus * 2; |
| time /= rush_factor; | time = time / rush_factor; |
| change %= 100; | change = change % 100; |
| amount *= cnt1 + cnt2; | amount = amount * (cnt1 + cnt2); |

# 2.4 SIMPLE FLOW OF CONTROL

> "If you think we're wax-works," he said, "you ought to pay, you know. Wax-works weren't made to be looked at for nothing. Nohow!"
> "Contrariwise," added the one marked "DEE," "if you think we're alive, you ought to speak."
> LEWIS CARROLL, Through the Looking-Glass

The programs you have seen thus far each consist of a simple list of statements to be executed in the order given. However, to write more sophisticated programs, you will also need some way to vary the order in which statements are executed. The order in which statements are executed is often referred to as flow of control. In this section we will present two simple ways to add some flow of control to our programs. We will discuss a branching mechanism that lets your program choose between two alternative actions, choosing one or the other depending on the values of variables. We will also present a looping mechanism that lets your program repeat an action a number of times.