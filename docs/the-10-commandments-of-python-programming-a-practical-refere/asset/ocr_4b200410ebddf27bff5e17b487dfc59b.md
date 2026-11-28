# # Python Control Flow Reference Sheet

In Python, control flow is the logic that determines which tasks your program must complete and in what order. Control flow statements direct program execution by testing conditions or changing the order of execution. Control flow statements, control keywords, and branching statements are other names for these. Control Flow Statements allow us to alter the normal sequence of code execution. They cause the program to jump to different locations during execution based on the fulfillment of a certain condition. Python provides the following control flow statements.

| Operators | Syntax | Basic Meaning | Example Expression in Python |
| :--- | :--- | :--- | :--- |
| `if... statement` | `if test expression: Body of if` | Evaluate the test expression and will execute the body of if only if the test expression is True. | `>>> num = 5
>>> if num > 0:
...     print(num, "is a positive number.")
...     print("Good job!")
...
# Output:
5 is a positive number.
Good job!` |
| `if...else statement` | `if test expression: Body of if
else: Body of else` | The test expression is evaluated, and either body of if or body of else is executed. If test expression is True, body of if is executed but if test expression is False, body of else is executed. | `>>> num = -5
>>> if num >= 0:
...     print("Positive or Zero")
... else:
...     print("Negative number")
...
# Output:
Negative number` |
| `if...elif...else Statement` | `if test expression: Body of if
elif test expression: Body of elif
else: Body of else` | In an if...elif...else, if looks for conditions. It executes the block of code immediately following the first condition that is found true. If all conditions are false, the body of else is executed. | `>>> num = 5.2
>>> if num > 0:
...     print("Positive number")
... elif num == 0:
...     print("Zero")
... else:
...     print("Negative number")
...
# Output:
-5.2 is a negative number.` |
| `for...in` | `for val in sequence: Body of for` | Each time the `for` loop runs, the item in the sequence is assigned to the iterating variable. The loop continues until we reach the last item in the sequence. The body of for loop is indented and is run for each item in the sequence. | `>>> numbs = [6, 5, 3, 8, 2, 5, 11]
>>> val = 0
>>> for val in numbs:
...     sum = sum + val
...
>>> print("The sum is", sum)
...
# Output:
The sum is 35` |
| `range()` | `range(val)
range(start, stop[, step])
list(range(val))` | The range function can be used to generate a sequence of numbers. The range function can take one, two or three arguments:
start: starting number of the sequence.
stop: generate numbers up to, but not including this number.
step: difference between each number in the sequence.
If no step is specified, the default is 1. | `>>> print(range(5))
>>> print(list(range(5)))
>>> print(list(range(1, 5)))
>>> print(list(range(0, 10, 2)))
...
# Output:
range(0, 5)
[0, 1, 2, 3, 4]
[1, 2, 3, 4]
[0, 2, 4, 6, 8]
>>> 2, 5, 11, 14
# every 3 steps` |