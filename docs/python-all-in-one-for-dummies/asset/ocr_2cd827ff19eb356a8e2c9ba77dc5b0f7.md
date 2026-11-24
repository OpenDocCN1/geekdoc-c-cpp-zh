```
import math
pi = math.pi
e = math.e
tau = math.tau
x = 61
y = 7
z = 22324.5454
print(pi)
print(e)
print(tau)
print(math.sqrt(x))
print(math.factorial(y))
print(math.floor(z))
print(math.degrees(y))
print(math.radians(45))

3.141592653589793
2.718281828459045
6.283185307179586
9.0
5040
-23235
401.7045659157626
0.7853981633974483
```

FIGURE 1-5: More playing around with built-in math constants.

# Formatting Numbers

Over the years, Python has offered different methods for displaying numbers in formats familiar to humans. For example, most people would rather see dollar amounts expressed in the format $1,234.56 than 1234.560065950695405695405959. The easiest way to format numbers in Python, starting with version 3.6, is to use f-strings.

# Formatting with f-strings

Format strings, or f-strings, are the easiest way to format data in Python. All you need is a lowercase f or uppercase F followed immediately by some text or expressions enclosed in quotation marks. Here is an example:

```
f'Hello {username}*'
```

The f before the first quotation mark tells Python that what follows is a format string. Inside the quotation marks, the text, called the literal part, is displayed literally (exactly as typed in the f-string). Anything in curly braces is the expression part of the f-string, a placeholder for what will appear when the code executes.