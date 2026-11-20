To return a value, you just write return followed by the value you want, which in this case is price. To use a function that returns a value, you call it in a place that would expect a value. For example, to set the priceOfCookie variable, call the calculateCookiePrice() function and enter a cost, such as 6:

```
priceOfCookie = calculateCookiePrice(6) # Value will be 80
```

You can use functions that return values to set the values of variables, and you can use them anywhere that you are expected to put a value, even as an argument for another function.

Functions that do not return a value cannot be used to set the values of variables. Let’s take a quick look at the difference.

Because the following function returns a value, it can be used anywhere a value can be used, such as to set a variable or even as an argument in another function call:

```
def numberOfChickens():
    return 5

coop = numberOfChickens()
print(numberOfChickens())
```

Run this code to see its output. You can treat the result from the function like a value and even do math with it. Here I add 4 to the returned value and store it in a variable called extraChickens:

```
extraChickens = 4 + numberOfChickens() # Value of 9
```

However, the following function doesn’t have a return statement, which means you can’t use it in place of a value. All you can do is call the function:

```
def chickenNoise():
    print("Cluck")

chickenNoise()
```

Writing this code in the text editor and running it prints “Cluck”, although it can’t be used in other statements because it doesn’t return a value to the program. For example, I could try to concatenate the function with a string, like so:

```
multipleNoises = chickenNoise() + ", Bork"
```

If I ran this program, I would get the following error message:

```
Traceback (most recent call last):
  File "pyshell#39", line 1, in <module>
    multipleNoises = chickenNoise() + ", Bork"
TypeError: unsupported operand type(s) for +: 'function' and 'str'
```