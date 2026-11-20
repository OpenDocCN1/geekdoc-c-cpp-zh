
## A Closer Look at the for Statement's Header

Figure 5.3 takes a closer look at the for statement in Fig. 5.2. The first line—including the keyword for and everything in parentheses after for (line 8 in Fig. 5.2)—is sometimes called the for statement header. For the header "does it all"—it specifies each item needed for counter-controlled iteration with a control variable. If there's more than one statement in the body of the for, braces are required to define the body of the loop.

![](img/4280821619cd5e3c795c4b5e26f298e0_220_0.png)

Fig. 5.3 | for statement header components.

## General Format of a for Statement

The general format of the for statement is

```
for ( initialization; loopContinuationCondition; increment ) {
   statements
}
```

where the initialization expression names the loop's control variable and optionally provides its initial value, loopContinuationCondition determines whether the loop should continue executing and increment modifies the control variable's value, so that the loop-continuation condition eventually becomes false. The two semicolons in the for header are required. If the loop-continuation condition is initially false, the program does not execute the body. Instead, execution proceeds with the statement following the for.

## Representing a for Statement with an Equivalent while Statement

The for statement often can be represented with an equivalent while statement as follows:

```
initialization;

while ( loopContinuationCondition ) {
   statements

   increment;
}
```

In Section 5.8, we show a case in which a for statement cannot be represented with an equivalent while statement. Typically, for statements are used for counter-controlled iteration and while statements for sentinel-controlled iteration. However, while and for can each be used for either iteration type.

## Scope of a for Statement's Control Variable

If the initialization expression in the for header declares the control variable (i.e., the control variable's type is specified before the variable name, as in Fig. 5.2), the control variable can be used only in that statement—it will not exist outside it. This restricted use is known as the variable's scope. The scope of a variable defines where it can be used in a program. For example, a local variable can be used only in the method that declares it and only from the point of declaration through the next right brace (}), which is often the brace that closes the method body. Scope is discussed in detail in Chapter 6, Methods: A Deeper Look.

**Common Programming Error 5.3**
When a for statement's control variable is declared in the initialization section of the for's header, using the control variable after the for's body is a compilation error.

## Expressions in a for Statement's Header Are Optional

The three expressions in a for header are optional. If the loopContinuationCondition is omitted, Java assumes that it's always true, thus creating an infinite loop. You might omit the initialization expression if the program initializes the control variable before the loop. You might omit the increment expression if the program calculates the increment with statements in the loop's body or if no increment is needed. The increment expression in a for acts as if it were a standalone statement at the end of the for's body. So, the expressions in a for

```
counter = counter + 1
counter += 1
++counter
counter++
```

are equivalent increment expressions in a for statement. Many programmers prefer counter++ because it's concise and because a for loop evaluates its increment expression after its body executes, so the postfix increment form seems more natural. In this case, the variable being incremented does not appear in a larger expression, so preincrementing and postincrementing actually have the same effect.

**Common Programming Error 5.4**
Placing a semicolon immediately to the right of the right parenthesis of a for header makes that for's body an empty statement. This is normally a logic error.

**Error-Prevention Tip 5.4**
Infinite loops occur when the loop-continuation condition in an iteration statement never becomes false. To prevent this situation in a counter-controlled loop, ensure that the control variable is modified during each iteration of the loop so that the loop-continuation condition will eventually become false. In a sentinel-controlled loop, ensure that the sentinel value will be able to be input.

## Placing Arithmetic Expressions in a For Statement's Header

The initialization, loop-continuation condition and increment portions of a for statement can contain arithmetic expressions. For example, assume that x = 2 and y = 10. If x and y are not modified in the body of the loop, the statement

```
for (int j = x; j <= 4 * x * y; j += y / x)
```

is equivalent to the statement

```
for (int j = 2; j <= 80; j += 5)
```

The increment of a for statement may also be negative, in which case it's a decrement, and the loop counts downward.

## Using a for Statement's Control Variable in the Statement's Body

Programs frequently display the control-variable value or use it in calculations in the loop body, but this use is not required. The control variable is commonly used to control iteration without being mentioned in the body of the for.

> Error-Prevention Tip 5.5
> Although the value of the control variable can be changed in the body of a for loop, avoid doing so, because this practice can lead to subtle errors.

## UML Activity Diagram for the for Statement

The for statement's UML activity diagram is similar to that of the while statement (Fig. 4.6). Figure 5.4 shows the activity diagram for the for statement in Fig. 5.2. The diagram makes it clear that initialization occurs once before the loop-continuation test is evaluated the first time, and that incrementing occurs each time through the loop after the body statement executes.

![](img/4280821619cd5e3c795c4b5e26f298e0_222_0.png)

Fig. 5.4 | UML activity diagram for the for statement in Fig. 5.2.

## 5.4 Examples Using the for Statement

The following examples show techniques for varying the control variable in a for statement. In each case, we write only the appropriate header. Note the change in the relational operator for the loops that decrement the control variable.

- a) Vary the control variable from 1 to 100 in increments of 1.
  ```java
  for (int i = 1; i <= 100; i++)
  ```

- b) Vary the control variable from 100 to 1 in decrements of 1.
  ```java
  for (int i = 100; i >= 1; i--)
  ```

- c) Vary the control variable from 7 to 77 in increments of 7.
  ```java
  for (int i = 7; i <= 77; i += 7)
  ```

- d) Vary the control variable from 20 to 2 in decrements of 2.
  `for (int i = 20; i >= 2; i -= 2)`

- e) Vary the control variable over the values 2, 5, 8, 11, 14, 17, 20.
  `for (int i = 2; i <= 20; i += 3)`

- f) Vary the control variable over the values 99, 88, 77, 66, 55, 44, 33, 22, 11, 0.
  `for (int i = 99; i >= 0; i -= 11)`

> **Common Programming Error 5.5**
> Using an incorrect relational operator in the loop-continuation condition of a loop that counts downward (e.g., using `i < 1` instead of `i >= 1` in a loop counting down to 1) is usually a logic error.

> **Common Programming Error 5.6**
> Do not use equality operators (`==` or `!=`) in a loop-continuation condition if the loop's control variable increments or decrements by more than 1. For example, consider the for statement header `for (int counter = 1; counter <= 10; counter += 2)`. The loop-continuation test `counter == 10` never becomes false (resulting in an infinite loop) because counter increments by 2 after each iteration.

> **Error-Prevention Tip 5.6**
> Counting loops are error prone. In subsequent chapters, we'll introduce lambdas and streams—technologies that you can use to eliminate such errors.

### 5.4.1 Application: Summing the Even Integers from 2 to 20

We now consider two sample applications that demonstrate simple uses of for. The application in Fig. 5.5 uses a for statement to sum the even integers from 2 to 20 and store the result in an int variable called total.

```java
1 // Fig. 5.5: Sum.java
2 // Summing integers with the for statement.
3
4 public class Sum {
5    public static void main(String[] args) {
6       int total = 0;
7
8       // total even integers from 2 through 20
9       for (int number = 2; number <= 20; number += 2) {
10          total += number;
11       }
12
13       System.out.printf("Sum is %d%n", total);
14    }
15 }
```

Sum is 110

Fig. 5.5 | Summing integers with the for statement.
