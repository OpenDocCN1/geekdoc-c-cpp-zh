
| Operators | Syntax | Basic Meaning | Example Expression in Python |
| :--- | :--- | :--- | :--- |
| join() | `string.join(iterable)` | This method joins all the elements of an iterable (list, tuple, string) | `>>> elem1 = "sam"`<br>`>>> elem2 = "1234"`<br>`# each element of elem2 is separated by elem1`<br>`>>> print(elem1.join(elem2))`<br>`1sam2sam3sam4`<br>`# OUTPUT: 1 join element 2: 1sam2sam3sam4` |
| split() | `str.split(separator, maxsplit)` | Splits a string at the specified separator and returns a list of strings. | `>>> phrase = "I Love Python"`<br>`>>> print(phrase.split())`<br>`['I', 'Love', 'Python']`<br>`>>> eggs = "Eggs, Waffle, Bread"`<br>`>>> eggs.split(", ")`<br>`['Eggs', 'Waffle', 'Bread']`<br>`# OUTPUT: ['I', 'Love', 'Python']`<br>`>>> print(eggs.split(','))`<br>`>>> ['Eggs', ' Waffle', ' Bread']` |
| rjust() [ljust()] | `string.rjust(width[, fillchar])`<br>- width = width of the given string.<br>- fillchar = character to fill the remaining width of the string. | Right or left text alignment justify. | `>>> name = 'cat'`<br>`>>> eggs = 6`<br>`>>> fillchar = '/'`<br>`# Print right justified string`<br>`>>> print(f"{name:rjust(10, fillchar)}")`<br>`# OUTPUT: //////cat`<br>`# Notice 3 slashes are added to fill in the missing 3 spaces to account for width 4` |
| strip() [rstrip() [lstrip()]] | `string.strip([chars])` | Remove any white space. | `>>> message = ' This cheat Sheet is awesome '`<br>`# Remove leading and trailing whitespace`<br>`>>> print("Message:", message.strip())`<br>`# OUTPUT: This cheat Sheet is awesome` |
| Concatenate | Using + | | `>>> 'Mark' + 'Smith'`<br>`# OUTPUT:`<br>`>>> 'MarkSmith'` |
| Concatenate | Using 2 string literal together | Join two or more strings into one. | `>>> 'Mark' 'Smith'`<br>`# OUTPUT:`<br>`>>> 'MarkSmith'` |
| Concatenate | Using Parenthesis | | `>>> s = ('John'`<br>`... 'Smith')`<br>`# OUTPUT:`<br>`>>> 'JohnSmith'` |
| Replicate | Using the multiplication sign | Duplicate a string using the given quantity | `>>> 'Cheat Sheet' * 3`<br>`# OUTPUT:`<br>`>>> 'Cheat SheetCheat SheetCheat Sheet'` |

## Python Formatting Strings Reference Sheet

When working with strings in Python, you must understand how to format them. You may need to display numbers in a specific format or add special characters such as quotation marks, apostrophes, dashes, and so on. In this case, formatting strings are crucial. String formatting is also known as string interpolation or string formatting.

Strings are character sequences in Python. The word "cat", for example, is a string made up of three characters: c, a, and t. Strings can be formatted to change how they appear visually. To do so, we must use double quotes around the formatting codes. This Cheat Sheet will show you how to format strings in Python using special characters.

| Operators | Syntax | Basic Meaning | Example Expression in Python |
| :--- | :--- | :--- | :--- |
| str.format() | `str.format()` | Pass the object into the format() function for string interpolation. | `>>> name = "Cheat Sheet"`<br>`>>> print("Hello, {0}".format(name))`<br>`# OUTPUT:`<br>`>>> Hello, Cheat Sheet` |
| f-string Formatted string literals | `f'string {expression}'` | Provide a minimal syntax for embedding expressions inside string literals. | `# f' stores the values of both the phrase and declare variables`<br>`>>> phrase = "Python Cheat Sheet"`<br>`>>> declare = "Awesome"`<br>`>>> print(f'This {phrase} is {declare}!')`<br>`# OUTPUT:`<br>`>>> This Python Cheat Sheet is Awesome!` |
| expandtabs() | | Replaces characters with whitespace (tab). | `>>> str = "love\t12345\tpython"`<br>`>>> tabsize is set to 2:`<br>`>>> print("Tabsize 2:", str.expandtabs(2))`<br>`# OUTPUT:`<br>`>>> Tabsize 2: love 12345 python`<br>`>>> tabsize is set to 4:`<br>`>>> print("Tabsize 4:", str.expandtabs(4))`<br>`# OUTPUT:`<br>`>>> Tabsize 2: love 12345 python`<br>`>>> Tabsize 4: love 12345 python` |

## Python Formatting Numbers Reference Sheet

When it comes to data and statistics, numbers are crucial. In a program, numbers can take on a variety of shapes and meanings. There are several ways to format numbers in Python to make them more readable. The “format” function in Python can be used to format numbers. The format function allows you to customize how a number appears in the output. You can use it to display a specific number of digits to the left of the decimal point, or to display the number in scientific notation or exponential format. Continue reading this to learn how to use the “format” function.

