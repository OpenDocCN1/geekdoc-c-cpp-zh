

for item in iterable:
    # code to be executed
```

The for loop will iterate over the items in the iterable, and for each item, it will assign the value to the item variable and execute the code inside the loop. Here is an example of a for loop in Python that iterates over a list of numbers.

**Code 4.12 A Program to demonstrate for loop in Python that iterates over a list of numbers.**

```
for i in [1, 2, 3, 4, 5]:
    print(i)
```

This for loop will print the numbers 1 through 5. It is also possible to use a break statement inside of a for loop to exit the loop early, or a continue statement to skip the remainder of the current iteration and move on to the next one.

```
for i in [1, 2, 3, 4, 5]:
    if i == 3:
        break
    print(i)
```

This for loop will print the numbers 1 and 2, and then exit when it encounters the number 3.

```
for i in [1, 2, 3, 4, 5]:
    if i % 2 == 0:
        continue
    print(i)
```

This for loop will print the odd numbers 1, 3, and 5, because the continue statement causes the loop to skip the remainder of the current iteration when i is even.

**Code 4.13 A Program to print sum of all the numbers given in a list.**

```
numbers = [1, 2, 3, 4, 5]
sum = 0
for num in numbers:
    sum += num
print("Sum of all numbers:", sum)
```

## 4.2.6 The range() Function

The range() function in Python is a built-in function that returns a sequence of numbers, starting from 0 by default, increments by 1 (also by default), and ends at a specified number. The syntax for the range() function is as follows:

```
range(stop)
range(start, stop[, step])
```

The stop parameter is required and specifies the end of the sequence. The start parameter is optional and specifies the starting number of the sequence. The step parameter is also optional and specifies the increment between each number in the sequence. Here are some examples of using the range() function:

**Code 4.14 Illustration of range() function**

```
# Print the numbers 0 through 9
for i in range(10):
    print(i)

# Print the numbers 2 through 9
for i in range(2, 10):
    print(i)

# Print the even numbers 0 through 8
for i in range(0, 10, 2):
    print(i)

# Print the odd numbers 1 through 9
for i in range(1, 10, 2):
    print(i)
```

The range() function is often used with a for loop to repeat a block of code a specific number of times. For example:

```
for i in range(5):
    print("Hello, World!")
```

This code will print "Hello, World!" 5 times.

Note that the range() function returns a sequence of numbers, but does not actually create a list. To create a list from a range(), you can use the list() function.

```python
numbers = list(range(10))
print(numbers) # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## 4.2.7 For Loop with else

In Python, the else clause of a for loop can be used to specify a block of code that should be executed after the loop has finished executing, but only if the loop completed normally (i.e., if the loop was not exited prematurely by a break statement). Here is an example of using an else clause with a for loop in Python:

```python
for i in [1, 2, 3, 4, 5]:
    print(i)
else:
    print("Done!")
```

In this example, the for loop will print the numbers 1 through 5, and then the else clause will be executed, printing “Done!”. If the for loop is exited prematurely by a break statement, the else clause will not be executed. For example:

**Code 4.15 break statement**

```python
for i in [1, 2, 3, 4, 5]:
    if i == 3:
        break
    print(i)
else:
    print("Done!")
```

In this example, the for loop will print the numbers 1 and 2, and then exit when it encounters the number 3. The else clause will not be executed.

The else clause of a for loop can be useful for executing clean-up code or for handling cases where the loop did not execute at all (e.g., if the iterable object is empty).

## 4.2.8 Nested Loops

It is possible to have loops inside of other loops in Python, known as nested loops. The inner loop will be executed completely for each iteration of the outer loop. Here is an example of a nested loop in Python:

**Code 4.16 Illustration of nested loop**

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, j)
```

This code will print the following:

```
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

The inner loop (the for loop with the variable j) will be executed completely for each iteration of the outer loop (the for loop with the variable i).

It is also possible to use a break statement inside a nested loop to exit both the inner loop and the outer loop, or a continue statement to skip the remainder of the current iteration of the inner loop and move on to the next one.

```python
for i in range(1, 4):
    for j in range(1, 4):
        if j == 2:
            break
        print(i, j)
```

This code will print the following:

```
1 1
2 1
3 1
```

The inner loop will exit when j becomes 2, causing the outer loop to move on to the next iteration.

```
for i in range(1, 4):
    for j in range(1, 4):
        if j == 2:
            continue
        print(i, j)
```

This code will print the following:

```
1 1
1 3
2 1
2 3
3 1
3 3
```

The inner loop will skip the remainder of the current iteration when j becomes 2, but the outer loop will continue running.

## 4.3 Python Control Statements

In Python to control the flow of the program basically used control statements are:

- break Statement
- continue Statement
- pass Statement

### 4.3.1 Python Break Statement

The break statement in Python is used to exit a loop early before the loop's condition becomes False. When a break statement is encountered inside a loop, the loop is immediately terminated, and the program execution moves to the next statement after the loop. Here is an example of using a break statement in a for loop in Python:

**Code 4.17 break statement in Python**

```
for i in range(10):
    if i == 5:
        break
    print(i)
```

This for loop will print the numbers 0 through 4, and then exit when i becomes 5. The output will be:

```
0
1
2
3
4
```

It is also possible to use a break statement inside a while loop:

```
i = 0
while True:
    print(i)
    i += 1
    if i == 5:
        break
```

This while loop will print the numbers 0 through 4, and then exit when i becomes 5. The output will be:

```
0
1
2
3
4
```

### 4.3.2 Python Continue Statement

In Python, the continue statement is used to skip the current iteration of a loop and move on to the next iteration. It is used to interrupt the normal flow of a loop and return control to the beginning of the loop, allowing the next iteration to begin.

Here is an example of how to use the continue statement in a for loop:

**Code 4.18 Illustration of continue statement**

```
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)
```

The output of this code will be:

```
1
3
5
7
9
```

The continue statement is encountered when it is even, causing the current iteration to be skipped and control to be returned to the beginning of the loop. As a result, only odd numbers from 1 to 9 are printed.

The continue statement can also be used in a while loop. In this case, it would cause the loop to skip the rest of the current iteration and move on to the next iteration, just as it does in a for loop.

```
i = 0
while i < 10:
    i += 1
    if i % 2 == 0:
        continue
    print(i)
```

This code will have the same output as the for loop example above.

### 4.3.3 Python Pass Statement

In Python, the pass statement is a null operation - it does nothing. It is used as a placeholder in code blocks where some action is required, but no action is necessary. For example, you might use the pass statement in an if statement when you have not yet decided what action to take:

```python
if some_condition:
    pass
```

The pass statement can also be used in a for or while loop when you have not yet decided what to do in the loop body:

**Code 4.19 Illustration of pass statement**

```python
for i in range(10):
    pass
```

```python
i = 0
while i < 10:
    i += 1
    pass
```

In both of these examples, the loop will iterate the specified number of times, but no action will be taken in the loop body.

The pass statement is often used as a placeholder while writing code, allowing you to get the basic structure of a program in place before adding more detailed code. It is also used in code blocks where the syntax requires a statement, but no action is needed.

## 4.4 Summary

In this chapter, we learned about the control structures available in Python. These include decision-making statements such as “if,” “if else,” and “elif,” as well as looping constructs like “while” and “for.” We also covered features like “while loop with else” and “for loop with else,” as well as the “range()” function. Additionally, we discussed control statements like “break,” “continue,” and “pass,” and provided flow diagrams for each control structure.

