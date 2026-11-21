
## DISPLAY 3.10 The Increment Operator as an Expression (part 2 of 2)

```
19 {
20 cin >> calories_for_item;
21 total_calories = total_calories
22 + calories_for_item;
23 }
24
25 cout << "Total calories eaten today = "
26 << total_calories << endl;
27 return 0;
28 }
29
```

### Sample Dialogue

How many items did you eat today?
7
Enter the number of calories in each of the
7 items eaten:
300 60 1200 600 150 1 120
Total calories eaten today = 2431

Everything we said about the increment operator applies to the decrement operator as well, except that the value of the variable is decreased by 1 rather than increased by 1. For example, consider the following code:

```
int number = 8;
int value_produced = number--;
cout << value_produced << endl;
cout << number << endl;
```

This produces the output

8
7

On the other hand, the code

```
int number = 8;
int value_produced = --number;
cout << value_produced << endl;
cout << number << endl;
```

produces the output

7
7

number-- returns the value of number and then decrements number; on the other hand, --number first decrements number and then returns the value of number.

### ++ and -- can only be used with variables

You cannot apply the increment and decrement operators to anything other than a single variable. Expressions such as (x + y)++, --(x + y), 5++, and so forth are all illegal in C++.

## SELF-TEST EXERCISES

- 21. What is the output of the following (when embedded in a complete program)?
```cpp
int count = 3;
while (count-- > 0)
    cout << count << " ";
```

- 22. What is the output of the following (when embedded in a complete program)?
```cpp
int count = 3;
while (--count > 0)
    cout << count << " ";
```

- 23. What is the output of the following (when embedded in a complete program)?
```cpp
int n = 1;
do
    cout << n << " ";
while (n++ <= 3);
```

- 24. What is the output of the following (when embedded in a complete program)?
```cpp
int n = 1;
do
    cout << n << " ";
while (++n <= 3);
```

## The for Statement

The while statement and the do-while statement are all the loop mechanisms you absolutely need. In fact, the while statement alone is enough. However, there is one sort of loop that is so common that C++ includes a special statement for this. In performing numeric calculations, it is common to do a calculation with the number 1, then with the number 2, then with 3, and so forth, until some last value is reached. For example, to add 1 through 10, you want the computer to perform the following statement ten times, with the value of n equal to 1 the first time and with n increased by 1 each subsequent time:

```
sum = sum + n;
```

The following is one way to accomplish this with a while statement:

```
sum = 0;
n = 1;
while (n <= 10)
{
    sum = sum + n;
    n++;
}
```

Although a while loop will do here, this sort of situation is just what the for statement (also called the for loop) was designed for. The following for statement will neatly accomplish the same task:

```
sum = 0;
for (n = 1; n <= 10; n++)
    sum = sum + n;
```

Let's look at this for statement piece by piece.

First, notice that the while loop version and the for loop version are made by putting together the same pieces: They both start with an assignment statement that sets the variable sum equal to 0. In both cases, this assignment statement for sum is placed before the loop statement itself begins. The loop statements themselves are both made from the pieces.

```
n = 1; n <= 10; n++ and sum = sum + n;
```

These pieces serve the same function in the for statement as they do in the while statement. The for statement is simply a more compact way of saying the same thing. Although other things are possible, we will only use for statements to perform loops controlled by one variable. In our example, that would be the variable n. With the equivalence of the previous two loops to guide us, let's go over the rules for writing a for statement.

A for statement begins with the keyword for followed by three things in parentheses that tell the computer what to do with the controlling variable. The beginning of a for statement looks like the following:

```
for (Initialization_Action; Boolean_Expression; Update_Action)
```

The n = 1 says that n is initialized to 1. The n <= 10 says the loop will continue to iterate the body as long as n is less than or equal to 10. The last expression, n++, says that n is incremented by 1 after each time the loop body is executed.

The three expressions at the start of a for statement are separated by two, and only two, semicolons. Do not succumb to the temptation to place a semicolon after the third expression. (The technical explanation is that these three things are expressions, not statements, and so do not require a semicolon at the end.)

Display 3.11 shows the syntax of a for statement and also describes the action of the for statement by showing how it translates into an equivalent while statement. Notice that in a for statement, as in the corresponding while statement, the stopping condition is tested before the first loop iteration. Thus, it is possible to have a for loop whose body is executed zero times.

## DISPLAY 3.11 The for Statement (part 1 of 2)

### for Statement

### SYNTAX

```
1 for (Initialization_Action; Boolean_Expression; Update_Action)
2 Body_Statement
```

### EXAMPLE

```
1 for (number = 100; number >= 0; number--)
2 cout << number
3 << " bottles of beer on the shelf.\n";
```

### Equivalent while Loop

### EQUIVALENT SYNTAX

```
1 Initialization_Action;
2 while (Boolean_Expression)
3 {
4 Body_Statement
5 Update_Action;
6 }
```

### EQUIVALENT EXAMPLE

```
1 number = 100;
2 while (number >= 0)
3 {
4     cout << number
5         << " bottles of beer on the shelf.\n";
6     number--;
7 }
```

Output
100 bottles of beer on the shelf.
99 bottles of beer on the shelf.
.
.
.
0 bottles of beer on the shelf.

### declaring variables within a for statement

Display 3.12 shows a sample for statement embedded in a complete (although very simple) program. The for statement in Display 3.12 is similar to the one discussed above, but it has one new feature. The variable n is declared when it is initialized to 1. So, the declaration of n is inside the for statement. The initializing action in a for statement can include a variable declaration. When a variable is used only within the for statement, this can be the best place to declare the variable. However, if the variable is also used outside of the for statement, then it is best to declare the variable outside of the for statement.

The ANSI C++ standard requires that a C++ compiler claiming compliance with the standard treat any declaration in a for loop initializer as if it were local to the body of the loop. Earlier C++ compilers did not do this. You should determine how your compiler treats variables declared in a for loop initializer. In the interests of portability, you should not write code that depends on this behavior. The ANSI C++ standard requires that variables declared in the initialization expression of a for loop be local to the block of the for loop. The next generation of C++ compilers will likely comply with this rule, but compilers presently available may or may not comply.

Our description of a for statement was a bit less general than what is allowed. The three expressions at the start of a for statement may be any C++ expressions and therefore they may involve more (or even fewer!) than one variable. However, our for statements will always use only a single variable in these expressions.

In the for statement in Display 3.12, the body was the simple assignment statement

```
sum = sum + n;
```