| Operators | Basic Meaning | Example Expression in Python |
|---|---|---|
| `{:.2f}` | Format float 2 decimal places (Precision operator) | `>>> print('{:.2f}'.format(3.14259))`<br>`>>> 3.14 # OUTPUT` |
| `{:+.1f}` | Format float with positive sign | `>>> print('{:+.1f}'.format(3.14259))`<br>`>>> +3.1 # OUTPUT` |
| `{:-.3f}` | Format float with negative sign | `>>> print('{:-.3f}'.format(-3.14259))`<br>`>>> -3.143 # OUTPUT` |
| `{:0f}` | Format float to integer (precision operator) | `>>> print('{:0f}'.format(6.5))`<br>`>>> 6 # OUTPUT` |
| `{:0>2d}` | Pad number with zeros (left padding, width 2) | `>>> print('{:0>2d}'.format(3))`<br>`>>> 03 # OUTPUT` |
| `{:x<4d}` | Pad number with x's (right padding, width 4) | `>>> print('{:x<4d}'.format(3))`<br>`>>> 3xxx # OUTPUT` |
| `{:,}` | Number format with comma separator | `>>> print('{:,}'.format(13589965))`<br>`>>> 13,589,865 # OUTPUT` |
| `{:.2%}` | Format percentage | `>>> print('{:.2%}'.format(29))`<br>`>>> 25.00% # OUTPUT` |
| `{:.2e}` | Exponent notation, with specified number of digits after decimal. | `>>> print('{:.2e}'.format(3563))`<br>`>>> 3.60e+03 # OUTPUT` |
| `{:11d}` | Right-aligned (default, width 11) | `>>> print('{:11d}'.format(156))`<br>`>>> 156 # OUTPUT` |
| `{:<11d}` | Left-aligned (width 11) | `>>> print('{:<11d}'.format(156))`<br>`>>> 156 # OUTPUT` |
| `{:^11d}` | Center aligned (width 11) | `>>> print('{:^11d}'.format(156))`<br>`>>> 156 # OUTPUT` |

## If, Elif, Else Flow Chart in Python

The conditional statements **if**, **else**, and **elif** are used to control code execution in Python. These statements can be used in a variety of ways, but their primary purpose is to validate conditions prior to running different sections of a larger program. Choosing which code to run based on these conditions can help you save time while also giving you more control over how your program runs. As a result, they're found in a wide range of programming languages.

The "**if**" statement is commonly used to determine whether a condition is true or false. If the condition is true, execution proceeds to the next statements; if the condition is false, execution terminates with the first statement after the "**if**". The "**elif**" statement enables you to test multiple conditions at the same time. The "**else**" statement is used to execute one of several code blocks when no other condition is met. It is typically used following an **if/else** or **elif/else** pair. The "**else**" statement should be followed by a colon (:).

The "**if**" statements are the most basic of Python's conditional statements and should be used whenever you only want to execute one section of code based on a single condition. The **if/else/elif** constructs, on the other hand, are more complex because they require you to check multiple conditions sequentially before deciding what code to run. As a result, when you need more complex behavior than can be expressed with an "**if**" alone, it is recommended that you combine an "**if**" with an **elif** or **else** statement. The flow chart below explains the conventional **if**-statement.

### if...elif...else expression Flow-Chart in Python

![](img/bdd1ba3c6a67f9d828f318e582ba649c_30_0.png)

Figure 2.0 - (Visualized Conditional Flow Chart)

## For - Loop Flow Chart in Python

If you're used to conditional statements in other programming languages, you'll recognize a basic for-loop in Python. The for-loop is used to iterate through a list of values one by one. In its most basic form, the code looks like this:

```
>>> for (target) in range (iterator):
... block of code
```

The first value is assigned to the variable “iteration,” the second to the variable “value,” and so on. So, the operation looks like this:

```
>>> for i in range(10):
... print(i)
```

The syntax appears to be straightforward, but there are some subtle differences when compared to conditional statements in other programming languages. A for loop compares the current value of a variable to a given condition rather than comparing two variables and evaluating the result. If the condition is met, the iteration number is increased by one. However, if the condition is false, the iteration remains at 0. Please keep in mind that this does not always imply that iteration will be zero! It simply means that there are no more values to iterate over, the iteration will end and the value will be reset to zero. This can be useful when attempting to simulate an infinite loop without actually creating one.

To exit the loop prematurely, use the break statement. Assume you want to know how many times each number appears in a list. You can accomplish this by constructing a simple loop:

```
>>> for x in [1, 2, 3, 4, 5]:
... # Perform some action on x
... # Determine whether x is already at the end.
... if x == 4: break
... print(x)
```

This example outputs: 1 2 3 4. Even though the value was 5, Python would have counted four times. This is due to the break statement being set to the value 4. The loop is terminated when the value of 4 is reached. The following two pages are cheat sheets that go into greater detail about how to use for-loop conditional statements in Python.

![](img/bdd1ba3c6a67f9d828f318e582ba649c_31_0.png)

Figure 3.9 - For Loop Conditional Flow Chart with Python Function
