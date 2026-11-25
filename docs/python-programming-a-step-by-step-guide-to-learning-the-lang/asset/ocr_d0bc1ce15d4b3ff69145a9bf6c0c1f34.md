# 4.2.1 Types of Loops

+   - while loop
+   - Infinite loop
+   - for loop
+   - Nested loop

# 4.2.2 Python While Loop

A while loop in Python is used to execute a block of code repeatedly as long as a certain condition is True. The syntax for a while loop is as follows:

```
while condition:
    # code to be executed
```

The code inside the while loop will be executed repeatedly until the condition becomes False. It is important to make sure that the condition eventually becomes False, or the loop will run indefinitely, which is known as an infinite loop. Here is an example of a while loop in Python:

# Code 4.9 A Program to print numbers from 0 to 9.

```
i = 0
while i < 10:
    print(i)
    i += 1
```

This while loop will print the numbers 0 through 9.

It is also possible to use a break statement inside a while loop to exit the loop early, or a continue statement to skip the remainder of the current iteration and move on to the next one.

```
i = 0
while True:
    if i == 5:
        break
    print(i)
    i += 1
```

This while loop will run indefinitely, but the break statement will cause it to exit when i becomes 5. The output will be the numbers 0 through 4.