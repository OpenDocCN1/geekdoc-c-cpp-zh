# # If-Else Conditional Statements

The programs you have created thus far execute each line in order from top to bottom.

The if keyword makes it possible to run code only if a condition is met, such as whether two variables are equal, one variable is larger than a specific value, or a bool variable has the value true.

The following if statement displays a message only when an integer called zombies meets a specific condition:

```
if (zombies == 0)
    std::cout << "No more zombies!\n";
```

This code displays the words “No more zombies!” if the zombies variable equals 0. The expression within parentheses is the condition. If the expression is true, the statement following the if is executed. If it is false, the statement is skipped.

For example, if the zombies variable equals 25 when this code runs, nothing is displayed.

The expression must be true for the conditional code to be executed. Because bool variables can be true or false, one can be used as the condition:

```
bool run = true;
if (run)
    std::cout << "Running\n";
```

This code displays the text “Running” only when the bool variable run equals true.

# ## The Else Clause

A program can execute one statement if an if condition is true and another if it is false. The else keyword identifies the statement to execute when the condition is false:

```
if (zombies == 0)
    std::cout << "No more zombies!\n";
else
    std::cout << "Beware the zombie apocalypse!\n";
```

The Grader program in Listing 4.3 demonstrates the use of conditional statements.

# ### LISTING 4.3 The Full Text of Grader.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
```